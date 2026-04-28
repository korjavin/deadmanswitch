# Secret Encryption — Design

> **Status:** design proposal, not yet implemented. The current implementation
> uses a hardcoded master key (see `internal/crypto/crypto.go` and the audit in
> `internal/web/handlers/secrets.go:714`); this document describes the
> replacement architecture.

## 1. Goals

1. **The server cannot read user secrets without active user participation.**
   In particular, a stolen database alone — or a stolen database plus the
   server source code — must not be enough to decrypt any secret. A hot RCE
   on the running server must not allow the attacker to read previously
   uploaded secrets.

2. **Recipients can decrypt without prior knowledge of the service.** A
   recipient learns about the system only when an inactivity-triggered email
   arrives. They do not register, do not have a passkey, and may never have
   visited the site before. Decryption must be possible from a single email
   link plus information they already know.

3. **Decryption is gated by shared knowledge.** The owner sets a list of
   personal questions for each recipient circle. The recipient is expected
   to know enough — but not necessarily all — of the answers. We use a
   k-of-n threshold scheme so the recipient does not need perfect recall.

4. **The owner can re-use questions and reshare secrets.** Adding the same
   secret to a new recipient (with a different question set) must not
   require re-entering all previous answers when the new set partially
   overlaps with an old one.

5. **Loss of the owner's passkey is recoverable.** The owner knows the
   answers (they wrote them) and can use the same recipient-style flow to
   recover access to their own circles.

## 2. Non-goals

- **Time-released decryption.** Recipients can decrypt as soon as they
  receive the envelope. Delivery scheduling is a separate concern handled
  by the inactivity scheduler, not by encryption.
- **Post-quantum security.** AES-256, Argon2id, and BLS signatures are
  classical primitives. Migration to post-quantum is out of scope.
- **Protection against a recipient who already knows all the answers.**
  Once the recipient has the envelope and enough knowledge, they can
  decrypt forever; there is no revocation.
- **Convenience-grade key storage for password-only owners.** Owners who
  do not enroll a PRF-capable passkey can still use the service, but no
  owner-side key material is stored on the server (see §7.10). Every
  operation that touches `K_circle` requires re-entering enough answers
  to reconstruct it. Security properties are identical to passkey mode;
  UX is degraded.

## 3. Terminology

| Term | Meaning |
|---|---|
| **Owner** | The user who creates secrets, circles, and questions. Authenticates via passkey. |
| **Recipient** | A person who will receive a secret if the owner becomes inactive. Has no account, no passkey, no prior knowledge of the service. Identified only by an email address. |
| **Secret** | A piece of data the owner wants delivered (e.g., a bank password). Plaintext exists only in the owner's browser at upload time and the recipient's browser at delivery. |
| **Circle** | A set of personal questions plus an associated symmetric key `K_circle`. A circle can include one or more recipients who share the same expected knowledge. |
| **Envelope** | The public output of Shamir-splitting `K_circle` and encrypting each share under the hash of one answer. Stored on the server and shipped to the recipient at delivery. |
| **Owner-wrap** | Ciphertext of `K_circle` (or of an individual answer) encrypted under a key derived from the owner's passkey via WebAuthn PRF. Stored on the server; only the owner can decrypt. |
| **PRF** | WebAuthn `prf` extension (CTAP2 `hmac-secret`). Lets an authenticator deterministically derive `HMAC(per_credential_secret, salt)` for a given salt, gated by user verification. |
| **K_S** | Per-secret random symmetric key (32 bytes). The secret payload is encrypted under `K_S`. |
| **K_circle** | Per-circle random symmetric key (32 bytes). For each (secret, circle) pair, `K_S` is wrapped under `K_circle`. Recovered by the recipient via Shamir reconstruction. |

## 4. Threat model

### Assets

1. **Secret payloads** — the most sensitive, the only thing we strongly
   protect.
2. **Question text** — stored in plaintext on the server (must be readable
   by the recipient). Leakage gives an attacker OSINT context.
3. **Recipient identity** — email address, stored unencrypted (server must
   send mail). Privacy concern, not a confidentiality break.
4. **Heartbeat metadata** — proves the owner is alive. Out of scope for
   this design.

### Adversaries

| Adversary | Capability | Against this scheme |
|---|---|---|
| **DB thief** | Reads all stored data offline | Must run offline brute-force against low-entropy answers. Bounded by Argon2id cost × answer entropy × Shamir threshold. No mass decryption from a single key. |
| **Hot RCE** | Reads server memory live | Sees no plaintext keys. Can attempt a recipient-substitution attack (see §10.5) but resulting attacker still faces the offline brute-force gate. |
| **MITM (post-TLS)** | Modifies in-flight traffic | Can DoS heartbeats or corrupt envelope uploads (denial of decryption). Cannot recover plaintext. |
| **Compelled disclosure** | Subpoena for keys | Server holds no keys. Can be compelled to surrender ciphertexts; attacker faces the same brute-force gate as DB theft. |
| **Malicious recipient** | Receives the envelope, knows some answers | Can decrypt their own delivery (intended). Cannot share with others before delivery is triggered. After delivery, sharing is recipient policy. |
| **Owner-account compromise** (cookie theft, session hijack) | Authenticated as owner, but no passkey | Can trigger the recovery flow; still bounded by online rate limit and answer brute-force. Cannot exfiltrate `K_circle` without passkey assertion. |
| **Owner-device compromise** (passkey + browser RCE) | Full owner privileges + can trigger PRF | Game over. Out of scope; this is equivalent to compromising the user themselves. |

### What this scheme eliminates vs the current design

**Eliminates:**

- Mass decryption from a single leaked server key (no such key exists).
- Operator-can-read-everything (we cannot decrypt).
- Compelled key disclosure (no key to compel).
- Stale-backup decryption: old backups are not weaker than current data
  (unlike time-locked schemes).

**Does not eliminate:**

- Recipient substitution under hot RCE (see §10.5).
- Question-text metadata leakage (questions are plaintext).
- Brute-forceability of low-entropy answers, especially with OSINT.
- Permanent decryptability of in-flight envelopes (no revocation).

## 5. Cryptographic primitives

| Use | Primitive | Parameters |
|---|---|---|
| Symmetric encryption (everywhere) | AES-256-GCM | 96-bit nonce, 128-bit tag |
| Key derivation from low-entropy answers | Argon2id | `time=4`, `memory=128 MiB`, `threads=4`, output 32 bytes |
| Threshold sharing of `K_circle` | Shamir Secret Sharing | byte-wise over GF(2^8); a 32-byte secret yields N shares of 32 bytes each (per Hashicorp Vault's `shamir.go` convention) |
| Owner-side key derivation from passkey | WebAuthn `prf` extension | salt = random 32 bytes per wrap, output = 32 bytes used as AES-256 key |
| Random number generation | `crypto/rand` (Go) | for all keys, salts, nonces |

The AES-GCM authentication tag is load-bearing: it is the only mechanism by
which the recipient (and owner during recovery) verifies that a typed answer
is correct. There is no separate verifier blob; if the tag verifies, the
answer was correct.

## 6. Data model

The following is the logical schema. SQLite types in parentheses.

### `secrets`

| Column | Type | Notes |
|---|---|---|
| `id` | TEXT (uuid) | PK |
| `owner_id` | TEXT | FK → users |
| `encrypted_payload` | BLOB | `AES-GCM(plaintext, K_S)`, prefixed with nonce |
| `created_at` | INTEGER | unix ms |

### `circles`

| Column | Type | Notes |
|---|---|---|
| `id` | TEXT (uuid) | PK |
| `owner_id` | TEXT | FK → users |
| `name` | TEXT | display only |
| `threshold_k` | INTEGER | Shamir `k` (≥ 2) |
| `normalize_version` | INTEGER | see §9 |
| `created_at` | INTEGER | unix ms |

### `circle_questions`

| Column | Type | Notes |
|---|---|---|
| `circle_id` | TEXT | FK → circles |
| `question_index` | INTEGER | 1..n; the Shamir x-coordinate |
| `question_text` | TEXT | plaintext, human-readable, includes format hint |
| `kdf_salt` | BLOB (16 bytes) | random per question, for Argon2id |
| PK = (circle_id, question_index) | | |

### `circle_envelopes`

| Column | Type | Notes |
|---|---|---|
| `circle_id` | TEXT | FK |
| `question_index` | INTEGER | matches `circle_questions.question_index` |
| `encrypted_share` | BLOB | `AES-GCM(shamir_share, KDF(normalized_answer, kdf_salt))` |
| PK = (circle_id, question_index) | | |

### `circle_secret_keys`

| Column | Type | Notes |
|---|---|---|
| `circle_id` | TEXT | FK |
| `secret_id` | TEXT | FK |
| `wrapped_K_S` | BLOB | `AES-GCM(K_S, K_circle)` |
| PK = (circle_id, secret_id) | | |

A single secret may appear in many circles via this table; the same `K_S`
is wrapped once per circle.

### `circle_owner_wraps`

| Column | Type | Notes |
|---|---|---|
| `id` | TEXT (uuid) | PK |
| `circle_id` | TEXT | FK |
| `passkey_id` | TEXT | FK → passkeys |
| `wrap_kind` | TEXT | `"K_circle"` or `"answer:N"` (N = question_index) |
| `prf_salt` | BLOB (32 bytes) | random; passed to the PRF call to derive AES key |
| `ciphertext` | BLOB | `AES-GCM(wrapped_value, KDF=PRF_output_as_key)` |

**Notes on owner-wraps:**

- `K_circle` wraps are mandatory (one per passkey per circle) — they let
  the owner add new secrets without re-typing answers.
- `answer:N` wraps are optional convenience — they let the owner re-use
  question N of this circle in a new circle without re-typing the answer.
  Can be selectively created (e.g., only for questions the owner expects to
  re-use).

### `recipients` (existing, unchanged in this design)

### `circle_recipients`

| Column | Type | Notes |
|---|---|---|
| `circle_id` | TEXT | FK |
| `recipient_id` | TEXT | FK |
| PK = (circle_id, recipient_id) | | |

Multiple recipients can share a circle if they share the same knowledge
(e.g., siblings).

## 7. Flows

### 7.1 Passkey enrollment with PRF

When the owner registers a passkey, the registration request must include
the `prf` extension to enable PRF support on credentials that allow it.

```
publicKey: {
  ...,
  extensions: { prf: {} }
}
```

After registration, the server checks the response for
`clientExtensionResults.prf.enabled === true` and stores a `prf_supported`
flag on the passkey row. If false, this passkey cannot be used for storing
owner-side convenience wraps — the owner remains in password-only mode for
encryption purposes (see §7.10) even though they have a passkey for
authentication. The UI should surface this distinction.

Owners are encouraged (but not required) to enroll a passkey at all and a
**second** passkey for backup if they do. The UI should prompt at sensible
moments, not block secret creation.

### 7.2 Creating a secret (no circle yet)

Plaintext only ever exists in the browser.

1. Owner enters secret plaintext `P` in the form.
2. Browser generates `K_S = random(32 bytes)`.
3. Browser computes `C_S = AES-GCM(P, K_S, nonce=random(12 bytes))`.
4. Browser uploads `C_S` to the server. Server stores in `secrets`.
5. Browser keeps `K_S` in memory until at least one circle is associated;
   on page navigation `K_S` is lost — a secret with no circle is
   undeliverable. (The UI flow forces "create + assign to circle" together
   for this reason.)

### 7.3 Creating a new circle

1. Owner adds questions, ≥ `threshold_k` of them. UI pushes them to
   include format hints in the question text itself (see §10).
2. Owner enters answers `A_1..A_n`.
3. Browser normalizes each answer (see §9): `A_i' = normalize(A_i)`.
4. Browser generates per-question salts `salt_i = random(16 bytes)`.
5. Browser derives per-answer keys `H_i = Argon2id(A_i', salt_i)`.
6. Browser generates `K_circle = random(32 bytes)`.
7. Browser performs Shamir(k, n) split of `K_circle` into shares `S_1..S_n`.
8. Browser computes envelope: `E_i = AES-GCM(S_i, H_i, nonce=random(12))`.
9. For each registered PRF-capable passkey, the browser performs a passkey
   ceremony with `prf.eval = { first: prf_salt }` (random per wrap), takes
   the PRF output as an AES key, and wraps `K_circle`:
   `W_j = AES-GCM(K_circle, prf_output, nonce=random(12))`.
10. Browser uploads to server: `circle` row, `circle_questions[]`,
    `circle_envelopes[]`, `circle_owner_wraps[]` (one per passkey).
11. Optionally, for each answer the owner marks "I might re-use this":
    repeat step 9 substituting `K_circle` with `A_i'` to produce
    `answer:N` wraps.
12. Browser zeroes `K_circle`, `S_*`, `H_*`, `A_*'`, plaintext answers.

### 7.4 Adding a secret to an existing circle (server stays blind)

1. Owner creates secret per §7.2 → has `K_S` in memory.
2. Owner selects a circle from a list.
3. Browser fetches the `circle_owner_wraps` for any passkey the owner is
   currently authenticated with.
4. Browser triggers a passkey ceremony with the stored `prf_salt`.
5. Browser computes the PRF output → unwraps `K_circle`.
6. Browser computes `W = AES-GCM(K_S, K_circle, nonce=random)`.
7. Browser uploads `W` to server as a new row in `circle_secret_keys`.
8. Browser zeroes `K_S` and `K_circle`.

### 7.5 Adding a recipient to a new circle that re-uses some questions

This is the scenario from the design discussion: the owner wants to send
the same secret to their wife, re-using 3 of the 5 questions used for mom
plus 2 new questions.

1. Owner picks "create new circle, re-using questions from circle X".
2. UI shows mom's questions with checkboxes.
3. Owner ticks 3 questions to re-use; UI requires entering 2 new
   questions + answers.
4. Browser fetches `circle_owner_wraps` of kind `answer:N` for the 3
   re-used questions.
5. Browser triggers a single passkey ceremony with all the relevant
   `prf_salt`s (the WebAuthn `prf.evalByCredential` API allows multiple
   eval inputs in one assertion). Outputs unwrap each `answer:N` blob.
6. Browser now has plaintext `A_1', A_3', A_5'` (re-used answers,
   normalized form) plus the freshly entered `A_6', A_7'`.
7. From here, identical to §7.3 steps 4–11, producing a new envelope with
   a new `K_circle_wife` and new `circle_secret_keys` entries linking
   existing secrets to this new circle.

If the `answer:N` wraps were not created (the owner opted out), step 4
fails and the UI falls back to asking the owner to type those answers
again.

### 7.6 Adding a new passkey (multi-wrap)

1. Owner is currently authenticated with an existing passkey `P_old`.
2. Owner registers new passkey `P_new` (standard WebAuthn enrollment with
   `prf` extension).
3. Server requires the next request to be authenticated by `P_old` (this
   step uses normal WebAuthn assertion; not PRF) — proves possession of
   the existing credential.
4. Browser fetches **all** `circle_owner_wraps` for the owner where
   `passkey_id = P_old.id`.
5. Browser does a single PRF ceremony on `P_old` with all the relevant
   `prf_salt`s, unwrapping each blob.
6. Browser does a PRF ceremony on `P_new` with **fresh** random salts,
   wrapping each unwrapped value under the new key.
7. Browser uploads the new wraps. Server inserts them; old wraps are
   untouched.

### 7.7 Removing a passkey

1. Owner triggers "delete passkey X".
2. UI must refuse if X is the only PRF-capable passkey AND there are
   non-empty circles (would orphan all wraps).
3. Otherwise: server deletes the passkey row and cascades to delete all
   `circle_owner_wraps` with `passkey_id = X`.

### 7.8 Delivery to a recipient

Triggered by the inactivity scheduler.

1. Server emails the recipient a one-time link, e.g.,
   `https://app.example/deliver/<random-token>`.
2. Recipient clicks the link. The page is **fully client-side**: it
   downloads its JavaScript and the `circle_questions`, `circle_envelopes`,
   `circle_secret_keys`, and `secrets.encrypted_payload` for this
   delivery, then performs all crypto in the browser.
3. Recipient is shown the question texts. They type answers.
4. For each typed answer:
   - Browser normalizes using `circles.normalize_version`.
   - Browser computes `H_i = Argon2id(answer_normalized, kdf_salt)`.
   - Browser attempts `S_i = AES-GCM-decrypt(E_i, H_i)`.
   - Auth tag verification tells the recipient whether this answer was
     correct. UI shows a per-question ✓ / ✗.
5. When the recipient has ≥ k correct answers, the browser runs Shamir
   reconstruction on the recovered `S_i` values to obtain `K_circle`.
6. For each delivered secret, the browser unwraps `K_S` from
   `circle_secret_keys.wrapped_K_S` using `K_circle`, then decrypts
   `secrets.encrypted_payload`, then displays the plaintext.
7. Server is told only "delivery completed" — never the answers, never
   the keys, never the plaintext.

The delivery page must be served with a strict CSP (no inline scripts, no
remote resources except a frozen subresource-integrity-pinned bundle), to
minimize XSS-on-the-recipient-page risk. Consider serving from a separate
subdomain to isolate from the main app's cookie scope.

### 7.9 Owner recovery after passkey loss

The owner is the only person who knows all answers. They can recover
access to any of their circles via the delivery flow:

1. Owner registers a fresh passkey `P_new` (via account-recovery email
   verification — out of scope for this doc).
2. On dashboard, server detects: there exist `circle_owner_wraps` not
   matching any current passkey of this owner. UI shows a banner per
   affected circle: *"Stored credentials for this circle are inaccessible.
   Enter the answers you set to restore access."*
3. Owner clicks "restore". Same UI as the recipient delivery flow:
   show all questions, owner types answers.
4. Browser performs the same Shamir reconstruction (§7.8 steps 4–5),
   recovering `K_circle`.
5. Browser performs a fresh PRF ceremony on `P_new`, wraps the recovered
   `K_circle` under `P_new`, uploads the new wrap.
6. Server **deletes the old `circle_owner_wraps` rows** for this circle
   (where `passkey_id` no longer exists). Reduces attack surface; old
   wraps are dead weight after recovery succeeds.
7. If the owner had `answer:N` wraps and wants to restore them, the UI
   asks them to enter the answers again now (already typed in step 3,
   so this can be a single-click "yes, save these for re-use"). New
   `answer:N` wraps under `P_new` are created.

If the owner cannot remember enough answers (Shamir reconstruction
fails), the UI offers three options:

- **Try again** (after rate-limiting backoff)
- **Recreate the circle** with new questions (existing envelopes for
  recipients remain valid; only owner-side ability to add new things is
  re-bootstrapped)
- **Delete the circle** (recipients still get their existing envelopes if
  delivery has not yet been triggered)

### 7.10 Password-only mode (no stored owner-wraps)

An owner who has not enrolled a PRF-capable passkey operates in this
mode. The differences from the passkey mode are entirely on the
convenience side; the cryptographic security model is identical (in fact
strictly stronger on the at-rest dimension, because there are no
owner-side wraps to attack).

**What changes from the standard flows:**

- **§7.3 Creating a circle:** steps 9–11 are skipped. No
  `circle_owner_wraps` rows are written. The server stores only the
  envelope and question metadata.
- **§7.4 Adding a secret to an existing circle:** the browser cannot
  unwrap `K_circle` from a stored owner-wrap (none exists). Instead,
  the UI prompts the owner to type at least `k` answers. Browser
  reconstructs `K_circle` from the envelope (same procedure as
  recipient delivery, §7.8 steps 4–5), wraps `K_S` under `K_circle`,
  uploads, and zeroes everything.
- **§7.5 Adding a recipient to a new circle that re-uses questions:**
  no `answer:N` wraps exist. The owner must re-type both the re-used
  answers and the new ones.
- **§7.6 Multi-wrap of new passkey:** N/A until the owner enrolls
  their first passkey. When they do, that becomes an "upgrade" event:
  the registration flow walks through every existing circle, prompts
  the owner to type at least `k` answers per circle to recover
  `K_circle`, then wraps it under the new passkey's PRF (and
  optionally creates `answer:N` wraps for selected questions). After
  this, the owner is in passkey mode for those circles.
- **§7.7 Removing the last passkey:** explicit downgrade. The UI
  warns the owner that owner-wraps will be deleted and they will need
  to re-type answers for every operation. On confirmation, all
  `circle_owner_wraps` rows for the owner are deleted.
- **§7.9 Recovery after passkey loss:** N/A — there is nothing to
  recover; the owner just continues operating in password-only mode.

**UI surface required:**

- A "you are in password-only mode" persistent indicator in the
  account area.
- A "register a passkey to remove this friction" CTA, with one-tap
  setup linking to the passkey enrollment flow described above.
- Every circle-touching action shows an inline note about the
  upcoming answer prompt before opening it (so the owner is not
  surprised and can decide whether they want to take the time now).

**Security note:** because no owner-wraps are stored, an attacker who
steals the database has strictly less material to attack than in
passkey mode. The only attack on the owner's circles is the same one
the recipient faces — offline brute force of low-entropy answers,
gated by Argon2id cost.

### 7.11 Memory verification

Not a periodic feature. The auth tag check in §7.9 step 4 (and in the
equivalent §7.10 flows) is the only "memory verification" in the
system, and it runs only when the owner is already typing answers for
another reason.

## 8. Online rate limiting

Both the recipient delivery flow (§7.8) and the owner recovery flow
(§7.9) accept user-typed answers and run Argon2id derivations.

To prevent online brute force:

- Per-token (delivery) and per-circle (recovery) attempt counter
- Exponential backoff: 3 attempts at full speed, then 1/min, then 1/hour,
  then locked for 24 h
- Server logs failed attempts and notifies the owner (when recovery is
  used) via email so they can detect attacks

Offline attack on a stolen DB cannot be rate-limited — there the only
defense is Argon2id cost × answer entropy.

## 9. Answer normalization

The normalization function MUST be:

- **Deterministic** — same input always yields same output
- **Versioned** — every (circle, envelope) records the version used at
  creation; verification uses the same version. New circles use the
  latest version. Old versions are never modified.

### Version 1 pipeline (in order)

1. **Unicode NFKC normalization** — canonicalize composite characters,
   ligatures, full-width forms.
2. **Locale-independent lowercase** — using Unicode case-folding (Go:
   `strings.ToLower` over a UTF-8 string is acceptable for V1; revisit
   if edge cases emerge).
3. **Strip diacritics** — NFKD decomposition, filter out characters in
   Unicode general category `Mn` (combining marks), then NFC. `café` →
   `cafe`, `naïve` → `naive`.
4. **Strip whitespace** — remove **all** Unicode whitespace characters
   (spaces, tabs, non-breaking space ` `, em/en space, zero-width
   space `​`).
5. **Strip punctuation** — remove all characters in Unicode general
   category `P*` (`Pc`, `Pd`, `Pe`, `Pf`, `Pi`, `Po`, `Ps`).
6. **Final UTF-8 byte representation** is the input to Argon2id.

### Explicitly out of scope for V1

- **Transliteration between alphabets.** No automatic Cyrillic→Latin or
  similar. Owners are responsible for telling the recipient which
  alphabet to use, by writing it in the question text (see §10).
- **Fuzzy matching** (Levenshtein, phonetic). Reduces entropy and is
  unpredictable.

### Version migration

The `normalize_version` is set at circle creation and never changes for
that circle. If a future V2 normalization is introduced, only newly
created circles use it. V1 circles continue to verify via V1.

## 10. Question authoring guidelines

These are presented to the owner in the create-question UI as inline help
and as soft validation warnings.

### 10.1 Format hints belong in the question

The recipient never agrees to anything ahead of time. They only see what
is in the question text. Format hints must be embedded:

✓ *"What was the name of the waiter we tipped in Berlin? (write in
English, only the first name)"*

✗ *"What was the name of the waiter?"* (ambiguous: which waiter? what
spelling?)

The UI provides quick-add chips: `[in English]`, `[only first name]`,
`[YYYY format]`, `[without spaces]`, `[digits only]`.

### 10.2 Good question shape

- Has **exactly one** answer the recipient could plausibly produce
- Has format that survives normalization (lowercase + no whitespace + no
  diacritics) without ambiguity
- Recipient is likely to remember without prompting
- Outsiders / OSINT cannot easily find the answer

### 10.3 Soft validation warnings

- **Color, emotion, opinion words** in the question → warn: "Color and
  description answers tend to have synonyms. Consider a more concrete
  question."
- **Question contains 'name', 'place', 'year' but no format hint** →
  suggest adding one.
- **Answer entropy estimation** is hard; we do not attempt automated
  scoring. Instead the UI shows examples of weak vs strong questions.

### 10.4 Threshold guidance

- Default `k=3, n=5`. Owner can adjust.
- UI warns if `k=1` (no real protection) or `n-k > 4` (recipient has too
  much slack, encouraging weak questions).

### 10.5 Recipient-substitution mitigation

A hot-RCE attacker can rewrite a recipient address before delivery, then
brute-force the answers themselves. We do **not** address this in the
core scheme. Possible future mitigations (out of scope for V1):

- Bind recipient identity into the envelope by encrypting `K_circle`
  shares additionally to a recipient-supplied public key (recipient must
  enroll a key — significant UX cost).
- Sign the (circle, recipients) tuple with an owner-side key derived
  from a passkey during creation; verify at delivery.

## 11. What the server stores in plaintext

For transparency, here is everything the server holds without
encryption:

- User accounts: email, password hash (current scheme), passkey public
  keys, `prf_supported` flag.
- Recipient names and email addresses.
- **Question text** for every circle.
- Per-circle `threshold_k`, `normalize_version`, KDF salts.
- PRF salts for owner wraps.
- Ciphertexts of everything else, plus AES-GCM nonces and tags.

A reader of the database — even with the server source code — learns
every owner's social graph (who their recipients are) and every
question they wrote. This is intentional design tradeoff: the server
must email recipients and the recipient must read questions on a public
delivery page.

## 12. Open questions

- **Multiple recipients per circle:** the design supports it, but the UX
  for telling the owner "this question must be answerable by ALL members
  of this circle" needs work. For V1 we may default to one-recipient-
  per-circle and add multi-recipient as an advanced option.
- **Account recovery preceding passkey re-enrollment.** This document
  assumes the owner can re-enroll a passkey via some other channel
  (email link). The security of that channel bounds the security of the
  whole system. Spec out separately.
- **Backup export.** Should we let the owner export a "sealed copy" of
  their circles for offline backup? Useful but adds another attack
  surface.
- **Audit log of delivery attempts** visible to the owner (when alive).
  Useful for detecting attacks; not yet in scope.

## 13. Implementation order (suggestion)

A future plan document should cover the following increments. Each is
independently shippable:

1. Replace hardcoded master key with env-var-derived key (immediate fix
   for the current implementation; **does not** require any of this
   design).
2. Add WebAuthn PRF support: store `prf_supported`, surface in UI.
3. Add `circles`, `circle_questions`, `circle_envelopes`,
   `circle_owner_wraps`, `circle_secret_keys`, `circle_recipients`
   tables.
4. Browser-side: implement Shamir, Argon2id (WASM or
   `argon2-browser`-style polyfill), AES-GCM (WebCrypto), normalization
   pipeline, PRF ceremony helpers.
5. Owner flow in **password-only mode**: create circle, add secret to
   circle, add recipient (with re-typed answers each time). This path
   exercises the full crypto stack without depending on PRF and gives a
   working baseline for users on any authenticator.
6. Owner flow in **passkey mode**: enroll PRF-capable passkey, upgrade
   existing circles by typing answers once, store owner-wraps,
   subsequent operations use PRF.
7. Multi-wrap of additional passkeys.
8. Recipient delivery page (fully client-side, hardened CSP, separate
   subdomain).
9. Owner recovery flow after passkey loss.
10. Migrate existing secrets — out of scope; existing secrets stay on
    the legacy scheme until the owner moves them.
