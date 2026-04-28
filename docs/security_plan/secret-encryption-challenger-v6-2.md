# Secret Encryption — Challenger Analysis (v6.2)

> **Status:** read-only artifact. External critique of the v6 design
> (`secret-encryption-design-v6.md`). Companion to v6.1. Do not edit;
> respond in subsequent design docs.

## Highest Risk

### Heartbeat semantics still have a hard contradiction

Line 579 says circle creation updates `last_heartbeat_at`, while
lines 587-595 say circle creation is explicitly **not** a heartbeat
reset. This needs to be unambiguous, because scheduler safety
depends on this field.

### The "no heartbeat on circle creation" rule may break first-use UX

If a user creates their first circle/secret and there is no
existing owner wrap to unwrap, the strict rule in lines 726-735 may
leave `last_heartbeat_at` unset or stale. The dummy-circle exploit
only needs to be blocked for recovery-enrolled/pending passkeys,
not necessarily for a normal existing passkey. I'd define an
explicit bootstrap heartbeat rule for the first real secret/circle,
with recovery-enrolled passkeys excluded.

### QR approval has a PRF mismatch

QR creation allows "fresh PRF if possible, bare assertion if not"
in lines 419-421, but approval later requires fresh PRF in
lines 453-464. If the primary passkey has no PRF, can it approve a
new PRF-capable secondary or not? The doc should either forbid QR
approval from non-PRF primaries or define a bare-assertion approval
path with reduced privileges.

### Static-origin owner recovery makes RP ID a major trust boundary

Lines 643-655 imply using a shared RP ID like `example.com` so both
app and static delivery origins can request PRF. That means every
eligible subdomain under the RP ID must be treated as
credential-trusted infrastructure. This should be called out
explicitly: no untrusted customer subdomains, no loose wildcard
hosting, strict DNS/TLS/HSTS discipline, and a clear statement that
compromise of any RP-ID subdomain may become credential-phishing
relevant.

## Medium Risk / UX

Owner recovery should bind promotion to the exact passkey used.
Line 659 says canary verification clears the recovery flag for
"this passkey". The flow should say the static bundle must perform
a PRF/assertion with the specific recovery-enrolled credential and
submit that credential id. Otherwise users with multiple passkeys
could accidentally promote the wrong one.

`owner_intro` display may now be too hostile to RTL text. The v6
rule keeps text unmodified, which is good, but lines 267-274 force
`direction: ltr`. That helps contain spoofing, but can make
legitimate Arabic/Hebrew intros render poorly. Consider
`unicode-bidi: isolate` plus `dir=auto` inside a visibly bounded
message area, while keeping all controls and security labels
outside the user-controlled block.

Trusted Types is useful but should not be a primary guarantee. The
policy in lines 848-891 is directionally good, especially throwing
on `createScript`. But browser support varies, so the design should
say static delivery remains safe even when Trusted Types is
ignored. The real invariant should be: no dynamic HTML/script URL
construction from server-controlled data.

PRF support copy needs product validation before shipping. The
fallback policy in lines 373-413 is much better than "PRF mandatory
at registration." But the user-facing claim in lines 392-396 should
be tested against current platform/browser/authenticator behavior
before being frozen into UX copy.

## Bottom Line

V6 is materially stronger. The next design pass should focus on:
making heartbeat initialization and reset rules precise, resolving
the QR non-PRF approval path, and documenting the
RP-ID/subdomain trust boundary for static-origin recovery. Those
are the areas most likely to turn into either a security bypass or
a confusing support incident.
