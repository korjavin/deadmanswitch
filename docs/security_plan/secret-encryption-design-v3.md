# Secret Encryption — Design (v3)

> **Status:** design proposal, ready for adversarial review. Supersedes
> v2 (`secret-encryption-design-v2.md`, retained as a historical
> record). Incorporates fixes for issues raised in challenger reviews
> v0.1, v0.2, v1.1, v1.2, v2.1, and v2.2 (all retained as
> `*-challenger-*.md`). The current implementation uses a hardcoded
> master key (see `internal/crypto/crypto.go` and
> `internal/web/handlers/secrets.go:714`); this document describes the
> replacement architecture.

## Changes from v2 (summary)

For challengers comparing against v2:

**Critical bug fixes:**

- **Dynamic tombstone deletion window** (§7.14). Was a static 30
  days; now sized as `max(now + 30d, scheduled_trigger_at + 7d
  grace)`. Closes the v2.1 #3 bug where long inactivity intervals
  let attackers purge circles before delivery fires.
- **K_root rotation single-salt** (§7.15). Was generating a new
  `app_prf_salt` inside the per-passkey loop (broken — each passkey
  ended up with a different salt). Now generates one new salt
  before the loop.
- **Single envelope_hash definition** (§5.3). Three inconsistent
  definitions in v2 collapsed into one length-delimited form.
- **Alternate envelopes get a `kdf_salt` column** (§6). Was
  referenced in manifest but missing from the table.

**Spec hardening:**

- **Explicit unsigned-delivery branch** (§7.8). Password-only
  circles no longer fail closed at delivery; instead, recipients see
  a prominent "no integrity proof" warning and explicitly opt to
  proceed.
- **WebAuthn signature verification spelled out correctly** (§5.3).
  v2 simplified to "ECDSA over `SHA256(manifest)`"; v3 specifies
  the full `authenticatorData || SHA256(clientDataJSON)` flow with
  origin / RP ID hash / UV / challenge checks.
- **Owner intro lives in the signed manifest** (§5.3, §7.8). The
  pre-Begin landing page is generic. Owner-composed intro is shown
  only after manifest verification, eliminating the
  social-engineering channel v2 accidentally created.
- **SRI / bootstrap story made honest** (§13). The hash-in-URL
  scheme is documented as defending against accidental tampering
  and stale-cache poisoning, not against full origin RCE. Visual
  URL verification by the recipient is the residual user-side
  control.

**Architectural changes:**

- **`linked_secret_ids` removed from the signed manifest** (§5.3).
  Adding a secret to an existing circle no longer requires
  re-signing — eliminates the v2.1 #2 friction. AAD on
  `wrapped_K_S` already binds secret to circle.
- **Server-enforced KDF floor; one conservative default**
  (§5.1). Adaptive client-side benchmarking dropped (it was
  vulnerable to malicious-script downgrade). Default for every
  circle is `time=4, memory=128 MiB, threads=1`. Owner can opt UP
  to Vault tier with explicit confirmation; opt DOWN to Lite tier
  only via separate flow with strong warning.
- **Combinatorial search at delivery: debounce + loading indicator
  + explicit-button fallback** (§7.8). Was "compute as recipient
  types"; now waits 800 ms after last keystroke or until explicit
  "Try answers" click. Mobile devices default to button mode.
- **`last_session_at` vs `last_heartbeat_at` split** (§6, §7.16).
  Login alone does not advance the heartbeat clock; only
  credential-asserted operations (passkey assertion or answer
  typing for any circle) do. Per the design discussion, **heartbeat
  is implicit** on such operations — no dedicated button.
- **Re-encryption mechanics for destructive ops spelled out per
  operation** (§7.14). v2 said "destructive ops require answer
  proof" but didn't say what happens to the crypto material
  afterwards.
- **Delivery-affecting settings now answer-gated too** (§7.14).
  Inactivity interval changes, pausing the scheduler, changing
  notification email, disabling reminders — all are forms of silent
  destruction and are protected accordingly.
- **Recipient notification on deletion: opt-in, default OFF**
  (§7.14). Privacy-preserving default; owner can enable per-circle.
- **Long-delay passkey-only deletion escape hatch** (§7.14). For
  owners who forgot answers: 90-day delay, recipient notification
  forced ON, reversible via passkey at any time.
- **`owner_intro` field in manifest** (§5.3). Owner writes the
  delivery email body / landing page intro at circle creation.
  Signed; bundle displays after verification.

## 1. Goals

1. **The server cannot read user secrets at rest.** A stolen DB
   alone — or a stolen DB plus the server source code — must not be
   enough to decrypt any secret. The only path to plaintext is the
   recipient (or owner during recovery) typing enough correct
   answers, forcing an attacker into offline brute-force bounded by
   Argon2id cost and answer entropy.
2. **Recipients can decrypt without prior knowledge of the
   service.** No registration, no passkey, no prior visit.
3. **Decryption is gated by shared knowledge.** Owner-set personal
   questions in a Shamir k-of-n threshold.
4. **The owner can re-use questions across circles.**
5. **Loss of the owner's passkey is recoverable** via the same
   answer-based flow recipients use.
6. **Account takeover cannot silently destroy pending deliveries.**
   Destructive operations (broadly defined; see §7.14) require the
   same answer-knowledge as reading. Combined with dynamically-sized
   tombstone deletion, an account-recovery attacker cannot prevent
   originally-scheduled deliveries from firing.

### What goal #1 does **not** promise

A live RCE attacker can serve malicious JS to a legitimate owner or
recipient and exfiltrate plaintext, answers, or `K_root` during
normal use. We mitigate via the static delivery bundle on a separate
origin (§13) but cannot fully eliminate this when the owner uses the
app server's web interface.

## 2. Non-goals

- Time-released decryption.
- Post-quantum security.
- Protection against a recipient who already knows all answers.
- PAKE-style server-mediated answer verification (§14).
- Equivalent security in password-only mode (§7.10).
- Defense against full hot RCE that also tampers with the static
  delivery bundle origin and public-key fetch.

## 3. Terminology

| Term | Meaning |
|---|---|
| **Owner** | Authenticates via passkey or password. Creates secrets, circles, questions. |
| **Recipient** | Receives secrets if owner becomes inactive. No account, no passkey, no prior visit. |
| **Secret** | Data the owner wants delivered. Plaintext exists only in the owner's browser at upload, and the recipient's browser at delivery. |
| **Circle** | A set of personal questions plus an associated `K_circle`. Includes one or more recipients sharing the same expected knowledge. |
| **Envelope** | The set of CTR-encrypted Shamir shares (one per question, plus optional alternates) and the AES-GCM canary. |
| **Canary** | AES-GCM-authenticated short blob encrypted under `K_circle`. The only mechanism by which the recipient (or owner during recovery) verifies correct reconstruction. |
| **Manifest** | Owner-signed JSON describing every cryptographic and displayed parameter of the circle, including the owner intro text. |
| **K_S** | Per-secret random key (32 bytes). Encrypts the secret payload. |
| **K_circle** | Per-circle random key (32 bytes). Wraps `K_S`; recovered by Shamir + canary. |
| **K_root** | Per-passkey root key. Derived from one PRF call per session per passkey. All owner-side wrap keys are HKDF-derived. |
| **APP_PRF_SALT** | Per-user 32-byte value stored in the user profile. Input to PRF. Rotatable via §7.15. |
| **PRF** | WebAuthn `prf` extension (CTAP2 `hmac-secret`). One or two salts per assertion. |
| **Tombstoned passkey** | A passkey with `is_active=0`. Sign-in disallowed; public key retained for past manifest verification. |
| **Destructive operation** | Any operation that reduces deliverability or correctness: delete circle, revoke per-recipient delivery, change recipient list, change threshold, change question set, change inactivity interval, pause scheduler, change notification email, disable reminders. Requires answer proof (§7.14). |
| **Pending-delete window** | Grace period after delete-circle initiation during which the circle still delivers normally. Sized as `max(30 d, scheduled_trigger + 7 d)`. After expiry, actual purge. |
| **Heartbeat** | Implicit, automatic update of `last_heartbeat_at` on any credential-asserted operation (passkey assertion or answer typing). No dedicated button. Inactivity countdown uses this timestamp. |

## 4. Threat model

### Assets

1. Secret payloads — primary asset.
2. Question text — plaintext on server.
3. Recipient identity — plaintext.
4. Manifest — owner-signed; visible to anyone with DB access.
5. Heartbeat continuity — needed for delivery to fire on time.

### Adversary classes

| Adversary | Capability | Defense / residual risk |
|---|---|---|
| **DB thief** (cold) | Reads all data offline; can simulate server | Offline brute-force on answers; cost bounded by Argon2id × entropy (target, not guarantee — see §10). |
| **Email/link thief** | Has a valid delivery token | Online rate limit slows token discovery; once link held, attacker downloads bundle and brute-forces offline (§10). |
| **Authenticated session thief** | Owner's session cookie | Cannot trigger PRF. Cannot read circle data without typing answers. Can initiate account recovery (subject to §7.12 protections). |
| **Account-recovery attacker** (controls primary email + owner deceased) | Completes recovery + re-enrolls passkey after 48 h | Cannot read secrets without answers. Cannot silently destroy pending deliveries (§7.14: destructive ops answer-gated; deletion tombstoned past trigger date). Cannot extend inactivity countdown (§7.16). |
| **Malicious server JS** (RCE on app server) | Ships arbitrary code via app origin | Owner sessions exposed (can exfiltrate `K_root`, plaintext, answers). Recipient delivery bundle on **separate origin** (§13); RCE on app server cannot serve modified bundle. **Caveat**: bundle fetches manifest signing public key from app server — full RCE that swaps the public key defeats verification. Recipient-facing warning shown on any verification failure. |
| **Hot RCE with origin tampering** (full pipeline) | Compromises both app and bundle origins + public-key fetch | No defense. Documented residual risk. Real fix: external CT-style log (deferred). |
| **Network MITM (post-TLS)** | Modifies in-flight traffic | Can DoS heartbeats / corrupt envelope uploads. Cannot recover plaintext. |
| **Compelled disclosure** | Subpoena | Server holds no decryption keys. Same as DB theft. |
| **Malicious recipient** | Has envelope, knows some answers | Decrypts their own delivery (intended). Cannot share before trigger. |

### Out of scope

- Owner-device compromise (passkey + browser RCE on owner's machine).
- Recipient-mailbox compromise + recipient knowledge.
- Quantum adversaries.

## 5. Cryptographic primitives

| Use | Primitive | Parameters |
|---|---|---|
| Symmetric encryption (most uses) | AES-256-GCM | 96-bit nonce (random), 128-bit tag, AAD always populated (§5.2) |
| Share encryption | AES-256-CTR | 128-bit nonce (random); integrity via manifest envelope-hash binding (§5.3) |
| KDF from low-entropy answers | Argon2id | Default: `time=4, memory=128 MiB, threads=1`. Server-enforced floor: `time>=3, memory>=64 MiB`. Vault tier: `time=6, memory=256 MiB, threads=2` (opt-in). Lite tier: floor parameters (opt-in via separate flow with warning). |
| Threshold sharing | Shamir Secret Sharing | byte-wise GF(2^8); 32-byte secret → N 32-byte shares (Hashicorp Vault `shamir.go` convention) |
| Owner-side root key derivation | WebAuthn `prf` | salt = `APP_PRF_SALT[owner_id]`; one assertion per session per passkey. Output is `K_root`. |
| Wrap-key derivation from K_root | HKDF-SHA256 | per-wrap salt + info string (§5.4) |
| Manifest signing | WebAuthn assertion | full assertion verification per §5.3 |
| Random number generation | `crypto/rand` (server) and `crypto.getRandomValues` (browser) | all keys, salts, nonces |
| Token storage | SHA-256 | tokens hashed at rest |
| Bundle integrity | SHA-384 | content-addressable URL + bootstrap self-check (§13) |

### 5.1 KDF parameter selection (revised in v3)

**No client-side adaptive benchmarking.** v2's adaptive scheme was
vulnerable to malicious-script downgrade (challenger v2.1 #1) and
could punish recipients on weaker devices than the owner (challenger
v2.2).

Three named tiers:

| Tier | time | memory | threads | When |
|---|---|---|---|---|
| **Lite** | 3 | 64 MiB | 1 | Opt-in only via "Lite" flow; UI warns: "Reduces protection against well-funded attackers. Choose only if recipients have very limited devices." |
| **Standard** (default) | 4 | 128 MiB | 1 | Default for every circle |
| **Vault** | 6 | 256 MiB | 2 | Opt-in; UI warns: "Recipients on weaker devices may need 5–10 seconds per attempt." |

Server-side enforcement:

- Reject any circle creation with `kdf_memory_kib < 65536` or
  `kdf_time < 3` UNLESS the create request includes the explicit
  `"acknowledge_lite_mode": true` flag from the Lite-mode opt-in
  flow.
- Server logs the chosen tier with each circle creation.

The owner's choice is recorded in the circle row and the manifest;
recipient bundle uses whatever was set at creation time.

### 5.2 AAD format

```
"v3|" + role + "|" + sorted_kv_pairs
```

`role` ∈ {`secret_payload`, `wrapped_K_S`, `canary`, `owner_wrap`,
`bundle_self_hash`}.

```
secret_payload:    owner_id, secret_id, version=v3
wrapped_K_S:       owner_id, circle_id, secret_id, version=v3
canary:            owner_id, circle_id, threshold_k, normalize_version,
                   kdf_params_hash, recipients_hash, question_set_hash,
                   version=v3
owner_wrap:        owner_id, circle_id, passkey_id, wrap_kind, version=v3
```

Where:
- `kdf_params_hash = SHA256("time=T|memory_kib=M|threads=R")`
- `recipients_hash = SHA256(JCS-canonicalized lowercase email list)`
- `question_set_hash = SHA256(JCS-canonicalized question array — see §5.3)`

### 5.3 Manifest scope and signing

Manifest is canonicalized JSON per RFC 8785 (JCS) and signed via
WebAuthn assertion.

```json
{
  "version": "v3",
  "circle_id": "uuid",
  "owner_id": "uuid",
  "created_at": "ISO 8601",
  "threshold_k": 4,
  "normalize_version": 1,
  "kdf_params": {"time": 4, "memory_kib": 131072, "threads": 1},
  "kdf_tier_label": "Standard",
  "questions": [
    {
      "index": 1,
      "text": "What was the name of the waiter we tipped in Berlin? (write in English)",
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
  "owner_intro": "Hi mom, I set up this service..."
}
```

`linked_secret_ids` is **NOT** in the manifest (changed in v3).
Adding a secret to an existing circle does not require re-signing.
The integrity of "this secret belongs to this circle" is provided
by the AAD on `wrapped_K_S` (§5.2), which an attacker cannot forge
without `K_circle`.

`owner_intro` (new in v3) is the message text the recipient sees on
the delivery landing page after the manifest is verified.
Plain-text (or restricted Markdown — see open question §16). Bound
into the signature.

`envelope_hash` definition is now exact and length-delimited (§5.5).

#### WebAuthn assertion verification (corrected from v2)

**At signing time (browser, owner side):**

```
manifest_bytes = JCS_canonicalize(manifest_json)
challenge = SHA256(manifest_bytes)
assertion = navigator.credentials.get({
  publicKey: {
    challenge,
    allowCredentials: [{ type: "public-key", id: <signing_passkey_credential_id> }],
    userVerification: "required",
    rpId: <our_rp_id>
  }
})
```

Server stores: `manifest_bytes`, `assertion.response.clientDataJSON`,
`assertion.response.authenticatorData`, `assertion.response.signature`,
`signing_passkey_id`.

**At verification time (delivery bundle):**

1. Recompute `manifest_bytes_canonical = JCS_canonicalize(manifest_json)`.
2. Parse `clientDataJSON`. Verify:
   - `type === "webauthn.get"`
   - `challenge === base64url(SHA256(manifest_bytes_canonical))`
   - `origin === <expected app origin>` (the origin where signing happened)
3. Parse `authenticatorData`. Verify:
   - First 32 bytes (`rpIdHash`) === `SHA256(<expected RP ID>)`
   - Flags byte: `UP=1` (user present), `UV=1` (user verified)
   - Signature counter: store and warn on regression, but do not
     reject (counters are not reliable across sync'd credentials)
4. Compute `signedData = authenticatorData || SHA256(clientDataJSON)`.
5. Verify `signature` over `signedData` using the stored credential
   public key (ECDSA P-256 typical; see WebAuthn algorithms list
   for supported variants).

If any check fails, the manifest is considered unsigned and §7.8
unsigned-delivery branch applies (with strong warning).

### 5.4 HKDF info-string format

```
K_wrap = HKDF-SHA256(
  ikm = K_root,
  salt = 32 random bytes (per-wrap, stored alongside ciphertext),
  info = "v3|wrap|" + circle_id + "|" + wrap_kind,
  L = 32 bytes
)
```

`wrap_kind` ∈ {`K_circle`, `answer:N`}.

### 5.5 Envelope hash (single definition)

```
envelope_hash = SHA256(
  utf8("v3|envelope_hash|") ||
  utf8(circle_id) || utf8("|") ||
  utf8(question_index) || utf8("|") ||
  utf8(alternate_index_or_zero) || utf8("|") ||
  base64url(nonce) || utf8("|") ||
  base64url(ciphertext)
)
```

`alternate_index_or_zero` is `0` for the primary share, `1..m` for
alternates. The base64url encoding eliminates ambiguity from raw
binary lengths.

This is the **only** definition. Used in §7.3 step 10, §7.8 step 4e,
and §6 references.

## 6. Data model

Logical schema.

### `users`

| Column | Type | Notes |
|---|---|---|
| `id` | TEXT (uuid) | PK |
| `email` | TEXT | unique |
| `password_hash` | TEXT | existing scheme |
| `app_prf_salt` | BLOB (32) | per-user PRF salt; rotatable (§7.15) |
| `secondary_email` | TEXT NULL | for recovery dual-notification |
| `last_session_at` | INTEGER | updated on any successful login (NEW v3) |
| `last_heartbeat_at` | INTEGER | updated only on credential-asserted operations (§7.16) |
| `inactivity_threshold_days` | INTEGER | configurable per owner |
| `reminders_enabled` | INTEGER (bool) | default true |

### `passkeys`

| Column | Type | Notes |
|---|---|---|
| `id` | TEXT (uuid) | PK |
| `owner_id` | TEXT | FK |
| `credential_id` | BLOB | WebAuthn credential ID |
| `public_key` | BLOB | retained even after `is_active=0` |
| `prf_supported` | INTEGER (bool) | from registration response |
| `is_active` | INTEGER (bool) | 0 = tombstoned |
| `created_at` | INTEGER | |
| `tombstoned_at` | INTEGER NULL | |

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
| `threshold_k` | INTEGER | server-enforced ≥3 (≥4 default) |
| `normalize_version` | INTEGER | §11 |
| `kdf_time` | INTEGER | server-enforced ≥3 |
| `kdf_memory_kib` | INTEGER | server-enforced ≥65536 unless lite-acknowledged |
| `kdf_threads` | INTEGER | ≥1 |
| `kdf_tier_label` | TEXT | `Lite` / `Standard` / `Vault` |
| `manifest_json` | TEXT | JCS-canonicalized; covers everything in §5.3 |
| `manifest_signature` | BLOB | WebAuthn signature (raw bytes) |
| `signing_passkey_id` | TEXT NULL | FK; NULL for unsigned (password-only) circles |
| `manifest_sig_clientdata` | BLOB NULL | WebAuthn `clientDataJSON` |
| `manifest_sig_authdata` | BLOB NULL | WebAuthn `authenticatorData` |
| `is_signed` | INTEGER (bool) | 0 for unsigned circles |
| `delete_pending_at` | INTEGER NULL | start of pending-delete window (§7.14) |
| `delete_purge_at` | INTEGER NULL | computed: `max(delete_pending_at + 30d, scheduled_trigger_at + 7d)` |
| `delete_initiated_via` | TEXT NULL | `answers` (default) or `passkey_long_delay` (§7.14 escape hatch) |
| `notify_recipients_on_delete` | INTEGER (bool) | default 0; opt-in per circle |
| `created_at` | INTEGER | |

### `circle_questions`

| Column | Type | Notes |
|---|---|---|
| `circle_id` | TEXT | FK |
| `question_index` | INTEGER | 1..n; Shamir x-coordinate |
| `question_text` | TEXT | covered by manifest (signed circles) |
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

### `circle_envelope_alternates`

| Column | Type | Notes |
|---|---|---|
| `circle_id` | TEXT | FK |
| `question_index` | INTEGER | |
| `alternate_index` | INTEGER | |
| `kdf_salt` | BLOB (16) | **NEW v3** — was missing in v2 |
| `nonce` | BLOB (16) | |
| `encrypted_share` | BLOB | same plaintext share, different KDF input |
| PK = (circle_id, question_index, alternate_index) | | |

### `circle_canary`

| Column | Type | Notes |
|---|---|---|
| `circle_id` | TEXT | PK |
| `nonce` | BLOB (12) | |
| `ciphertext` | BLOB | `AES-GCM("CANARY-V3" || circle_id, K_circle, nonce, AAD)` |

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
| `passkey_id` | TEXT | FK; cascades on **actual** passkey deletion (not tombstone) |
| `wrap_kind` | TEXT | `K_circle` or `answer:N` |
| `hkdf_salt` | BLOB (32) | |
| `nonce` | BLOB (12) | |
| `ciphertext` | BLOB | `AES-GCM(value, K_wrap, nonce, AAD)` |

### `recipients`, `circle_recipients`

(Existing schema; emails lowercased and trimmed.)

### `delivery_tokens`

| Column | Type | Notes |
|---|---|---|
| `token_hash` | BLOB (32) | PK; `SHA256(raw_token)` — raw never stored |
| `circle_id` | TEXT | FK |
| `recipient_id` | TEXT | FK |
| `state` | TEXT | `active` / `opened` / `consumed` / `expired` / `revoked` |
| `created_at` | INTEGER | |
| `expires_at` | INTEGER | |
| `attempts` | INTEGER | |
| `last_attempt_at` | INTEGER | |
| `consumed_at` | INTEGER NULL | |
| `opened_at` | INTEGER NULL | set only on explicit user gesture (§7.13) |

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

Append-only log per circle.

| Column | Type | Notes |
|---|---|---|
| `id` | TEXT (uuid) | PK |
| `circle_id` | TEXT | FK |
| `event_type` | TEXT | enumerated (§7.14) |
| `actor_proof` | TEXT | `passkey:<id>` / `answers:<count>` / `recovery:<request_id>` |
| `at` | INTEGER | |
| `details_json` | TEXT | event-specific |

## 7. Flows

### 7.1 Passkey enrollment with PRF, derive K_root

Enrollment requests include the PRF extension:

```
publicKey: { ..., extensions: { prf: { eval: { first: APP_PRF_SALT } } } }
```

`APP_PRF_SALT` is fetched from the user's profile after authentication;
generated server-side (32 random bytes) at user creation.

Server stores `prf_supported = clientExtensionResults.prf.enabled`. If
false, the passkey works for sign-in but not for owner-side
encryption.

Per session per passkey: one WebAuthn assertion with
`prf: { eval: { first: APP_PRF_SALT } }`. Output is `K_root[passkey_id]`,
held in browser memory until tab close, navigation away, or explicit
lock.

### 7.2 Creating a secret

1. Owner enters secret plaintext `P`.
2. Browser generates `K_S = random(32)`.
3. Browser computes `C_S = AES-GCM(P, K_S, random_nonce, AAD)`.
4. Browser uploads `C_S` and nonce. Server stores in `secrets`.
5. Flow continues into §7.3 (new circle) or §7.4 (existing). `K_S`
   held in browser memory until association completes.

### 7.3 Creating a new circle

**Pre-check:** if owner has zero PRF-capable active passkeys, UI shows
the strong nudge from §7.10 and offers "Enroll a passkey" or
"Continue without one". Continuing creates an unsigned circle.

If the owner has at least one PRF-capable active passkey:

1. Owner adds questions (UI: type tag per question, format-hint
   chips, optional alternates, owner-intro text, KDF tier selector
   defaulting to Standard).
2. Owner enters answer(s); UI normalizes (§11) and shows preview.
3. UI runs "type as recipient would" check (§12.4).
4. Browser generates per-question `salt_i = random(16)` (and per
   alternate).
5. KDF parameters: take from owner's tier selection. Server will
   reject anything below the floor unless `acknowledge_lite_mode`
   flag is set.
6. Browser derives `H_i = Argon2id(A_i', salt_i, kdf_params)` for
   each answer (and each alternate).
7. Browser generates `K_circle = random(32)`.
8. Browser performs Shamir(k, n) → shares `S_1..S_n`.
9. Browser computes envelope: `E_i = AES-CTR(S_i, H_i, random_nonce)`.
   Alternates: same `S_i`, different `H_i`.
10. Browser computes `envelope_hash` per §5.5 for each share + each
    alternate.
11. Browser computes canary: `V = AES-GCM("CANARY-V3" || circle_id,
    K_circle, random_nonce, AAD)`.
12. Browser builds JCS-canonicalized `manifest_json` per §5.3,
    including `owner_intro`, `kdf_tier_label`, all envelope hashes
    and alternate hashes. **Does NOT include `linked_secret_ids`.**
13. Browser performs WebAuthn assertion per §5.3 with
    `challenge = SHA256(manifest_bytes_canonical)`.
14. Browser performs **one PRF assertion per active enrolled passkey**
    sequentially. UI: "We'll prompt for each of your registered
    passkeys so backup credentials stay synchronized." For each:
    a. PRF → `K_root[passkey_id]`
    b. Derive `K_wrap` via HKDF
    c. `W = AES-GCM(K_circle, K_wrap, random_nonce, AAD)`
    d. Optionally wrap selected `answer:N` values
15. Browser uploads atomically. Server inserts rows; sets
    `is_signed = 1`.
16. Browser zeroes all sensitive material.
17. Server appends `created` event to `circle_audit`.
18. Server updates `users.last_heartbeat_at` (this is a credential-
    asserted operation per §7.16).

### 7.4 Adding a secret to an existing circle (signed mode)

**No manifest re-sign required** (changed from v2). Adding a secret
extends `circle_secret_keys`; integrity of the binding is provided
by AAD on `wrapped_K_S`.

1. Owner enters secret per §7.2 → `K_S` in memory.
2. Owner picks circle from list.
3. Browser fetches `K_circle` owner-wrap for the active passkey.
4. If `K_root` not yet in session: PRF assertion → `K_root`.
5. Browser derives `K_wrap` via HKDF, decrypts wrap → `K_circle`.
6. Browser computes `W = AES-GCM(K_S, K_circle, nonce, AAD)`. AAD
   includes `circle_id`, `secret_id`, `owner_id`, `version=v3` —
   any cross-circle substitution fails GCM.
7. Browser uploads `W`. Server inserts in `circle_secret_keys`.
8. Browser zeroes `K_S`, `K_circle`.
9. Server appends `secret_added` event; updates `last_heartbeat_at`.

### 7.5 Adding a recipient to a new circle that re-uses some questions

Same as v2 §7.5 with §7.3 step 14 (per-passkey PRF) applied. If
`answer:N` wraps were not stored, owner re-types those answers.
**This creates a new circle** (own envelope, own canary, own
manifest) — does not modify the existing circle.

### 7.6 Adding a new passkey

1. Owner registers new passkey `P_new`.
2. Server requires next request authenticated by existing passkey
   `P_old`.
3. Owner triggers "wrap existing data for `P_new`":
   a. PRF on `P_old` → `K_root_old`
   b. PRF on `P_new` → `K_root_new`
   c. For each `circle_owner_wraps` row with `passkey_id = P_old`:
      decrypt under `K_root_old`-derived `K_wrap`, re-encrypt under
      `K_root_new`-derived `K_wrap` with fresh HKDF salt, insert
      new row with `passkey_id = P_new`.
4. Server appends per-circle audit events; updates `last_heartbeat_at`.

### 7.7 Removing (tombstoning) a passkey

1. Owner triggers "remove passkey X".
2. UI refuses if X is the only PRF-capable active passkey AND there
   exist `circle_owner_wraps` referencing X (would orphan all wraps).
   Owner must add another passkey or accept that they'll need to
   recover via answers (§7.9) per circle later.
3. Otherwise: `is_active = 0`, `tombstoned_at = now`. Public key
   retained.
4. Server deletes `circle_owner_wraps` for `passkey_id = X` (no
   longer useful).
5. Tombstoned passkeys remain queryable for past manifest
   verification.

### 7.8 Delivery to a recipient

Runs entirely on the **separate static origin** (§13). Trigger email
contains:

```
https://deliver.example/v1/<bundle_hash>/?token=<TOKEN>
```

Where `<bundle_hash>` is the content-addressable hash of the bundle
release. Email body includes a visible verification line: *"If you
share this link with the sender (or the sender's family), the URL
fragment after the `?` and before `&` is the bundle version
identifier. It should match what they expect."*

#### 7.8.1 Pre-Begin (generic landing page)

1. Recipient opens URL. Static landing page loads from CDN at the
   content-addressable path. The page contains:
   - Bundle bootstrap script (inline, audited, hash matches the
     URL path)
   - Generic text: "You have received an encrypted message via
     [Service Name]. Click Begin to decrypt."
   - **No owner-specific content.** Mail scanners and link previews
     see only this static page.
   - A single "Begin" button.
2. Bootstrap performs self-check: re-fetches the page, computes
   SHA-384 of body, compares to the hash in the URL path. On
   mismatch → error message, refuse to proceed. (This catches
   accidental tampering and stale-cache; see §13 for limits.)
3. **No state transition yet.** No POST to the app server.

#### 7.8.2 Begin (explicit user gesture)

4. Recipient clicks "Begin" → bundle issues `POST
   /v1/begin/<token>` to app server. Server transitions
   `active → opened`, sets `opened_at = now`, sets
   `expires_at = min(expires_at, now + 24h)`.
5. Bundle calls app API for circle metadata, envelope, canary,
   alternates, secret keys, encrypted payloads, manifest, manifest
   signature, `signing_passkey_id`, public key of signing passkey.

#### 7.8.3 Manifest verification (signed circles)

If `is_signed = 1`:

6. Bundle performs full WebAuthn assertion verification per §5.3:
   - Re-canonicalize manifest_json (JCS)
   - Verify clientDataJSON: type, challenge, origin
   - Verify authenticatorData: rpIdHash, UV, UP flags
   - Verify signature over `authenticatorData || SHA256(clientDataJSON)`
     using stored credential public key
7. Bundle additionally verifies:
   - `circle_id` in manifest matches what the bundle was loading
   - `recipient_emails_sorted` contains an entry equal to the
     recipient's address (URL-derived from token mapping)
   - `recipients_hash` derived from manifest matches what's bound in
     the canary AAD
   - For each share + alternate: `envelope_hash` per §5.5 matches
     SHA256 of the corresponding fetched ciphertext
   - `kdf_params` are within accepted ranges (>= server floor)
   - `kdf_tier_label` matches `kdf_params`
8. **If any verification fails**: bundle shows
   *"Delivery integrity check failed. This message may have been
   tampered with. Do not enter any answers."* No questions
   displayed. No further interaction.
9. **If verification succeeds**: bundle displays
   `manifest.owner_intro` (rendered as plain text — see §16 on
   restricted Markdown), then the questions verbatim from the
   manifest.

#### 7.8.4 Unsigned-delivery branch (NEW v3)

If `is_signed = 0`:

6'. Bundle does **not** attempt manifest verification.
7'. Bundle shows a prominent warning, taking up the full screen:

> **⚠ This message has no cryptographic proof of who sent it.**
>
> The sender did not protect their account with a passkey. We
> cannot guarantee this message is from them. Verify their identity
> through another channel (a phone call, an in-person conversation,
> or another trusted communication method) before entering personal
> answers.
>
> The sender's stated identity is: `<owner.email>` (this is what the
> server claims; we cannot verify it without a passkey signature).
>
> [I understand and want to proceed]   [I'd rather not]

8'. If recipient clicks "I understand and want to proceed", bundle
    fetches the question text directly from the server (no manifest
    verification possible). Bundle displays a permanent banner
    above the questions: *"Unsigned message — verify sender by
    other means."*
9'. From here, the rest of §7.8 proceeds the same way (combinatorial
    search, canary verification, decryption).

#### 7.8.5 Combinatorial search (revised in v3)

10. Bundle waits for recipient to type. **Debounce 800 ms** after
    last keystroke. Or recipient can click "Try answers" button to
    trigger immediately.
11. After debounce or button click:
    a. For each typed answer, compute
       `H_i = Argon2id(normalize(answer), kdf_salt, kdf_params)`.
       Cache by `(question_index, raw_answer)` to avoid recompute.
    b. UI shows "Trying combinations..." with spinner.
    c. Web Worker iterates k-subsets of typed answers (cap concurrent
       Argon2id derivations to 4 to avoid thermal throttling).
       For each subset: decrypt corresponding shares (try each
       alternate's `H_i` if the question has alternates), Shamir
       reconstruct → check canary.
    d. The moment any subset succeeds: transition to "decrypted".
12. **On mobile devices** (`navigator.deviceMemory < 4` OR mobile
    UA): default to button-only mode (no auto-debounce). UI says
    "Type all answers, then click Try."
13. After every full attempt cycle without success: send
    `POST /v1/attempt/<token>` with body `{"event": "attempted"}`.
    No answer data, no derived hashes — just a counter event.

#### 7.8.6 On success

14. Bundle reveals per-question correctness (✓/✗): for each typed
    answer, test against the reconstructed Shamir polynomial. Now
    safe to leak — threshold has been met.
15. Decrypt `wrapped_K_S` rows → `K_S` per secret → decrypt
    `encrypted_payload` → plaintext.
16. Display plaintexts. Show options:
    - "Save securely now" with **5-minute auto-consume timer**
    - "Download as encrypted file" (recipient picks a passphrase;
      bundle creates an Argon2id-protected archive and triggers
      download) — completes triggers consume immediately
    - "I'm done" (consume now)
17. After consume trigger, bundle issues `POST /v1/consume/<token>`;
    server transitions `opened → consumed`.

#### 7.8.7 On unsuccessful attempt cycle

Bundle shows "Not enough correct answers yet — review and try again.
Tip: each typed answer's normalized form is shown above the input."
**No per-question oracle until success.**

Bundle never sends raw answers, normalized answers, derived hashes,
`K_circle`, `K_S`, or plaintext to any server.

### 7.9 Owner recovery after passkey loss (via answers)

Same as §7.8 flow but for the owner. After successful canary
verification:

1. Browser performs fresh PRF ceremony on the owner's new active
   passkey → `K_root_new`.
2. Wraps `K_circle` (and any opted-in `answer:N` values) under
   `K_root_new`-derived `K_wrap`s.
3. Uploads new wraps. Server inserts.
4. **Old wraps are NOT auto-deleted** — owner must explicitly clean
   up after verifying access.
5. Server appends `recovery_succeeded` event; updates
   `last_heartbeat_at` (typing answers counts).

### 7.10 Password-only mode

An owner with no PRF-capable active passkey operates in this mode.

**Cumulative security degradation:**

1. Every operation requires typing answers into the app server's web
   interface — exposed to malicious-server-JS exfiltration.
2. Circles created in this mode have **no signed manifest**. Recipient
   delivery shows the §7.8.4 warning. Recipient cannot
   cryptographically distinguish a legitimate password-only message
   from a fully attacker-fabricated one.
3. Manifest verification (which would normally protect against
   recipient substitution under hot RCE) does not apply.
4. Heartbeat (§7.16) for password-only owners requires answer-typing
   for some circle — no passkey assertion option.

**UI requirements:**

- Persistent banner: *"Your account has no passkey. Recipients see
  your messages as unverified, and your operations expose more data
  to potential server compromise. [Enroll a passkey]"*
- Pre-circle-creation hard nudge: *"You're about to create a circle
  without integrity protection. Recipients will see a warning. We
  strongly recommend enrolling a passkey first."*
- Each answer-typing prompt notes the exposure.

**What changes in flows:**

- §7.3: steps 13 (manifest signing) and 14 (per-passkey PRF) skipped.
  No `circle_owner_wraps`. `is_signed = 0`. `signing_passkey_id =
  NULL`. Manifest fields are NULL.
- §7.4: cannot fetch wrap → UI prompts owner to type ≥k answers.
  Same combinatorial reconstruction as §7.8.
- §7.5: re-type all re-used answers.
- §7.6: enrolling a first passkey is the upgrade flow — walks every
  existing circle, prompts ≥k answers per circle, signs manifest
  with new passkey, creates wraps. Circle moves to signed mode.
- §7.7 N/A.
- §7.9 N/A.

### 7.11 Memory verification

Not periodic. Canary verification in §7.9 / §7.14 destructive ops
serves as memory verification when the owner is already typing
answers for another reason.

### 7.12 Account recovery

Hardened against deceased-owner DoS:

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

- Either email's raw `cancel_token` marks request `cancelled`.
- No further requests accepted for 7 days unless prior is
  explicitly cancelled.

**After 48 hours:**

1. Owner clicks confirm link → enrolls new passkey.
2. Server marks request `effective`.
3. Existing passkeys remain valid; explicit deletion is separate.
4. **The new passkey does NOT automatically receive copies of any
   existing `circle_owner_wraps`.** Owner runs §7.9 per circle.
5. **Account recovery does NOT update `last_heartbeat_at`.** The
   inactivity scheduler continues counting from the last
   credential-asserted activity.

**Anti-DoS protections** (closes deceased-owner scenario per
challenger v1.1 #2):

- Recovery cannot perform destructive operations on circles. Those
  require §7.14 answer proofs separately.
- Tombstone deletion (§7.14) sized to outlast the inactivity
  trigger.
- Optional opt-in: owner can configure "notify all my recipients on
  successful recovery" at account level (default off).

**Audit log:** every initiation, cancellation, effective recovery
recorded.

### 7.13 Delivery token state machine

States and transitions:

| State | Entry | Allowed transitions |
|---|---|---|
| `active` | Token created | → `opened` (POST `/v1/begin/<token>` only); → `expired`; → `revoked` |
| `opened` | Explicit user gesture (POST) | `expires_at = min(expires_at, now + 24h)`. → `consumed` (auto after 5 min post-decrypt OR explicit done OR encrypted-download); → `expired`; → `revoked` |
| `consumed` | Auto / explicit | terminal |
| `expired` | Time elapsed | terminal |
| `revoked` | Owner action | terminal |

**GET requests load only the static landing page.** No state
transition.

**Attempt counter:** every failed reconstruction cycle increments
`attempts` via `POST /v1/attempt/<token>` with body
`{"event": "attempted"}`. **No answer data.** Malicious clients can
skip; this is UX accounting and rate-limit signaling, not a
security boundary. Documented as such.

**Refresh behavior:** during 24-hour `opened` window, recipient can
refresh, return, use multiple devices.

**Token storage:** `SHA256(token)` only. Raw token only in URL.

### 7.14 Destructive operations (revised in v3)

Operations that reduce deliverability or correctness require
answer-proof:

- Delete circle entirely
- Revoke per-recipient delivery (delete that recipient's
  `delivery_tokens` row + remove from `circle_recipients`)
- Add or remove a recipient (changes `recipients_hash` and the
  manifest)
- Lower or raise `threshold_k`
- Add or remove a question
- **Change inactivity interval** (any direction)
- **Pause scheduler** for the account
- **Change owner notification email** (account-level, gated against
  any one circle of the owner's)
- **Change secondary email**
- **Disable reminder emails**

#### 7.14.1 Authorization flow (all destructive ops)

1. Owner clicks destructive action.
2. UI shows: *"To prove you are the owner of this circle, please
   answer the following questions."* Same UI as §7.8.5.
3. Owner types answers; Web Worker runs combinatorial search.
4. On canary verification success → operation authorized.
5. For account-level operations (notification email etc.), the
   answered circle is recorded in audit; subsequent destructive
   ops within 1 hour can re-use the proof.

#### 7.14.2 Re-encryption mechanics per operation

| Operation | Crypto changes | Mechanics |
|---|---|---|
| Delete circle entirely | None | Mark `delete_pending_at = now`; compute `delete_purge_at`; mark all delivery tokens to also expire at `delete_purge_at`. After purge: cascade-delete circle rows. |
| Revoke per-recipient delivery | `recipients_hash` changes | After answer proof, browser fetches current envelope, regenerates canary with new `recipients_hash`, updates manifest (`recipient_emails_sorted` minus this recipient), re-signs manifest, uploads. Server deletes the recipient's `delivery_tokens` row. |
| Add a recipient | Same as above (recipients_hash) | Same flow with addition. |
| Lower threshold_k | New Shamir polynomial | After answer proof, browser has `K_circle`. Generate new polynomial with new k, new shares for all questions. Encrypt new shares under same per-question `H_i` (no need to re-derive — same answers). Regenerate canary (threshold_k in AAD). Update manifest, re-sign, upload. Server replaces all `circle_envelopes` rows. |
| Raise threshold_k | Same | Same flow. |
| Add a question | Polynomial extension | After answer proof, browser has `K_circle` plus existing share points. Owner provides new question + answer. Browser interpolates `f(new_index)` from existing (point, share) pairs, encrypts new share under `H_new`. Update manifest with new question entry, re-sign, upload. |
| Remove a question | Just delete the share | After answer proof, just delete the envelope row + manifest entry. K_circle and other shares unchanged. (Threshold k must still be ≤ remaining n.) Re-sign manifest. |
| Change inactivity interval | None | Just metadata; manifest doesn't bind it. Recompute `delete_purge_at` for any pending-delete circles. |
| Pause scheduler | None | Account-level flag. |
| Change notification email | None | Account-level. |
| Change secondary email | None | Account-level. |
| Disable reminders | None | Account-level. |

#### 7.14.3 Tombstone deletion (revised — dynamic window)

When a circle is marked for deletion:

```
delete_pending_at = now
scheduled_trigger_at = users.last_heartbeat_at + users.inactivity_threshold_days * 86400000
delete_purge_at = max(delete_pending_at + 30 days, scheduled_trigger_at + 7 days)
```

This ensures:

- Minimum 30-day grace window during which owner can cancel
- If trigger is scheduled to fire after the 30-day window (e.g.,
  6-month inactivity threshold), `delete_purge_at` is pushed past
  the trigger date so delivery still fires before purge

During the pending-delete window:

- The scheduler still fires for this circle as normally scheduled
- Owner can cancel deletion via passkey assertion (no answer
  required for cancellation) or repeat answer proof
- After `delete_purge_at`: server-side cron purges all crypto
  material for the circle

#### 7.14.4 Recipient notification on deletion (revised — opt-in)

`circles.notify_recipients_on_delete` defaults to `0` (off).

If the owner opted in at circle creation and a destructive deletion
is initiated: at `delete_pending_at`, server emails recipients:

> *"The sender has initiated deletion of a message they prepared
> for you. If you were expecting this, no action needed. If this is
> unexpected, contact them via another channel."*

If the flag is off: no notification. Deletion completes silently.

#### 7.14.5 Long-delay passkey-only deletion (escape hatch — NEW v3)

For owners who forgot answers: requires only passkey assertion (no
answers).

- 90-day delay (vs 30 for answer-gated)
- **Recipient notification forced ON** (overrides per-circle opt-in;
  this is the cost of the escape hatch — visibility is mandatory)
- During delay, scheduler still fires normally
- Owner can cancel via passkey at any time within the 90 days
- After 90 days, circle purged

Flow:

1. Owner triggers "I forgot my answers and want to delete this
   circle".
2. UI shows: *"Because you cannot prove answer-knowledge, this
   deletion takes 90 days and your recipients will be notified now.
   You can cancel at any time within the 90 days using your
   passkey."*
3. Owner confirms via passkey assertion.
4. `delete_pending_at = now`, `delete_initiated_via =
   "passkey_long_delay"`,
   `delete_purge_at = max(now + 90d, scheduled_trigger_at + 7d)`,
   force-notify recipients.

For account-takeover-attackers: they need a passkey too (account
recovery in §7.12). If attacker uses this path, recipients are
notified — visibility maintained.

### 7.15 K_root rotation (revised in v3)

User-triggered. Useful when owner suspects browser compromise,
malicious extension, lost device.

1. Owner triggers "rotate keys".
2. UI confirms: *"This will require unwrapping and re-wrapping all
   your circle keys. You'll need to authenticate with each of your
   passkeys in turn. The operation may take a few seconds per
   circle."*
3. **Server generates one new `app_prf_salt_new = random(32)`**
   (NEW v3 — fixes the v2 sequencing bug).
4. For each active passkey (sequentially):
   a. Browser performs PRF assertion with **old** `APP_PRF_SALT`
      → `K_root_old`
   b. Browser performs PRF assertion with **new**
      `APP_PRF_SALT_new` → `K_root_new`
   c. For each `circle_owner_wraps` for this passkey: decrypt under
      `K_root_old`-derived `K_wrap`, re-encrypt under
      `K_root_new`-derived `K_wrap` with fresh HKDF salt
5. Atomically: server updates `users.app_prf_salt = new`, replaces
   all wraps.
6. Server appends `key_rotated` event to user audit log.

**Residual risk** (NEW v3 acknowledgment):

Rotation invalidates wraps for the **current** stored data. It does
not retroactively invalidate:

- Old DB backups containing pre-rotation wraps (anyone with the old
  `K_root` can still decrypt those)
- Already-exfiltrated `K_root` material in attacker's possession
  (rotation only changes future wraps)

Rotation is a forward-looking control. For full backup hygiene,
combine with periodic backup re-encryption — out of scope for this
design.

### 7.16 Heartbeat (NEW v3)

Replaces the v2 `last_legit_activity_at` ambiguity.

**Two timestamps in `users`:**

- `last_session_at` — updated on any successful authentication
  (login). Used for session timeout, audit. **Not** used for
  inactivity countdown.
- `last_heartbeat_at` — updated only on credential-asserted
  operations.

**Credential-asserted operations** (each implicitly resets
`last_heartbeat_at`):

- Any WebAuthn assertion (PRF or signing): creating a circle,
  adding a secret to a signed circle, modifying a circle (§7.14),
  rotating keys, registering/removing passkeys
- Any answer-typing operation that reaches canary verification:
  recovery via answers (§7.9), destructive op authorization
  (§7.14), delivery (only if owner is also a recipient — edge case)
- The "I'm here" link in inactivity reminder emails: link goes to
  the app and triggers a passkey assertion (or, for password-only
  owners, prompts to type ≥k answers for any of their circles)

**Operations that do NOT reset heartbeat:**

- Login alone (whether by password or passkey assertion just for
  sign-in)
- Viewing dashboard / browsing UI
- Account recovery completion (per §7.12)

**Reminder schedule:**

When `now - last_heartbeat_at > inactivity_threshold_days * 0.5`:
send reminder email at 50%, 75%, 90% of threshold. The reminder
includes the "I'm here" link.

**For password-only owners:**

The "I'm here" link prompts the owner to answer one randomly-chosen
question from any of their circles. The bundle does the same canary
verification. On success, `last_heartbeat_at` updates.

### 7.17 Migrating existing legacy-encrypted secrets

Out of scope. Existing secrets stay on the legacy scheme (after
the immediate env-var fix from implementation step 1) until owner
explicitly re-creates them in a circle.

## 8. Online rate limiting

Server-side rate limits exist on:

- Token discovery (random tokens being tried from any IP)
- Per-token attempt counter
- Account recovery initiation (one per 7 days)
- Failed answer submissions (per token, per source IP, per circle for
  destructive-op proofs)

These limits **only protect against attackers without a valid
delivery token**. Once a valid token is in attacker's hands, the
download-and-brute-force-offline attack is unblocked.

## 9. Honest framing of online rate limiting and link compromise

- **Stolen delivery link:** attacker fetches all circle data in one
  POST and brute-forces offline. Online rate limiting is
  ineffective. Effective cost equals DB theft scoped to one circle.
- **Token-discovery attack:** rate limited; 256-bit token entropy
  makes discovery infeasible.
- **DB theft:** offline brute-force on every circle.

## 10. Honest entropy framing

The often-cited cost `2^(k × min_entropy) × Argon2id_cost` is a
**target upper bound**, not an expected guarantee. Real attacker
cost is reduced by:

- **Easiest-k targeting**: attacker picks lowest-entropy k of n.
- **Alternates**: each opt-in alternate per question reduces effective
  entropy by `log2(n_alternates)`.
- **OSINT correlation**: questions about the same trip, person, or
  event are not independent.
- **Public personal data**: social media, leaked breach data, public
  records narrow the answer space.

**Strong question design is the load-bearing security control.** The
KDF and threshold raise the floor; question quality sets the
ceiling.

## 11. Answer normalization

Versioned per circle. `normalize_version` recorded in the manifest;
immutable for that circle.

### Version 1 pipeline (text type)

1. Unicode NFKC.
2. Locale-independent lowercase.
3. Strip diacritics: NFKD → drop `Mn` category → NFC.
4. Strip whitespace (all Unicode whitespace).
5. Strip punctuation (Unicode `P*` categories).
6. UTF-8 bytes → Argon2id.

### Type-specific normalizers (V1)

- `number`: NFKC, lowercase, map English number words to digits via
  curated dictionary, strip everything but `[0-9]`.
- `date`: behaves like `text`. **No permissive parsing.** Owner must
  embed explicit format in question text (e.g., "DD-MM-YYYY"). Type
  tag is purely a UI hint.
- `phone`: strip everything but `[0-9+]`; optional E.164.
- `name`: same as `text`.

### Out of scope

- Cross-alphabet transliteration
- Fuzzy matching

## 12. Question authoring guidelines

### 12.1 Format hints belong in the question

Quick-add chips: `[in English]`, `[only first name]`, `[YYYY format]`,
`[without spaces]`, `[digits only]`, `[DD-MM-YYYY]`.

### 12.2 Per-question type tags

Drives normalizer (§11) and inline hint UI.

### 12.3 Multiple acceptable answers

Opt-in. UI surfaces entropy cost.

### 12.4 "Type as recipient would" check at creation

After answer entry, owner retypes; UI compares normalized forms.

### 12.5 Quality warnings

Soft warnings for color/emotion/opinion words, missing format hints,
very short questions.

### 12.6 Threshold tiers

| Tier | Default | Visual |
|---|---|---|
| **Standard** (recommended) | k=4, n=6 | green |
| **Vault** | k=5, n=8 | green / "Strong" |
| **Convenience** | k=3, n=5 | **amber / "Weaker"** |
| ~~Express k=2~~ | — | **Removed in v2** |

### 12.7 KDF tier selection

| Tier | Argon2id | UI notes |
|---|---|---|
| **Standard** (default) | t=4, m=128 MiB, threads=1 | green |
| **Vault** | t=6, m=256 MiB, threads=2 | green / "Strong; recipients on weaker devices may need 5–10 seconds per attempt" |
| **Lite** | t=3, m=64 MiB, threads=1 | **amber / "Weaker — for very limited devices only"**; opt-in via separate flow |

### 12.8 Live normalization preview

Recipient sees "Will be checked as: …" as they type.

### 12.9 Combinatorial search transparency

After successful reconstruction (§7.8.6), recipient sees per-question
✓/✗. Before reconstruction, spinner only.

## 13. Static delivery bundle and bootstrap (revised in v3)

The recipient delivery flow runs on a separate origin from the app
server. Trigger emails contain content-addressable URLs:

```
https://deliver.example/v1/<bundle_hash>/?token=<TOKEN>
```

`<bundle_hash>` is `sha384-<base64url>` of the bundle's HTML body.

### 13.1 Bootstrap self-check

The HTML page contains a tiny inline bootstrap script (~50 lines,
audited per release). On load, it:

1. Reads `<bundle_hash>` from `window.location.pathname`
2. Re-fetches `window.location.pathname` via `fetch()`
3. Computes SHA-384 of the response body
4. Compares to expected hash from URL path
5. On mismatch: replaces page contents with an error message
   ("Bundle integrity check failed. Do not proceed.") and refuses
   to evaluate the rest of the bundle
6. On match: proceeds to evaluate the bundle, which loads further
   scripts via SRI-pinned `<script integrity="sha384-...">` tags

### 13.2 What the bootstrap defends against

- **Accidental tampering** (e.g., proxy injecting analytics)
- **Stale-cache poisoning** (an attacker who briefly served bad
  content; cache eviction would catch up)
- **Partial CDN compromise** where attacker can change one file but
  not the URL routing

### 13.3 What it does NOT defend against (honest disclaimer)

- **Full origin RCE** on `deliver.example` that serves modified
  HTML AND modified bootstrap. The bootstrap is part of the HTML
  it's verifying. If the attacker can rewrite the HTML, they can
  rewrite the bootstrap to skip the check.
- The only real defense against full origin RCE is **out-of-band
  verification by the recipient**: the URL in the email contains
  the bundle hash; the recipient (or someone who knew the sender)
  can compare to the known-good hash for the release the sender was
  on. This is best-effort; we surface the hash in the email and
  suggest recipients can ask family/friends to verify, but most
  recipients won't.

### 13.4 Operational

- Bundle releases are tagged. Each release has a unique
  `bundle_hash`. Old hashes remain servable indefinitely (so old
  trigger emails keep working).
- The static origin is separate from the app server, ideally on a
  CDN with immutable content storage.
- App server's delivery API is configured with CORS to allow the
  bundle's origin.
- Bundle code is open source and reviewable.

### 13.5 Public-key fetch caveat

The bundle fetches the manifest signing public key from the app
server. A full app-server RCE that swaps the public key defeats
manifest verification (the bundle accepts a forged manifest signed
with the attacker's key). The recipient-facing delivery integrity
warning (§7.8.3 step 8) is shown only on verification failure, not
on attacker-forged-and-passed verification.

The only fix for this is an external trust anchor (Certificate
Transparency-style log for owner public keys). Out of scope for v3.

## 14. Why not PAKE / OPAQUE

(Same five reasons as v2 §13, with the corrected rationale on
key-separation. Reproduced for self-containment.)

PAKE protocols (notably OPAQUE) would harden the "stolen delivery
link → offline brute force" gap by requiring multi-round server
participation, allowing per-attempt rate limiting.

We defer to a future version. Five reasons:

1. **Marginal benefit is narrow.** OPAQUE hardens link theft. It
   also can harden DB theft *if and only if* the server's
   OPAQUE/OPRF secret is kept outside the DB (HSM, env-only,
   separate KMS). With proper key separation, DB theft alone does
   not let an attacker simulate the server. With key-in-DB,
   simulation is trivial. So OPAQUE's value is bounded by both the
   link-theft threat *and* the operator's willingness to maintain
   separately-hosted key material.
2. **Composes awkwardly with Shamir k-of-n.** Standard PAKE is one
   password ↔ one secret. We have k correct of n. Threshold OPRF
   research exists but lacks production-grade libraries.
3. **Significant new cryptographic surface.** OPAQUE requires OPRF
   primitives, multi-round state machines, secure channel
   establishment. Bug history is poor.
4. **Server statefulness changes architecture.** Per-attempt
   server-side session state.
5. **The threat is moderate for this use case.** Trigger fires
   after weeks of inactivity. The link goes to the recipient's
   email. If the recipient's email is compromised, they likely have
   bigger problems than just our link.

**Reconsider when:** evidence of real-world attacks on stolen
delivery links; mature audited threshold-OPRF library for Go and
JS/WASM; operator threat model that justifies HSM-grade key
separation cost.

## 15. What the server stores in plaintext

- User accounts: email, password hash, `app_prf_salt`, secondary
  email, `last_session_at`, `last_heartbeat_at`,
  `inactivity_threshold_days`, `reminders_enabled`
- Passkeys: credential IDs, public keys (incl. tombstoned),
  `is_active`, `prf_supported`
- Recipients: names, email addresses
- Question text, type, KDF salt per question; KDF salt per alternate
- AES nonces, HKDF salts, KDF parameters
- Manifest JSON, manifest signature, WebAuthn assertion auxiliaries
  (signed circles only)
- Delivery token state and metadata (token hash, not raw)
- Account recovery request state
- Audit log entries
- Tombstone metadata (`delete_pending_at`, `delete_purge_at`,
  `delete_initiated_via`, `notify_recipients_on_delete`)

## 16. Open questions

- **`owner_intro` Markdown subset:** plain text only, or restricted
  Markdown (links rendered as plain text, no HTML)? Plain text is
  safer; restricted Markdown is friendlier. Default to plain in v3
  pending product decision.
- **Multi-recipient circles:** UX for "this question must be
  answerable by all members of this circle". v3 may default to one
  recipient per circle and expose multi-recipient as advanced.
- **Owner-side backup export:** sealed offline copy encrypted with a
  passphrase. Useful but adds attack surface.
- **CT-style log for owner public keys:** would close the residual
  hot-RCE-with-public-key-tampering gap (§13.5). Out of scope for
  v3; considered for v4.
- **K_root rotation cadence:** §7.15 is user-triggered. Should there
  be event-driven nudges (new device login, suspicious activity)?
- **`owner_intro` length cap:** without a cap, manifest could grow
  large. Cap at e.g. 4 KB.
- **Delivery bundle update process:** how do existing trigger
  emails referencing old bundle hashes coexist with bug-fix
  releases? Old bundles servable indefinitely, but security fixes
  may need recall. Out of scope for v3.

## 17. Implementation order

Each step is independently shippable.

1. **Replace hardcoded master key with env-var-derived key.**
   Independent fix to current scheme. Existing secrets continue to
   work.
2. **Add WebAuthn PRF support.** Store `prf_supported` flag.
3. **Schema migrations.** All v3 tables, including tombstone
   fields, hashed delivery tokens, dynamic `delete_purge_at`,
   `app_prf_salt`, `last_heartbeat_at` / `last_session_at`,
   `circle_audit`, `kdf_salt` on `circle_envelope_alternates`.
4. **Crypto library, browser side.** Argon2id (WASM, with the three
   named tiers; no client-side benchmark), AES-GCM and AES-CTR
   (WebCrypto), Shamir SSS, normalization pipeline, HKDF, PRF
   helpers, combinatorial search Web Worker (with debounce + button
   fallback + mobile detection).
5. **Crypto library, server side.** WebAuthn assertion
   verification per §5.3 with full check list, AAD construction,
   per-envelope KDF parameter handling, KDF floor enforcement.
6. **Owner password-only flow** (§7.10).
7. **Owner passkey mode** (§7.3 with manifest signing including
   `owner_intro`, per-passkey PRF ceremonies).
8. **Static delivery bundle on a separate origin**, with content-
   addressable URLs and bootstrap self-check (§13).
9. **Recipient delivery flow** end-to-end with signed branch (§7.8.3),
   unsigned branch (§7.8.4), combinatorial search with debounce
   (§7.8.5).
10. **Owner recovery via answers** (§7.9).
11. **Account recovery** (§7.12) with 48-h delay, dual notification,
    recovery-doesn't-touch-heartbeat.
12. **Destructive operations** with full re-encryption mechanics per
    §7.14.2; dynamic tombstone window per §7.14.3; opt-in recipient
    notification per §7.14.4; long-delay passkey-only escape hatch
    per §7.14.5.
13. **K_root rotation** (§7.15) with single-salt sequencing.
14. **Heartbeat semantics** (§7.16) with reminder emails and the
    "I'm here" link.
15. Question template library and tiered-mode UI.

## Appendix: notes for challengers

If you are reviewing this document adversarially, please consider:

- **Re-encryption mechanics (§7.14.2):** are the per-operation
  flows correct and sufficient? Are there destructive ops we
  missed? Does the answer-proof reuse window (1 hour for
  account-level ops) create exploitable race conditions?
- **Dynamic tombstone window (§7.14.3):** does
  `max(now+30d, scheduled_trigger+7d)` correctly handle edge cases
  like inactivity threshold being changed (which is itself
  destructive — does the new threshold apply to existing pending
  deletions)?
- **Bootstrap self-check (§13.1–13.3):** is the honesty disclaimer
  in §13.3 sufficient? Is there a more practical defense against
  full origin RCE we should adopt?
- **Heartbeat semantics (§7.16):** does the "credential-asserted
  operation = heartbeat" definition cover all realistic active-user
  patterns? Is there a way for a session-thief or recovered-account
  attacker to forge a heartbeat without passkey assertion or
  answer typing?
- **Unsigned-delivery branch (§7.8.4):** is the warning strong
  enough to deter recipient harm without scaring legitimate
  password-only deliveries into being deleted?
- **WebAuthn verification (§5.3):** all checks correctly listed?
  Is the signature counter policy (warn but don't reject) the right
  call for our use case?
- **`owner_intro` rendering:** is plain text the right default?
  What about phishing via crafted intro text ("To prove you're the
  recipient, click [malicious link]")? Should the UI strip URLs
  from the displayed intro?
- **Long-delay escape hatch (§7.14.5):** does forcing recipient
  notification create privacy harm in legitimate "I just want to
  delete this" scenarios? Is 90 days the right delay?
- **Manifest re-sign elimination (§7.4):** does removing
  `linked_secret_ids` from the signed manifest open any practical
  attack? Specifically: can an attacker who can write to the DB
  inject `circle_secret_keys` rows that decrypt to attacker-chosen
  plaintext under an existing `K_circle`? (We claim no; the AAD
  binds owner_id and prevents this without `K_circle`. Verify.)
- **KDF tiers (§5.1, §12.7):** are the three named tiers (Lite /
  Standard / Vault) the right granularity? Should there be a
  fourth (e.g., "Mobile" with reduced memory)?
- **Heartbeat reminder cadence (§7.16):** are 50% / 75% / 90%
  reminders sufficient? Should there be a final last-chance
  reminder at 99%?
- **Performance:** with `n=8, k=5` and Vault Argon2id (256 MiB,
  t=6), is the combinatorial search at delivery (§7.8.5) realistic
  on mid-range mobile devices? Worst case `C(8,5)=56` reconstructions
  with 8 cached Argon2id derivations (one-time cost ~5s on slow
  device). Subsequent attempts are cache-hits. Acceptable?

We welcome counter-examples and concrete attack scenarios; please
file them as `secret-encryption-challenger-v3-X.md` in `docs/`.
