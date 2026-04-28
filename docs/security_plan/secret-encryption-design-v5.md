# Secret Encryption — Design (v5)

> **Status:** design proposal, ready for adversarial review. Supersedes
> v4 (`secret-encryption-design-v4.md`, retained as a historical
> record). Incorporates fixes for issues raised in challenger reviews
> v0.1, v0.2, v1.1, v1.2, v2.1, v2.2, v3.1, v3.2, v4.1, and v4.2 (all
> retained as `*-challenger-*.md`). The current implementation uses a
> hardcoded master key (see `internal/crypto/crypto.go` and
> `internal/web/handlers/secrets.go:714`); this document describes the
> replacement architecture.

## Changes from v4 (summary)

For challengers comparing against v4:

**Architectural shift:**

- **Passkey at registration is mandatory.** Password-only mode is
  removed. This eliminates ~250 lines of complexity (unsigned
  delivery branch, unsigned-to-signed upgrade, password-only
  heartbeat) and closes the v4.1 #9 product-safety-floor concern.
  Registration is now a two-step ceremony (email/password, then
  passkey) with strong nudge to pair a second device immediately.
- **Second-device pairing via QR code** (§7.2). New flow lets the
  owner enroll a backup passkey on a different device by scanning
  a short-lived QR code from the primary device.
- **Password retained for sign-in only**, not for crypto operations
  and not heartbeat-eligible (§7.14). Closes the password-thief
  delays-delivery vector that v4 documented as accepted weakness.
- **All circles are signed.** No `is_signed=0` branch anywhere in
  the design. Manifest verification at delivery is unconditional.

**Critical bug fixes from v4.1/v4.2:**

- **Recovery-enrolled passkey never resets heartbeat by itself**
  (§7.11, §7.14). Closes the v4.2 #1 dummy-circle exploit. Real
  state field `passkeys.enrolled_via_recovery`, cleared only by
  canary-verified answer-typing on an existing circle.
- **Default-on `answer:N` wrap storage at circle creation** (§7.6).
  Threshold/KDF changes use stored wraps; owners only see the
  v4.2 #2 lockout if they explicitly opted out AND forgot answers.
- **Comprehensive CSP rewrite** (§13.1). No `'self'` for scripts or
  styles; SRI on every script and stylesheet; CSS-keylogging vector
  closed (v4.2 #3). Plus restrictive defaults for `img-src`,
  `connect-src`, `form-action`, `frame-ancestors`, `base-uri`.
- **Unicode normalization for `owner_intro`** at signing time
  (§5.3). Strips bidi controls, zero-width chars, format chars.
  Plus layout containment and sticky banner so even surviving
  unusual characters can't push the identity banner off-screen
  (v4.1 #7, v4.2 #4).
- **Threat-table wording corrected** (§4). The "RCE swaps public
  key → recipient sees warning" claim was wrong; v5 says no
  recipient-facing warning is possible in that case (v4.1 #2).
- **Tombstoned passkeys clear `prf_salt`** (§7.4). Wraps are
  deleted on tombstone, so PRF salt is no longer needed; only
  `public_key` is retained for past manifest verification
  (v4.1 #3).
- **Per-operation alternate handling spelled out** (§7.12.2). When
  KDF or threshold change, all primary AND alternate shares are
  regenerated and rehashed (v4.1 #4).
- **Completeness gap mitigation reworded** (§1, §7.7). Drop the
  weak "split into multiple circles" suggestion; just acknowledge
  the gap as accepted residual (v4.1 #8).

## 1. Goals

1. **The server cannot read user secrets at rest.** A stolen DB —
   even with the server source code — is not enough to decrypt any
   secret. The only path to plaintext is the recipient (or owner
   during recovery) typing enough correct answers, forcing offline
   brute-force bounded by Argon2id cost and answer entropy.
2. **Recipients can decrypt without prior knowledge of the
   service.** No registration, no passkey, no prior visit.
3. **Decryption is gated by shared knowledge.** Owner-set personal
   questions in a Shamir k-of-n threshold.
4. **The owner can re-use questions across circles.**
5. **Loss of a single passkey is recoverable** via either a backup
   passkey (the recommended path) or via the answer-based recovery
   flow recipients use.
6. **Account takeover cannot silently destroy or pause pending
   deliveries.** Destructive operations require answer proof
   (§7.12). Heartbeat resets require credentials that existed
   before the takeover (§7.14).

### What goal #1 does **not** promise

A live RCE attacker can serve malicious JS to a legitimate owner or
recipient and exfiltrate plaintext, answers, or `K_root` during
normal use. We mitigate via the static delivery bundle on a separate
origin (§13) but cannot fully eliminate this when the owner uses the
app server's web interface.

### Known integrity gap

A DB attacker can silently **omit** individual `circle_secret_keys`
rows from a recipient's delivery. Recipients receive fewer secrets
than the owner intended, with no cryptographic warning. AAD on
`wrapped_K_S` prevents injection or modification of secrets across
circles, but does not provide completeness. Accepted residual.

## 2. Non-goals

- Time-released decryption.
- Post-quantum security.
- Protection against a recipient who already knows all answers.
- PAKE-style server-mediated answer verification (§14).
- **Password-only operation.** Removed in v5: a passkey is required
  to create or use circles. Password remains for account sign-in
  only.
- Defense against full hot RCE that also tampers with the static
  delivery bundle origin and public-key fetch.
- Cryptographic completeness of the secret list per circle.

## 3. Terminology

| Term | Meaning |
|---|---|
| **Owner** | Authenticates via passkey (required for crypto) or password (sign-in only). Creates secrets, circles, questions. |
| **Recipient** | Receives secrets if owner becomes inactive. No account, no passkey, no prior visit. |
| **Secret** | Data the owner wants delivered. Plaintext exists only in the owner's browser at upload, and the recipient's browser at delivery. |
| **Circle** | A set of personal questions plus an associated `K_circle`. Includes one or more recipients sharing the same expected knowledge. |
| **Envelope** | The set of CTR-encrypted Shamir shares (one per question, plus optional alternates) and the AES-GCM canary. |
| **Canary** | AES-GCM-authenticated short blob encrypted under `K_circle`. The only mechanism by which the recipient (or owner during recovery) verifies correct reconstruction. |
| **Manifest** | Owner-signed JSON describing every cryptographic and displayed parameter of the circle, including the owner intro text. |
| **K_S** | Per-secret random key (32 bytes). Encrypts the secret payload. |
| **K_circle** | Per-circle random key (32 bytes). Wraps `K_S`; recovered by Shamir + canary. |
| **K_root** | Per-passkey root key. Derived from one PRF call per session per passkey using that passkey's own `prf_salt`. |
| **prf_salt** | Per-passkey 32-byte value stored in `passkeys.prf_salt`. Cleared when the passkey is tombstoned. |
| **PRF** | WebAuthn `prf` extension (CTAP2 `hmac-secret`). One or two salts per assertion. |
| **Tombstoned passkey** | A passkey with `is_active=0`. Sign-in disallowed; `public_key` retained for past manifest verification; `prf_salt` cleared. |
| **Recovery-enrolled passkey** | A passkey added via the §7.11 lost-all-passkeys recovery flow. `enrolled_via_recovery=1` until proven by answer-typing on an existing circle. |
| **Destructive operation** | Any operation that reduces deliverability or correctness. Requires answer proof (§7.12). |
| **Heartbeat** | Implicit, automatic update of `last_heartbeat_at` on credential-asserted operations. |
| **QR pairing** | Short-lived QR-code-mediated handoff that lets the owner enroll a passkey on a different device while logged in on the primary (§7.2). |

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
| **DB thief** (cold) | Reads all data offline; can simulate server | Offline brute-force on answers; cost bounded by Argon2id × entropy (target, not guarantee — see §10). Can also silently omit `circle_secret_keys` rows — accepted gap (§1). |
| **Email/link thief** | Has a valid delivery token | Online rate limit slows token discovery; once link held, attacker downloads bundle and brute-forces offline (§9). |
| **Authenticated session thief** | Owner's session cookie | Cannot trigger PRF. Cannot read circle data without typing answers. Can initiate account recovery (subject to §7.11 protections). |
| **Account-recovery attacker** (controls primary email + owner deceased) | Completes recovery + enrolls a passkey after 48 h | Cannot read secrets without answers. Cannot silently destroy pending deliveries (§7.12). **Cannot extend heartbeat** — recovery-enrolled passkeys do not reset heartbeat until proven by answer-typing (§7.14). |
| **Password thief** | Has owner's password (phishing, breach reuse) | Can sign in to dashboard. Cannot perform any crypto operation (those require passkey PRF). Cannot reset heartbeat (sign-in alone does not). Cannot perform destructive ops (those require answer proof). |
| **Malicious server JS** (RCE on app server) | Ships arbitrary code via app origin | Owner sessions exposed (can exfiltrate `K_root`, plaintext, answers). Recipient delivery bundle on **separate origin** (§13). **Caveat:** bundle fetches manifest signing public key from app server — full RCE that swaps the public key produces a forged manifest signed by an attacker key. The bundle's signature verification will succeed against the swapped key. **No recipient-facing warning is possible in this case.** Closed only by external trust anchor (deferred to v6+). |
| **Hot RCE with origin tampering** (full pipeline) | Compromises app + bundle origins + public-key fetch | No defense. Documented residual risk. |
| **Network MITM (post-TLS)** | Modifies in-flight traffic | Can DoS heartbeats / corrupt envelope uploads. Cannot recover plaintext. |
| **Compelled disclosure** | Subpoena | Server holds no decryption keys. Same as DB theft. |
| **Malicious recipient** | Has envelope, knows some answers | Decrypts their own delivery (intended). Cannot share before trigger. |

### Out of scope

- Owner-device compromise (passkey + browser RCE on owner's machine).
- Recipient-mailbox compromise + recipient knowledge.
- Quantum adversaries.

### Accepted residual risks

1. **Secret-list completeness:** DB attacker can omit individual
   secrets from a recipient's delivery. No mitigation in v5.
2. **Hot RCE with full pipeline tampering:** if the attacker
   compromises both the app origin and the static bundle origin
   (and the public-key fetch), no defense.
3. **Targeted OSINT-augmented brute force on low-entropy answers:**
   strong question design is the only real defense.
4. **Account recovery completion by an attacker who controls the
   primary email AND no secondary email is configured.** The 48-h
   delay and dual-channel notification are the only defenses; both
   are bypassed in this single-channel scenario. Mitigated by
   strongly recommending secondary email at registration.

## 5. Cryptographic primitives

| Use | Primitive | Parameters |
|---|---|---|
| Symmetric encryption (most uses) | AES-256-GCM | 96-bit nonce (random), 128-bit tag, AAD always populated (§5.2) |
| Share encryption | AES-256-CTR | 128-bit nonce (random); integrity via manifest envelope-hash binding (§5.3) |
| KDF from low-entropy answers | Argon2id | Default: `time=4, memory=128 MiB, threads=1`. See §5.1. |
| Threshold sharing | Shamir Secret Sharing | byte-wise GF(2^8); 32-byte secret → N 32-byte shares (Hashicorp Vault `shamir.go` convention) |
| Owner-side root key derivation | WebAuthn `prf` | salt = `passkeys.prf_salt` (per-passkey, 32 bytes); one assertion per session per passkey. Output is `K_root[passkey_id]`. |
| Wrap-key derivation from K_root | HKDF-SHA256 | per-wrap salt + info string (§5.4) |
| Manifest signing | WebAuthn assertion | full assertion verification per §5.3 |
| Random number generation | `crypto/rand` (server) and `crypto.getRandomValues` (browser) | all keys, salts, nonces |
| Token storage | SHA-256 | tokens hashed at rest |
| Bundle integrity | SHA-384 | content-addressable URL + bootstrap self-check (§13) |
| Owner-intro normalization | Unicode NFKC + character class filter | applied at signing time (§5.3) |

### 5.1 KDF tier policy

Three named tiers:

| Tier | time | memory | threads | UI label |
|---|---|---|---|---|
| **Lite** | 3 | 64 MiB | 1 | Amber "Weaker — for very limited devices only"; opt-in only via separate flow with `acknowledge_lite_mode=true` |
| **Standard** (default) | 4 | 128 MiB | 1 | Green "Recommended" |
| **Vault** | 6 | 256 MiB | 2 | Green "Strong"; warns about recipient device load |

Server enforcement:
- Reject creation if `kdf_tier_label = "Lite"` AND no
  `"acknowledge_lite_mode": true`.
- Reject if `kdf_time < 4` OR `kdf_memory_kib < 131072` AND no
  `"acknowledge_lite_mode": true`.
- Reject below absolute floor (`time<3` or `memory<65536`) regardless.
- Reject if `kdf_tier_label` and actual params disagree.

### 5.2 AAD format

```
"v5|" + role + "|" + sorted_kv_pairs
```

```
secret_payload:    owner_id, secret_id, version=v5
wrapped_K_S:       owner_id, circle_id, secret_id, version=v5
canary:            owner_id, circle_id, threshold_k, normalize_version,
                   kdf_params_hash, recipients_hash, question_set_hash,
                   version=v5
owner_wrap:        owner_id, circle_id, passkey_id, wrap_kind, version=v5
```

Where:
- `kdf_params_hash = SHA256("time=T|memory_kib=M|threads=R")`
- `recipients_hash = SHA256(JCS-canonicalized lowercase email list)`
- `question_set_hash = SHA256(JCS-canonicalized question array — see §5.3)`

### 5.3 Manifest scope and signing

Every circle is signed. There is no unsigned circle in v5.

```json
{
  "version": "v5",
  "circle_id": "uuid",
  "owner_id": "uuid",
  "owner_email": "owner@example",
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
  "owner_intro": "plain-text intro, normalized, max 4 KiB"
}
```

#### `owner_intro` normalization (NEW v5)

Browser normalizes the intro before canonicalization for signing:

1. Unicode NFKC.
2. **Strip Unicode bidi control characters**: U+202A–U+202E,
   U+2066–U+2069.
3. **Strip zero-width characters**: U+200B–U+200F, U+FEFF.
4. **Strip other Unicode `Cf` category** (format) characters.
5. Cap consecutive newlines at 2.
6. Cap total length at 4 KiB after normalization.

The bundle additionally:

- Renders intro via `textContent` (no HTML interpretation).
- Wraps intro in a fixed-height scrollable container (`max-height:
  200px; overflow: auto`).
- Anchors the sender-identity banner with `position: sticky` so it
  remains visible regardless of intro contents.
- Highlights any character in the Unicode confusables list with a
  yellow underline + tooltip ("unusual character").

#### `envelope_hash` definition

```
envelope_hash = SHA256(
  utf8("v5|envelope_hash|") ||
  utf8(circle_id) || utf8("|") ||
  utf8(question_index) || utf8("|") ||
  utf8(alternate_index_or_zero) || utf8("|") ||
  base64url(nonce) || utf8("|") ||
  base64url(ciphertext)
)
```

#### WebAuthn assertion signing & verification

(Unchanged from v4 §5.3; full assertion verification per WebAuthn
spec.)

**On any verification failure: FAIL CLOSED.** Display the
integrity-failure message; do not prompt for answers. Every circle
in v5 is signed, so there is no fallback branch.

### 5.4 HKDF info-string format

```
K_wrap = HKDF-SHA256(
  ikm = K_root,
  salt = 32 random bytes (per-wrap, stored alongside ciphertext),
  info = "v5|wrap|" + circle_id + "|" + wrap_kind,
  L = 32 bytes
)
```

`wrap_kind` ∈ {`K_circle`, `answer:N`}.

## 6. Data model

Logical schema. v5 changes noted.

### `users`

| Column | Type | Notes |
|---|---|---|
| `id` | TEXT (uuid) | PK |
| `email` | TEXT | unique |
| `password_hash` | TEXT | sign-in only; not used for crypto |
| `secondary_email` | TEXT NULL | for recovery dual-notification; **strongly recommended at registration** |
| `last_session_at` | INTEGER | updated on any successful login |
| `last_heartbeat_at` | INTEGER | updated only on credential-asserted operations (§7.14) |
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
| `prf_salt` | BLOB (32) NULL | NULL after tombstone (v5: cleared on tombstone) |
| `is_active` | INTEGER (bool) | 0 = tombstoned |
| `enrolled_via_recovery` | INTEGER (bool) | **NEW v5**: 1 if added via §7.11 recovery flow; cleared by canary-verified answer-typing on an existing circle |
| `device_label` | TEXT | user-supplied name ("Phone", "Laptop", "YubiKey-Safe") |
| `created_at` | INTEGER | |
| `tombstoned_at` | INTEGER NULL | |

### `circles`

(Same as v4 except `is_signed` column is **removed** — every circle
is signed.)

| Column | Type | Notes |
|---|---|---|
| `id` | TEXT (uuid) | PK |
| `owner_id` | TEXT | FK |
| `name` | TEXT | display only |
| `threshold_k` | INTEGER | server-enforced ≥3 (≥4 default) |
| `normalize_version` | INTEGER | §11 |
| `kdf_time`, `kdf_memory_kib`, `kdf_threads` | INTEGER | server-enforced per §5.1 |
| `kdf_tier_label` | TEXT | `Lite` / `Standard` / `Vault` |
| `manifest_json` | TEXT | JCS-canonicalized |
| `manifest_signature` | BLOB | WebAuthn signature |
| `signing_passkey_id` | TEXT | FK; passkey may be tombstoned |
| `manifest_sig_clientdata` | BLOB | |
| `manifest_sig_authdata` | BLOB | |
| `delete_pending_at` | INTEGER NULL | |
| `delete_purge_at` | INTEGER NULL | |
| `delete_initiated_via` | TEXT NULL | |
| `notify_recipients_on_delete` | INTEGER (bool) | default 0 |
| `created_at` | INTEGER | |

### `circle_questions`, `circle_envelopes`, `circle_envelope_alternates`, `circle_canary`, `circle_secret_keys`, `circle_owner_wraps`, `recipients`, `circle_recipients`, `delivery_tokens`, `account_recovery_requests`, `circle_audit`

Unchanged from v4 except:

- `circle_owner_wraps`: a fully-populated v5 circle includes
  `K_circle` wrap **and** `answer:N` wraps for all `N` per active
  passkey (default-on storage per §7.6).

### `device_pairing_tokens` (NEW v5)

For QR-based second-device enrollment (§7.2).

| Column | Type | Notes |
|---|---|---|
| `token_hash` | BLOB (32) | PK; `SHA256(raw_token)` |
| `owner_id` | TEXT | FK |
| `state` | TEXT | `active` / `consumed` / `expired` / `revoked` |
| `created_at` | INTEGER | |
| `expires_at` | INTEGER | `created_at + 5 minutes` |
| `consumed_by_passkey_id` | TEXT NULL | |
| `creating_session_id` | TEXT | for revocation if primary device session ends |

## 7. Flows

### 7.1 Registration with mandatory passkey (NEW v5)

A two-step registration ceremony. The user cannot complete account
creation without enrolling at least one passkey.

**Step 1: email + password**
1. User enters email + chooses a password.
2. Server creates the user row with `last_heartbeat_at = NULL`
   (heartbeat clock starts only after a circle exists).
3. Server emails verification link to confirm email ownership.

**Step 2: mandatory passkey enrollment**
4. After email verification, the user is presented with the passkey
   enrollment page. Educational copy:

   > **Set up your secure key**
   >
   > Your messages are protected by a passkey on this device.
   > Without it, no one — including this service — can read your
   > messages.
   >
   > **Choose:** A passkey on this device (recommended) using your
   > fingerprint, face, or PIN. Or a hardware security key
   > (YubiKey, etc.).
   >
   > [Set up passkey now]   [Why is this required?]

   "Why is this required?" expands to a plain-language explanation
   of the dead-man's switch design and why passkeys are necessary.

5. Browser performs WebAuthn registration. PRF extension required;
   if the authenticator does not support PRF, registration is
   refused with a clear message: *"This authenticator can't be used
   here because it doesn't support the cryptographic feature we
   need. Try a different device or hardware key."*
6. On success: server stores passkey row with
   `prf_salt = random(32)`, `enrolled_via_recovery = 0`.

**Step 3: strongly nudged — pair a backup device**

7. After successful first passkey, the user is shown:

   > **Add a backup device (highly recommended)**
   >
   > If you only have one passkey and lose this device, recovering
   > your account takes 48 hours and may require remembering
   > personal answers. Adding a second device now (your phone, your
   > laptop, or a hardware key in a safe place) means losing one
   > device doesn't lock you out.
   >
   > [Add a backup device]   [Skip for now (you can add later)]

8. If "Add a backup device" → §7.2 QR pairing flow.
9. If "Skip" → user lands on dashboard, but a persistent banner
   reminds them at every login until at least 2 active passkeys
   exist.

### 7.2 Second-device pairing via QR code (NEW v5)

Allows a user logged in on the primary device (with at least one
existing passkey) to enroll a passkey on a different device by
scanning a QR code.

**On primary device:**

1. Owner clicks "Add a device" or follows the registration nudge.
2. Owner authenticates with an existing passkey (fresh PRF
   assertion required to prevent stale-session pairing).
3. Server generates `raw_token = random(32)`, stores
   `SHA256(raw_token)` in `device_pairing_tokens` with
   `expires_at = now + 5 minutes`, state `active`,
   `creating_session_id = current session`.
4. Browser displays a QR code encoding:

   ```
   https://app.example.com/pair/<base64url(raw_token)>
   ```

   Plus on-screen instructions: "Scan with your other device's
   camera, or open this link in any browser on it."

**On secondary device:**

5. Owner opens the URL on the new device.
6. Page displays:

   > **Add this device to [owner.email]'s account**
   >
   > You're about to enroll this device as a backup passkey for the
   > account `[owner.email]`. This pairing was started 30 seconds
   > ago on another device; it expires in 4 minutes 30 seconds.
   >
   > [Continue]   [Cancel]

7. On Continue, server validates the token (state `active`, not
   expired). If valid → server begins WebAuthn registration
   ceremony for the same `owner_id` as the token's owner.
8. New device performs WebAuthn registration. PRF support required.
9. On success: server stores new passkey row, sets `prf_salt =
   random(32)`, `enrolled_via_recovery = 0`. Marks pairing token
   `consumed`, sets `consumed_by_passkey_id = new passkey id`.

**On primary device (after pairing):**

10. The primary device polls the server. On detecting the token is
    consumed:
    a. PRF assertion on existing passkey → `K_root_old`
    b. PRF assertion on new passkey would normally require
       physical presence on new device. Instead: owner is offered
       to perform the wrap-creation ceremony either:
       - Now, on the new device (one-time interruption)
       - Later, via the §7.3 "wrap existing data for this passkey"
         flow when the new device is next active
    c. Server appends audit event.

If pairing window expires before consumption: token marked
`expired`; primary device shows "QR code expired, generate a new
one".

If primary device session ends before consumption: token also
marked `revoked`.

### 7.3 Adding wraps for a passkey that lacks them

When a new passkey was added without immediately wrapping circle
keys (e.g., QR-paired device went offline before wrap-creation), the
owner can later run:

1. Authenticate with both passkeys (existing one for unwrapping,
   new one for re-wrapping).
2. PRF assertion on existing passkey → `K_root_old`.
3. PRF assertion on new passkey → `K_root_new`.
4. For each `circle_owner_wraps` row with `passkey_id = existing
   passkey`: decrypt under `K_root_old`-derived `K_wrap`,
   re-encrypt under `K_root_new`-derived `K_wrap` with fresh HKDF
   salt, insert new row with `passkey_id = new passkey`.
5. Server appends per-circle audit events; updates
   `last_heartbeat_at` (this is a normal credential-asserted
   operation, not recovery).

### 7.4 Tombstoning a passkey

1. Owner triggers "remove this device".
2. UI refuses if it's the only active passkey OR if removing it
   would orphan all `circle_owner_wraps` (no other passkey holds
   wraps for some circle).
3. Otherwise: `is_active = 0`, `tombstoned_at = now`,
   **`prf_salt = NULL`** (cleared in v5; no longer needed since
   wraps are gone).
4. Server deletes `circle_owner_wraps` for this passkey.
5. Public key retained for past manifest verification (the
   tombstoned passkey may be the `signing_passkey_id` for some
   circles; tombstone does not break delivery).

### 7.5 Creating a secret

1. Owner enters secret plaintext `P`.
2. Browser generates `K_S = random(32)`.
3. Browser computes `C_S = AES-GCM(P, K_S, random_nonce, AAD)`.
4. Browser uploads `C_S`. Server stores in `secrets`.
5. Flow continues into §7.6 (new circle) or §7.7 (existing).
6. Browser updates `last_heartbeat_at` (PRF assertion happens in
   §7.6/§7.7).

### 7.6 Creating a new circle

1. Owner adds questions (UI: type tag per question, format-hint
   chips, optional alternates, owner-intro text, KDF tier selector
   defaulting to Standard).
2. Owner enters answer(s); UI normalizes (§11) and shows preview.
3. UI runs "type as recipient would" check (§12.4).
4. **Default-on `answer:N` wrap storage prompt:**

   > Store your answers (encrypted under your passkey) so you can
   > modify this circle later without re-typing? **Recommended —
   > makes future maintenance much easier.**
   >
   > [☑ Store answer wraps]   [I prefer not to (I accept future
   > re-typing)]

   Default checked. Owner can opt out for privacy.

5. Browser generates per-question `salt_i = random(16)` (and per
   alternate).
6. Browser derives `H_i = Argon2id(A_i', salt_i, kdf_params)` for
   each answer (and each alternate).
7. Browser generates `K_circle = random(32)`.
8. Browser performs Shamir(k, n) → shares `S_1..S_n`.
9. Browser computes envelope: `E_i = AES-CTR(S_i, H_i,
   random_nonce)`. Alternates: same `S_i`, different `H_i`.
10. Browser computes `envelope_hash` per §5.3 for each share + each
    alternate.
11. Browser computes canary: `V = AES-GCM("CANARY-V5" || circle_id,
    K_circle, random_nonce, AAD)`.
12. Browser builds JCS-canonicalized `manifest_json` per §5.3,
    including normalized `owner_intro`.
13. Browser performs WebAuthn assertion with `challenge =
    SHA256(manifest_bytes_canonical)`.
14. Browser performs **one PRF assertion per active enrolled
    passkey** sequentially. For each:
    a. PRF → `K_root[passkey_id]`
    b. Derive `K_wrap` for `K_circle` via HKDF
    c. `W = AES-GCM(K_circle, K_wrap, random_nonce, AAD)`
    d. **If owner opted in (default):** also derive `K_wrap` for
       each `answer:N` and wrap `A_i'` (normalized answer)
       under it. Stored in `circle_owner_wraps` with `wrap_kind =
       "answer:N"`.
15. Browser uploads atomically. Server inserts rows; runs KDF tier
    enforcement per §5.1.
16. Browser zeroes all sensitive material.
17. Server appends `created` event to `circle_audit`. Updates
    `last_heartbeat_at`.

### 7.7 Adding a secret to an existing circle

**No manifest re-sign required.** Adding a secret extends
`circle_secret_keys`; integrity of the binding is provided by AAD
on `wrapped_K_S`.

**Accepted gap:** the manifest does not bind the secret list. A DB
attacker can silently delete `circle_secret_keys` rows; recipients
receive fewer secrets without a cryptographic warning. AAD prevents
injection or modification, not omission.

Flow:
1. Owner enters secret per §7.5 → `K_S` in memory.
2. Owner picks circle.
3. Browser fetches `K_circle` owner-wrap for the active passkey;
   PRF assertion if not in session → `K_root` → `K_wrap`.
4. Browser unwraps `K_circle`.
5. Browser computes `W = AES-GCM(K_S, K_circle, nonce, AAD)`.
6. Browser uploads `W`. Server inserts in `circle_secret_keys`.
7. Browser zeroes.
8. Server appends `secret_added` event; updates
   `last_heartbeat_at`.

### 7.8 Adding a recipient to a new circle that re-uses some questions

1. Owner picks "create new circle, re-using questions from circle
   X".
2. UI shows X's questions with checkboxes; owner ticks re-use,
   enters new questions + answers.
3. Browser fetches `K_circle` and `answer:N` owner-wraps for the
   re-used questions (per the active passkey).
4. PRF assertion if not in session → `K_root`.
5. Browser unwraps the re-used answers. (If owner opted out of
   wrap storage at original creation, fallback prompts for
   re-typing the re-used answers.)
6. Owner provides new answers in the form.
7. Proceeds as §7.6 with the combined answer set, producing a new
   circle with new `K_circle_new`, new envelope, new canary, new
   manifest signature.
8. New `circle_secret_keys` rows wrap any selected pre-existing
   `K_S` values under the new `K_circle_new`.

### 7.9 Delivery to a recipient

(Largely unchanged from v4; simplified because no unsigned branch
exists.)

Trigger email contains:

```
https://deliver.example/v1/<bundle_hash>/?token=<TOKEN>
```

Where `<bundle_hash>` is `sha384-<base64url>` of the bundle's HTML
body, in the URL path **between `/v1/` and `/?`**.

#### 7.9.1 Pre-Begin (generic landing page)

1. Recipient opens URL. Static landing page loads from CDN with
   strict CSP (§13). Page contains inline bootstrap script,
   generic intro text, single "Begin" button.
2. Bootstrap performs self-check (§13.1).
3. **No state transition.**

#### 7.9.2 Begin (explicit user gesture)

4. Recipient clicks "Begin" → `POST /v1/begin/<token>`. Server
   transitions `active → opened`.
5. Bundle calls app API for circle metadata, envelope, canary,
   alternates, secret keys, encrypted payloads, manifest, manifest
   signature, `signing_passkey_id`, public key of signing passkey.

#### 7.9.3 Manifest verification (mandatory in v5)

6. Bundle performs full WebAuthn assertion verification per §5.3.
7. Bundle additionally verifies:
   - `circle_id` in manifest matches what the bundle was loading
   - `recipient_emails_sorted` contains an entry equal to the
     recipient's address
   - `recipients_hash` derived from manifest matches what's bound
     in the canary AAD
   - For each share + alternate: `envelope_hash` per §5.3 matches
     `SHA256` of the corresponding fetched ciphertext
   - `kdf_params` are within accepted ranges
   - `kdf_tier_label` matches `kdf_params`
8. **On any failure: FAIL CLOSED.** Bundle shows: *"This message
   has been tampered with. We strongly recommend you do not enter
   any answers."* No questions; no opt-to-proceed.
9. **On success:**
   a. Display sender-identity banner (sticky, position: fixed at
      top):

      > *"Message from **[manifest.owner_email]**, signed with
      > passkey. The text below is from them. If they ask you to
      > visit a link, send money, or share information, verify
      > through another channel before acting."*

   b. Display `manifest.owner_intro` rendered via `textContent`
      inside a fixed-height scrollable container (`max-height:
      200px; overflow: auto`). Confusables-list characters
      highlighted with yellow underline + tooltip.
   c. Display the questions verbatim from the manifest.
10. **Source of truth: the bundle uses ONLY values from the
    verified manifest** for question text, type, KDF salt, KDF
    params, recipient set, owner intro, envelope hashes. Any
    conflicting metadata served by the app server is ignored.

#### 7.9.4 Combinatorial search

(Same as v4: debounce 800 ms after last keystroke, or explicit
"Try answers" button, with mobile devices defaulting to
button-only mode.)

#### 7.9.5 On success

(Same as v4: per-question correctness reveal, decrypt secrets,
display, 5-minute auto-consume, encrypted-download option.)

#### 7.9.6 On unsuccessful attempt cycle

(Same as v4: "Not enough correct answers yet" message, no
per-question oracle until success.)

### 7.10 Owner recovery after passkey loss (via answers)

When the owner has lost their only passkey OR all their passkeys
and has access only via password / account recovery (§7.11):

1. Owner registers a fresh passkey via either:
   - The §7.1 / §7.2 enrollment flow (if they still have at least
     one existing passkey), OR
   - The §7.11 account recovery flow (if they have no passkeys).
2. On dashboard, server detects circles whose `circle_owner_wraps`
   are not unwrappable by the new passkey. UI shows a banner per
   affected circle.
3. Owner clicks "restore". The delivery bundle is loaded for this
   circle (same code path as §7.9, but for the owner instead of a
   recipient).
4. Owner types answers; bundle reconstructs `K_circle` via §7.9.4
   combinatorial search.
5. Browser performs fresh PRF ceremony on the new active passkey
   → `K_root_new`.
6. Wraps `K_circle` (and any `answer:N` values if the owner is
   re-storing them) under `K_root_new`-derived `K_wrap`s.
7. Uploads new wraps. Server inserts.
8. Old wraps NOT auto-deleted; owner cleans up explicitly after
   verifying access.
9. **Server appends `recovery_succeeded` event AND clears
   `passkeys.enrolled_via_recovery` for this passkey** (the
   owner has now demonstrated answer knowledge — see §7.14).

### 7.11 Account recovery (lost all passkeys)

For owners who have lost all their passkeys.

(Same as v4 §7.12 with explicit `enrolled_via_recovery` field
handling.)

**Initiation:**
1. Owner visits "I lost my passkey" link, enters email.
2. Server creates `account_recovery_requests` with `effective_at =
   now + 48h`, generates raw `cancel_token` and `confirm_token`,
   stores hashes.
3. Server emails primary address with both tokens (cancel link
   first).
4. Server emails secondary address (if set) with cancel link only.
5. Server emails an alert to primary.

**During 48-hour window:**
- Either email's `cancel_token` marks request `cancelled`.
- No further requests for 7 days unless prior is cancelled.

**After 48 hours:**
1. Owner clicks confirm link → enrolls new passkey via §7.1
   passkey enrollment.
2. **Server marks the new passkey's
   `enrolled_via_recovery = 1`.**
3. Server marks request `effective`.
4. **Heartbeat does NOT update** from this enrollment alone.
5. Owner runs §7.10 per circle to recover access. The successful
   §7.10 canary verification clears
   `enrolled_via_recovery = 0`.
6. Until cleared, the recovery-enrolled passkey's PRF assertions
   alone do not reset heartbeat (§7.14).

**Anti-DoS recap:** an attacker who completes recovery on a
deceased owner's account cannot extend the heartbeat by creating a
dummy circle, because creating a circle uses only PRF (the
attacker's recovery-enrolled passkey is flagged), not answer
verification. To extend heartbeat, the attacker must brute-force
answers — same gate that protects read.

### 7.12 Destructive operations

Operations requiring answer proof:

- Delete circle entirely
- Revoke per-recipient delivery
- Add or remove a recipient
- Lower or raise `threshold_k`
- Add or remove a question
- Change `kdf_params`
- Change `inactivity_threshold_days`
- Pause scheduler
- Change owner notification email or secondary email
- Disable reminder emails

#### 7.12.1 Authorization flow

(Same as v4.)

#### 7.12.2 Re-encryption mechanics per operation (revised v5)

Default-on `answer:N` wrap storage means most owners never need to
re-type answers. The "all-n typing" requirement applies only when
wraps are missing.

| Operation | Answer requirement (with stored wraps) | Re-encryption work |
|---|---|---|
| Delete circle | k (canary verification only) | Mark `delete_pending_at`; tombstone tokens; cascade-delete after `delete_purge_at`. |
| Revoke per-recipient | k | Regenerate canary (new `recipients_hash`), update manifest, re-sign. Delete recipient rows. |
| Add a recipient | k | Same as remove. |
| **Lower or raise `threshold_k`** | All n (auto-unwrapped from stored `answer:N` wraps; only missing answers prompt for typing) | Generate new polynomial of new degree with `f(0) = K_circle`. **Re-encrypt every primary share AND every alternate share** under existing per-question `H_i`. Recompute every `envelope_hash`. Regenerate canary, manifest, re-sign. |
| Add a question | k + new question's answer | Compute `f(new_index)` via Lagrange interpolation. Encrypt new share + new alternates under new `H_new` and alternate `H`s. Update manifest; re-sign. |
| Remove a question | k | Delete envelope row + alternates + manifest entry. K_circle and other shares unchanged. Re-sign. |
| **Change `kdf_params`** | All n (same as threshold; uses stored wraps) | Regenerate every `H_i` AND every alternate `H_i` with new params. Re-encrypt every primary share AND every alternate share. Recompute every `envelope_hash`. Regenerate canary, manifest, re-sign. |
| Change `inactivity_threshold_days` | k | Just metadata; manifest doesn't bind it. Recompute `delete_purge_at` for any pending-delete circles. |
| Pause scheduler | k | Account-level. |
| Change notification email / secondary email | k | Account-level. |
| Disable reminders | k | Account-level. |

**Lockout case:** owner who opted out of `answer:N` wrap storage
AND forgot some answers cannot perform threshold/KDF changes.
Documented in UI: *"You opted out of saving your answers. To change
threshold or KDF parameters, you must remember all n answers. If
you've forgotten some, you can recreate this circle with new
questions."* This is the v4.2 #2 lockout, mitigated by the
default-on storage but explicitly accepted for opt-out owners.

#### 7.12.3 Tombstone deletion (dynamic window)

(Same as v4: `delete_purge_at = max(now+30d, scheduled_trigger+7d)`.)

#### 7.12.4 Recipient notification on deletion (opt-in default OFF)

(Same as v4.)

#### 7.12.5 Long-delay passkey-only deletion (escape hatch)

(Same as v4: 90-day delay, recipient notification forced ON.)

### 7.13 Per-passkey rotation

(Same as v4 §7.15; per-passkey `prf_salt` rotated independently.)

### 7.14 Heartbeat

(Revised v5 to incorporate the recovery-enrolled flag fix.)

**Two timestamps in `users`:**

- `last_session_at` — updated on any successful authentication.
- `last_heartbeat_at` — updated only on credential-asserted
  operations from credentials that were not flagged as
  recovery-enrolled (or that have since been promoted by
  answer-typing).

#### 7.14.1 Operations that update `last_heartbeat_at`

- PRF assertion on a passkey with `enrolled_via_recovery = 0`
  (this includes ALL passkeys enrolled via §7.1 normal flow or
  §7.2 QR pairing)
- Answer-typing reaching canary verification on an EXISTING circle
- The "I'm here" link in inactivity reminder emails (which
  triggers a passkey assertion)

#### 7.14.2 Operations that do NOT update `last_heartbeat_at`

- Login alone (password or passkey-for-sign-in)
- PRF assertion on a passkey with `enrolled_via_recovery = 1`
- Account recovery completion
- **Creating a new circle using only a recovery-enrolled passkey**
  (the answers in the new circle are the actor's invention, not
  proof of pre-existing knowledge)

#### 7.14.3 Promotion of recovery-enrolled passkeys

A recovery-enrolled passkey is **promoted** (flag cleared,
`enrolled_via_recovery = 0`) when the owner performs answer-typing
that reaches canary verification on an existing circle (§7.10
recovery, §7.12 destructive op authorization). The promotion is
account-wide: clearing the flag on one passkey clears it on all
the owner's recovery-enrolled passkeys, since the owner has now
demonstrated answer knowledge.

After promotion, all subsequent PRF assertions on these passkeys
update heartbeat normally.

#### 7.14.4 Reminder schedule

When `now - last_heartbeat_at > inactivity_threshold_days * 0.5`:
send reminder emails at 50%, 75%, 90% of threshold. Each reminder
includes the "I'm here" link.

#### 7.14.5 Why password alone can't extend heartbeat

A password thief can sign in to the dashboard but cannot:
- Trigger PRF (no passkey assertion possible from password alone)
- Complete answer-typing canary verification (doesn't know answers)

Therefore password compromise does not enable heartbeat-faking.
This closes the v4 password-only weakness entirely.

### 7.15 Delivery token state machine

(Same as v4: `active → opened → consumed`, with explicit gesture
required for `opened`, hashed token storage.)

### 7.16 Migrating existing legacy-encrypted secrets

Out of scope. Existing secrets stay on the legacy scheme (after
implementation step 1 env-var fix) until owner explicitly
re-creates them in a circle.

## 8. Online rate limiting

Same as v4.

## 9. Honest framing of online rate limiting and link compromise

Same as v4.

## 10. Honest entropy framing

Same as v4.

## 11. Answer normalization

Same as v4.

## 12. Question authoring guidelines

Same as v4.

## 13. Static delivery bundle and bootstrap (revised CSP in v5)

The recipient delivery flow runs on a separate origin from the app
server.

### 13.1 Strict CSP (revised v5)

HTTP response includes the following CSP header for the delivery
bundle origin:

```
Content-Security-Policy:
  default-src 'none';
  script-src 'sha384-<bootstrap-hash>' 'sha384-<bundle-script-hash-1>' 'sha384-<bundle-script-hash-2>' ...;
  style-src 'sha384-<stylesheet-hash-1>' 'sha384-<stylesheet-hash-2>' ...;
  img-src 'self';
  connect-src https://app.example.com;
  form-action 'none';
  frame-ancestors 'none';
  base-uri 'none';
  require-trusted-types-for 'script';
```

Notable v5 changes from v4:

- **No `'self'` in `script-src`.** Only specific SRI-hashed scripts
  permitted: the inline bootstrap (allowed by hash) and the bundle
  scripts (allowed by their SRI hashes).
- **No `'self'` in `style-src`.** Only specific SRI-hashed
  stylesheets permitted. Closes the v4.2 #3 CSS-keylogging vector
  (a partial CDN compromise that modified a stylesheet would now
  fail SRI and CSP).
- **`form-action 'none'`** prevents any form submission from
  exfiltrating data via form POST.
- **`base-uri 'none'`** prevents `<base>` injection attacks.
- **`require-trusted-types-for 'script'`** prevents any DOM API
  that takes a string as code (e.g., `innerHTML`, `eval`,
  `setTimeout(string)`) from being called without going through a
  trusted-types policy.

All `<link rel="stylesheet">` tags include `integrity="sha384-..."`.

### 13.2 Bootstrap inert until self-check

Same as v4 §13.1: HTML contains exactly one inline script (the
bootstrap), self-check via re-fetch + SHA-384 comparison, dynamic
script appending only after success.

### 13.3 What the bootstrap defends against

- Accidental tampering
- Stale-cache poisoning
- Partial CDN compromise (script OR stylesheet — v5 closes the
  stylesheet gap)

### 13.4 What it does NOT defend against (honest disclaimer)

- Full origin RCE on `deliver.example` that serves modified HTML
  AND modified bootstrap.
- Out-of-band verification (visually checking the bundle hash in
  the URL against what the sender expected) is the only fallback.

### 13.5 Operational

(Same as v4.)

### 13.6 Email body text

Trigger email includes a verification line:

> *To verify this message hasn't been tampered with, the URL above
> has a version identifier between `/v1/` and `/?`. It should
> match what the sender expects, and ideally what other
> recipients of the sender's messages also see.*

### 13.7 Public-key fetch caveat

Same as v4: full app-server RCE that swaps the public key produces
a forged manifest signed by the swapped key; bundle's signature
check succeeds against the swapped key; **no recipient-facing
warning**. External CT-style log is the real fix; deferred to v6+.

## 14. Why not PAKE / OPAQUE

Same as v4 §14.

## 15. What the server stores in plaintext

- Users: email, password hash, secondary email, `last_session_at`,
  `last_heartbeat_at`, `inactivity_threshold_days`,
  `reminders_enabled`. **No `app_prf_salt`.**
- Passkeys: credential IDs, public keys (incl. tombstoned),
  `is_active`, `prf_supported`, `prf_salt` (NULL when tombstoned),
  `enrolled_via_recovery`, `device_label`, timestamps.
- Recipients: names, email addresses.
- Question text, type, KDF salt per question; KDF salt per
  alternate.
- AES nonces, HKDF salts, KDF parameters.
- Manifest JSON, manifest signature, WebAuthn assertion auxiliaries
  (always present in v5; no unsigned circles).
- Delivery token state and metadata (token hash, not raw).
- Device pairing token state (token hash, not raw).
- Account recovery request state.
- Audit log entries.
- Tombstone metadata.

## 16. Open questions

- **Multi-recipient circles:** UX for "this question must be
  answerable by all members of this circle". v5 may default to one
  recipient per circle.
- **Owner-side backup export:** sealed offline copy encrypted with
  a passphrase. Useful but adds attack surface.
- **CT-style log for owner public keys:** would close the residual
  hot-RCE-with-public-key-tampering gap (§13.7). Deferred to v6+.
- **Optional TOTP 2FA for sign-in:** while password is no longer
  used for crypto, adding TOTP to sign-in would harden against
  password thieves accessing the dashboard. Recommended extension;
  out of scope for v5 implementation schedule.
- **Recovery-promotion semantics edge case:** if an owner has TWO
  recovery-enrolled passkeys (e.g., recovered, then re-recovered
  later), and answer-typing on circle X promotes one, does the
  other auto-promote too? Spec says yes (account-wide promotion);
  is this the right call? Alternative: per-passkey promotion based
  on which passkey was used for answer-typing.
- **QR pairing UX edge cases:** what happens if both devices are
  the SAME device (user opens link in another tab)? Should we
  detect and warn?

## 17. Implementation order

Each step is independently shippable.

1. **Replace hardcoded master key with env-var-derived key.**
   Independent fix to current scheme.
2. **Add WebAuthn PRF support.** Store `prf_supported` flag and
   per-passkey `prf_salt`.
3. **Schema migrations.** All v5 tables and columns:
   - `passkeys.prf_salt`, `passkeys.enrolled_via_recovery`,
     `passkeys.device_label`
   - Drop `circles.is_signed` (no longer needed)
   - Drop `users.app_prf_salt`
   - `device_pairing_tokens` (NEW)
   - All other v4 tables/columns
4. **Mandatory passkey at registration** (§7.1).
5. **QR-based device pairing flow** (§7.2).
6. **Crypto library, browser side.** Argon2id (WASM, three named
   tiers), AES-GCM and AES-CTR (WebCrypto), Shamir SSS,
   normalization pipeline (including Unicode normalization for
   `owner_intro`), HKDF, PRF helpers, combinatorial search Web
   Worker.
7. **Crypto library, server side.** WebAuthn assertion verification
   per §5.3, AAD construction, KDF tier enforcement.
8. **Owner circle creation** with mandatory manifest signing,
   per-passkey PRF ceremonies, default-on `answer:N` wrap storage
   (§7.6).
9. **Static delivery bundle** with revised CSP including
   stylesheet SRI (§13.1).
10. **Recipient delivery flow** end-to-end with mandatory manifest
    verification, sender-identity sticky banner, scrollable
    intro container, combinatorial search.
11. **Owner recovery via answers** (§7.10).
12. **Account recovery** (§7.11) with `enrolled_via_recovery` flag
    handling.
13. **Destructive operations** with full re-encryption mechanics
    per §7.12.2 including alternate handling.
14. **Per-passkey rotation** (§7.13).
15. **Heartbeat semantics** (§7.14) with promotion-of-
    recovery-enrolled-passkeys logic.
16. Question template library and tiered-mode UI.

## Appendix: notes for challengers

If you are reviewing this document adversarially, please consider:

- **Mandatory passkey at registration (§7.1):** does requiring PRF
  support exclude any reasonable user population? What's the
  authenticator support landscape for `prf` extension as of 2026?
- **QR pairing token (§7.2):** is the 5-minute window appropriate?
  Could a malicious browser extension on the primary device
  exfiltrate the raw token before display? (Probably yes — this is
  in the malicious-server-JS adversary class.) Should the token be
  bound to additional context (e.g., camera-only via
  `navigator.mediaDevices.getUserMedia` proof)?
- **Recovery-promotion semantics (§7.14.3):** account-wide vs
  per-passkey promotion — which is correct?
- **`enrolled_via_recovery` and the dummy-circle exploit
  (§7.14.2):** is "creating a new circle with a recovery passkey
  doesn't reset heartbeat" a complete fix, or are there other
  PRF-only operations that effectively act as heartbeat extensions?
  Specifically consider: rotating that passkey, removing other
  passkeys, anything else that takes a PRF assertion.
- **Default-on `answer:N` wrap storage (§7.6):** does the privacy
  concern (server holds answer ciphertext, decryptable only by
  passkey PRF) outweigh the UX benefit for any user population?
- **CSP + SRI on stylesheets (§13.1):** are we sure all the bundle's
  stylesheets are static and content-addressable? What about
  dynamically inserted styles for things like loading spinners?
- **`owner_intro` Unicode normalization (§5.3):** does stripping
  bidi controls and zero-width characters break legitimate uses
  (e.g., owners writing in Arabic, Hebrew, or languages that need
  ZWJ for proper rendering)? What's the right balance?
- **Layout containment for `owner_intro` (§5.3):** is `max-height:
  200px` overflow:auto sufficient on mobile? Could CSS injection
  into the surrounding container override?
- **Removal of password-only mode:** any concrete user population
  this excludes that we should support via a different mechanism
  (e.g., enterprise SSO, device-bound passkeys via OS-level)?
- **All-n typing for KDF/threshold change with opted-out wraps
  (§7.12.2):** is the lockout for forgetful opted-out owners
  acceptable? Or should we offer a "remove some questions" path
  that doesn't require all n?
- **Delivery completeness gap (§1):** does the v5 acknowledgment
  read as honest enough, or does "no mitigation" sound too
  resigned? Should we offer at least a manual "verify completeness"
  feature where the owner can periodically re-sign the
  `linked_secret_ids`?

We welcome counter-examples and concrete attack scenarios; please
file them as `secret-encryption-challenger-v5-X.md` in `docs/`.
