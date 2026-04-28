# Secret Encryption — Challenger Analysis (v3.2)

> **Status:** read-only artifact. External critique of the v3 design
> (`secret-encryption-design-v3.md`). Companion to v3.1. Do not edit;
> respond in subsequent design docs.

## Hard Blockers

### Signed-manifest failure must not downgrade to unsigned delivery

§5.3 says if WebAuthn verification fails, the manifest is considered
unsigned and §7.8 unsigned branch applies (line 327). But §7.8.3
correctly says verification failure should fail closed with "Do not
enter any answers" (line 730). These must be reconciled: only
`is_signed=0` at circle creation should use unsigned delivery.
`is_signed=1` plus invalid signature is **tampering** and must fail
closed.

### Password-only heartbeat asks for one question, but canary verification needs k shares

§7.16 says password-only "I'm here" prompts one randomly chosen
question and then does canary verification (line 1140). That cannot
work for `k>=3`. It must ask for at least `k` answers for one
circle, or define a separate heartbeat verifier.

### Threshold-change re-encryption assumes answer keys the browser may not have

§7.14.2 says lowering/raising `threshold_k` regenerates all shares
and encrypts under the same per-question `H_i` with "no need to
re-derive" (line 986). But answer proof only reconstructs `K_circle`
from some `k` answers; the browser does not know `H_i` for
unanswered questions. You need all answers, stored `answer:N` wraps
for all questions, or a rule that threshold/question-set changes
require re-entering every answer.

### Lite KDF opt-in is not actually server-enforced

Lite is `time=3, memory=64 MiB` (line 205), and server rejection
only applies below `time<3` or `memory<65536` unless acknowledged
(line 211). So Lite can be created without the Lite acknowledgement.
Server should require `acknowledge_lite_mode=true` whenever params
equal the Lite tier or `kdf_tier_label=Lite`.

### The bootstrap must be inert until self-check completes

§13 says the HTML contains inline bootstrap and then "refuses to
evaluate the rest of the bundle" on mismatch (line 1283). This only
works if no other executable script runs before the check, the rest
of the bundle is loaded dynamically after success, and CSP blocks
unexpected scripts. Spell that out, or the self-check can become
decorative.

## Security / UX Challenges

Unsigned-to-signed upgrade can launder tampering. Password-only
circles have no manifest (line 859), and first-passkey upgrade signs
the current server state (line 865). If unsigned metadata was
tampered with before upgrade, the owner may sign bad question
text/envelope metadata. The upgrade UI should show every field and
say it is certifying the current state, not historical authenticity.

Manifest source-of-truth needs to be explicit. For signed delivery,
question text, type, salts, kdf params, and envelope hashes should
come from the verified manifest, not parallel DB fields. §7.8
verifies envelope hashes (line 726), but should also state the
bundle ignores conflicting server metadata.

`owner_intro` can still phish even as plain text. It is signed, but
a real owner can write "click this link / send me codes / enter
answers elsewhere." Since recipients are unfamiliar with the
service, consider stripping URLs or rendering them inert with a
warning.

Heartbeat semantics still have one ambiguity. §7.16 says registering
passkeys resets heartbeat (line 1117), while §7.12 says account
recovery passkey enrollment does not (line 906). Explicitly
distinguish normal passkey registration from recovery-authenticated
registration.

Removing `linked_secret_ids` is acceptable, but delivery completeness
is not protected. A DB/RCE attacker cannot forge a valid
`wrapped_K_S`, but can omit valid `circle_secret_keys` rows so
recipients receive fewer secrets. That is a DoS/integrity-of-
completeness gap. If completeness matters, you need a signed
append-only secret list or accept this explicitly.

The bundle hash text is confusing. The URL puts `<bundle_hash>` in
the path (line 673), but the email text says "after the `?` and
before `&`" (line 678). That should be corrected before users see
it.

V3's core model is now coherent: signed manifests, separate delivery
origin, no per-answer oracle, honest offline-brute-force framing.
The remaining risky parts are mostly state transitions and mutation
flows, not the basic encryption shape.
