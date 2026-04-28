# Secret Encryption — Challenger Analysis (v12.1)

> **Status:** read-only artifact. External critique of the v12 design
> (`secret-encryption-design-v12.md`). Do not edit; respond in
> subsequent design docs.

## Highest Risk

### `recovery_flow` lineage is server-attested, so app-server RCE may still authorize a logged attacker key unless the log verifies recovery evidence independently

Lines 384-390 trust a server signature for `recovery_flow`;
lines 629-636 claim app-server RCE cannot bypass recovery
delay/notifications. But if the compromised app server also
controls the server recovery signing key or can call the signer,
it can mint a valid `recovery_flow` entry. The log should require
independently verifiable recovery evidence, or the recovery
signing key must be isolated behind a policy-enforcing signer
that checks the 48h delay and notification receipts from
append-only/audited storage.

### Genesis verification depends on a log query that many append-only logs do not natively prove

Lines 370-375 require "no earlier entry with same pseudonym."
That is a non-inclusion/range proof, not a normal Merkle
inclusion proof. If the log cannot provide verifiable indexed
lookup by `log_pseudonym_id`, the bundle may have to trust an
app/log API response. This needs a concrete verifiable
mechanism: indexed transparency map, per-owner append-only
sublog, or a log-provided auditable search proof.

### `previous_key` authorization must bind to the actual WebAuthn credential and RP, not just a public key signature

Lines 251-263 describe a WebAuthn assertion over
`authorization_payload`. The verifier needs to check
`clientData`/`authenticatorData`, RP ID hash, user verification,
challenge equality, sign count behavior if available, and that
the authorizing credential's `credential_id_hash` matches the
previous log entry. Make those requirements explicit in the
log-entry verification rules.

### Log lineage needs revocation/tombstone semantics

The chain verifies that a key was once authorized, but I do not
see a way to say "this manifest-signing key was later
tombstoned/removed." If a passkey is compromised and then
removed, old logged key entries remain valid forever unless
manifests carry key status or the log has revocation entries. The
bundle should reject manifests signed after a key's logged
revocation/tombstone time.

## Medium Risk

`mutation_request_hash` should be required for all mutations, not
optional for medium-risk ones. Lines 160-174 make it recommended
for `add_question`, `remove_question`,
`change_inactivity_threshold`, and `pause_scheduler`. These can
materially affect delivery safety and recovery. The simpler rule
is better: every `modify_circle` mutation includes a full
canonical request hash.

Schema-version support needs a minimum overlap policy in the main
spec. Lines 131-144 define HTTP 426, and lines 700-705 mention one
release cycle. I'd make the overlap normative, probably 90 days
for static bundles and cached clients, unless a security
revocation forces shorter support.

`log_pseudonym_id` needs a uniqueness constraint. The appendix
calls this out at lines 737-740. It should move into §6:
`UNIQUE(log_pseudonym_id)` plus retry on collision.

Recursive lineage needs hard limits and caching rules. Lines
376-383 recurse until genesis. Add a hard depth cap, max total
CT fetches, cycle detection by credential hash, and maybe
server-provided chain bundle that the client independently
verifies. Without this, delivery UX can become fragile for owners
with many passkeys.

## Net

V12 is the right architecture, but the `recovery_flow` signer and
genesis non-inclusion proof need stronger specification before
I'd call v13 consensus. Those are not huge redesigns, but they
are load-bearing details.
