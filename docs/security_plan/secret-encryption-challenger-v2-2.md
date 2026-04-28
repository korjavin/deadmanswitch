# Secret Encryption — Challenger Analysis (v2.2)

> **Status:** read-only artifact. External critique of the v2 design
> (`secret-encryption-design-v2.md`). Companion to v2.1. Do not edit;
> respond in subsequent design docs.

## Hard Blockers

### Password-only delivery is still inconsistent

Password-only circles are allowed and `is_signed = 0` (line 759), but
delivery says failed verification shows "Do not enter any answers"
and displays no questions (line 677). There needs to be an explicit
unsigned delivery branch: what is verified, what warning is shown,
and whether recipients can proceed.

### WebAuthn manifest signing is underspecified / slightly wrong

The doc says "ECDSA over `SHA256(manifest_json)`" (line 207), but
WebAuthn assertions sign `authenticatorData || SHA256(clientDataJSON)`,
where `clientDataJSON.challenge` must equal the manifest hash. The
delivery verifier must check challenge, origin, RP ID hash, flags,
signature counter policy, credential ID/public key, and user
verification requirements. This is easy to implement incorrectly if
the design keeps the simplified wording.

### Static landing page cannot both be static and show owner-composed intro safely

Step 1 says the static page shows owner-composed introduction before
state transition (line 648). If that intro is fetched from the app
server before manifest verification, it is an injection /
social-engineering channel. If it is not fetched, a static page
cannot know it. Make the pre-Begin page generic; show owner text
only after signed manifest verification, and include intro text in
the manifest.

### SRI wording overpromises

"Browser verifies SRI" for the loaded landing page/bundle (line 648,
line 1099) is not automatic for a top-level HTML document. SRI
protects subresources referenced by a trusted document. If
`deliver.example.com` serves compromised HTML, the email hash is
mostly human-readable decoration unless you use an immutable
bootstrap or hash-in-fragment scheme.

### Envelope hash definition is inconsistent

§5.3 defines `envelope_hash` as `SHA256(AES-CTR ciphertext bytes)`
(line 293), but creation computes `SHA256(E_i || nonce_i)`
(line 554), and delivery says hash of corresponding ciphertext
(line 671). Define one exact hash input, preferably length-delimited
over role, `circle_id`, `question_index`, `alternate_index`, nonce,
and ciphertext.

### Alternate-answer storage is incomplete

Manifest alternates include `kdf_salt` (line 282), but
`circle_envelope_alternates` has no salt column (line 403). If the
manifest is the source of truth, say so explicitly; otherwise add
the column.

## Security / Consistency Challenges

Destructive operations are more than authorization. Lowering
`threshold_k`, removing a question, or changing recipients changes
canary AAD and/or Shamir material (line 867). After answer proof,
the browser must reconstruct `K_circle`, regenerate
envelopes/canary/manifest, and re-sign. The doc currently describes
authorization, not the required re-encryption/resigning mechanics.

Delivery-affecting settings need the same protection. Goal #6 is
"delivery still fires" (line 104), but destructive operations omit
changing inactivity interval, pausing scheduler, changing owner
email/notification settings, changing recipient email, or disabling
reminders. Those can be equivalent to silent destruction.

`K_root` rotation has a global-salt sequencing bug. `app_prf_salt` is
per-user (line 330), but rotation generates a new salt inside the
per-passkey loop (line 924). Generate one new salt for the whole
user before looping. Also scope "old `K_root` is now useless"
(line 936): it is not useless against old DB backups or wraps
already exfiltrated.

Adaptive Argon2id based on the owner's device can punish recipients.
Circle creation benchmarks the owner's device (line 213), but
recipients may be on weaker phones years later. Picking the highest
tier under 1.5s on a desktop can create a delivery-time failure.
Consider a conservative default plus explicit "high friction" mode.

Continuous Argon2id while typing is likely bad UX. Step 7 says
compute Argon2id as the recipient types (line 683). Even with
caching, every character change is a new raw answer. Debounce,
compute on blur/submit, or require an explicit "try these answers"
action.

Recipient notifications on deletion can leak secret existence.
Tombstone deletion notifies recipients immediately (line 895). If
the owner is alive and just cleaning up, this reveals that a
message existed. This may be worse than silent deletion for some
users; make the privacy tradeoff explicit.

Answer-gated deletion can trap legitimate owners. If an owner
forgets answers, they may be unable to remove a mistaken recipient
or revoke a circle (line 875). That is secure, but harsh. You may
need a passkey + long-delay + recipient-notification fallback.

V2 is converging, but I would resolve the unsigned-delivery branch,
WebAuthn signature verification details, static-origin/SRI story, and
mutable-manifest mechanics before implementing.
