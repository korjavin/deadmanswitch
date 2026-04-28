# Secret Encryption — Design (v1)

> **Status:** design proposal, ready for adversarial review. Supersedes v0
> (`secret-encryption-design.md`, retained as a historical record).
> Incorporates fixes for issues raised in `secret-encryption-challenger-v0-1.md`
> and `secret-encryption-challenger-v0-2.md`. The current implementation
> uses a hardcoded master key (see `internal/crypto/crypto.go` and
> `internal/web/handlers/secrets.go:714`); this document describes the
> replacement architecture.

## Changes from v0 (summary)

For challengers comparing against v0:

- **Removed per-share AES-GCM auth tags.** Each Shamir share is now
  encrypted with AES-CTR (no per-share integrity). A single canary
  authenticated under `K_circle` is the only verifier. Eliminates the
  per-question brute-force oracle that made attacker cost additive
  rather than multiplicative.
- **Added AEAD associated data on every AES-GCM operation.** Binds
  context (owner_id, circle_id, role, version, etc.) into integrity
  checks; defends against record-substitution attacks for free.
- **Owner-signed circle manifest.** At creation the owner's browser
  signs `(circle_id, recipient_emails, kdf_params, normalize_version,
  question_indices)` with their passkey. Delivery client verifies
  before showing questions. Mitigates RCE recipient substitution
  (with caveats — see §13).
- **PRF wrapping hierarchy.** One PRF ceremony per session derives a
  per-passkey root key `K_root`; all wrap keys are derived from
  `K_root` in the browser via HKDF. Corrects the v0 design error of
  assuming arbitrary multi-salt PRF batching (WebAuthn allows only
  `first` and optional `second` per assertion).
- **Argon2id parameters tuned for mobile.** Default lowered to
  `time=4, memory=64 MiB, threads=1`; stored per envelope so
  verification uses what was set at encryption.
- **Account recovery is now a designed flow, not deferred.** §7.12
  specifies a 48-hour delay, dual notification, no auto-deletion of
  old wraps.
- **Static delivery bundle on a separate origin** is required, not
  optional. RCE on the app server cannot then serve malicious JS to
  recipients.
- **One-time link state machine specified** (§7.13).
- **Question authoring upgraded.** Per-question type tags
  (`text`/`number`/`date`/...), smart normalizers per type, multiple
  acceptable answers per question, "type as recipient would" check at
  creation, live normalization preview at delivery.
- **Threat model rewritten** to explicitly enumerate actor classes
  (§4) including malicious-server-serving-JS, link thief, session
  thief, malicious recipient.
- **Honest framing of online rate limiting.** Rate limits protect
  against token discovery; they do **not** stop offline attack on a
  stolen link's downloaded data. See §9.
- **Password-only mode reframed as security degradation**, not just
  UX degradation (every typed answer is an opportunity for
  malicious-JS exfiltration).
- **PAKE/OPAQUE explicitly considered and deferred** with rationale
  (§13).
- **"Delete the circle" semantics split** into "retire owner access"
  vs "revoke pending deliveries" vs "delete entirely" (§7.7, §7.10).

## 1. Goals

1. **The server cannot read user secrets at rest.** A stolen database
   alone — or a stolen database plus the server source code — must not
   be enough to decrypt any secret. The only path to plaintext is the
   recipient (or the owner during recovery) typing enough correct
   answers, which forces an attacker into a brute-force attack
   bounded by Argon2id cost and answer entropy.

2. **Recipients can decrypt without prior knowledge of the service.**
   A recipient learns about the system only when an inactivity-triggered
   email arrives. They do not register, do not have a passkey, and may
   never have visited the site before.

3. **Decryption is gated by shared knowledge.** The owner sets a list
   of personal questions for each recipient circle. The recipient is
   expected to know enough — but not necessarily all — of the answers.
   We use a k-of-n threshold (Shamir Secret Sharing) so the recipient
   does not need perfect recall.

4. **The owner can re-use questions.** Adding a recipient to a new
   circle that re-uses some old questions does not require re-typing
   already-answered questions.

5. **Loss of the owner's passkey is recoverable.** The owner knows
   the answers (they wrote them) and can use the same recipient-style
   flow to recover access to their own circles.

### What goal #1 does **not** promise

A live RCE attacker can serve malicious JavaScript to a legitimate
owner or recipient and exfiltrate plaintext, answers, or `K_root`
during normal use. This design mitigates that with §12 (static
delivery bundle on a separate origin) but cannot fully eliminate it
when the owner uses the app server's web interface to manage their
data. The promise is "not at rest", not "even against a live RCE
attacker who can ship code to the user's browser".

## 2. Non-goals

- **Time-released decryption.** Recipients can decrypt as soon as
  they receive the envelope. Delivery scheduling is a separate concern
  handled by the inactivity scheduler.
- **Post-quantum security.** AES-256, Argon2id, and ECDSA passkey
  signatures are classical primitives.
- **Protection against a recipient who already knows all answers.**
  Once the recipient has the envelope and enough knowledge, they can
  decrypt forever.
- **PAKE-style server-mediated answer verification.** Considered and
  deferred for explicit reasons (§13).
- **Equivalent security in password-only mode.** Owners who do not
  enroll a PRF-capable passkey are explicitly running with
  materially-higher exposure to compromised-server attacks (§7.10).

## 3. Terminology

| Term | Meaning |
|---|---|
| **Owner** | The user who creates secrets, circles, and questions. Authenticates via passkey or password. |
| **Recipient** | A person who will receive a secret if the owner becomes inactive. Has no account, no passkey, no prior knowledge of the service. Identified only by an email address. |
| **Secret** | A piece of data the owner wants delivered (e.g., a bank password). Plaintext exists only in the owner's browser at upload time and the recipient's browser at delivery. |
| **Circle** | A set of personal questions plus an associated symmetric key `K_circle`. A circle includes one or more recipients who share the same expected knowledge. |
| **Envelope** | The set of CTR-encrypted Shamir shares (one per question) plus a single canary blob. Stored on the server and shipped to the recipient at delivery. |
| **Canary** | An AES-GCM-authenticated short blob encrypted under `K_circle`. The only mechanism by which a recipient (or owner during recovery) verifies whether they have reconstructed the correct `K_circle`. |
| **K_S** | Per-secret random symmetric key (32 bytes). The secret payload is encrypted under `K_S`. |
| **K_circle** | Per-circle random symmetric key (32 bytes). For each (secret, circle) pair, `K_S` is wrapped under `K_circle`. Recovered by the recipient via Shamir reconstruction + canary verification. |
| **K_root** | Per-passkey root key, derived deterministically from one PRF call per session. All owner-side wrap keys are HKDF-derived from `K_root`. |
| **Manifest** | Structured metadata describing the circle (recipients, kdf params, normalization version, question indices). Signed by the owner's passkey at creation; verified client-side by the delivery bundle. |
| **PRF** | WebAuthn `prf` extension (CTAP2 `hmac-secret`). Lets an authenticator deterministically derive `HMAC(per_credential_secret, salt)` for one or two salts per assertion. |

## 4. Threat model

### Assets

1. **Secret payloads** — the only thing we strongly protect.
2. **Question text** — stored in plaintext on the server (must be
   readable by the recipient). Leakage gives an attacker OSINT
   context.
3. **Recipient identity** (email address) — stored unencrypted.
   Privacy concern, not a confidentiality break.
4. **Circle manifest** — owner-signed, integrity-protected; content
   visible to anyone with DB access.

### Adversary classes

| Adversary | Capability | Defense / residual risk |
|---|---|---|
| **DB thief** (cold compromise — exfiltrated DB dump or backup) | Reads all stored data offline; can simulate server | Must run offline brute-force against low-entropy answers. Cost is `2^(k × min_entropy) × Argon2id_cost`. With recommended defaults this is computationally hard for typical answers but feasible for very-low-entropy ones (see §11). |
| **Email/link thief** (intercepts a delivery email or compromises a recipient's mailbox) | Has a valid delivery token | Online rate limiting on the token slows token discovery and casual guessing, but the recipient's downloaded payload is itself a brute-force target — see §9. **Material risk:** stolen link ≈ stolen DB *for that one circle*. |
| **Authenticated session thief** (steals owner's session cookie) | Acts as the owner, but does not have the passkey | Cannot trigger PRF → cannot unwrap `K_root` → cannot read `K_circle` from owner-wraps. Can initiate operations that require typing answers, which are subject to online rate limit and email notification. Can initiate account recovery, which is delayed 48 h with dual notification (§7.12). |
| **Malicious server JS** (RCE on the app server, can modify any served HTML/JS) | Can ship arbitrary code to owner's or recipient's browser via the app origin | The app origin is **assumed compromised** for users in this scenario. Crypto operations done in the app origin are exfiltratable. **Mitigation:** the recipient delivery flow runs on a **separate static origin** (§12) with SRI-pinned bundle whose hash is included in trigger emails. Owner-side operations remain exposed when the app origin is compromised. |
| **Hot RCE with origin tampering** (RCE plus ability to swap the static delivery bundle and its public-key reference) | Full pipeline modification | No defense from this design. Out-of-scope; would require external public-key publication (CT-style log) or hardware attestation. Documented as residual risk. |
| **Network MITM (post-TLS)** | Modifies in-flight traffic | Can DoS heartbeats or corrupt envelope uploads (denial of decryption). Cannot recover plaintext. |
| **Compelled disclosure** (subpoena) | Court order for keys/data | Server holds no keys. Can be compelled to surrender ciphertexts; attacker faces the same brute-force gate as DB theft. |
| **Malicious recipient** | Receives the envelope, knows some answers | Can decrypt their own delivery (intended). Cannot share with others before delivery is triggered. After delivery, sharing is recipient policy. |
| **Malicious account recoverer** (compromises owner's email) | Initiates account recovery | 48-hour delay + dual notification gives the owner time to cancel; old wraps are not auto-deleted; rate limit blocks repeated attempts (§7.12). |

### Out of scope

- Owner-device compromise (passkey + browser RCE on the owner's
  machine). Equivalent to compromising the user themselves.
- Recipient-mailbox compromise *plus* recipient knowledge of answers.
  No protection possible.
- Drand network failure (we do not use drand in v1).

## 5. Cryptographic primitives

| Use | Primitive | Parameters |
|---|---|---|
| Symmetric encryption (most uses) | AES-256-GCM | 96-bit nonce (random), 128-bit tag, AAD always populated (§5.1) |
| Share encryption (no integrity needed at share level) | AES-256-CTR | 128-bit nonce (random), no tag |
| Key derivation from low-entropy answers | Argon2id | Default: `time=4`, `memory=64 MiB`, `threads=1`, output 32 bytes. Per-envelope; can be raised to `time=6, memory=128 MiB, threads=2` for high-value circles with explicit warning. |
| Threshold sharing of `K_circle` | Shamir Secret Sharing | byte-wise over GF(2^8); a 32-byte secret yields N shares of 32 bytes each (Hashicorp Vault `shamir.go` convention) |
| Owner-side root key derivation | WebAuthn `prf` | salt = constant 32-byte app-wide value baked into client code, called once per session per passkey, output 32 bytes used as `K_root`. |
| Wrap-key derivation from `K_root` | HKDF-SHA256 | `info` string encodes circle/wrap context (§5.2); output 32 bytes per derivation |
| Manifest signing | WebAuthn assertion (passkey) | Standard ECDSA over the manifest hash; verified at delivery time against the owner's stored credential public key |
| Random number generation | `crypto/rand` (Go) and `crypto.getRandomValues` (browser) | for all keys, salts, nonces |

### 5.1 AAD format

Every AES-GCM call uses associated data with this layout (UTF-8
bytes):

```
"v1|" + role + "|" + sorted_kv_pairs
```

where `role` is one of: `secret_payload`, `wrapped_K_S`, `canary`,
`owner_wrap`, `manifest_sig_envelope`. `sorted_kv_pairs` is `key=value`
joined by `|`, alphabetically sorted by key.

Examples:

- Secret payload: `v1|secret_payload|owner_id=A|secret_id=S`
- Wrapped K_S: `v1|wrapped_K_S|circle_id=C|secret_id=S`
- Canary: `v1|canary|circle_id=C|normalize_version=1|recipients_hash=H`
- Owner wrap: `v1|owner_wrap|circle_id=C|passkey_id=P|wrap_kind=K_circle`

`recipients_hash` in the canary AAD is the hash of the
canonicalized recipient email list, binding the envelope to a specific
recipient set.

### 5.2 HKDF info-string format

Wrap-key derivation from `K_root`:

```
K_wrap = HKDF-SHA256(
  ikm = K_root,
  salt = 32 random bytes (per-wrap, stored alongside ciphertext),
  info = "v1|wrap|" + circle_id + "|" + wrap_kind,
  L = 32 bytes
)
```

`wrap_kind` is `K_circle` or `answer:N` (N = question_index).

## 6. Data model

Logical schema. SQLite types in parentheses.

### `secrets`

| Column | Type | Notes |
|---|---|---|
| `id` | TEXT (uuid) | PK |
| `owner_id` | TEXT | FK |
| `encrypted_payload` | BLOB | `AES-GCM(plaintext, K_S, nonce, AAD)` |
| `nonce` | BLOB (12) | |
| `created_at` | INTEGER | unix ms |

### `circles`

| Column | Type | Notes |
|---|---|---|
| `id` | TEXT (uuid) | PK |
| `owner_id` | TEXT | FK |
| `name` | TEXT | display only |
| `threshold_k` | INTEGER | Shamir `k` (≥ 2) |
| `normalize_version` | INTEGER | see §10 |
| `kdf_time` | INTEGER | Argon2id time cost (default 4) |
| `kdf_memory_kib` | INTEGER | Argon2id memory in KiB (default 65536 = 64 MiB) |
| `kdf_threads` | INTEGER | Argon2id parallelism (default 1) |
| `manifest_json` | TEXT | canonicalized JSON describing recipients, question indices, kdf params, normalize_version |
| `manifest_signature` | BLOB | passkey-produced ECDSA signature over `SHA256(manifest_json)` |
| `signing_passkey_id` | TEXT | FK → passkeys, identifies which credential signed |
| `manifest_sig_clientdata` | BLOB | WebAuthn `clientDataJSON` accompanying the assertion (needed for verification) |
| `manifest_sig_authdata` | BLOB | WebAuthn `authenticatorData` accompanying the assertion |
| `created_at` | INTEGER | |

### `circle_questions`

| Column | Type | Notes |
|---|---|---|
| `circle_id` | TEXT | FK |
| `question_index` | INTEGER | 1..n; the Shamir x-coordinate |
| `question_text` | TEXT | plaintext, includes format hint |
| `question_type` | TEXT | `text` (default), `number`, `date`, `phone`, `name` — selects normalizer (§10) |
| `kdf_salt` | BLOB (16) | random per question |
| `accepts_alternates` | INTEGER (bool) | if 1, `circle_envelope_alternates` may have additional rows |
| PK = (circle_id, question_index) | | |

### `circle_envelopes`

The envelope is the set of CTR-encrypted shares. **No per-share auth
tag.**

| Column | Type | Notes |
|---|---|---|
| `circle_id` | TEXT | FK |
| `question_index` | INTEGER | matches `circle_questions.question_index` |
| `nonce` | BLOB (16) | AES-CTR nonce |
| `encrypted_share` | BLOB | `AES-CTR(shamir_share, KDF(normalize(answer), kdf_salt, kdf_params))` |
| PK = (circle_id, question_index) | | |

### `circle_envelope_alternates`

Optional per-question alternate answers. Each alternate independently
encrypts the same Shamir share. Recipient's typed answer is matched
against any.

| Column | Type | Notes |
|---|---|---|
| `circle_id` | TEXT | FK |
| `question_index` | INTEGER | |
| `alternate_index` | INTEGER | 0..m for this question |
| `nonce` | BLOB (16) | |
| `encrypted_share` | BLOB | same plaintext share, different KDF input |
| PK = (circle_id, question_index, alternate_index) | | |

### `circle_canary`

| Column | Type | Notes |
|---|---|---|
| `circle_id` | TEXT | PK |
| `nonce` | BLOB (12) | |
| `ciphertext` | BLOB | `AES-GCM("CANARY-V1" || circle_id, K_circle, nonce, AAD)` |

### `circle_secret_keys`

| Column | Type | Notes |
|---|---|---|
| `circle_id` | TEXT | FK |
| `secret_id` | TEXT | FK |
| `nonce` | BLOB (12) | |
| `wrapped_K_S` | BLOB | `AES-GCM(K_S, K_circle, nonce, AAD)` |
| PK = (circle_id, secret_id) | | |

### `circle_owner_wraps`

| Column | Type | Notes |
|---|---|---|
| `id` | TEXT (uuid) | PK |
| `circle_id` | TEXT | FK |
| `passkey_id` | TEXT | FK |
| `wrap_kind` | TEXT | `K_circle` or `answer:N` |
| `hkdf_salt` | BLOB (32) | random per wrap |
| `nonce` | BLOB (12) | |
| `ciphertext` | BLOB | `AES-GCM(value, K_wrap, nonce, AAD)` where `K_wrap = HKDF(K_root, salt=hkdf_salt, info=...)` |

### `recipients`, `circle_recipients`

(Existing schema, unchanged. `recipients.email` is now also the
canonical input to `recipients_hash` in the canary AAD.)

### `delivery_tokens`

| Column | Type | Notes |
|---|---|---|
| `token` | TEXT (32 bytes random hex) | PK |
| `circle_id` | TEXT | FK |
| `recipient_id` | TEXT | FK |
| `state` | TEXT | `active` / `opened` / `consumed` / `expired` / `revoked` |
| `created_at` | INTEGER | |
| `expires_at` | INTEGER | initially `created_at + 7d`, narrowed on first open |
| `attempts` | INTEGER | |
| `last_attempt_at` | INTEGER | |
| `consumed_at` | INTEGER | nullable |

### `account_recovery_requests`

| Column | Type | Notes |
|---|---|---|
| `id` | TEXT (uuid) | PK |
| `owner_id` | TEXT | FK |
| `state` | TEXT | `pending` / `cancelled` / `effective` |
| `created_at` | INTEGER | |
| `effective_at` | INTEGER | `created_at + 48h` |
| `cancel_token` | TEXT | random; included in notification emails for one-click cancel |
| `confirm_token` | TEXT | random; required to actually re-enroll a passkey after the delay |

## 7. Flows

### 7.1 Passkey enrollment with PRF, derive K_root

Enrollment requests must include the PRF extension:

```
publicKey: { ..., extensions: { prf: { eval: { first: APP_PRF_SALT } } } }
```

`APP_PRF_SALT` is a constant 32-byte value baked into the client
JavaScript bundle (visible to anyone; this is fine — its only purpose
is to be a stable input).

The server stores `prf_supported = clientExtensionResults.prf.enabled`.
If `false`, the user is in password-only mode (§7.10).

When the owner needs to perform any owner-side cryptographic
operation, the browser performs **one** WebAuthn assertion with `prf:
{ eval: { first: APP_PRF_SALT } }`. The PRF output is `K_root` and is
held in browser memory until tab close or explicit lock. All subsequent
unwraps in the session derive `K_wrap` keys from `K_root` via HKDF
without further passkey ceremonies.

### 7.2 Creating a secret

1. Owner enters secret plaintext `P`.
2. Browser generates `K_S = random(32)`.
3. Browser computes `C_S = AES-GCM(P, K_S, random_nonce, AAD = "v1|secret_payload|owner_id=...|secret_id=...")`.
4. Browser uploads `C_S` and nonce to server. Server stores in
   `secrets`.
5. The flow continues into §7.3 (new circle) or §7.4 (existing
   circle); `K_S` is held in browser memory until association
   completes.

### 7.3 Creating a new circle

1. Owner adds questions, ≥ `threshold_k` of them. UI:
   - Owner picks `question_type` per question
   - UI offers format-hint chips (§11) and inserts them into question
     text
   - Owner enters answer(s); for opt-in alternates, multiple answers
     per question
2. Browser normalizes each answer per `question_type` (§10): `A_i' =
   normalize(A_i, type_i)`.
3. UI shows the normalized form back: "Will be checked as: …".
   Owner confirms.
4. Browser generates per-question salts `salt_i = random(16)`.
5. Browser derives `H_i = Argon2id(A_i', salt_i, kdf_params)`.
6. Browser generates `K_circle = random(32)`.
7. Browser performs Shamir(k, n) split → shares `S_1..S_n`.
8. Browser computes envelope: `E_i = AES-CTR(S_i, H_i, random_nonce)`.
   No auth tag.
9. For each alternate answer of a question: same `S_i`, different
   `H_i`, separate row in `circle_envelope_alternates`.
10. Browser computes canary: `V = AES-GCM("CANARY-V1" || circle_id,
    K_circle, random_nonce, AAD = "v1|canary|circle_id=...|normalize_version=1|recipients_hash=H")`
    where `H = SHA256(canonicalized recipient email list)`.
11. Browser builds `manifest_json` with: `circle_id`,
    `normalize_version`, `threshold_k`, `kdf_params`,
    `question_indices`, `recipient_emails (sorted, lowercase)`,
    `canary_nonce`. Canonicalized via JSON Canonicalization Scheme
    (RFC 8785).
12. Browser performs a WebAuthn assertion with `challenge =
    SHA256(manifest_json)`; server stores
    `manifest_signature`, `clientDataJSON`, `authenticatorData`,
    and `signing_passkey_id`.
13. Browser computes `K_root` (one PRF call per §7.1).
14. For each of the owner's enrolled passkeys, browser derives
    `K_wrap = HKDF(K_root, salt=fresh_random, info="v1|wrap|<circle_id>|K_circle")`
    and computes `W = AES-GCM(K_circle, K_wrap, random_nonce, AAD)`.
    Repeats for each `answer:N` wrap the owner opts into.
15. Browser uploads everything atomically. Server inserts rows.
16. Browser zeroes all sensitive material.

### 7.4 Adding a secret to an existing circle

1. Owner enters secret per §7.2 → has `K_S` in memory.
2. Owner picks circle from a list.
3. Browser fetches `K_circle` owner-wrap and HKDF salt for the active
   passkey.
4. If `K_root` is not yet in this session: one PRF assertion → `K_root`.
5. Browser derives `K_wrap = HKDF(K_root, hkdf_salt, info)`, decrypts
   wrap → `K_circle`.
6. Browser computes `W = AES-GCM(K_S, K_circle, random_nonce, AAD =
   "v1|wrapped_K_S|circle_id=...|secret_id=...")`.
7. Browser uploads; server inserts in `circle_secret_keys`.
8. Browser zeroes `K_S`, `K_circle`.

### 7.5 Adding a recipient to a new circle that re-uses some questions

1. Owner picks "create new circle, re-using questions from circle X".
2. UI shows X's questions with checkboxes; owner ticks re-use,
   enters new questions + answers.
3. Browser fetches `K_circle` and selected `answer:N` owner-wraps for
   the active passkey.
4. One PRF assertion (if not already in session) → `K_root`.
5. Browser derives wrap keys via HKDF, unwraps `K_circle_X` (not
   strictly needed) and the re-used `answer:N` plaintexts.
6. Browser also takes new answers from the form and normalizes them.
7. Proceeds as in §7.3 with all answers (re-used + new) to construct a
   new circle Y with new `K_circle_Y`, new envelope, new canary, new
   manifest signature.
8. Optionally creates `circle_secret_keys` rows linking existing
   secrets to circle Y.

If `answer:N` wraps were not stored at original creation, step 3
returns no data; UI prompts the owner to type those answers. (Same
fallback as password-only mode.)

### 7.6 Adding a new passkey

1. Owner registers new passkey `P_new` per standard WebAuthn (with PRF
   extension).
2. Server requires the next request to be authenticated with an
   existing passkey `P_old` (proof-of-possession — distinct from PRF).
3. Owner triggers "wrap existing data for P_new". Browser:
   a. PRF assertion on `P_old` → `K_root_old`
   b. PRF assertion on `P_new` → `K_root_new`
   c. For each `circle_owner_wraps` row with `passkey_id = P_old`:
      derive old wrap key, decrypt; derive new wrap key with fresh
      HKDF salt, encrypt; insert new row with `passkey_id = P_new`.
4. Server appends new wraps; old wraps untouched.

This is two passkey ceremonies in one user interaction, which is a
reasonable cost for a rare event.

### 7.7 Removing a passkey

1. Owner triggers "delete passkey X".
2. UI refuses if X is the only PRF-capable passkey AND there exist
   non-empty circles owned by the owner (would orphan the wraps).
3. Otherwise: server deletes the passkey row and cascades to delete
   all `circle_owner_wraps` with `passkey_id = X`.

### 7.8 Delivery to a recipient

Triggered by the inactivity scheduler.

The delivery flow runs entirely on a **separate static origin**
(§12). The trigger email contains a URL of the form
`https://deliver.example/v1/<token>` and the SRI hash of the
expected bundle.

1. Recipient opens the URL. The delivery bundle loads from its
   pinned origin (browser verifies SRI). The bundle is open-source,
   reviewed, frozen per release.
2. The bundle calls the app server's API to fetch:
   a. circle metadata: questions, types, normalize_version, kdf_params
   b. envelope (CTR ciphertexts) and canary blob
   c. all `circle_secret_keys` for this circle
   d. all `secrets.encrypted_payload` for the linked secrets
   e. owner's manifest, manifest signature, signing_passkey_id
   f. the public key of `signing_passkey_id` (also from app server)
3. **Manifest verification**: the bundle verifies the WebAuthn
   signature on the manifest using the fetched public key. Checks:
   - `recipient_emails` in manifest contains this recipient's
     address
   - `recipients_hash` derived matches the AAD baked into the canary
   - `kdf_params` and `normalize_version` are within accepted ranges
   - `circle_id` matches what the bundle was asked to load
4. If verification fails, bundle shows "delivery integrity check
   failed" with no questions presented. (Caveat in §13: an attacker
   who can also tamper with the public-key fetch can pass this check;
   acknowledged residual risk.)
5. Bundle shows the questions. Recipient types answers.
6. **Live normalization preview**: as the recipient types, the bundle
   shows what the normalized form will be ("Will be checked as: …").
7. Recipient submits all answers at once (no per-question feedback).
8. Bundle:
   a. Normalizes each answer per its question_type
   b. Derives `H_i = Argon2id(answer_normalized, kdf_salt, kdf_params)`
      for each question that was answered
   c. For each answered question, decrypts the corresponding `E_i`
      (and any alternates), producing candidate share values
   d. For each k-subset of (answered question, candidate share)
      pairs, runs Shamir reconstruction → candidate `K_circle`
   e. For each candidate `K_circle`, attempts AES-GCM verification of
      the canary with the AAD constructed from the manifest's
      `recipients_hash` and `normalize_version`
   f. Only the correct `K_circle` produces a valid canary. If found,
      proceed to step 9. If not, show "Not enough correct answers
      yet — review and try again." No per-question feedback.
9. With `K_circle`, decrypt each `wrapped_K_S` → `K_S`, then decrypt
   each `encrypted_payload` → plaintext.
10. Display plaintexts. Offer "I've saved them" button → bundle
    notifies app server, which marks token `consumed`.
11. Bundle never sends raw answers, normalized answers, derived hashes,
    `K_circle`, `K_S`, or plaintext to any server.

### 7.9 Owner recovery after passkey loss (via answers)

The owner is the only person who knows all answers. They can recover
access to any of their circles via the same delivery flow:

1. Owner registers a fresh passkey via account recovery (§7.12).
2. On dashboard, server detects circles with no owner-wrap matching
   any current passkey. UI shows a banner per affected circle.
3. Owner clicks "restore". The delivery bundle is loaded for this
   circle (same code path as §7.8).
4. Owner types answers; bundle reconstructs `K_circle` exactly as in
   §7.8.
5. Bundle then performs a fresh PRF ceremony on the new passkey →
   `K_root_new`, derives wrap keys, encrypts `K_circle` and any opted-in
   `answer:N` values, uploads new wraps.
6. Server inserts new wraps. **Old wraps are not auto-deleted** —
   the UI surfaces a separate "remove old wraps" action that the
   owner runs after confirming everything works. This protects against
   mistaken or malicious recovery.

If the owner cannot remember enough answers, options are:

- Try again (rate-limited)
- Recreate the circle with new questions (existing envelopes for
  recipients remain valid until explicitly revoked)
- Retire owner access to the circle (owner can no longer add new
  secrets; pending deliveries continue to work)
- Revoke pending deliveries (delete envelopes and tokens; recipients
  who haven't opened links get nothing)
- Delete the circle entirely (all of the above)

### 7.10 Password-only mode (no stored owner-wraps)

An owner who has not enrolled a PRF-capable passkey operates in this
mode.

**Cryptographic security at rest is identical to passkey mode** — in
fact strictly stronger, since there are no owner-wraps to attack.
**Operational exposure is materially worse:** every operation
requires typing answers into the app server's web interface. A
compromised app origin (malicious-server-JS adversary, §4) can
exfiltrate them on every entry. In passkey mode, the owner's normal
operations involve no answer typing, so this exfiltration vector is
silent.

**What changes in flows:**

- §7.3: steps 13–14 are skipped. No `circle_owner_wraps` rows.
- §7.4: cannot fetch wrap → UI prompts the owner to type ≥ `k`
  answers. Browser reconstructs `K_circle` from envelope (same
  procedure as §7.8 steps 8a–8f), wraps `K_S`, uploads.
- §7.5: same fallback — must re-type re-used answers.
- §7.6 N/A until first passkey is enrolled (then: upgrade flow walks
  through every existing circle, prompts for ≥ `k` answers per circle,
  produces wraps under the new passkey).
- §7.7 removing the last passkey is an explicit downgrade with
  warning; cascades wrap deletion.
- §7.9 N/A.

UI requirements:

- Persistent "you are in password-only mode" indicator with link to
  "register a passkey to reduce exposure to compromised-server
  attacks"
- Each answer-typing prompt explicitly notes "this requires typing
  answers; if you suspect this site is compromised, do not proceed"

### 7.11 Memory verification

Not a periodic feature. The canary verification in §7.9 step 4 (and
the equivalent §7.10 flows) is the only "memory verification". It
runs only when the owner is already typing answers for another
reason.

### 7.12 Account recovery

Required for passkey re-enrollment after total credential loss. The
security of this flow bounds the security of the whole system, so it
is specified here.

**Initiation:**

1. Owner visits "I lost my passkey" link, enters their email.
2. Server creates an `account_recovery_requests` row with
   `effective_at = now + 48h`, generates `cancel_token` and
   `confirm_token`.
3. Server emails the **primary** address with both tokens (cancel
   link prominently first). If the owner has a **secondary**
   notification address on file, server also emails it with the
   cancel link only.
4. Server emails an alert to the primary address: "If you did not
   request this, click cancel."

**During the 48-hour window:**

- Owner (or anyone holding either email) can click cancel → request
  marked `cancelled`, no effect.
- No further recovery requests are accepted for 7 days unless the
  prior request is explicitly cancelled (anti-spam).
- Existing logged-in sessions continue to work.
- The owner's existing passkeys (if any are still functional)
  continue to work.

**After the 48 hours:**

1. Owner clicks the confirm link → directed to a passkey enrollment
   page authenticated by `confirm_token`.
2. Owner enrolls a new passkey.
3. Server marks request `effective`. Old passkeys remain valid (the
   owner may have lost access to one but not all); explicit deletion
   is a separate user action.
4. The new passkey **does not** automatically receive copies of any
   existing `circle_owner_wraps`. The owner must run the §7.9
   recovery flow per circle.

**Rate limit:** at most one active request per owner. After
cancellation, 7-day cooldown before a new initiation.

**Audit log:** every initiation, cancellation, and effective recovery
is recorded in an append-only table visible to the owner on their
account page.

### 7.13 Delivery token state machine

States and transitions:

| State | Entry | Allowed transitions |
|---|---|---|
| `active` | Token created | → `opened` (first GET on token); → `expired` (now > expires_at); → `revoked` (owner action) |
| `opened` | First open | `expires_at = min(expires_at, now + 24h)`. → `consumed` (recipient confirms save); → `expired`; → `revoked` |
| `consumed` | Recipient confirms save | terminal |
| `expired` | Time elapsed | terminal |
| `revoked` | Owner action | terminal |

**Attempt counter:** every POST of answers increments `attempts`.
Server rate-limits per token: 3 attempts at full speed, then
exponential backoff (1/min, 1/hour). After 30 total attempts, token
is revoked and owner is notified.

**Refresh behavior:** during the 24-hour window after first open, the
recipient can refresh, return later, etc. Multiple devices can use
the same token within the window.

**Token discovery defense:** tokens are 32 random bytes (256 bits),
URL-safe base64. Tried-but-not-found tokens incur server-side rate
limit per source IP.

## 8. Online rate limiting

(Honest framing — see also §9.)

Server-side rate limits exist on:

- Token discovery (random tokens being tried from any IP)
- Per-token attempt counter (§7.13)
- Account recovery initiation (one per 7 days)
- Failed answer submissions (per token)

These limits **only protect against attackers without a valid
delivery token**. Once an attacker has a valid token (e.g., they
intercepted an email), they can download the full crypto material in
one request and brute-force offline at their own pace. See §9.

## 9. Honest framing of online rate limiting and link compromise

This is a known limitation worth restating explicitly:

- **Stolen delivery link (token in attacker's hands):** the attacker
  fetches all circle data in one GET, then runs offline brute-force
  on their own hardware. Online rate limiting is ineffective. The
  cost to break is `2^(k × min_entropy) × Argon2id_cost` — the same
  as DB theft scoped to that one circle.
- **Token-discovery attack (attacker tries random tokens):** rate
  limited per-IP and globally. Token entropy (256 bits) makes
  discovery infeasible.
- **DB theft:** attacker has every circle's data. Same offline
  brute-force, scaled across all circles.

What we do to limit blast radius:

- Per-recipient minimal-scope tokens. One stolen token compromises
  one circle's data, not all of an owner's circles.
- Per-owner global rate limit on recovery initiation.
- Notifications: every delivery email is logged and visible to the
  owner if they later return; account-recovery initiations notify the
  owner immediately on both primary and secondary addresses.

What we do **not** do (and why is in §13):

- PAKE / OPAQUE-style server-mediated answer verification, which
  would prevent the stolen-link → offline-brute-force escalation.

## 10. Answer normalization

Versioned. The normalization function MUST be deterministic and
versioned. `normalize_version` is recorded per circle and is
immutable for that circle. New circles use the latest version.

### Version 1 pipeline (text type)

Default normalizer for `question_type = text`:

1. **Unicode NFKC** — canonicalize composite characters and ligatures.
2. **Locale-independent lowercase** — Unicode case-folding.
3. **Strip diacritics** — NFKD decomposition, drop characters in
   Unicode general category `Mn`, then NFC. `café` → `cafe`.
4. **Strip whitespace** — remove all Unicode whitespace including
   non-breaking space, em/en spaces, zero-width space.
5. **Strip punctuation** — remove all characters in Unicode general
   category `P*`.
6. UTF-8 byte representation is the input to Argon2id.

### Type-specific normalizers (V1)

`number`:
1. Lowercase, NFKC.
2. Map English number words to digits: "fifteen" → "15", "twenty
   one" → "21". Curated dictionary, documented and versioned.
3. Strip everything but `[0-9]`.
4. Result is the digit string.

`date`:
1. NFKC, lowercase.
2. Parse via permissive date parser (accept "May 10", "10th of May",
   "10/05", "2024-05-10", etc.).
3. Output canonical ISO date, year omitted if not provided
   (`MM-DD` or `YYYY-MM-DD`).
4. UI clarifies: "if you don't provide year, only the month and day
   matter."

`phone`:
1. Strip everything but `[0-9+]`.
2. Normalize country code prefix per E.164 if a country is specified
   in the question type metadata.

`name`:
1. Same as `text` plus: collapse internal multiple spaces to single
   (then strip — same effect).

### Out of scope for V1

- Cross-alphabet transliteration (Cyrillic ↔ Latin etc.). Owners
  must specify the alphabet in the question text.
- Fuzzy matching (Levenshtein, phonetic) — reduces entropy
  unpredictably.

### Version migration

`normalize_version` is fixed at circle creation. New versions only
apply to new circles.

## 11. Question authoring guidelines

Surfaced as inline help, soft validation warnings, and the
"type-as-recipient-would" check at creation.

### 11.1 Format hints belong in the question

Recipients have no prior knowledge of conventions. Any expectation
must be in the question text:

✓ *"What was the name of the waiter we tipped in Berlin? (write in
English, only the first name)"*

✗ *"What was the name of the waiter?"*

UI provides quick-add chips: `[in English]`, `[only first name]`,
`[YYYY format]`, `[without spaces]`, `[digits only]`.

### 11.2 Per-question type tags

Owner picks `question_type` from the type list. The selection drives
both the normalizer and the inline hint UI. For `number` type, the UI
auto-suggests "(write the number in digits or words; either works)".

### 11.3 Multiple acceptable answers

For questions with legitimate variants (e.g., "What dessert did we
order?" — "tiramisu" / "tiramisú"), the owner can opt in to multiple
acceptable answers. Each gets its own KDF and decrypts the same
share. Effective entropy drops by `log2(N_alternates)` per question;
the UI surfaces this cost in plain language.

### 11.4 "Type as recipient would" check at creation

After the owner enters question + answer:

1. UI prompts: "Type the answer the way you'd expect [recipient name]
   to type it."
2. UI normalizes both inputs, compares.
3. If they don't match, UI warns: "Your two attempts produced
   different normalized forms. Recipients are likely to fail this
   question."
4. Owner can edit the question, the answer, or accept.

### 11.5 Quality warnings

Soft warnings, not blocks:

- Question contains color, emotion, opinion words → "Your answer may
  have synonyms. Recipients often guess differently."
- Question contains 'name', 'place', 'year', 'date' but no format
  hint → suggest adding one.
- Owner uses very short questions (under 30 chars) → "Short
  questions tend to lack disambiguating context."

### 11.6 Threshold guidance

- **Express mode** default: `k=2, n=3`. For lower-stakes secrets.
- **Standard mode** default: `k=4, n=6`. Recommended for most
  secrets.
- **Vault mode** default: `k=5, n=8`. For high-value secrets;
  warning that more questions = more chance of recipient failure.

### 11.7 Live normalization preview at delivery

(Already specified in §7.8 step 6.) Recipients see "Will be checked
as: cafe" as they type, so format mistakes are caught before
submission.

## 12. Static delivery bundle on a separate origin

The recipient delivery flow (§7.8) runs on a separate origin from
the app server.

| Component | Origin | Notes |
|---|---|---|
| App server (owner UI, scheduler, API) | `app.example.com` | Standard Go server |
| Delivery bundle | `deliver.example.com` (or a CDN-hosted equivalent) | Static HTML/JS, no server-side logic |
| Delivery API (read-only fetch of envelope, canary, manifest, etc.) | served by app server | The delivery bundle calls into this from a different origin |

Trigger email contains:

- The delivery URL: `https://deliver.example.com/v1/<token>`
- The SRI hash of the bundle index file, in plaintext, as a
  verification anchor (e.g., "*If the link looks suspicious, the
  expected bundle SRI is `sha384-…`. Your browser will block any
  modified bundle.*")

The bundle:

- Is open source and reviewed; releases are tagged
- Is served with strict CSP (no inline scripts, no remote resources
  except SRI-pinned)
- Verifies its own self-hash on load (defense in depth)
- Fetches data from `app.example.com` via CORS-restricted endpoints

**Threat coverage:**

- Hot RCE on `app.example.com` cannot serve malicious JS to
  recipients — the delivery bundle loads from a separate origin not
  under the attacker's control
- Hot RCE that *also* compromises `deliver.example.com` defeats this
  defense (residual risk; documented)
- Hot RCE on `app.example.com` can still corrupt the encrypted data
  served via the API (causing decryption failure but not
  exfiltration)
- Hot RCE on `app.example.com` can swap the owner's signing-passkey
  public key. The bundle's manifest verification then accepts a
  forged manifest. Future work: publish the owner's signing public
  key to a Certificate-Transparency-style log

### Operational implications

- Two origins must be operated. CDN with origin pinning is the
  simplest setup.
- Bundle releases require coordinating with email templates that
  include the SRI hash.
- Same-origin policies require CORS configuration on the app
  server's delivery API.

## 13. Why not PAKE / OPAQUE

PAKE (Password-Authenticated Key Exchange) is a class of
cryptographic protocols where two parties establish a shared key
using a low-entropy password without ever transmitting it and without
storing anything that lets an offline attacker brute-force it. The
modern variant most relevant here is **OPAQUE** (an aPAKE; IETF
standard).

If integrated, OPAQUE would mitigate the "stolen delivery link →
offline brute force" gap (§9): the recipient's typed answer would
participate in a multi-round protocol with the server, which can
rate-limit each round without ever seeing the answer. A stolen link
would no longer collapse to a stolen-DB-equivalent for that circle.

**We deliberately defer OPAQUE / PAKE to a future version. Five
reasons, ordered by weight:**

1. **It only solves one specific threat (link theft) and not the
   bigger one (DB theft).** With full DB compromise, the attacker
   has the OPAQUE envelopes and can simulate the server side
   themselves — back to offline brute-force. PAKE is a fix for
   "attacker stole only the email link" — narrower than the DB-theft
   scenario we cannot eliminate.

2. **It composes awkwardly with Shamir k-of-n.** Standard PAKE is
   one password ↔ one secret. We have k correct answers out of n,
   where any k subset must work. There are research papers on
   threshold OPRF and PAKE-with-secret-sharing, but they are not
   standard and there is no production-grade library for them.

3. **Significant new cryptographic surface.** OPAQUE requires
   Oblivious PRF primitives, multi-round state machines, secure
   channel establishment. The Go server side and the WASM browser
   side both need correct, audited implementations.
   `@cloudflare/opaque-ts` exists but is not widely deployed; bugs
   in PAKE implementations are historically nasty.

4. **Server statefulness changes architecture.** PAKE requires
   per-attempt server-side session state. The current design is
   mostly DB-backed and stateless. PAKE adds session middleware,
   in-memory state, cleanup logic.

5. **The threat is moderate for this use case.** For a dead-man's
   switch, the trigger fires after weeks of inactivity. The link
   goes to the recipient's email. If the recipient's email is
   already compromised, the attacker likely has bigger problems than
   just our link. The window of "stolen link, recipient still alive
   and unaware" is narrow.

**When we will reconsider:**

- Evidence of real-world attacks on stolen delivery links
- A mature, audited threshold-OPRF library for Go and JS/WASM
- User demand for stronger online-attack resistance that
  outweighs the implementation cost

## 14. What the server stores in plaintext

For full transparency:

- User accounts: email, password hash (current scheme), passkey
  public keys, `prf_supported` flag, secondary notification email
  if provided
- Recipient names and email addresses
- Question text for every circle
- `question_type` per question
- `kdf_salt`, AES nonces, HKDF salts
- `manifest_json` (contains canonical recipient list and circle
  metadata)
- `manifest_signature` and the WebAuthn `clientDataJSON` /
  `authenticatorData`
- Delivery tokens and their state
- Account recovery request state

A reader of the database — even with the server source code — learns
every owner's social graph (recipients) and every question they
wrote. This is intentional: the server must email recipients and the
recipient must read questions on a public delivery page.

## 15. Open questions

- **Multi-recipient circles:** the design supports it. UX needs work
  to communicate "this question must be answerable by **all** members
  of this circle". V1 may default to one-recipient-per-circle and
  expose multi-recipient as advanced.
- **Audit log of delivery attempts visible to owner while alive:**
  useful for detecting attacks. Not yet specified in the data model.
- **Owner-side backup export:** sealed offline copy of circles
  (encrypted with a passphrase). Useful but adds attack surface.
- **External CT-style log for owner's signing public key:** would
  close the residual hot-RCE gap in §12. Out of scope for V1.
- **Migration path for existing legacy-encrypted secrets:** existing
  secrets stay on the legacy scheme (env-var master key, recommended
  intermediate fix) until the owner explicitly migrates them to a
  circle.

## 16. Implementation order

Each step is independently shippable. Steps 1 and 2 are immediate
fixes against the current implementation; steps 3–11 build the v1
scheme.

1. **Replace hardcoded master key with env-var-derived key.**
   Immediate fix to the current encryption scheme (independent of
   this design). Existing secrets continue to work.
2. **Add WebAuthn PRF support.** Store `prf_supported` flag on
   passkey rows. UI surfaces capability.
3. **Schema migrations.** Add `circles`, `circle_questions`,
   `circle_envelopes`, `circle_envelope_alternates`, `circle_canary`,
   `circle_secret_keys`, `circle_owner_wraps`, `circle_recipients`,
   `delivery_tokens`, `account_recovery_requests`.
4. **Crypto library, browser side.** Argon2id (WASM), AES-GCM and
   AES-CTR (WebCrypto), Shamir SSS, normalization pipeline (V1
   pipeline + per-type), HKDF, PRF helpers.
5. **Crypto library, server side.** Manifest signature
   verification, AAD construction, per-envelope KDF parameter
   handling.
6. **Owner password-only flow.** Create circle, add secret to
   circle, add recipient (re-typing answers each time). Exercises
   the full crypto stack without depending on PRF.
7. **Owner passkey mode.** PRF enrollment, K_root derivation, wrap
   creation, multi-passkey wrapping (§7.6).
8. **Static delivery bundle on a separate origin.** Deploy
   infrastructure (CDN, second domain, SRI workflow). Bundle code
   for §7.8.
9. **Recipient delivery flow** end-to-end with manifest
   verification, no per-question feedback, live normalization
   preview, alternates support.
10. **Owner recovery via answers** (§7.9).
11. **Account recovery** (§7.12) with 48-hour delay, dual
    notifications, and audit log.
12. **Question template library and tiered-mode UI** (§11.6).

## Appendix: notes for challengers

If you are reviewing this document adversarially, please consider:

- Is the AAD format in §5.1 sufficient to prevent every
  cross-record substitution attack you can construct? Specifically
  consider: substitutions across owners, across circles within an
  owner, across question indices within a circle, and across
  versions.
- Is the manifest verification in §7.8 step 3 sufficient to detect
  all forms of recipient substitution that a hot-RCE attacker can
  perform without also tampering with the static bundle origin?
- Are there concrete attack scenarios where the §13 deferral of
  PAKE causes harm that we have not adequately documented?
- Are the Argon2id defaults (`time=4, memory=64 MiB, threads=1`)
  defensible against current GPU/ASIC capabilities for the assumed
  answer entropy distribution?
- Is the account recovery flow (§7.12) robust against the specific
  scenario where the attacker simultaneously controls the primary
  email mailbox AND the owner is dead (no one to cancel)?
- Are there UX failure modes in the recipient delivery flow (§7.8)
  that would lead to permanent data loss in realistic conditions?

We welcome counter-examples and concrete attack scenarios; please
file them as `secret-encryption-challenger-v1-X.md` in `docs/`.
