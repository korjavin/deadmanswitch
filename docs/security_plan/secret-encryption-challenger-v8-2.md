# Secret Encryption — Challenger Analysis (v8.2)

> **Status:** read-only artifact. External critique of the v8 design
> (`secret-encryption-design-v8.md`). Companion to v8.1. Do not edit;
> respond in subsequent design docs.

## Highest Risk

### WebAuthn challenges bind operation type, but not operation context

The challenge payload in lines 95-103 includes `operation_type`,
session, expiry, and nonce. That prevents using a QR challenge as
a heartbeat, but it does not prevent reusing a `modify_circle`
challenge for the wrong circle or wrong mutation. Add an
`operation_context_hash` covering target ids and intent:
`circle_id`, `passkey_id`, recipient id, mutation type, new
threshold, etc. The server should verify both `operation_type` and
context hash before accepting the assertion.

### Challenge lookup is internally inconsistent

The server says it stores by nonce and later "looks up the
challenge by nonce" in lines 108-114, but the WebAuthn assertion
returns the challenge bytes, not the original JSON nonce unless you
pass that separately. Since `challenge = SHA256(challenge_payload)`,
store and look up by `challenge_hash`, or make the canonical
payload itself the challenge.

### Bundle redirect binding is still underspecified

Lines 316-321 say direct `/v1/<arbitrary_hash>/` loads are rejected
because no token-source binding was established by the redirect.
But an HTTP redirect does not create binding by itself. You need a
concrete mechanism: short-lived redirect nonce, server-side
token-to-bundle-resolution record, signed redirect ticket, or a
server-set cookie. Also define exactly how `POST
/v1/begin/<token>` proves which bundle path initiated it.

### Recovery promotion must bind both ceremonies to the same credential

The flow does a promotion assertion and a separate PRF assertion in
lines 377-386. The doc says "same one used for PRF", but the server
only verifies the promotion assertion in lines 401-410. Make it
normative: both challenges must be issued for the same session,
same owner, same circle, and same `allowCredentials` credential id.
Otherwise this is easy to get subtly wrong.

## Medium Risk

IndexedDB resume stores high-value derived material. Lines 465-469
store completed derivation results locally until upload. Those are
effectively answer-derived decryption capabilities. Add TTL,
explicit "resume/forget" UX, cleanup on failure, and a rule that
cross-device handoff in lines 486-487 restarts computation rather
than uploading derived material to the server.

Challenge issuance rate limiting is too narrow. Lines 564-567 limit
by session, but attackers can create many sessions. Also rate-limit
by IP/network, owner/account, token, and operation type; add
cleanup for expired rows in `webauthn_challenges`.

Bundle release state needs atomicity constraints. Lines 617-618
require exactly one current safe bundle. Make that a database
invariant, not admin discipline: partial unique index or
equivalent, plus transactional promote/revoke. The race handling in
lines 630-642 depends on this being impossible to half-apply.

Deploy-time checks can become an availability trap. The checks in
lines 672-701 are good, but startup should not hard-depend on live
third-party APIs like HSTS preload or CT provider APIs. Use
CI/preflight for external checks, cache signed/approved results for
startup, and alert hard if freshness expires.

Public-key fetch remains the central residual integrity risk.
Lines 703-705 still defer the CT-style owner-key log. That is
acceptable as a tracked v9 blocker, but v8 should not be described
as complete against app-server key-substitution attacks.

## Net

V8 is close, but I'd tighten three contracts before implementation:
context-bound WebAuthn challenges, a concrete redirect/bundle
binding mechanism, and same-credential binding for recovery
promotion.
