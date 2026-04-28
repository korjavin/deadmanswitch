# Secret Encryption — Challenger Analysis (v10.1)

> **Status:** read-only artifact. External critique of the v10 design
> (`secret-encryption-design-v10.md`). Do not edit; respond in
> subsequent design docs.

## Highest Risk

### `create_circle` is still not context-bound

Lines 130-142 define required operation contexts, but
`create_circle` has none because the circle does not exist yet.
That leaves the assertion authorizing "some circle creation", not
a specific circle configuration. A malicious in-session request
mutation could alter threshold, questions, recipients, inactivity
settings, or intro while still using the same challenge. Bind
`create_circle` to a canonical `new_circle_request_hash`.

### `modify_circle` is not actually exhaustive

Line 134 still says "plus mutation-specific fields" with examples.
That is better than v9, but not exhaustive. For security review,
every mutation type needs an exact required context schema:
`old_threshold`, `new_threshold`, added/removed question ids,
recipient id/email hash, KDF params hash, scheduler delta, etc.

### Resolution auto-renewal may repeatedly extend attacker access to a stolen token

Lines 201-220 allow stale/consumed resolution renewal when the
delivery token is opened and inside its 24-hour window. That is
good for mobile UX, but a stolen token can keep getting fresh
bundle resolutions during that window. Make sure answer-attempt
limits, token-open limits, and renewal limits are tied to the
delivery token, not just `bundle_resolutions`.

### CT-style key log is still the biggest release gate

Lines 644-646 defer the public-key log again. That is fine only if
v10 is not the final launch security story. Without it,
app-server key substitution still defeats recipient manifest
verification without warning.

## Medium Risk

The threat model wording around malicious app-origin JS is getting
muddy. Lines 333-335 say app-origin RCE is out of scope, but
lines 721-728 call owner-session JS exfiltration a major residual.
Separate these explicitly: CT-style logging mitigates public-key
swap, not malicious JS running in the owner or delivery page.

`account_setting_change` may leak predictable new values. Line 141
uses `new_value_hash`. For emails or booleans, plain SHA-256 is
guessable from DB/log access. Use a server-side HMAC or store only
the full context inside the short-lived challenge row and avoid
persistent logs.

Plaintext IndexedDB is acceptable only with very explicit scoping.
Lines 382-395 now honestly store derived material in plaintext.
That is coherent with the threat model, but the UI should say
"this device/browser" plainly and include a visible "discard saved
progress" action before and during long operations.

Preflight expiry blocks sensitive operations but may block urgent
recovery. Lines 592-607 refuse sensitive challenges when the
manifest expires. That protects the RP-ID domain, but it can also
block owner recovery during an ops issue. That may be acceptable,
but the user-facing 503 should distinguish "temporary security
maintenance" from ordinary failure.
