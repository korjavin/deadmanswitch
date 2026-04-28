# Secret Encryption — Challenger Analysis (v13.2)

> **Status:** read-only artifact. External critique of the v13 design
> (`secret-encryption-design-v13.md`). Companion to v13.1. Do not
> edit; respond in subsequent design docs.

## Consensus Blockers

### VLBM proves a key belongs to some pseudonym, not necessarily this delivery's owner

Lines 354-359 fetch the claimed signing key and chain bundle
from the app server, then lines 368-415 verify that lineage. But
if the app server is compromised, it can provide an
attacker-controlled pseudonym with a valid lineage and a forged
manifest signed by that key. The bundle needs an independent
commitment to the expected `log_pseudonym_id` or key lineage for
this delivery.

**Practical fix:** bind the delivery link/email/token to the
owner's `log_pseudonym_id` or expected signing-key lineage head,
ideally in recipient-held data that the app server cannot
rewrite at open time. Otherwise the VLBM only proves "valid
account key," not "sender's account key."

### Revocation relies on `manifest.created_at`, which a compromised key can backdate

Lines 405-411 reject only when
`manifest.created_at > revocation.revoked_at`. If an attacker has
a revoked key, they can sign a forged manifest with an old
`created_at`. You need a trusted signing-time proof, or simpler:
fail closed for revoked signing keys unless the manifest carries
an independently verifiable timestamp/inclusion proof predating
revocation.

## Worth Fixing, But Not Architectural

### Recovery signer must trust append time, not app-provided event time

Lines 450-455 check that `initiated` is at least 48h old. Make
this based on signer-observed append timestamp or an external
timestamped audit log, not a timestamp written by the app server.

### `SELECT ... FOR UPDATE` may not match the actual DB

Lines 316-345 are right conceptually, but if the project uses
SQLite, this needs `BEGIN IMMEDIATE` or an application-level
per-token lock rather than `SELECT FOR UPDATE`.

### VLBM split-view monitoring should be explicit

Lines 585-589 verify consistency from the baked checkpoint, but
public monitors/gossip are still needed to catch equivocation
after that checkpoint. This can be an ops requirement, not a
redesign.
