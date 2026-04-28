# Secret Encryption — Challenger Analysis (v11.1)

> **Status:** read-only artifact. External critique of the v11 design
> (`secret-encryption-design-v11.md`). Do not edit; respond in
> subsequent design docs.

V11 is much closer, but I would not call it consensus/freeze yet.
The CT log closes one version of key substitution, but not the
strongest app-server compromise path.

## Highest Risk

### The CT log does not prove owner-authorized key enrollment

Lines 605-612 assume an attacker cannot make a logged substitute
key pass because `registered_at > manifest.created_at`. But with
app-server RCE, the attacker can submit their own key to the log,
wait for inclusion, then forge a manifest with `manifest.created_at`
**after** `registered_at`. A transparency log proves "this key was
logged," not "the owner authorized this key."

You need **key lineage**: new manifest-signing keys should be
authorized by the previous logged owner key, a verified WebAuthn
ceremony, or a recovery flow with delay/notifications. The bundle
should verify that lineage, not just inclusion + timestamp.

### CT degraded mode reopens the exact attack the CT log is meant to close

Lines 562-563 say any failure fails closed, but lines 627-639
allow a warning/degraded mode if the log is unreachable. For
recipient delivery, warning-and-proceed is dangerous: during a log
outage, app-server key substitution becomes viable again. I'd
fail closed for any flow where the recipient would enter answers
or view secrets. Cached proofs are fine only if they still
cryptographically verify against a fresh-enough pinned checkpoint.

### The log root/checkpoint model is underspecified

Lines 551-556 say the bundle verifies inclusion against the
current Merkle root fetched from the log, with a minimum
acceptable root timestamp baked into the bundle. That needs more
precision: the bundle must pin the log public key, verify signed
tree heads/checkpoints, and ideally verify consistency from a
baked-in checkpoint to the fetched root. Otherwise split-view/
stale-root behavior is not clearly constrained.

### Renewal cap can be weaponized into delivery revocation

Lines 312-314 revoke the token after 20 resolution renewals.
Anyone with a delivery token can burn those renewals and revoke
the recipient's delivery. In a dead-man flow, "owner can issue a
new token" may be false. Prefer temporary throttling, suspicion
marking, or requiring a fresh `/d/<TOKEN>` page load, but avoid
irreversible token revocation caused only by renewal count.

## Medium Risk

`wrap_kind` alternate validation still accepts sparse/nonexistent
alternates. Lines 352-356 validate `M` as `0..MAX(alternate_index)`.
If alternate indexes are sparse after edits, this accepts
nonexistent alternates. Validate membership in the actual
`(question_index, alternate_index)` set, not a max range.

`modify_circle` schemas may still miss request fields over time.
The table in lines 168-181 is much better, but it is brittle. For
high-risk mutations, consider binding a canonical full mutation
request hash in addition to the human-readable fields. That
prevents future fields from being added without context binding.

`create_circle` canonical schema needs explicit versioning. Lines
260-270 bind creation to a canonical request, which is good. Add
a schema version inside the canonical object so future fields
cannot create ambiguous verification behavior.

"Intended consensus" language is premature. Given the CT-log
owner-authorization gap, the statement in lines 46-51 that v11
closes app-server key substitution is too strong. It closes
unlogged substitution, but not malicious logged-key substitution
unless the log enforces or exposes owner-authorized key lineage.

## Net

The next architectural fix is not "more CT," it is **"CT plus
authorized key history."** The bundle needs to verify that the
manifest key is part of the owner's valid key lineage for that
circle/account, not merely that the key appears in an
append-only log.
