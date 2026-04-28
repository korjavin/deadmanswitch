# Secret Encryption — Challenger Analysis (v4.1)

> **Status:** read-only artifact. External critique of the v4 design
> (`secret-encryption-design-v4.md`). Do not edit; respond in
> subsequent design docs.

## Remaining Blockers

### CSP still allows same-origin scripts too broadly

§13.1 says only the bootstrap and SRI-pinned bundle resources can
execute, but the sample CSP includes `script-src 'self' ...`
(line 947). `'self'` allows arbitrary scripts from `deliver.example`,
which weakens the "only SRI-pinned resources" claim. Remove broad
`'self'` from `script-src` or make the claim more modest.

### App-server RCE/public-key swap behavior is inconsistent

The threat table says if app RCE swaps the public key, "recipient
sees integrity-failure warning" (line 176). But §13.6 correctly says
attacker-forged-and-passed verification is not detectable
(line 1015). The latter is right. Fix the threat-table wording.

### Tombstoned passkeys do not need `prf_salt` for manifest verification

The terminology and §7.7 say tombstoning preserves `prf_salt` for
past manifest verification (line 153, line 557). Manifest
verification uses the public key, not PRF. If wraps are deleted on
tombstone, keeping `prf_salt` is unnecessary. Either delete it or
clearly state why it remains.

### Question-set changes still under-specify alternates and answer wraps

§7.14.2 now correctly requires all-n answers for threshold/KDF
changes (line 771), but it does not explicitly say alternates must
also be rederived/re-encrypted and rehashed when KDF params or
threshold changes. Add that, otherwise alternates become stale or
unverifiable.

## Security / UX Challenges

Recovery-authenticated marking is still open. The appendix calls
this out, and it matters: when is the marker cleared after first
normal use (line 1160)? Make this a real state field, e.g.
`passkeys.enrolled_via_recovery`, cleared only after a successful
non-recovery passkey assertion that updates heartbeat.

Unsigned warning may now be too soft. The V4 copy says "this is
most likely real" if expected (line 646). That is product-friendly,
but it weakens the security message. I would avoid making a
likelihood claim and say "it may be real, but we cannot verify the
sender cryptographically."

`owner_intro` Unicode spoofing remains real. Plain text via
`textContent` prevents HTML injection (line 621), but not RTL
overrides, zero-width characters, or homoglyph phishing. Normalize
or visibly mark suspicious bidi/control characters.

Completion gap mitigation sounds weak. "Split high-value content
across multiple circles" (line 191) does not really let recipients
detect omissions unless they know what to expect. If accepting the
gap, I'd drop that as a mitigation or make it an owner-side
operational suggestion only.

Password-only mode is arguably below product safety floor. V4 is
honest that password theft can prevent delivery indefinitely
(line 694). That may be acceptable, but if this is a dead-man's
switch, I would strongly consider requiring passkeys for any real
delivery circle and making password-only a draft/demo mode.
