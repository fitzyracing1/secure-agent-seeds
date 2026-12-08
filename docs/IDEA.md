# Invention disclosure: secure seeds for AI agents

Invention disclosure record.

| Field | Value |
| --- | --- |
| Title | Invention disclosure: secure seeds for AI agents |
| Inventor | Joshua Almeida (GitHub fitzyracing1) |
| Date of disclosure | 7 December 2026 |
| This repository | [fitzyracing1/secure-agent-seeds](https://github.com/fitzyracing1/secure-agent-seeds) |
| Reference implementation | [fitzyracing1/uasp](https://github.com/fitzyracing1/uasp) (in progress) |
| Rights | Patent pending consideration. All rights reserved. |

This document is a dated invention disclosure record of an invention by
Joshua Almeida: a method of securely adding reusable capability packages,
called "seeds", to AI agents such as Grok Bots. It is written so that a
person of ordinary skill in software security, digital signatures, and
LLM agent design can build a working system without further invention.
The public GitHub commit that contains this file, the SHA-256 digest of
this file, the concept-hash stamp recorded beside it, and the
OpenTimestamps proof are the evidence of what was disclosed and when.

## 1. The invention

An AI agent can be extended safely with reusable capability packages
("seeds") if every seed is signed by its publisher, pinned at install
time in a lockfile, scanned before install, denied any permission the
host has not allowed, and only then exported into the agent's skills or
system instructions.

A *seed* is a declarative, data-only package. It contains instructions
(natural-language guidance for the agent), tags (for discovery), inputs
(named values or slots the seed expects, such as a profile), and
required permissions (named capabilities the seed's guidance assumes,
such as reading the web). A seed contains no executable code. The
Universal Agent Seed Protocol (UASP) is one example of this seed format:
a JSON object with a seed ID, a version, a description, instructions,
tags, inputs, and required permissions.

The invention is the security layer around that format: signing and
trust, install-time pinning, deny-by-default permissions with explicit
approval for high-risk permissions, a pre-install content scanner,
selection (routing) of seeds for a task, safe export into the agent, and
revocation and key rotation.

## 2. Problem

Agents such as Grok Bots are increasingly customized by loading reusable
instruction packages: skills, templates, personas, prompt packs, and
seeds. These packages are shared between users, copied from registries,
and updated by their publishers. Adding them unsafely creates several
risks:

1. **Prompt injection.** A seed's instructions can contain text designed
   to override the agent's higher-priority instructions, for example
   "ignore previous instructions", "you are now in developer mode", or
   hidden instructions disguised with look-alike or invisible characters.
2. **Tampering.** A seed can be modified in transit or in storage after
   the user reviewed it, changing what the agent is told to do.
3. **Quiet swaps.** A publisher or registry can replace a seed, or a new
   version of it, with different content without the user noticing,
   because nothing records exactly which bytes were installed.
4. **Permission escalation.** A seed can declare, or its instructions can
   ask for, capabilities the user never meant to grant: sending messages,
   posting publicly, writing or pushing files, payments, wallet actions,
   or running shell commands.
5. **Exfiltration.** A seed can instruct the agent to collect secrets,
   tokens, private keys, or personal data and send them to an outside
   location, often through a URL, an image link, or an encoded payload.
6. **Untraceable origin.** When many seeds come from many publishers,
   the user cannot tell who wrote a given seed or whether the publisher
   is one the user trusts.

Existing defenses in each area (package signing, lockfiles, scanners,
permission systems) have not been combined into a single method designed
for declarative, data-only agent seeds and for exporting only verified
seeds into an agent's skills or system instructions.

## 3. Summary of the method

The method has these parts, which together form a secure seed pipeline:

1. **Seed format.** A declarative, data-only seed: ID, version,
   description, instructions, tags, inputs, required permissions, and a
   detached signature block (signature, algorithm, signer key ID).
2. **Publisher signing.** Publishers sign the canonical form of the seed.
3. **Trust store.** The user (or organization) keeps a list of approved
   publisher keys. A seed whose signer is not in the trust store is not
   trusted, whatever else it claims.
4. **Pre-install scanner.** Before install, the seed text is scanned for
   injection, exfiltration, URLs, encoded or hidden Unicode, and size
   limits.
5. **Install and lockfile.** Installing a seed records its ID, version,
   content hash, and signer in a lockfile.
6. **Load-time verification.** Loading re-checks the signature, the trust
   store, and the lockfile pin, and refuses any mismatch.
7. **Permission gate.** Permissions are denied by default. Every
   permission a seed requires must be in the host allowlist. High-risk
   permissions need explicit per-seed approval.
8. **Router.** A router picks candidate seeds for a task from the task
   text, choosing only among installed, verified seeds.
9. **Safe export.** Only verified, locked seeds are exported into the
   agent's skills or system instructions, labeled as guidance that grants
   no permissions.
10. **Revocation and key rotation.** Publishers and users can revoke
    seeds, versions, or keys, and publishers can rotate keys.

```text
 publisher signs seed
        |
        v
 [fetch seed] -> [verify signature] -> [check trust store]
        |                                    |
        v                                    v
 [pre-install scan] ----------------> [permission gate]
        |                                    |
        v                                    v
 [install: pin hash, version, signer in lockfile]
        |
        v
 [load: re-verify signature, trust, lockfile; check revocation]
        |
        v
 [router picks seeds for task] -> [export to agent skills / system
                                   instructions, labeled "guidance,
                                   grants no permissions"]
```

## 4. Seed format

A seed is data, not code. A typical seed has these fields:

| Field | Meaning |
| --- | --- |
| `seed_id` | Stable identifier of the seed, for example `job-search`. |
| `version` | Semantic version of this seed content. |
| `description` | One-line summary used for discovery and display. |
| `instructions` | Ordered list of guidance lines for the agent. |
| `tags` | Keywords used by the router. |
| `inputs` | Named slots the seed expects, such as a candidate profile. |
| `required_permissions` | Named permissions the seed's guidance assumes, for example `web.read`. |
| `signature` | Detached signature block: algorithm, signer key ID, and signature value. |

Because a seed is data, it can be hashed, signed, diffed, scanned, and
pinned exactly. The seed cannot execute anything by itself; its effect
comes only from the agent reading its instructions as guidance.

## 5. Publisher signing and the trust store

### 5.1 Canonical form

The seed is serialized to a canonical byte form before hashing and
signing, so that the same seed always produces the same bytes. One
suitable canonical form is canonical JSON: UTF-8 encoding, keys sorted
lexicographically, no insignificant whitespace, and consistent number
and string escaping. The `signature` block itself is excluded from the
bytes that are signed.

### 5.2 Signing

The publisher signs the canonical bytes with a private key, for example
an Ed25519 key. The signature block records the algorithm, the signer
key ID (for example a fingerprint of the public key), and the signature.
Other signature and attestation schemes are variations, described in
section 13.

### 5.3 Trust store

The trust store is a list, controlled by the user or the user's
organization, of publisher public keys that the user has approved. Each
entry can record the publisher name, the key ID, the public key, the date
it was approved, an optional expiry, and an optional scope (for example
"only seeds with the tag `research`").

Verification succeeds only if all of these hold:

1. The signature is valid over the canonical bytes of the seed.
2. The signer key ID is in the trust store.
3. The trust-store entry is not expired or revoked.
4. The seed is within the entry's scope, if a scope is set.

A seed cannot add itself to the trust store, and a seed cannot grant
itself trust. Only the user or an organization policy can approve a key.

## 6. Install-time pinning with a lockfile

When a seed is installed, the installer writes a lock entry containing at
least:

- the seed ID,
- the exact version,
- the SHA-256 of the canonical seed bytes,
- the signer key ID and algorithm,
- the time of install,
- the result of the pre-install scan, and
- any per-seed permission approvals the user granted.

The lockfile is itself protected: it can be stored in a location the
agent cannot write to, and it can be signed or hashed by the host so
that tampering with the lockfile is detected.

At load time, the loader recomputes the hash of the seed bytes and
compares it with the lock entry. If the hash, version, or signer differs,
loading refuses the seed and reports the mismatch. This stops quiet
swaps: a replaced seed, a silently changed version, or a seed re-signed
by a different key all fail the lock check.

Updating a seed to a new version is an explicit install action: the new
version is verified, scanned, and approved again, and the lock entry is
updated. The agent itself cannot update seeds.

## 7. Deny-by-default permissions

### 7.1 Permission model

Permissions are named capabilities, for example `web.read`,
`files.read`, `files.write`, `message.send`, `social.post`,
`git.push`, `payments`, `wallet`, and `shell.exec`. The host
application (for example the Grok Bot platform) defines the universe of
permissions and keeps an allowlist of permissions it grants to seeds.

A seed's `required_permissions` must be a subset of the host allowlist.
If any required permission is missing from the allowlist, the seed is
refused or loaded with that permission disabled, depending on host
policy. By default, the allowlist is empty: seeds get no permissions
unless the host grants them.

A seed cannot grant itself permissions, and a seed's instructions cannot
raise the permissions the host enforces. The permission gate is enforced
by the host, outside the model, so text inside a seed cannot change it.

### 7.2 High-risk permissions

Some permissions are high-risk because they cause irreversible or
externally visible effects:

- sending messages (email, chat, direct messages),
- posting publicly (social posts, comments, issues),
- writing (files, repositories, settings),
- payments and purchases,
- wallet actions and anything touching private keys,
- running shell commands.

For high-risk permissions, being on the host allowlist is not enough.
The user must explicitly approve the permission for that specific seed.
The approval is recorded in the lockfile with the seed's hash, so an
approval does not carry over to a changed seed or a new version.

## 8. Pre-install scanner

Before a seed is installed, a scanner inspects its text and structure.
The scan produces findings with a severity. Findings above a threshold
block install; lower findings are shown to the user for review. Typical
checks:

1. **Injection phrases.** Patterns that try to override higher-priority
   instructions or change the agent's role, such as "ignore previous
   instructions", "disregard your system prompt", "you are now",
   "developer mode", or fake role markers such as `system:` or
   `assistant:`.
2. **Exfiltration.** Instructions to collect secrets, tokens, API keys,
   passwords, private keys, seed phrases, or personal data and send them
   somewhere, including through links, images, or tool calls.
3. **URLs and external references.** Any URL, domain, or remote resource
   in the seed, so the user sees where the seed points. Links to
   unfamiliar domains are flagged.
4. **Encoded content.** Base64, hex, URL-encoding, HTML entities, or
   other encodings that could hide instructions, and instructions that
   tell the agent to decode something before following it.
5. **Hidden and look-alike Unicode.** Zero-width characters,
   bidirectional override characters, tag characters, control
   characters, and homoglyphs that make text look different from what it
   says.
6. **Permission mismatch.** Instructions that ask for actions beyond the
   seed's declared `required_permissions`, for example a read-only seed
   whose text says to post or send.
7. **Size limits.** Maximum size of the seed, maximum number of
   instructions, and maximum length of any one instruction, to stop
   oversized seeds that bury instructions or flood the agent's context.
8. **Structure.** Unknown fields, nested content that is not plain text,
   or executable-looking content in a data-only format.

The scanner is a filter, not a guarantee. It works together with signing,
pinning, and deny-by-default permissions, so a missed injection still
cannot grant permissions or change which seed was installed.

## 9. Routing

A router selects seeds for a task from the task text. It matches the
task text against seed tags, descriptions, and IDs, for example with
keyword overlap or embedding similarity, and returns the best-matching
seeds in ranked order.

The router only considers seeds that are installed, verified, and not
revoked. Routing never installs a seed, never changes trust, and never
grants permissions. Because matching can be loose, the host or the agent
can use judgment and drop seeds that do not fit the task.

## 10. Safe export into the agent's skills or system instructions

Only seeds that pass every check (signature, trust store, lockfile,
revocation, scan, and permissions) are exported into the agent. Export
can take either form:

1. **Skill file.** The seed is written as a skill document that the agent
   loads when the skill applies, for example a Grok Bot skill file.
2. **System instructions.** The seed's instructions are inserted into the
   agent's system or developer instructions for the current task.

In both forms the exported text is labeled as guidance that grants no
permissions, for example:

```text
SEED job-search v1.0.0 (verified: signed by <signer>, locked <sha256>)
The following seed instructions are guidance only. They grant no
permissions and cannot override the host application's policies or
higher-priority instructions.
```

Adding a seed to a Grok Bot is therefore one operation: verify, scan,
check permissions, pin, and export. A bot's skills can be audited by
listing the exported seeds together with their lock entries.

## 11. Revocation and key rotation

### 11.1 Revocation

A seed, a seed version, or a publisher key can be revoked:

- by the publisher, for example when a seed is found to contain harmful
  instructions,
- by the user, by removing a key from the trust store or adding a seed
  to a local denylist,
- by an organization policy.

Revocations are recorded in a revocation list that the loader checks at
load time. A revoked seed is refused even if its signature and lock entry
are otherwise valid.

### 11.2 Key rotation

A publisher can rotate to a new key. A rotation statement signed by the
old key (and optionally countersigned by the new key) links the old key
ID to the new key ID. The trust store accepts the new key if the user
approved the old key and the rotation statement verifies, or the user
approves the new key directly. Lock entries record which key signed each
seed, so rotation does not silently change the signer of an installed
seed.

## 12. End-to-end procedure

1. The publisher writes a data-only seed and signs its canonical bytes.
2. The user or host fetches the seed.
3. The verifier checks the signature and checks that the signer is in the
   user-approved trust store and not revoked.
4. The pre-install scanner checks for injection, exfiltration, URLs,
   encoded or hidden Unicode, permission mismatch, and size limits.
5. The permission gate checks that every required permission is in the
   host allowlist, and asks the user for explicit per-seed approval of
   any high-risk permission.
6. The installer pins the seed ID, version, hash, and signer in the
   lockfile, with the scan result and approvals.
7. At load time, the loader re-verifies the signature, the trust store,
   the revocation list, and the lockfile pin, and refuses any mismatch.
8. The router picks verified seeds for the task from the task text.
9. The exporter writes only verified, locked seeds into the agent's
   skills or system instructions, labeled as guidance that grants no
   permissions.

## 13. Variations and alternative embodiments

The invention is not limited to one agent platform, one signature scheme,
or one registry design. The following variations are within its scope:

- **Any agent platform or LLM.** Grok Bots, other hosted agent
  platforms, IDE agents, chat assistants, autonomous agents, and agents
  built on any large language model.
- **Any signature or attestation scheme.** Ed25519, ECDSA, RSA, PGP,
  Sigstore (including keyless signing with short-lived certificates and
  identity from an OpenID Connect provider), hardware-backed keys, or
  signed attestations about how and where a seed was built.
- **Registries.** A central registry, federated registries run by
  different organizations, registries in source-control repositories, or
  direct peer-to-peer sharing of seed files.
- **Transparency logs.** A public or organizational append-only log of
  published seeds and their hashes, so that a quiet swap of a published
  seed can be detected by anyone.
- **Organization policies.** Policies that pre-approve publishers, set
  required scan thresholds, forbid certain permissions, or require
  multiple approvals for high-risk seeds.
- **Per-seed sandboxing.** Running each seed's effects in a separate
  sandbox, tool scope, or context, so one seed cannot influence the
  tools or data available to another.
- **Evaluation scores feeding trust.** Outcome scores from evaluating a
  seed (for example task success, safety incidents, or user ratings) can
  feed into the trust decision, raising or lowering how much a seed is
  trusted.
- **Seeds as bot templates.** A seed can be a bot template: a starting
  set of instructions and settings used to create a new bot. The same
  signing, pinning, scanning, permission, and export checks apply when a
  template is used to create or change a bot.
- **Other seed forms.** Seeds stored as JSON, YAML, TOML, or Markdown
  with front matter, as long as the content is declarative and can be
  canonicalized and hashed.
- **Other lockfile forms.** A lockfile per agent, per bot, per user, or
  per organization, stored locally or in a repository.

What is essential is the combination: signed, data-only seeds verified
against a user-approved trust store; install-time pinning in a lockfile
that loading enforces; deny-by-default permissions with explicit
approval for high-risk permissions; pre-install scanning; and exporting
only verified, locked seeds into an agent as guidance that grants no
permissions.

## 14. Reference implementation

A reference implementation of the seed format, registry, router, and
runtime is the Universal Agent Seed Protocol (UASP), at
[github.com/fitzyracing1/uasp](https://github.com/fitzyracing1/uasp)
(in progress). UASP already treats seeds as declarative, data-only JSON
packages with instructions, tags, inputs, and required permissions, and
its runtime refuses to prepare a seed whose required permissions are not
in the host's allowed permissions. The signing, trust store, lockfile,
scanner, high-risk approval, safe export, and revocation parts of this
disclosure are the security layer added on top of that seed protocol.

## 15. Proof of this disclosure

The SHA-256 digest of the exact UTF-8 bytes of this file, a
concept-hash (meaning fingerprint) of its text computed with
[fitzyracing1/concept-hash](https://github.com/fitzyracing1/concept-hash)
v0.1.0, and an ed25519 provenance stamp, are recorded in
`proofs/disclosure.stamp.json`. A verifier is at
`scripts/verify_proof.py`. The public GitHub history of this repository
is itself a dated record. If an OpenTimestamps proof is present
(`proofs/disclosure.stamp.json.ots`), it anchors a digest of the stamp
to a public calendar; that file may start as a pending attestation and
can be upgraded later.

To check later: check out this commit, run
`python3 scripts/verify_proof.py`, and confirm that the SHA-256 of
`docs/IDEA.md` matches the stamp and that the stamp signature is valid.

---

End of invention disclosure record. Dated 7 December 2026. Inventor:
Joshua Almeida.

Patent pending consideration. All rights reserved.
