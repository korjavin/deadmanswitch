# Secret Encryption — Challenger Analysis (v9.2)

> **Status:** read-only artifact. External critique of the v9 design
> (`secret-encryption-design-v9.md`). Companion to v9.1. Do not edit;
> respond in subsequent design docs.

## Highest Risk

### Challenge lookup still has a hash mismatch

Lines 174-176 define the WebAuthn challenge as
`base64url(challenge_hash)`, where
`challenge_hash = SHA256(canonical_payload)`. But line 184 says the
server computes `SHA256(clientDataJSON.challenge bytes)`. That
would hash the already-hashed challenge again. The server should
**decode `clientDataJSON.challenge` and look that value up
directly**, or return the canonical payload itself as the WebAuthn
challenge.

### Promotion still should verify the PRF assertion server-side

V9 verifies only `promotion_assertion` in lines 405-422. But the
security property you need is: the credential that signed
`promote_after_recovery` is the same credential that performed
`unwrap_for_recovery`. The server can verify the WebAuthn
assertion portion of the PRF ceremony too, even though it cannot
see the PRF output. I'd include both assertions in the upload and
require same `credentialId`, same owner, same session, same
circle, and expected operation types.

### The AAD `passkey_id` rejection is overstated

Lines 417-420 say the server parses AAD and rejects if `passkey_id`
differs, but the sample `new_wraps` body in lines 392-395 does not
include `passkey_id`/AAD fields. More importantly, **the server
cannot AEAD-verify owner wraps because it does not know K_root.**
If a MITM changes client-declared AAD metadata, the server may only
store an undecryptable wrap. That is DoS, but if promotion is also
accepted it may clear `enrolled_via_recovery` incorrectly.
Server-side verification of the PRF assertion identity is the
cleaner fix.

### The "exactly one current safe bundle" invariant is not actually guaranteed

The partial unique index in lines 229-233 enforces **at most** one
current safe bundle, not exactly one. The transaction in lines
239-245 can still leave zero current bundles if `NEW_HASH` does not
match a row or is revoked. Add affected-row checks,
`revoked_at IS NULL` constraints, and make resolution query filter
`revoked_at IS NULL`; lines 308-309 currently only query
`is_current_safe = 1`.

## Medium Risk

Bundle resolution is a bearer capability, not cryptographic
binding. The mechanism in lines 310-348 is reasonable, but
lines 654-656 call it cryptographic binding. It is server-side
state plus a random one-shot bearer id. That is fine, but document
it accurately and ensure logs/referrers never leak `token` or `r`.

IndexedDB resume conflicts with "session-bound key cleared on tab
close". Lines 535-537 encrypt stored derivation results with a
session-bound key cleared on tab close. That means crash/tab-close
resume will not work, despite the broader resume UX. Decide which
property wins: durable encrypted resume, or tab-close destruction.
The current text promises both.

Operation context schemas need to be exhaustive, not example-driven.
Lines 160-165 use examples with `...`. Before implementation, define
required context fields per operation type. Otherwise
endpoint-by-endpoint matching will drift, and the security
guarantee in lines 188-198 becomes inconsistent.

Emergency preflight bypass needs a two-person rule. The
`--skip-preflight` path in lines 724-729 is operationally
necessary, but it bypasses checks protecting the RP-ID domain. I'd
require two-person approval or a signed break-glass token, not just
a flag plus alerts.

## Net

V9 is close. The main thing I would fix next is the
recovery-promotion proof: verify both WebAuthn ceremonies and
require they resolve to the same credential. The AAD cross-check
is useful metadata hygiene, but it should not carry the core
security argument alone.
