# Secret Encryption — Design (v2)

> **Status:** design proposal, ready for adversarial review. Supersedes
> v1 (`secret-encryption-design-v1.md`, retained as a historical
> record). Incorporates fixes for issues raised in challenger reviews
> v0.1, v0.2, v1.1, and v1.2 (all retained as `*-challenger-*.md`).
> The current implementation uses a hardcoded master key (see
> `internal/crypto/crypto.go` and
> `internal/web/handlers/secrets.go:714`); this document describes the
> replacement architecture.

## Changes from v1 (summary)

For challengers comparing against v1:

**Hard-blocker fixes:**

- **One PRF ceremony per enrolled passkey at circle creation** (§7.3).
  Previous v1 incorrectly assumed one ceremony could produce wraps
  for multiple passkeys; each passkey has its own `K_root`.
- **Tombstone passkeys instead of deleting** (§7.7). Public keys
  needed for past manifest verification are retained indefinitely
  (`is_active` flag). Owner-wraps are still purged on deletion.
- **Manifest binding scope expanded** (§5.3). Now signs question
  text, type, KDF salts, envelope ciphertext hashes, alternate
  counts, and linked secret IDs. The bundle refuses to display
  question text not present in the verified manifest.
- **Password-only circles have no signed manifest** (§7.10). Recipient
  delivery shows a prominent "no integrity proof" warning. Owners are
  strongly nudged to enroll a passkey before creating circles.
- **Attempt-count POST clarified** (§7.13) as event-only signaling
  (`{"event": "attempted"}`); no answer data or derived hashes are
  sent. Documented as UX accounting, not a security boundary.

**New attack mitigations:**

- **Destructive operations require typed answers** (§7.14). Deleting
  a circle, revoking pending deliveries, or modifying recipients
  requires answering ≥k questions for that circle. This forces an
  account-takeover attacker to break the same answer crypto that
  protects confidentiality. Closes the "deceased-owner DoS" vector
  identified in challenger v1.1 #2.
- **Tombstone deletion: 30-day window** (§7.14). Circle deletion
  marks `delete_pending_at`; scheduler still fires during the
  window; recipients are notified that owner intends to delete the
  circle.
- **Inactivity scheduler ignores account-recovery events** (§7.12).
  The "last legitimate heartbeat" timestamp is updated only by
  passkey-asserted or answer-asserted activity; account recovery
  does not reset the trigger countdown.
- **K_root rotation** (§7.15). User-triggered re-derivation with a
  fresh per-user `APP_PRF_SALT`. Old `K_root` becomes useless.
  `APP_PRF_SALT` is now per-user (stored in user profile), not a
  baked-in constant.
- **Combinatorial search at delivery** (§7.8). Browser continuously
  attempts every k-subset of currently-typed answers in a Web
  Worker; success appears the moment a valid subset reconstructs.
  After success, per-question correctness is revealed (safe because
  threshold has been met). Eliminates the "type 6, hope all 4 are
  exactly right, no feedback" failure mode.
- **Express mode dropped to minimum k=3** (§11.6). `k=2` removed
  entirely. Default standard `k=4, n=6`. Visual labels show "weaker"
  for `k=3`.
- **Argon2id baseline raised to memory=128 MiB** (§5). Adaptive
  measurement at creation picks the highest params completing in
  under 1.5s on the owner's device.
- **Mail-scanner-resistant token state** (§7.13). `active → opened`
  transition requires an explicit user gesture (POST after click),
  not a GET on the link. Mail scanners hitting GET don't burn the
  window.
- **Auto-consume 5 minutes after successful decrypt** (§7.13). Plus
  optional encrypted-download for offline access. Removes reliance
  on recipient clicking "I've saved them".
- **Permissive date parsing dropped** (§10). Question-embedded
  format only.
- **Expanded AAD format** with all stable identity and version
  fields (§5.2).
- **Delivery tokens hashed at rest** (§6).
- **Honest entropy framing** (§9). `2^(k × min_entropy)` is a target
  upper bound; OSINT correlation, alternates, and easiest-k targeting
  reduce real cost. Strong question design is the load-bearing
  control.
- **OPAQUE deferral rationale corrected** (§13). DB compromise
  enables server simulation only if OPAQUE secret is in DB. With
  proper key separation it does not. Deferral remains for the more
  precise reason: cost vs marginal benefit.

## 1. Goals

1. **The server cannot read user secrets at rest.** A stolen database
   alone — or a stolen database plus the server source code — must
   not be enough to decrypt any secret. The only path to plaintext is
   the recipient (or owner during recovery) typing enough correct
   answers, forcing an attacker into an offline brute-force bounded
   by Argon2id cost and answer entropy.
2. **Recipients can decrypt without prior knowledge of the service.**
   No registration, no passkey, no prior visit. They learn about the
   system only via the inactivity-triggered email.
3. **Decryption is gated by shared knowledge.** Owner-set personal
   questions in a k-of-n threshold (Shamir Secret Sharing).
4. **The owner can re-use questions across circles.**
5. **Loss of the owner's passkey is recoverable** via the same
   answer-based flow recipients use.
6. **Account takeover cannot silently destroy pending deliveries.**
   Destructive operations require the same answer-knowledge as
   reading. Combined with tombstoned 30-day deletion, an
   account-recovery attacker cannot prevent originally-scheduled
   deliveries from firing.

### What goal #1 does **not** promise

A live RCE attacker can serve malicious JS to a legitimate owner or
recipient and exfiltrate plaintext, answers, or `K_root` during normal
use. We mitigate via the static delivery bundle on a separate origin
(§12) but cannot fully eliminate this when the owner uses the app
server's web interface to manage their data. The promise is "not at
rest", not "even against a live RCE attacker who can ship code to the
user's browser".

### Goal #6 nuance (deceased-owner protection)

For deceased owners, the relevant property is: **delivery still
fires**. We achieve this by binding destructive operations to the
same crypto knowledge that gates read access, and by ignoring
account-recovery in the inactivity countdown. We do **not** prevent
an attacker who breaks the answer crypto (full read compromise) from
also destroying — at that point they have the secret content anyway.

## 2. Non-goals

- **Time-released decryption.** Decryption happens on email arrival.
- **Post-quantum security.** Classical primitives only.
- **Protection against a recipient who already knows all answers.**
  No revocation after delivery.
- **PAKE-style server-mediated answer verification.** Considered and
  deferred for explicit reasons (§13).
- **Equivalent security in password-only mode.** Owners without a
  PRF-capable passkey run with materially-higher exposure across
  multiple dimensions (§7.10).
- **Defense against full hot RCE that also tampers with the static
  delivery bundle origin and public-key fetch.** Out of scope; would
  require external trust anchors (CT-style log).

## 3. Terminology

| Term | Meaning |
|---|---|
| **Owner** | Authenticates via passkey or password. Creates secrets, circles, questions. |
| **Recipient** | Receives secrets if owner becomes inactive. No account, no passkey, no prior visit. |
| **Secret** | Data the owner wants delivered. Plaintext exists only in the owner's browser at upload and the recipient's browser at delivery. |
| **Circle** | A set of personal questions plus an associated `K_circle`. Includes one or more recipients sharing the same expected knowledge. |
| **Envelope** | The set of CTR-encrypted Shamir shares (one per question, plus optional alternates) and the AES-GCM canary. |
| **Canary** | AES-GCM-authenticated short blob encrypted under `K_circle`. The only mechanism by which the recipient (or owner during recovery) verifies correct reconstruction. |
| **Manifest** | Owner-signed JSON describing every cryptographic and displayed parameter of the circle. The delivery bundle verifies before showing anything to the recipient. |
| **K_S** | Per-secret random key (32 bytes). Encrypts the secret payload. |
| **K_circle** | Per-circle random key (32 bytes). Wraps `K_S`; recovered by Shamir + canary. |
| **K_root** | Per-passkey root key. Derived from one PRF call per session per passkey. All owner-side wrap keys are HKDF-derived from `K_root`. |
| **APP_PRF_SALT** | Per-user 32-byte value stored in the user profile. Input to PRF. Rotatable via §7.15 to invalidate old `K_root`s. |
| **PRF** | WebAuthn `prf` extension (CTAP2 `hmac-secret`). One or two salts per assertion. |
| **Tombstoned passkey** | A passkey row with `is_active=0`. Sign-in disallowed; public key retained for past manifest verification. |
| **Destructive operation** | Any operation that reduces deliverability: delete circle, revoke pending delivery, change recipient list, lower threshold k, remove a question. Requires answer proof (§7.14). |
| **Pending-delete window** | 30-day grace period after delete-circle initiation during which the circle still delivers normally. Owner can cancel. After 30 days, actual purge. |

## 4. Threat model

### Assets

1. **Secret payloads** — primary asset.
2. **Question text** — plaintext on server (recipient must read it).
   Leakage gives OSINT context.
3. **Recipient identity** (email) — plaintext.
4. **Manifest** — owner-signed integrity-protected metadata; visible
   to anyone with DB access.
5. **Heartbeat continuity** — needed for delivery to fire on time.

### Adversary classes

| Adversary | Capability | Defense / residual risk |
|---|---|---|
| **DB thief** (cold compromise) | Reads all stored data offline; can simulate server | Offline brute-force on answers. Cost is *targeted* at `2^(k × min_entropy) × Argon2id_cost` but reduced in practice by easiest-k targeting, alternates, and OSINT correlation (§9). With recommended params hard but not impossible for low-entropy answers. |
| **Email/link thief** | Has a valid delivery token | Online rate limit slows token discovery; once link is held, attacker downloads the encrypted bundle and brute-forces offline (§9). |
| **Authenticated session thief** | Owner's session cookie | Cannot trigger PRF. Cannot read circle data without typing answers. Can initiate account recovery (subject to §7.12 protections). |
| **Account-recovery attacker** (controls primary email + owner is deceased) | Can complete recovery and re-enroll a passkey after 48h delay | **Cannot read** secrets without answers. **Cannot silently destroy** pending deliveries (§7.14: destructive ops require answers; tombstone 30-day delete). **Cannot extend inactivity countdown** (§7.12: scheduler ignores recovery). |
| **Malicious server JS (RCE on app server)** | Ships arbitrary code via app origin | Owner sessions are exposed (can exfiltrate `K_root`, plaintext, answers). Recipient delivery bundle runs on **separate origin** with SRI-pinned hash in trigger emails (§12); RCE on app server cannot serve modified bundle. **Caveat**: the bundle fetches the manifest signing public key from the app server — full RCE that swaps the public key defeats manifest verification. Recipient-facing warning required (§7.8 step 3). |
| **Hot RCE with origin tampering** | Full pipeline modification (app + bundle origins + public-key fetch) | No defense. Documented residual risk. Real fix would be external CT-style log for owner public keys. |
| **Network MITM (post-TLS)** | Modifies in-flight traffic | Can DoS heartbeats / corrupt envelope uploads. Cannot recover plaintext. |
| **Compelled disclosure** | Subpoena | Server holds no decryption keys. Same as DB theft. |
| **Malicious recipient** | Has envelope, knows some answers | Decrypts their own delivery (intended). Cannot share before trigger. |

### Out of scope

- Owner-device compromise (passkey + browser RCE)
- Recipient-mailbox compromise + recipient knowledge
- Drand failures (we don't use drand)
- Quantum adversaries

## 5. Cryptographic primitives

| Use | Primitive | Parameters |
|---|---|---|
| Symmetric encryption (most uses) | AES-256-GCM | 96-bit nonce (random), 128-bit tag, AAD always populated (§5.2) |
| Share encryption | AES-256-CTR | 128-bit nonce (random); integrity provided by manifest envelope-hash binding (§5.3) |
| Key derivation from low-entropy answers | Argon2id | Default: `time=4, memory=128 MiB, threads=1`. Adaptive: bundle benchmarks at creation, picks highest params completing in <1.5s. Per-envelope. Mobile floor: `time=3, memory=64 MiB, threads=1` only when explicitly accepted. |
| Threshold sharing | Shamir Secret Sharing | byte-wise GF(2^8); 32-byte secret yields N 32-byte shares (Hashicorp Vault `shamir.go` convention) |
| Owner-side root key derivation | WebAuthn `prf` | salt = `APP_PRF_SALT[owner_id]` (per-user, 32 bytes, in user profile). One assertion per session per passkey. Output is `K_root`. |
| Wrap-key derivation from K_root | HKDF-SHA256 | per-wrap salt + info string (§5.2) |
| Manifest signing | WebAuthn assertion | ECDSA over `SHA256(canonicalized manifest_json)` |
| Random number generation | `crypto/rand` (server) and `crypto.getRandomValues` (browser) | all keys, salts, nonces |
| Token storage | SHA-256 | tokens hashed at rest (§6) |

### 5.1 Adaptive Argon2id selection

At circle creation the bundle:

1. Runs three Argon2id benchmarks:
   - "tier-low": `time=3, memory=64 MiB, threads=1`
   - "tier-mid" (recommended baseline): `time=4, memory=128 MiB, threads=1`
   - "tier-high": `time=6, memory=256 MiB, threads=2`
2. Picks the highest tier that completes in <1.5 seconds on the
   owner's device.
3. Stores chosen params in the circle row; embeds in the manifest.
4. Recipients use whatever was chosen; bundle warns at delivery if
   their device is too slow ("this may take ~N seconds per attempt").

The owner can manually override (e.g., raise to `tier-high` even on
slow devices, accepting longer delivery wait) with explicit
confirmation.

### 5.2 AAD format

Every AES-GCM call uses associated data with this layout (UTF-8
bytes):

```
"v2|" + role + "|" + sorted_kv_pairs
```

`role` is one of: `secret_payload`, `wrapped_K_S`, `canary`,
`owner_wrap`, `manifest_sig_envelope`. `sorted_kv_pairs` is `key=value`
joined by `|`, alphabetically sorted by key.

**Required fields per role:**

```
secret_payload:    owner_id, secret_id, version=v2
wrapped_K_S:       owner_id, circle_id, secret_id, version=v2
canary:            owner_id, circle_id, threshold_k, normalize_version,
                   kdf_params_hash, recipients_hash, question_set_hash,
                   version=v2
owner_wrap:        owner_id, circle_id, passkey_id, wrap_kind, version=v2
```

Where:
- `kdf_params_hash = SHA256("time=T|memory_kib=M|threads=R")`
- `recipients_hash = SHA256(canonicalized email list)`
- `question_set_hash = SHA256(canonicalized question array — see §5.3)`

Any cross-record substitution (different owner, different circle,
different version, different question set) breaks AEAD verification.

### 5.3 Manifest scope

The manifest is canonicalized JSON (RFC 8785) and is signed via
WebAuthn assertion.

```json
{
  "version": "v2",
  "circle_id": "uuid",
  "owner_id": "uuid",
  "created_at": "ISO 8601",
  "threshold_k": 4,
  "normalize_version": 1,
  "kdf_params": {"time": 4, "memory_kib": 131072, "threads": 1},
  "questions": [
    {
      "index": 1,
      "text": "<verbatim displayed text including format hint>",
      "type": "text|number|date|phone|name",
      "kdf_salt": "base64",
      "envelope_hash": "sha256-base64",
      "alternates": [
        {"alternate_index": 0, "kdf_salt": "...", "envelope_hash": "..."}
      ]
    }
  ],
  "recipient_emails_sorted": ["lowercase@example"],
  "canary_nonce": "base64",
  "linked_secret_ids": ["sorted", "uuids"]
}
```

`envelope_hash` is `SHA256(AES-CTR ciphertext bytes for that share)`.
This puts the CTR shares (which lack their own AAD) under integrity
protection: any bit-flip in the envelope changes the hash, breaks the
manifest signature, fails delivery verification.

`linked_secret_ids` is the list of secrets currently encrypted under
this circle's `K_circle`. Adding new secrets to an existing circle
requires re-signing the manifest (§7.4).

The bundle MUST refuse to display question text not present in the
verified manifest. The server cannot inject UI prompts that look like
they come from the owner.

### 5.4 HKDF info-string format

```
K_wrap = HKDF-SHA256(
  ikm = K_root,
  salt = 32 random bytes (per-wrap, stored alongside ciphertext),
  info = "v2|wrap|" + circle_id + "|" + wrap_kind,
  L = 32 bytes
)
```

`wrap_kind` is `K_circle` or `answer:N`.

## 6. Data model

Logical schema. SQLite types in parentheses.

### `users`

| Column | Type | Notes |
|---|---|---|
| `id` | TEXT (uuid) | PK |
| `email` | TEXT | unique |
| `password_hash` | TEXT | existing scheme |
| `app_prf_salt` | BLOB (32) | per-user PRF salt; rotatable (§7.15) |
| `secondary_email` | TEXT NULL | for recovery dual-notification (§7.12) |
| `last_legit_activity_at` | INTEGER | unix ms; updated by passkey- or answer-asserted operations only (§7.12) |

### `passkeys`

| Column | Type | Notes |
|---|---|---|
| `id` | TEXT (uuid) | PK |
| `owner_id` | TEXT | FK |
| `credential_id` | BLOB | WebAuthn credential ID |
| `public_key` | BLOB | retained even after `is_active=0` for past manifest verification |
| `prf_supported` | INTEGER (bool) | from registration response |
| `is_active` | INTEGER (bool) | 0 = tombstoned, 1 = usable for sign-in |
| `created_at` | INTEGER | |
| `tombstoned_at` | INTEGER NULL | when `is_active` flipped to 0 |

### `secrets`

| Column | Type | Notes |
|---|---|---|
| `id` | TEXT (uuid) | PK |
| `owner_id` | TEXT | FK |
| `encrypted_payload` | BLOB | `AES-GCM(plaintext, K_S, nonce, AAD)` |
| `nonce` | BLOB (12) | |
| `created_at` | INTEGER | |

### `circles`

| Column | Type | Notes |
|---|---|---|
| `id` | TEXT (uuid) | PK |
| `owner_id` | TEXT | FK |
| `name` | TEXT | display only |
| `threshold_k` | INTEGER | ≥3 enforced; ≥4 recommended |
| `normalize_version` | INTEGER | §10 |
| `kdf_time` | INTEGER | |
| `kdf_memory_kib` | INTEGER | |
| `kdf_threads` | INTEGER | |
| `manifest_json` | TEXT | canonicalized; covers everything in §5.3 |
| `manifest_signature` | BLOB | ECDSA over SHA256(manifest_json) |
| `signing_passkey_id` | TEXT | FK; passkey may be tombstoned (still verifiable) |
| `manifest_sig_clientdata` | BLOB | WebAuthn `clientDataJSON` |
| `manifest_sig_authdata` | BLOB | WebAuthn `authenticatorData` |
| `is_signed` | INTEGER (bool) | 0 for password-only-created circles (§7.10) |
| `delete_pending_at` | INTEGER NULL | start of 30-day window (§7.14) |
| `created_at` | INTEGER | |

### `circle_questions`

| Column | Type | Notes |
|---|---|---|
| `circle_id` | TEXT | FK |
| `question_index` | INTEGER | 1..n; Shamir x-coordinate |
| `question_text` | TEXT | covered by manifest |
| `question_type` | TEXT | `text` / `number` / `date` / `phone` / `name` |
| `kdf_salt` | BLOB (16) | |
| `accepts_alternates` | INTEGER (bool) | |
| PK = (circle_id, question_index) | | |

### `circle_envelopes`

| Column | Type | Notes |
|---|---|---|
| `circle_id` | TEXT | FK |
| `question_index` | INTEGER | |
| `nonce` | BLOB (16) | AES-CTR nonce |
| `encrypted_share` | BLOB | `AES-CTR(shamir_share, KDF(normalize(answer), kdf_salt, kdf_params))` |
| PK = (circle_id, question_index) | | |

Integrity is provided by the `envelope_hash` field in the signed
manifest (§5.3).

### `circle_envelope_alternates`

| Column | Type | Notes |
|---|---|---|
| `circle_id` | TEXT | FK |
| `question_index` | INTEGER | |
| `alternate_index` | INTEGER | |
| `nonce` | BLOB (16) | |
| `encrypted_share` | BLOB | same plaintext share, different KDF input |
| PK = (circle_id, question_index, alternate_index) | | |

### `circle_canary`

| Column | Type | Notes |
|---|---|---|
| `circle_id` | TEXT | PK |
| `nonce` | BLOB (12) | |
| `ciphertext` | BLOB | `AES-GCM("CANARY-V2" || circle_id, K_circle, nonce, AAD)` |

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
| `passkey_id` | TEXT | FK; cascades on actual passkey deletion (not tombstone) |
| `wrap_kind` | TEXT | `K_circle` or `answer:N` |
| `hkdf_salt` | BLOB (32) | |
| `nonce` | BLOB (12) | |
| `ciphertext` | BLOB | `AES-GCM(value, K_wrap, nonce, AAD)` |

### `recipients`, `circle_recipients`

(Existing schema; `recipients.email` lowercased and trimmed; canonical
input to `recipients_hash`.)

### `delivery_tokens`

| Column | Type | Notes |
|---|---|---|
| `token_hash` | BLOB (32) | PK; `SHA256(raw_token)` |
| `circle_id` | TEXT | FK |
| `recipient_id` | TEXT | FK |
| `state` | TEXT | `active` / `opened` / `consumed` / `expired` / `revoked` |
| `created_at` | INTEGER | |
| `expires_at` | INTEGER | |
| `attempts` | INTEGER | |
| `last_attempt_at` | INTEGER | |
| `consumed_at` | INTEGER NULL | |
| `opened_at` | INTEGER NULL | set only on explicit user gesture (§7.13) |

Raw token is in URL only; never stored.

### `account_recovery_requests`

| Column | Type | Notes |
|---|---|---|
| `id` | TEXT (uuid) | PK |
| `owner_id` | TEXT | FK |
| `state` | TEXT | `pending` / `cancelled` / `effective` |
| `created_at` | INTEGER | |
| `effective_at` | INTEGER | `created_at + 48h` |
| `cancel_token_hash` | BLOB (32) | |
| `confirm_token_hash` | BLOB (32) | |

### `circle_audit`

Append-only log of significant events per circle. Visible to owner.

| Column | Type | Notes |
|---|---|---|
| `id` | TEXT (uuid) | PK |
| `circle_id` | TEXT | FK |
| `event_type` | TEXT | `created` / `secret_added` / `recipient_added` / `delivery_initiated` / `delete_pending_started` / `delete_pending_cancelled` / `purged` / `manifest_resigned` / ... |
| `actor_proof` | TEXT | `passkey:<id>` / `answers:<count>` / `recovery:<request_id>` |
| `at` | INTEGER | |
| `details_json` | TEXT | event-specific |

## 7. Flows

### 7.1 Passkey enrollment with PRF, derive K_root

Enrollment requests include the PRF extension:

```
publicKey: { ..., extensions: { prf: { eval: { first: APP_PRF_SALT } } } }
```

`APP_PRF_SALT` is fetched from the user's profile after authentication.
For a brand-new user it is generated server-side (32 random bytes) on
first registration.

If `clientExtensionResults.prf.enabled` is `false`, the passkey works
for sign-in but not for owner-side encryption. The user's effective
mode is "password-only" for any circle they create with no
PRF-capable passkey enrolled (§7.10).

When the owner needs to perform an owner-side cryptographic
operation, the browser performs **one** WebAuthn assertion per
session per passkey with `prf: { eval: { first: APP_PRF_SALT } }`.
Output is `K_root[passkey_id]`, held in browser memory (cleared on
tab close, navigation away, or explicit lock action).

### 7.2 Creating a secret

1. Owner enters secret plaintext `P`.
2. Browser generates `K_S = random(32)`.
3. Browser computes `C_S = AES-GCM(P, K_S, random_nonce, AAD)`.
4. Browser uploads `C_S` and nonce. Server stores in `secrets`.
5. Flow continues into §7.3 (new circle) or §7.4 (existing); `K_S`
   held in browser memory until association completes.

### 7.3 Creating a new circle

**Pre-check:** if owner has zero PRF-capable passkeys, UI shows a
strong nudge:

> *"You're about to create a circle without any passkey-protected
> integrity. Recipients will see a warning at delivery time that
> your message has no cryptographic proof of authenticity. We
> strongly recommend enrolling a passkey before continuing —
> [Enroll a passkey] [Continue without one]."*

If the user continues, the circle is created in unsigned mode
(§7.10).

If the user has at least one PRF-capable passkey:

1. Owner adds questions (UI: type tag per question, format-hint
   chips, optional alternates).
2. Owner enters answer(s); UI normalizes (§10) and shows preview.
3. UI runs "type as recipient would" check (§11.4).
4. Browser generates per-question `salt_i = random(16)`.
5. Browser runs adaptive Argon2id benchmark (§5.1), picks
   `kdf_params`.
6. Browser derives `H_i = Argon2id(A_i', salt_i, kdf_params)` for
   each answer (and each alternate).
7. Browser generates `K_circle = random(32)`.
8. Browser performs Shamir(k, n) → shares `S_1..S_n`.
9. Browser computes envelope: `E_i = AES-CTR(S_i, H_i, random_nonce)`.
   For alternates: same `S_i`, different `H_i`.
10. Browser computes `envelope_hash_i = SHA256(E_i || nonce_i)` for
    each share + each alternate.
11. Browser computes canary: `V = AES-GCM("CANARY-V2" || circle_id,
    K_circle, random_nonce, AAD)`.
12. Browser builds canonicalized `manifest_json` per §5.3 covering
    every parameter, hashed envelopes, alternates, recipients, and
    linked secret IDs.
13. Browser performs a WebAuthn assertion with `challenge =
    SHA256(manifest_json)` using the owner's preferred passkey.
    Saves `manifest_signature`, `clientDataJSON`,
    `authenticatorData`, `signing_passkey_id`.
14. Browser performs **one PRF assertion per enrolled passkey**
    sequentially. UI: "We'll prompt for each of your registered
    passkeys so backup credentials stay synchronized. You can skip
    backup wraps and add them later via the Add Passkey flow."
    For each passkey:
    a. PRF → `K_root[passkey_id]`
    b. Derive `K_wrap` via HKDF
    c. `W = AES-GCM(K_circle, K_wrap, random_nonce, AAD)`
    d. Optionally wrap selected `answer:N` values for re-use
15. Browser uploads everything atomically. Server inserts rows.
16. Browser zeroes all sensitive material.
17. Server appends `created` event to `circle_audit`.

### 7.4 Adding a secret to an existing circle (signed mode)

1. Owner enters secret per §7.2 → `K_S` in memory.
2. Owner picks circle from list.
3. Browser fetches `K_circle` owner-wrap for the active passkey.
4. If `K_root` not yet in session: PRF assertion → `K_root`.
5. Browser derives `K_wrap` via HKDF, decrypts wrap → `K_circle`.
6. Browser computes `W = AES-GCM(K_S, K_circle, nonce, AAD)`.
7. **Browser must re-sign the manifest** because
   `linked_secret_ids` changes:
   a. Build new manifest with updated `linked_secret_ids`
   b. WebAuthn assertion over new manifest hash
   c. Replace stored manifest fields
8. Upload the wrap and the new manifest atomically.
9. Browser zeroes `K_S`, `K_circle`.
10. Server appends `secret_added` and `manifest_resigned` events.

The need to re-sign on every secret addition is a UX cost (one
passkey ceremony per add). UX mitigation: when the owner is creating
multiple secrets in one session, batch them — collect all secrets,
then one re-sign at the end. Document explicitly.

### 7.5 Adding a recipient to a new circle that re-uses some questions

Same as v1 §7.5, with §7.3 step 14 (per-passkey PRF) applied. If
`answer:N` wraps were not stored, fallback prompts owner to type
those answers.

### 7.6 Adding a new passkey

1. Owner registers new passkey `P_new`.
2. Server requires next request authenticated by existing passkey
   `P_old`.
3. Owner triggers "wrap existing data for `P_new`":
   a. PRF on `P_old` → `K_root_old`
   b. PRF on `P_new` → `K_root_new`
   c. For each `circle_owner_wraps` row with `passkey_id = P_old`:
      decrypt with `K_root_old`-derived `K_wrap`, re-encrypt with
      fresh HKDF salt under `K_root_new`-derived `K_wrap`, insert
      new row with `passkey_id = P_new`.
4. Server appends per-circle audit event.

If owner wants to add `P_new` but lost `P_old`, they fall through to
§7.9 (recovery via answers) per circle, then add wraps for `P_new`.

### 7.7 Removing (tombstoning) a passkey

1. Owner triggers "remove passkey X".
2. UI refuses if X is the only PRF-capable active passkey AND there
   exist signed circles whose manifests are signed by X (would
   leave nothing to verify against if also deleted later) — actually
   no, since we tombstone, this is fine. UI refuses only if X is
   the only PRF-capable active passkey AND there exist
   `circle_owner_wraps` referencing X (would orphan the wraps).
3. Otherwise: `is_active = 0`, `tombstoned_at = now`.
4. Server **does not** delete the passkey row (public key retained
   for past manifest verification).
5. Server **does** delete `circle_owner_wraps` for `passkey_id = X`
   (no longer useful; cannot be unwrapped).
6. UI shows tombstoned passkeys in a separate list; owner can
   permanently delete a tombstoned passkey only when no signed
   circle references it (i.e., all such circles deleted or
   re-signed by another passkey).

### 7.8 Delivery to a recipient

Runs entirely on the **separate static origin** (§12). Trigger email
contains the URL `https://deliver.example/v1/<token>` and the SRI
hash of the expected bundle.

1. Recipient opens URL. Static landing page loads from CDN
   (browser verifies SRI). Page shows owner-composed introduction
   and a single "Begin" button. **No state transition yet** — mail
   scanners and link previews see only this static page.
2. Recipient clicks "Begin" → bundle issues `POST
   /v1/begin/<token>` to app server. Server transitions
   `active → opened`, sets `opened_at = now`, sets
   `expires_at = min(expires_at, now + 24h)`.
3. Bundle calls app API for:
   a. Circle metadata, envelope, canary, alternates, secret keys,
      encrypted payloads
   b. Owner manifest, manifest signature, signing_passkey_id
   c. Public key of `signing_passkey_id` (from `passkeys` table —
      may be tombstoned, still served)
4. **Manifest verification:**
   a. Re-canonicalize the fetched manifest, hash, verify ECDSA
      signature against the fetched public key
   b. Verify `circle_id` matches what the bundle is loading
   c. Verify `recipient_emails_sorted` contains an entry equal to
      the recipient's address (which the bundle asks them to
      confirm by typing in step 6, OR is supplied via the URL
      token's server-side mapping)
   d. Verify `recipients_hash` matches the canary AAD
   e. Verify each `envelope_hash` matches `SHA256` of the
      corresponding fetched ciphertext
   f. Verify `kdf_params` are within accepted ranges
   g. Verify each `question.text` will be displayed verbatim — the
      bundle MUST reject any later attempt to display
      not-in-manifest text
5. **If verification fails**, bundle shows: *"Delivery integrity
   check failed. This may indicate the message was tampered with or
   that the sender did not protect their account with a passkey.
   Do not enter any answers."* No questions are displayed.
6. **If verification succeeds**, bundle shows owner-composed intro
   + the questions (verbatim from manifest) + answer fields.
7. Bundle runs **continuous combinatorial search in a Web Worker**:
   a. As recipient types into a field, bundle computes
      `H_i = Argon2id(normalize(answer), kdf_salt, kdf_params)`.
      Caches the result keyed by `(question_index, raw_answer)` so
      re-typing doesn't recompute.
   b. After at least k answers are typed, for every k-subset of
      typed answers, attempt: decrypt corresponding shares + any
      alternates → Shamir reconstruct → verify canary.
   c. The moment any subset succeeds, transition to "decrypted"
      state.
   d. If recipient typed > k answers and reconstruction succeeds,
      additionally test each remaining typed answer against the
      reconstructed Shamir polynomial → know which were correct.
   e. After every full attempt cycle without success, send `POST
      /v1/attempt/<token>` with body `{"event": "attempted"}` (no
      answer data) for server-side rate limit accounting.
8. **On success**:
   a. Display per-question feedback: ✓ for those that were correct,
      ✗ for those that were not (now safe to leak — threshold met).
   b. Decrypt `wrapped_K_S` rows → `K_S` per secret → decrypt
      `encrypted_payload` → plaintext.
   c. Display plaintexts.
   d. Show options: "Save these securely now" timer (auto-consumes
      in 5 minutes) plus "Download as encrypted file" (recipient
      picks a passphrase; bundle creates an Argon2id-protected
      archive and triggers download).
   e. After 5 min OR on encrypted-download completion OR on
      explicit "I'm done", bundle issues `POST /v1/consume/<token>`;
      server transitions `opened → consumed`.
9. **On unsuccessful attempt cycle**: bundle shows "Not enough
   correct answers yet — review and try again. Tip: the smart
   normalizer will show you what each typed answer is being
   checked as." No per-question oracle (until success). The
   continuous search continues as recipient edits answers.
10. Bundle never sends raw answers, normalized answers, derived
    hashes, `K_circle`, `K_S`, or plaintext to any server.

### 7.9 Owner recovery after passkey loss (via answers)

Same as v1 §7.9 with combinatorial search from §7.8 step 7. Adds new
per-passkey wraps via §7.6 path. Old wraps not auto-deleted; owner
must explicitly clean up after verifying access.

### 7.10 Password-only mode

An owner who has not enrolled a PRF-capable passkey operates in this
mode.

**Cumulative security degradation (worse than v1's framing):**

1. **Every operation requires typing answers into the app server's
   web interface.** A compromised app origin (malicious-server-JS
   adversary) can exfiltrate them on every entry. In passkey mode,
   the owner's normal operations involve no answer typing.
2. **Circles created in this mode have no signed manifest.** Recipient
   delivery shows a prominent warning. The recipient cannot
   cryptographically distinguish a legitimate password-only circle
   from a fully attacker-fabricated one served by a compromised app
   server.
3. **Destructive operations cannot be answer-gated against an
   account-takeover attacker** — well, they still can be (the
   answers are still required), but the attacker can also mount the
   same answer attack the legitimate owner does, since they're
   typing into the same compromised UI.

**UI requirements:**

- Persistent banner: "Your account has no passkey. Recipients of
  your messages will see them as unverified, and your operations
  expose more data to potential server compromise. [Enroll a
  passkey]"
- Pre-circle-creation warning (§7.3 pre-check)
- Each answer-typing prompt notes the exposure

**What changes in flows:**

- §7.3: steps 13 (manifest signing) and 14 (per-passkey PRF)
  skipped. No `circle_owner_wraps`. `is_signed = 0`.
- §7.4: cannot fetch wrap → UI prompts owner to type ≥ k answers.
  Same combinatorial reconstruction as §7.8.
- §7.5: must re-type all re-used answers.
- §7.6: enrolling a first passkey is the upgrade flow — walks
  every existing circle, prompts ≥ k answers per circle, signs
  manifest with new passkey, creates wraps. Circle moves to
  signed mode.
- §7.7 N/A.
- §7.9 N/A.

### 7.11 Memory verification

Not periodic. Canary verification in §7.9 / §7.14 destructive ops
serves as memory verification when the owner is already typing
answers for another reason.

### 7.12 Account recovery

Required for passkey re-enrollment after total credential loss.
Hardened against account-takeover-DoS:

**Initiation:**

1. Owner visits "I lost my passkey" link, enters email.
2. Server creates `account_recovery_requests` with `effective_at =
   now + 48h`, generates raw `cancel_token` and `confirm_token`,
   stores SHA-256 hashes.
3. Server emails primary address with both tokens (cancel link
   first).
4. Server emails secondary address (if set) with cancel link only.
5. Server emails an alert to primary: "If you did not request this,
   click cancel."

**During 48-hour window:**

- Either email + raw cancel_token can mark request `cancelled`.
- No further requests accepted for 7 days unless prior is
  explicitly cancelled.

**After 48 hours:**

1. Owner clicks confirm link → enrolls new passkey.
2. Server marks request `effective`.
3. Existing passkeys remain valid (separate user action to delete).
4. **The new passkey does NOT automatically receive copies of any
   existing `circle_owner_wraps`.** Owner must run §7.9 per circle
   (which requires answers).
5. **Account recovery does NOT update `last_legit_activity_at`.**
   The inactivity scheduler continues counting from the last
   passkey- or answer-asserted activity. Recovery alone does not
   extend the deadline.

**Anti-DoS protections (closes deceased-owner scenario):**

- Recovery cannot perform destructive operations on circles. Those
  require `§7.14` answer proofs separately.
- Tombstone deletion (§7.14): even if an attacker eventually breaks
  answers, the 30-day window allows scheduled delivery to fire
  first.
- All recipients of the recovering owner's circles receive an
  out-of-band notification email when recovery completes:
  *"[Owner name]'s account was recovered. If you receive a delivery
  email from this address that does not match what they told you to
  expect, treat it with caution."* (Optional opt-in by owner at
  circle creation, since some owners may consider this a
  privacy concern.)

**Audit log:** every initiation, cancellation, effective recovery
recorded in append-only `account_recovery_requests` table visible to
the owner on their account page.

### 7.13 Delivery token state machine

States and transitions:

| State | Entry | Allowed transitions |
|---|---|---|
| `active` | Token created | → `opened` (POST `/v1/begin/<token>` only); → `expired`; → `revoked` |
| `opened` | Explicit user gesture | `expires_at = min(expires_at, now + 24h)`. → `consumed` (auto after 5 min post-decrypt OR explicit done OR encrypted-download); → `expired`; → `revoked` |
| `consumed` | Auto-consume or explicit | terminal |
| `expired` | Time elapsed | terminal |
| `revoked` | Owner action | terminal |

**GET requests (link previews, mail scanners) load the static
landing page only.** No state transition occurs until POST.

**Attempt counter:** every failed reconstruction cycle increments
`attempts` via `POST /v1/attempt/<token>` with body
`{"event": "attempted"}`. **No answer data is sent.** Server
rate-limits per token and per source IP. Malicious clients can skip
this POST; the design relies on it for UX accounting and
rate-limiting honest clients, not as a security boundary.

**Refresh behavior:** during the 24-hour `opened` window, the
recipient can refresh, return later, etc. Multiple devices can use
the same token within the window.

**Token storage:** server stores `SHA256(token)`. Raw token only in
the URL. Recipient's browser sends the raw token in URLs and POST
bodies; server hashes and looks up.

**Token discovery defense:** tokens are 32 random bytes (256 bits);
server-side rate limit per source IP for not-found lookups.

### 7.14 Destructive operations (NEW)

Operations that reduce deliverability of an existing circle:

- Delete circle entirely
- Revoke pending deliveries (delete envelopes and tokens)
- Remove a recipient from a circle
- Lower `threshold_k`
- Remove a question

**All of these require answer-proof.**

**Flow:**

1. Owner clicks destructive action.
2. UI shows: *"To prove you are the owner of this circle, please
   answer the following questions."* Same UI as §7.8 / §7.9.
3. Owner types answers. Browser runs combinatorial search (§7.8
   step 7).
4. On success (canary verified), the destructive action is
   authorized.
5. **Tombstone deletion**: instead of immediate purge, the circle
   row is updated with `delete_pending_at = now`. The scheduler
   continues to fire for this circle for 30 days. Owner can cancel
   delete during the window via passkey (or repeat answer proof).
6. After 30 days, server-side cron purges `circle_envelopes`,
   `circle_canary`, `circle_secret_keys`, `circle_owner_wraps`,
   `circle_recipients`, `delivery_tokens` for the circle.
7. Server appends `delete_pending_started` event with
   `actor_proof = answers:<count>` to `circle_audit`.
8. **Recipients receive notification** at `delete_pending_started`:
   *"The sender has initiated deletion of a message they prepared
   for you. If you were expecting this, no action needed. If this
   is unexpected, contact them via another channel."* This makes
   silent destruction visible.

**Why this closes the deceased-owner DoS:**

An attacker who completes account recovery (§7.12) cannot trigger
delete without answering ≥k questions for that circle. To answer,
they must brute-force the same low-entropy answers that protect
read access — by the time they succeed, they've also recovered the
secret content (read compromise = destroy capability is acceptable
because the worst has already happened). Meanwhile, the inactivity
scheduler does not pause during recovery (§7.12), so legitimate
delivery fires on the original schedule even if the attacker is
attempting destruction in parallel. The 30-day pending window
provides further insurance against partial successes.

### 7.15 K_root rotation (NEW)

User-triggered. Useful when the owner suspects browser compromise,
malicious extension, lost device, etc.

1. Owner triggers "rotate keys".
2. UI confirms: *"This will require unwrapping and re-wrapping all
   your circle keys. You'll need to authenticate with each of your
   passkeys in turn. The operation may take a few seconds per
   circle."*
3. For each active passkey:
   a. Browser performs PRF assertion with **old** `APP_PRF_SALT`
      → `K_root_old`
   b. Server generates new `APP_PRF_SALT_new = random(32)` (browser
      can also propose; server is the source of truth)
   c. Browser performs PRF assertion with **new** `APP_PRF_SALT_new`
      → `K_root_new`
   d. For each `circle_owner_wraps` for this passkey:
      decrypt under `K_root_old`-derived `K_wrap`, re-encrypt under
      `K_root_new`-derived `K_wrap` with fresh HKDF salt
4. Atomically: server updates `users.app_prf_salt = new`, replaces
   all wraps.
5. Old `K_root` is now useless (no wrap decrypts under it).
6. Server appends `key_rotated` event to user audit log.

Note: password-derived material (manifest signatures, secret
payloads, etc.) does not change — they're not wrapped under
`K_root`. Only owner-side convenience wraps are re-keyed.

## 8. Online rate limiting

(See also §9 for honest framing.)

Server-side rate limits exist on:

- Token discovery (random tokens being tried from any IP)
- Per-token attempt counter (§7.13) — accepts UX-accounting events
- Account recovery initiation (one per 7 days)
- Failed answer submissions (per token, per source IP)
- Destructive-operation answer attempts (per circle, per owner)

These limits **only protect against attackers without a valid
delivery token**. Once a valid token is in attacker's hands, the
download-and-brute-force-offline attack is unblocked.

## 9. Honest framing of online rate limiting and entropy targets

This is a known limitation worth restating explicitly:

- **Stolen delivery link (token in attacker's hands):** attacker
  fetches all circle data in one POST and brute-forces offline.
  Online rate limiting is ineffective. Effective cost is the same
  as DB theft scoped to one circle.
- **Token-discovery attack:** rate limited per-IP and globally;
  256-bit token entropy makes discovery infeasible.
- **DB theft:** attacker has every circle's data; same offline
  brute-force, scaled across all circles.

### Entropy framing (corrected from v1)

The often-cited cost `2^(k × min_entropy) × Argon2id_cost` is a
**target upper bound**, not an expected guarantee. Real attacker
cost is reduced by:

- **Easiest-k targeting**: attacker picks the lowest-entropy k of n
  questions, not arbitrary k.
- **Alternates**: each opt-in alternate per question reduces effective
  entropy of that question by `log2(n_alternates)`.
- **OSINT correlation**: questions about the same trip, person, or
  event are not independent. Correlated answers can be brute-forced
  jointly more cheaply than independently.
- **Public personal data**: social media, leaked breach data, public
  records all narrow the answer space.

Strong question design (specifically: high-entropy, OSINT-resistant
answers with clear unique formatting) is the load-bearing security
control. The KDF and threshold raise the floor; question quality
sets the ceiling.

What we do to limit blast radius:

- Per-recipient minimal-scope tokens (one stolen link compromises
  one circle, not all).
- Per-owner global rate limit on recovery initiation.
- Notifications of delivery and recovery events.
- Tombstone deletion (§7.14): destruction is reversible for 30
  days; delivery still fires.

## 10. Answer normalization

Versioned per circle. `normalize_version` is recorded in the
manifest; immutable for that circle.

### Version 1 pipeline (text type)

1. Unicode NFKC.
2. Locale-independent lowercase (Unicode case-folding).
3. Strip diacritics: NFKD → drop `Mn` category → NFC.
4. Strip whitespace (all Unicode whitespace).
5. Strip punctuation (Unicode `P*` categories).
6. UTF-8 bytes → Argon2id input.

### Type-specific normalizers (V1)

`number`:
1. NFKC, lowercase.
2. Map English number words to digits via curated dictionary
   (versioned).
3. Strip everything but `[0-9]`.

`date`:
- **Permissive parsing dropped (was in v1, removed in v2).** The
  `date` type now requires the owner to embed an explicit format in
  the question text (e.g., "DD-MM-YYYY"). Normalizer behaves like
  `text`. The type tag is purely a UI hint to remind the owner to
  include the format.

`phone`:
1. Strip everything but `[0-9+]`.
2. Optional E.164 normalization if country specified.

`name`:
- Same as `text`.

### Out of scope

- Cross-alphabet transliteration
- Fuzzy matching

## 11. Question authoring guidelines

### 11.1 Format hints belong in the question

Surface in UI as inline help and quick-add chips: `[in English]`,
`[only first name]`, `[YYYY format]`, `[without spaces]`,
`[digits only]`, `[DD-MM-YYYY]`.

### 11.2 Per-question type tags

Drives normalizer (§10) and inline hint UI.

### 11.3 Multiple acceptable answers

Opt-in. Each alternate gets its own KDF and decrypts the same share.
UI surfaces the entropy cost: *"Each alternate makes this question
~1 bit easier to guess. Use sparingly."*

### 11.4 "Type as recipient would" check

After answer entry, UI prompts owner to retype the way they expect
the recipient to type it. If normalized forms differ → warn.

### 11.5 Quality warnings

- Color/emotion/opinion words → synonym warning.
- 'name'/'place'/'year'/'date' without format hint → suggest one.
- Very short questions (<30 chars) → "may lack disambiguating
  context".

### 11.6 Threshold guidance (revised in v2)

| Mode | Default | Visual label | Notes |
|---|---|---|---|
| **Standard** (recommended) | k=4, n=6 | green / "Recommended" | Default selection |
| **Vault** | k=5, n=8 | green / "Strong" | High-value secrets |
| **Convenience** | k=3, n=5 | **amber / "Weaker — convenience tier"** | Opt-in with warning |
| ~~Express k=2~~ | — | — | **Removed in v2.** Minimum k is 3. |

UI blocks `k=3` for any secret marked "high value" by the owner.

### 11.7 Live normalization preview

(See §7.8 step 7.) Recipient sees "Will be checked as: …" as they
type.

### 11.8 Combinatorial search transparency

After successful reconstruction (§7.8 step 8a), recipient sees
per-question ✓/✗. Before reconstruction, they see a spinner and
"Searching for valid combinations…". Combined with live
normalization preview, this gives sufficient feedback for typical
recall failures without leaking pre-threshold information.

## 12. Static delivery bundle on a separate origin

Unchanged from v1: separate origin (CDN), SRI hash baked into
trigger emails, open-source bundle. The only update:

- The static landing page is what mail scanners see (no state
  change, no questions).
- POST `/v1/begin/<token>` is the gesture that opens the token
  state machine (§7.13).
- Bundle verifies `envelope_hash` for every share against the
  manifest before attempting any decryption (closes CTR
  malleability per §5.3).

Residual risk: hot RCE that **also** compromises the public-key
fetch can serve a forged manifest with a forged signing key. The
recipient-facing warning is shown if any verification step fails;
beyond that, only an external trust anchor (CT-style log) closes
this gap. Out of scope for v2.

## 13. Why not PAKE / OPAQUE (corrected rationale)

PAKE (Password-Authenticated Key Exchange) protocols establish a
shared key from a low-entropy password without transmitting it and
without storing material that lets an attacker brute-force it
offline — *under specific deployment assumptions about server-side
key storage*.

If integrated, OPAQUE would harden the "stolen delivery link" gap
(§9): the recipient's typed answer would participate in a
multi-round protocol with the server, which can rate-limit each
round.

**We deliberately defer OPAQUE / PAKE to a future version. Five
reasons, ordered by weight:**

1. **It addresses one specific threat (link theft) — the
   marginal benefit over our current scheme is narrow.** It does
   harden link theft. It also can harden DB theft *if and only if*
   the OPAQUE/OPRF server secret is kept outside the DB (HSM,
   env-only, separate KMS service). With proper key separation, DB
   theft alone does not let the attacker simulate the server. With
   key-in-DB, simulation is trivial and OPAQUE adds nothing for DB
   theft. So OPAQUE's value is bounded by both the link-theft
   threat *and* the operator's willingness to maintain a
   separately-hosted key — both of which are real but limited.

2. **It composes awkwardly with Shamir k-of-n.** Standard PAKE is
   one password ↔ one secret. We have k correct of n, where any
   k-subset must work. Threshold OPRF and PAKE-with-secret-sharing
   exist as research papers but lack production-grade libraries.

3. **Significant new cryptographic surface.** OPAQUE requires OPRF
   primitives, multi-round state machines, secure channel
   establishment. Both Go server and JS/WASM browser implementations
   need correctness audits. `@cloudflare/opaque-ts` exists but is
   not widely deployed; PAKE bug history is not pretty.

4. **Server statefulness changes architecture.** PAKE requires
   per-attempt server-side session state. Current design is mostly
   DB-backed and stateless. PAKE adds session middleware and
   cleanup logic.

5. **The threat is moderate for this use case.** Trigger fires
   after weeks of inactivity. The link goes to the recipient's
   email. If the recipient's email is compromised, the attacker
   likely has bigger problems than just our link.

**When we will reconsider:**

- Evidence of real-world attacks on stolen delivery links
- A mature, audited threshold-OPRF library for Go and JS/WASM
- An operator threat model that explicitly assumes key separation
  is feasible (HSM/KMS), tilting the cost-benefit toward PAKE
  hardening DB theft as well

## 14. What the server stores in plaintext

- User accounts: email, password hash, `app_prf_salt`, secondary
  email, `last_legit_activity_at`
- Passkeys: credential IDs, public keys (incl. tombstoned),
  `is_active`, `prf_supported`
- Recipients: names, email addresses
- Question text, type, KDF salt per question
- AES nonces, HKDF salts, KDF parameters
- Manifest JSON, manifest signature, WebAuthn assertion auxiliaries
- Delivery token state and metadata (token hash, not raw)
- Account recovery request state
- Audit log entries

A reader of the database — even with the server source code —
learns every owner's social graph, every question they wrote, every
manifest they signed, and the timing of every operation. This is
intentional: the server must email recipients and the recipient
must read questions on a public delivery page.

## 15. Open questions

- **Multi-recipient circles:** UX for "this question must be
  answerable by all members of this circle". V2 may default to
  one-recipient-per-circle and expose multi-recipient as advanced.
- **Owner-side backup export:** sealed offline copy encrypted with
  a passphrase. Useful but adds attack surface.
- **CT-style log for owner public keys:** would close the residual
  hot-RCE-with-public-key-tampering gap (§12). Out of scope for v2;
  considered for v3.
- **K_root rotation cadence:** §7.15 is user-triggered only. Should
  there be a recommended schedule, or events that nudge rotation
  (e.g., new device login)?
- **Recipient-notification on owner recovery (§7.12) opt-in vs
  default-on:** privacy vs anti-DoS visibility tradeoff.
- **Migration path for existing legacy-encrypted secrets:**
  existing secrets stay on the legacy scheme until owner explicitly
  migrates them.

## 16. Implementation order

Each step is independently shippable. Steps 1–2 are immediate fixes;
3–13 build the v2 scheme.

1. **Replace hardcoded master key with env-var-derived key.**
   Independent of this design.
2. **Add WebAuthn PRF support.** Store `prf_supported` flag.
3. **Schema migrations.** All v2 tables, including tombstone
   fields, hashed delivery tokens, `delete_pending_at`,
   `app_prf_salt`, `last_legit_activity_at`, `circle_audit`.
4. **Crypto library, browser side.** Argon2id (WASM with adaptive
   benchmarking), AES-GCM and AES-CTR (WebCrypto), Shamir SSS,
   normalization pipeline, HKDF, PRF helpers, **combinatorial
   search Web Worker**.
5. **Crypto library, server side.** Manifest signature
   verification, AAD construction with v2 fields, per-envelope KDF
   handling.
6. **Owner password-only flow** (no signed manifest, repeated
   answer typing, prominent warnings).
7. **Owner passkey mode** (signed manifest, per-passkey PRF
   ceremonies, K_root in-session caching).
8. **Static delivery bundle on a separate origin.** Infrastructure
   (CDN, second domain, SRI workflow).
9. **Recipient delivery flow** end-to-end with manifest
   verification, combinatorial search, after-success per-question
   feedback, auto-consume, encrypted-download option.
10. **Owner recovery via answers** (§7.9).
11. **Account recovery** (§7.12) with 48-h delay, dual
    notification, recovery-doesn't-touch-heartbeat, optional
    recipient notification.
12. **Destructive operations gated by answer proof** (§7.14) with
    30-day tombstone deletion and recipient notification.
13. **K_root rotation** (§7.15).
14. Question template library and tiered-mode UI (§11.6).
15. Adaptive Argon2id benchmarking UI.

## Appendix: notes for challengers

If you are reviewing this document adversarially, please consider:

- **Hard-blocker re-review:** are §5.3 manifest scope, §7.7
  tombstone semantics, §7.14 destructive-op gating, §7.12
  scheduler-ignores-recovery, and §7.13 gesture-only opening
  actually correct, complete, and consistent across the data
  model in §6?
- **Combinatorial search performance:** is the §7.8 step 7
  in-browser search realistic on mobile devices for `n=8, k=5`
  Vault-mode circles? Worst case is `C(8,5) = 56` Shamir
  reconstructions per attempt cycle, plus 8 cached Argon2id
  derivations. With `tier-mid` Argon2id (~1s per derivation), the
  initial wait is ~8 seconds; subsequent edits are sub-second from
  cache. Acceptable?
- **Manifest re-signing on every secret-add (§7.4):** is the UX
  cost (one passkey ceremony per add or per session-batch) too
  high to be tolerable? Are there constructions that avoid it
  while still binding `linked_secret_ids`?
- **Tombstone vs hard-delete of passkeys (§7.7):** does the
  retained public key create any new attack surface (e.g., social
  engineering "I see your old key was removed; please verify your
  identity")?
- **Destructive-op answer-gating (§7.14):** does it create a
  backdoor where an attacker who has answered for one circle can
  destroy that circle (which they could already read)? Is that
  acceptable?
- **Scheduler-ignores-recovery (§7.12):** is `last_legit_activity_at`
  unambiguously definable? What counts as "legit activity" for
  passkey-asserted operations vs answer-asserted vs neither?
- **Tombstone deletion 30-day window (§7.14):** is 30 days the
  right number relative to typical inactivity grace periods? Should
  it be configurable per circle or per owner?
- **K_root rotation (§7.15):** is the per-user `app_prf_salt`
  storage safe given that any login surface can return it? Does it
  enable any user enumeration?
- **Express mode removal (§11.6):** is requiring k≥3 going to drive
  users away from the service entirely (toward keeping passwords in
  text files)? Is the security floor worth it?
- **Recipient notification on owner recovery (§7.12):** privacy
  cost vs anti-DoS visibility — which way is right for default?
- **Adaptive Argon2id (§5.1):** can a malicious owner-side script
  manipulate the benchmark to write low-tier params into a manifest
  the owner thinks is high-tier?

We welcome counter-examples and concrete attack scenarios; please
file them as `secret-encryption-challenger-v2-X.md` in `docs/`.
