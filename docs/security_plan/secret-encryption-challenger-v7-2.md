# Secret Encryption — Challenger Analysis (v7.2)

> **Status:** read-only artifact. External critique of the v7 design
> (`secret-encryption-design-v7.md`). Companion to v7.1. Do not edit;
> respond in subsequent design docs.

## Highest Risk

### Bundle revocation must not depend on a client-supplied bundle hash

Lines 294-300 say the server checks the bundle hash "from the
request URL". If an old/vulnerable bundle can choose what it sends
to `POST /v1/begin/<token>`, it can claim a current hash. The
revocation check should use a server-side binding:
`delivery_tokens.bundle_hash`, or a token-bound signed bundle id,
not anything reported by the running bundle.

### The 90-day bundle expiry may break the core dead-man use case

Lines 535-548 expire old bundles and notify senders to regenerate.
But in this product, the sender may be dead, incapacitated, or
intentionally absent when delivery happens. The recipient UX in
lines 550-557 asks them to wait for a new link from someone who may
never respond. Prefer stable delivery tokens that resolve to the
**latest safe bundle at open time**, with 410 only when migration
is genuinely impossible.

### QR pairing says "PRF on both ends" but does not enforce secondary PRF

The summary says QR pairing requires PRF on both ends in
lines 25-27, and the primary is checked in lines 204-215. But the
secondary registration still stores `prf_salt` "only if PRF
supported" in lines 233-239. Decide whether QR-paired secondaries
must be PRF-capable. If yes, reject non-PRF registration there. If
no, change the summary and explain the sign-in-only device state.

### Heartbeat reset is now too broad unless the PRF challenge is purpose-bound

Lines 406-412 say any PRF assertion on a non-recovery, non-pending,
active passkey resets heartbeat. That creates future footguns: QR
approval, passkey management, or some later PRF-using feature may
accidentally become a heartbeat. The challenge should carry an
explicit server-side purpose like
`heartbeat_eligible_operation=create_circle`, and only an
allowlist of operation types should update `last_heartbeat_at`.

## Medium Risk

Promotion should not trust `promoted_passkey_credential_id` as
client input. Lines 316-328 and 440-443 make the bundle submit the
credential id. The server should instead derive the promoted
credential id from a **verified WebAuthn assertion response**. The
submitted id can be redundant/debug data, but not authority.

The non-PRF-primary fallback is still under-specified. The
appendix notes that a user with only a non-PRF passkey cannot use
QR pairing and must use "direct enrollment" on the new device in
lines 676-680. That path needs its own security flow. Otherwise it
may become the less-reviewed bypass around the carefully designed
QR approval path.

Subdomain controls should become deploy-time checks, not only
policy. Lines 570-601 are the right operational requirements. I'd
add automated checks before production deploy: HSTS preload status,
known DNS inventory, dangling CNAME scan, CT monitor enrollment,
and a hard denylist for adding arbitrary subdomains under the RP
ID root.

The public-key fetch caveat remains the biggest unresolved
integrity hole. Lines 603-605 leave CT-style manifest-key logging
to v8. That is acceptable only if v7 is not treated as the final
security architecture. Without it, app-server compromise can still
swap owner public keys and make forged manifests look normal.

## Net

V7 fixes the v6 contradictions, but I would not implement until the
bundle revocation model is token-bound/auto-upgradable, QR PRF
requirements are made internally consistent, and heartbeat resets
are tied to explicit operation intent.
