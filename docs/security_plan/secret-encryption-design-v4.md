# Secret Encryption — Design (v4)

> **Status:** design proposal, ready for adversarial review. Supersedes
> v3 (`secret-encryption-design-v3.md`, retained as a historical
> record). Incorporates fixes for issues raised in challenger reviews
> v0.1, v0.2, v1.1, v1.2, v2.1, v2.2, v3.1, and v3.2 (all retained as
> `*-challenger-*.md`). The current implementation uses a hardcoded
> master key (see `internal/crypto/crypto.go` and
> `internal/web/handlers/secrets.go:714`); this document describes the
> replacement architecture.

## Changes from v3 (summary)

For challengers comparing against v3:

**Critical bug fixes:**

- **PRF salt is now per-passkey, not per-user** (§5.1, §6, §7.15).
  v3's per-user `app_prf_salt` caused silent data loss on absent
  passkeys during rotation. Each passkey now has its own
  `prf_salt`, generated at enrollment. Rotation operates per-passkey
  and never affects unrelated credentials.
- **Password-only heartbeat = login + click, not answer typing**
  (§7.16). v3 prompted for one answer (which couldn't actually pass
  canary verification, requiring k shares) AND leaked answers over
  time. Now password-only heartbeat is just login + an "I'm here"
  click. Documented as a degradation: an attacker with the password
  can prevent delivery indefinitely. Strong nudge to enroll a
  passkey.
- **Threshold/question-set changes require all-n answers** (§7.14.2).
  v3 said "lower threshold, encrypt new shares under same H_i, no
  re-derive needed" — but the browser only has H_i for the k
  answered questions. Now per operation: removing a question needs
  k answers; adding needs k+1; threshold changes need n.
- **Lite KDF acknowledgement enforced correctly** (§5.1). v3's
  server check passed Lite parameters because the floor matched
  exactly. Now `acknowledge_lite_mode=true` is required whenever
  `kdf_tier_label=Lite` OR params are below Standard tier
  (`time<4 OR memory<131072`).
- **Bootstrap CSP and dynamic loading explicit** (§13). v3 said the
  bootstrap "refuses to evaluate the rest of the bundle" without
  spelling out how. Now: HTML contains exactly one inline script
  (the bootstrap); CSP locks `script-src` to that hash plus
  SRI-pinned bundle resources; bootstrap dynamically appends bundle
  scripts only after self-check passes.
- **Signed-manifest verification failure fails closed, never
  downgrades** (§5.3, §7.8.3). v3's §5.3 said failed verification
  treats the manifest as unsigned; §7.8.3 said fail closed. Now
  unambiguous: `is_signed=0` at creation uses unsigned branch;
  `is_signed=1` with invalid signature is **tampering** and fails
  closed with no opt-to-proceed.

**Architectural changes:**

- **`linked_secret_ids` completeness gap acknowledged, not fixed.**
  Per design discussion, we accept the residual: a DB attacker can
  silently delete `circle_secret_keys` rows (recipient gets fewer
  secrets, no cryptographic warning). Documented prominently in §4
  and §7.4. AAD on `wrapped_K_S` still prevents injection or
  modification, just not omission.
- **`owner_intro` strict plain text, no clickable URLs, prominent
  sender banner** (§5.3, §7.8.3). Eliminates the
  signed-manifest-as-phishing-platform risk identified in v3.1 #4.
- **Unsigned-delivery warning softened** (§7.8.4). v3's "we cannot
  guarantee" reads like a Gmail spam alert and would scare
  legitimate end-of-life recipients into abandoning real messages.
  New copy is informative and friendly while still surfacing the
  verification gap.
- **Unsigned-to-signed upgrade requires per-field verification**
  (§7.6, §7.10). Owner sees every question, recipient, parameter
  before signing — explicitly certifying current state, not
  historical authenticity.
- **Heartbeat semantics distinguish credential-asserted vs
  recovery-authenticated** (§7.16). Normal passkey registration
  resets heartbeat; recovery-authenticated registration does not.
  Password-only heartbeat = successful password login + click
  (acknowledged-weak; only mitigated by enrolling a passkey).
- **Manifest is the source of truth for signed circles** (§7.8.3).
  Bundle uses ONLY manifest fields for question text, type, KDF
  salts, KDF params, recipients, owner intro, envelope hashes.
  Conflicting server metadata is ignored.
- **Bundle hash email text fixed** (§13). v3 said "after the `?`
  and before `&`" — wrong. The `bundle_hash` is in the URL path
  between `/v1/` and `/?`.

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

### Known integrity gap (NEW v4 acknowledgment)

A DB attacker can silently **omit** individual `circle_secret_keys`
rows from a recipient's delivery. Recipients receive fewer secrets
than the owner intended, with no cryptographic warning. AAD on
`wrapped_K_S` prevents injection or modification of secrets across
circles, but does not provide completeness. Documented in §4 and
§7.4 as accepted residual risk.

## 2. Non-goals

- Time-released decryption.
- Post-quantum security.
- Protection against a recipient who already knows all answers.
- PAKE-style server-mediated answer verification (§14).
- Equivalent security in password-only mode (§7.10).
- Defense against full hot RCE that also tampers with the static
  delivery bundle origin and public-key fetch.
- **Cryptographic completeness of the secret list per circle** (per
  v4 product decision: accepted gap, see §1 and §7.4).
- **Strong heartbeat for password-only owners** (per v4 product
  decision: accepted weakness, see §7.10 and §7.16).

## 3. Terminology

| Term | Meaning |
|---|---|
| **Owner** | Authenticates via passkey or password. Creates secrets, circles, questions. |
| **Recipient** | Receives secrets if owner becomes inactive. No account, no passkey, no prior visit. |
| **Secret** | Data the owner wants delivered. Plaintext exists only in the owner's browser at upload, and the recipient's browser at delivery. |
| **Circle** | A set of personal questions plus an associated `K_circle`. Includes one or more recipients sharing the same expected knowledge. |
| **Envelope** | The set of CTR-encrypted Shamir shares (one per question, plus optional alternates) and the AES-GCM canary. |
| **Canary** | AES-GCM-authenticated short blob encrypted under `K_circle`. The only mechanism by which the recipient (or owner during recovery) verifies correct reconstruction. |
| **Manifest** | Owner-signed JSON describing every cryptographic and displayed parameter of the circle, including the owner intro text. Does NOT include `linked_secret_ids` (see §1 known gap). |
| **K_S** | Per-secret random key (32 bytes). Encrypts the secret payload. |
| **K_circle** | Per-circle random key (32 bytes). Wraps `K_S`; recovered by Shamir + canary. |
| **K_root** | Per-passkey root key. Derived from one PRF call per session per passkey using that passkey's own `prf_salt`. All owner-side wrap keys are HKDF-derived. |
| **prf_salt** | Per-passkey 32-byte value stored in `passkeys.prf_salt`. Input to PRF. Rotatable per-passkey via §7.15. |
| **PRF** | WebAuthn `prf` extension (CTAP2 `hmac-secret`). One or two salts per assertion. |
| **Tombstoned passkey** | A passkey with `is_active=0`. Sign-in disallowed; public key (and `prf_salt`) retained for past manifest verification. |
| **Destructive operation** | Any operation that reduces deliverability or correctness. Requires answer proof (§7.14). |
| **Pending-delete window** | Grace period after delete-circle initiation during which the circle still delivers normally. Sized as `max(30 d, scheduled_trigger_at + 7 d)`. After expiry, actual purge. |
| **Heartbeat** | Implicit, automatic update of `last_heartbeat_at` on credential-asserted operations (passkey-mode) or successful password login + "I'm here" click (password-only mode). |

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
| **DB thief** (cold) | Reads all data offline; can simulate server | Offline brute-force on answers; cost bounded by Argon2id × entropy (target, not guarantee — see §10). **Can also silently omit `circle_secret_keys` rows** — accepted gap (§1). |
| **Email/link thief** | Has a valid delivery token | Online rate limit slows token discovery; once link held, attacker downloads bundle and brute-forces offline (§9). |
| **Authenticated session thief** | Owner's session cookie | Cannot trigger PRF. Cannot read circle data without typing answers. Can initiate account recovery (subject to §7.12 protections). |
| **Account-recovery attacker** (controls primary email + owner deceased) | Completes recovery + re-enrolls passkey after 48 h | Cannot read secrets without answers. Cannot silently destroy pending deliveries (§7.14). Cannot extend inactivity countdown (§7.16). |
| **Malicious server JS** (RCE on app server) | Ships arbitrary code via app origin | Owner sessions exposed (can exfiltrate `K_root`, plaintext, answers). Recipient delivery bundle on **separate origin** (§13). **Caveat**: bundle fetches manifest signing public key from app server — full RCE that swaps the public key defeats verification (recipient sees integrity-failure warning and is told not to enter answers — §7.8.3). |
| **Hot RCE with origin tampering** (full pipeline) | Compromises app + bundle origins + public-key fetch | No defense. Documented residual risk. Real fix: external CT-style log (deferred). |
| **Password-only owner's password thief** | Has owner's password (phishing, breach reuse, etc.) | Cannot read circles (still needs answers). **Can prevent delivery indefinitely** by faking heartbeats (accepted weakness — §7.10). Cannot complete destructive operations without answers (§7.14). |
| **Network MITM (post-TLS)** | Modifies in-flight traffic | Can DoS heartbeats / corrupt envelope uploads. Cannot recover plaintext. |
| **Compelled disclosure** | Subpoena | Server holds no decryption keys. Same as DB theft. |
| **Malicious recipient** | Has envelope, knows some answers | Decrypts their own delivery (intended). Cannot share before trigger. |

### Out of scope

- Owner-device compromise (passkey + browser RCE on owner's machine).
- Recipient-mailbox compromise + recipient knowledge.
- Quantum adversaries.

### Accepted residual risks (NEW v4 — explicit list)

1. **Secret-list completeness:** DB attacker can omit individual
   secrets from a recipient's delivery. Mitigation: none in v4. To
   address, owner can split high-value content across multiple
   circles (omission of one is more visible because recipient knows
   they should have received both).
2. **Password-only heartbeat:** an attacker with the owner's
   password can fake heartbeats indefinitely, preventing delivery.
   Mitigation: enrolling a passkey eliminates this.
3. **Hot RCE with full pipeline tampering:** if the attacker
   compromises both the app origin and the static bundle origin
   (and the public-key fetch), no defense. Mitigation: would
   require external trust anchor (deferred to v5+).
4. **Targeted OSINT-augmented brute force on low-entropy answers:**
   strong question design is the only real defense; Argon2id and
   threshold raise the floor but cannot substitute for entropy.

## 5. Cryptographic primitives

| Use | Primitive | Parameters |
|---|---|---|
| Symmetric encryption (most uses) | AES-256-GCM | 96-bit nonce (random), 128-bit tag, AAD always populated (§5.2) |
| Share encryption | AES-256-CTR | 128-bit nonce (random); integrity via manifest envelope-hash binding (§5.3) |
| KDF from low-entropy answers | Argon2id | Default: `time=4, memory=128 MiB, threads=1`. See §5.1 for tier policy. |
| Threshold sharing | Shamir Secret Sharing | byte-wise GF(2^8); 32-byte secret → N 32-byte shares (Hashicorp Vault `shamir.go` convention) |
| Owner-side root key derivation | WebAuthn `prf` | salt = `passkeys.prf_salt` (per-passkey, 32 bytes); one assertion per session per passkey. Output is `K_root[passkey_id]`. |
| Wrap-key derivation from K_root | HKDF-SHA256 | per-wrap salt + info string (§5.4) |
| Manifest signing | WebAuthn assertion | full assertion verification per §5.3 |
| Random number generation | `crypto/rand` (server) and `crypto.getRandomValues` (browser) | all keys, salts, nonces |
| Token storage | SHA-256 | tokens hashed at rest |
| Bundle integrity | SHA-384 | content-addressable URL + bootstrap self-check (§13) |

### 5.1 KDF tier policy (revised in v4)

Three named tiers:

| Tier | time | memory | threads | UI label / when |
|---|---|---|---|---|
| **Lite** | 3 | 64 MiB | 1 | Amber "Weaker — for very limited devices only"; opt-in only via separate flow with `acknowledge_lite_mode=true` |
| **Standard** (default) | 4 | 128 MiB | 1 | Green "Recommended"; default for every circle |
| **Vault** | 6 | 256 MiB | 2 | Green "Strong"; opt-in with warning about recipient device load |

**Server enforcement (corrected from v3):**

- Server rejects circle creation if `kdf_tier_label = "Lite"` AND
  the request does not include `"acknowledge_lite_mode": true`.
- Server rejects circle creation if `kdf_time < 4` OR
  `kdf_memory_kib < 131072` (i.e., below Standard) AND the request
  does not include `"acknowledge_lite_mode": true`.
- Server rejects any circle with `kdf_time < 3` OR
  `kdf_memory_kib < 65536` even with the flag — this is the
  absolute floor.
- Server rejects circles where `kdf_tier_label` and actual params
  disagree.

Every circle stores its actual params; the tier label is a UI hint
recorded in the manifest.

**No client-side adaptive benchmarking.** v3 dropped this and v4
keeps it dropped (it was vulnerable to malicious-script downgrade).

### 5.2 AAD format

```
"v4|" + role + "|" + sorted_kv_pairs
```

`role` ∈ {`secret_payload`, `wrapped_K_S`, `canary`, `owner_wrap`}.

```
secret_payload:    owner_id, secret_id, version=v4
wrapped_K_S:       owner_id, circle_id, secret_id, version=v4
canary:            owner_id, circle_id, threshold_k, normalize_version,
                   kdf_params_hash, recipients_hash, question_set_hash,
                   version=v4
owner_wrap:        owner_id, circle_id, passkey_id, wrap_kind, version=v4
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
  "version": "v4",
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
  "owner_intro": "plain-text intro, max 4 KiB"
}
```

**Not in the manifest** (deliberate, accepted gaps in v4):

- `linked_secret_ids` — see §1 and §7.4. Adds are smooth (no
  re-signing per add) at the cost of completeness verification.
- Inactivity threshold, reminder settings, secondary email, and
  other account-level metadata — these change too often to bind in
  per-circle manifests; protected via §7.14 destructive-op gating.

#### `owner_intro` rules (v4 hardening)

- Plain text only. **No** Markdown, **no** HTML, **no** URL
  auto-detection by the bundle.
- Max length: 4 KiB UTF-8.
- Bundle renders with `textContent`; URLs in the text are not
  clickable. Recipient must manually copy if they want to follow.
- Bundle displays a sender-identity banner above the intro (§7.8.3).

#### `envelope_hash` definition

```
envelope_hash = SHA256(
  utf8("v4|envelope_hash|") ||
  utf8(circle_id) || utf8("|") ||
  utf8(question_index) || utf8("|") ||
  utf8(alternate_index_or_zero) || utf8("|") ||
  base64url(nonce) || utf8("|") ||
  base64url(ciphertext)
)
```

`alternate_index_or_zero` is `0` for the primary share, `1..m` for
alternates. Used in §7.3 and §7.8 verification.

#### WebAuthn assertion signing & verification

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

**At verification time (delivery bundle), per §7.8.3:**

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
   public key.

**On any failure for a circle with `is_signed=1`: fail closed.**
Display the integrity-failure message; do NOT prompt for answers;
do NOT downgrade to unsigned branch. Only `is_signed=0` (created
without a passkey) uses the unsigned branch (§7.8.4).

### 5.4 HKDF info-string format

```
K_wrap = HKDF-SHA256(
  ikm = K_root,
  salt = 32 random bytes (per-wrap, stored alongside ciphertext),
  info = "v4|wrap|" + circle_id + "|" + wrap_kind,
  L = 32 bytes
)
```

`wrap_kind` ∈ {`K_circle`, `answer:N`}.

## 6. Data model

Logical schema. Changes from v3 noted inline.

### `users`

| Column | Type | Notes |
|---|---|---|
| `id` | TEXT (uuid) | PK |
| `email` | TEXT | unique |
| `password_hash` | TEXT | existing scheme |
| ~~`app_prf_salt`~~ | — | **REMOVED in v4** (moved to `passkeys.prf_salt`) |
| `secondary_email` | TEXT NULL | for recovery dual-notification |
| `last_session_at` | INTEGER | updated on any successful login |
| `last_heartbeat_at` | INTEGER | updated only on credential-asserted operations OR explicit "I'm here" click after login (password-only) (§7.16) |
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
| `prf_salt` | BLOB (32) | **NEW in v4** — per-passkey salt; rotatable per §7.15 |
| `is_active` | INTEGER (bool) | 0 = tombstoned |
| `created_at` | INTEGER | |
| `tombstoned_at` | INTEGER NULL | |

(All other tables unchanged from v3 except as noted in `circles`.)

### `circles`

Same as v3. Notable: `kdf_tier_label` is now strictly enforced by
server per §5.1.

### `circle_questions`, `circle_envelopes`, `circle_envelope_alternates`, `circle_canary`, `circle_secret_keys`, `circle_owner_wraps`, `recipients`, `circle_recipients`, `delivery_tokens`, `account_recovery_requests`, `circle_audit`

Unchanged from v3. (`circle_envelope_alternates.kdf_salt` remains
present; v3 added it.)

## 7. Flows

### 7.1 Passkey enrollment with PRF, derive K_root

Enrollment includes the PRF extension. **At enrollment time, the
server generates a fresh random `prf_salt = random(32)` for this
specific passkey** and stores it in the `passkeys` row. The
enrollment ceremony also calls PRF immediately to verify the salt
produces a usable output.

Subsequently:

```
publicKey: { ..., extensions: { prf: { eval: { first: passkey.prf_salt } } } }
```

When the owner needs an owner-side cryptographic operation, the
browser performs **one** WebAuthn assertion with the active
passkey's salt. Output is `K_root[passkey_id]`, held in browser
memory until tab close, navigation away, or explicit lock.

### 7.2 Creating a secret

Same as v3.2: generate `K_S = random(32)`, encrypt payload with AAD
binding `owner_id` and `secret_id`, upload.

### 7.3 Creating a new circle

Same as v3 with these adjustments:

- KDF parameters per §5.1; server enforces tier policy.
- Manifest does NOT include `linked_secret_ids` (see §7.4).
- Manifest includes `owner_intro` (plain text, ≤ 4 KiB).
- For each enrolled passkey, browser performs one PRF assertion
  with that passkey's `prf_salt`, derives `K_root`, computes wraps.

### 7.4 Adding a secret to an existing circle

**No manifest re-sign required.** Adding a secret extends
`circle_secret_keys`; integrity of the binding (this secret belongs
to this circle) is provided by AAD on `wrapped_K_S` (§5.2).

**Accepted gap (v4):** the manifest does not bind the set of
secrets in the circle. A DB attacker can silently delete individual
`circle_secret_keys` rows; recipients receive fewer secrets without
a cryptographic warning. AAD prevents injection or modification, but
not omission. To raise the bar, owners can split high-value content
across multiple circles.

Flow:

1. Owner enters secret per §7.2 → `K_S` in memory.
2. Owner picks circle.
3. Browser fetches `K_circle` owner-wrap for the active passkey;
   PRF assertion if not in session → `K_root` → `K_wrap`.
4. Browser unwraps `K_circle`.
5. Browser computes `W = AES-GCM(K_S, K_circle, nonce, AAD)`.
6. Browser uploads `W`. Server inserts in `circle_secret_keys`.
7. Browser zeroes sensitive material.
8. Server appends `secret_added` event; updates `last_heartbeat_at`
   (this is a credential-asserted operation per §7.16).

### 7.5 Adding a recipient to a new circle that re-uses some questions

Same as v3.

### 7.6 Adding a new passkey

1. Owner registers new passkey `P_new`. Server generates
   `P_new.prf_salt = random(32)` at enrollment.
2. Server requires the next request authenticated with an existing
   active passkey `P_old`.
3. Owner triggers "wrap existing data for `P_new`":
   a. PRF assertion on `P_old` with `P_old.prf_salt` → `K_root_old`
   b. PRF assertion on `P_new` with `P_new.prf_salt` → `K_root_new`
   c. For each `circle_owner_wraps` row with `passkey_id = P_old`:
      decrypt under `K_root_old`-derived `K_wrap`, re-encrypt under
      `K_root_new`-derived `K_wrap` with fresh HKDF salt, insert
      new row with `passkey_id = P_new`.
4. Server appends per-circle audit events; updates
   `last_heartbeat_at` (§7.16: this is a normal credential-asserted
   passkey registration, not recovery-authenticated).

### 7.6.1 Unsigned-to-signed circle upgrade (NEW explicit flow)

When a password-only owner enrolls their first PRF-capable passkey,
the system offers to upgrade existing unsigned circles to signed
mode.

**Upgrade ceremony per circle (with explicit verification):**

1. UI shows the circle's full state for owner verification:
   - Every question text, type, format hint
   - Every recipient email
   - Threshold k, n
   - Normalize version, KDF params
   - Owner intro
2. Banner above: *"You are about to certify these values as your
   own. While your circle was unsigned, the server may have
   modified them. Review each value carefully — only sign if you
   recognize them."*
3. Owner ticks "All values look correct, sign now".
4. Browser PRF on new passkey → `K_root_new`.
5. Owner provides ≥ k answers (browser reconstructs `K_circle` for
   wrap creation).
6. Browser builds manifest with current state, signs via WebAuthn
   assertion.
7. Browser wraps `K_circle` under `K_root_new`-derived `K_wrap`.
8. Server replaces `circles.is_signed` with 1, stores manifest +
   signature + signing passkey id; inserts `circle_owner_wraps`.

If owner does NOT recognize the values, they can:
- Edit (treated as a destructive op per §7.14, requiring answer
  proof to authorize) and then sign
- Cancel the upgrade (circle stays unsigned)

### 7.7 Removing (tombstoning) a passkey

Same as v3. Notable: tombstoning preserves `prf_salt` along with
the public key, since both are needed for past manifest verification
to remain consistent.

### 7.8 Delivery to a recipient

Runs entirely on the **separate static origin** (§13). Trigger email
contains:

```
https://deliver.example/v1/<bundle_hash>/?token=<TOKEN>
```

`<bundle_hash>` is the SHA-384 hash of the bundle's HTML body,
content-addressable in the URL path between `/v1/` and `/?`.

#### 7.8.1 Pre-Begin (generic landing page)

1. Recipient opens URL. Static landing page loads from CDN. The
   page contains:
   - Inline bootstrap script (~50 lines, audited per release)
   - Generic text: *"You have received an encrypted message via
     [Service Name]. Click Begin to decrypt."*
   - A single "Begin" button.
2. Bootstrap performs self-check (§13.1).
3. **No state transition yet.**

#### 7.8.2 Begin (explicit user gesture)

4. Recipient clicks "Begin" → bundle issues `POST
   /v1/begin/<token>` to app server. Server transitions
   `active → opened`.
5. Bundle calls app API for circle metadata, envelope, canary,
   alternates, secret keys, encrypted payloads, manifest, manifest
   signature, `signing_passkey_id`, public key of signing passkey,
   `is_signed` flag.

#### 7.8.3 Manifest verification (signed branch)

If `is_signed = 1`:

6. Bundle performs full WebAuthn assertion verification per §5.3.
7. Bundle additionally verifies:
   - `circle_id` in manifest matches what the bundle was loading
   - `recipient_emails_sorted` contains an entry equal to the
     recipient's address
   - `recipients_hash` derived from manifest matches what's bound in
     the canary AAD
   - For each share + alternate: `envelope_hash` per §5.3 matches
     `SHA256` of the corresponding fetched ciphertext
   - `kdf_params` are within accepted ranges
   - `kdf_tier_label` matches `kdf_params`
8. **If any verification fails: FAIL CLOSED.** Bundle shows:
   *"This message has been tampered with. We strongly recommend
   you do not enter any answers."* No questions are displayed. No
   opt-to-proceed button. No downgrade to unsigned branch.
9. **If verification succeeds:**
   a. Display sender-identity banner (NEW v4 explicit format):

      > *"Message from **[manifest.owner_email]**, signed with
      > passkey. The text below is from them. If they ask you to
      > visit a link, send money, or share information, verify
      > through another channel before acting."*

   b. Display `manifest.owner_intro` rendered as plain text via
      `textContent` — no HTML, no clickable links.
   c. Display the questions verbatim from the manifest.
10. **Source of truth: the bundle uses ONLY values from the verified
    manifest** for question text, type, KDF salt, KDF params,
    recipient set, owner intro. Any conflicting metadata served by
    the app server is ignored.

#### 7.8.4 Unsigned-delivery branch (revised — softer UX)

If `is_signed = 0`:

6'. Bundle does NOT attempt manifest verification.
7'. Bundle shows a yellow informational banner (full-screen but
    friendly):

    > **About this message**
    >
    > This message was prepared by **[server-claimed
    > owner.email]** using [Service Name].
    >
    > Unlike most messages on our service, this one was not
    > signed with a passkey. We can deliver the encrypted contents
    > but cannot independently verify it is authentic.
    >
    > **If you knew this person and were expecting them to leave
    > you a message:** this is most likely real. The questions
    > below are personal things only you and they would know.
    >
    > **If you do not know this person, or were not expecting
    > this:** please verify with someone who knew them before
    > entering personal answers.
    >
    > [Continue to questions]   [This isn't for me]

8'. If recipient clicks "Continue to questions", bundle fetches
    question text directly from the server (no manifest to verify
    against). Bundle displays a permanent banner above the
    questions: *"Unsigned message — verify sender by other means
    if unsure."*
9'. From here, the rest of §7.8 proceeds (combinatorial search,
    canary verification, decryption).

#### 7.8.5 Combinatorial search

Same as v3.2: debounce 800 ms after last keystroke, or explicit
"Try answers" button, with mobile devices defaulting to
button-only mode.

#### 7.8.6 On success

Same as v3: per-question correctness reveal, decrypt secrets,
display, 5-minute auto-consume, encrypted-download option.

#### 7.8.7 On unsuccessful attempt cycle

Same as v3: "Not enough correct answers yet — review and try
again." No per-question oracle until success.

### 7.9 Owner recovery after passkey loss (via answers)

Same as v3.2.

### 7.10 Password-only mode (revised heartbeat)

An owner with no PRF-capable active passkey operates in this mode.

**Cumulative security degradation:**

1. Every operation requires typing answers into the app server's web
   interface — exposed to malicious-server-JS exfiltration.
2. Circles created in this mode have no signed manifest. Recipient
   delivery shows the §7.8.4 banner.
3. **Heartbeat is just login + click** (§7.16). An attacker with the
   owner's password can fake heartbeats indefinitely, preventing
   delivery from firing. **This is the dead-man-switch killer for
   password-only mode** and the strongest reason to enroll a
   passkey.

**UI requirements:**

- Persistent banner: *"Your account has no passkey. Without one,
  anyone with your password can prevent your messages from being
  delivered. [Enroll a passkey]"*
- Pre-circle-creation hard nudge.
- Each answer-typing prompt notes the JS-exfiltration exposure.
- On first passkey enrollment, offer the upgrade flow (§7.6.1) for
  every existing unsigned circle.

**What changes in flows:**

- §7.3: manifest signing skipped; `is_signed = 0`; no
  `circle_owner_wraps`.
- §7.4: cannot fetch wrap → owner types ≥ k answers per §7.8.5.
- §7.5: re-type all re-used answers.
- §7.6.1: this is the upgrade path described above.
- §7.7 N/A.
- §7.9 N/A.

### 7.11 Memory verification

Not periodic. Canary verification in §7.9 / §7.14 destructive ops
serves as memory verification when the owner is already typing
answers for another reason.

### 7.12 Account recovery

Same as v3.2 with the heartbeat clarification:

- The new passkey enrolled via the recovery flow is **explicitly
  flagged as recovery-authenticated** for the purposes of §7.16.
- The first time the owner uses this new passkey for a normal
  credential-asserted operation (creating a circle, adding a
  secret, modifying a circle, key rotation), the heartbeat resets.
- Until that first non-recovery use, account recovery alone does
  NOT update `last_heartbeat_at`.

This closes the deceased-owner DoS while still allowing the
recovered owner (if alive) to resume normal operation.

### 7.13 Delivery token state machine

Same as v3.

### 7.14 Destructive operations (revised re-encryption mechanics)

Operations requiring answer proof:

- Delete circle entirely
- Revoke per-recipient delivery
- Add or remove a recipient
- Lower or raise `threshold_k`
- Add or remove a question
- Change `inactivity_threshold_days`
- Pause scheduler
- Change owner notification email
- Change secondary email
- Disable reminder emails

#### 7.14.1 Authorization flow

Same as v3.

#### 7.14.2 Re-encryption mechanics per operation (revised in v4)

| Operation | Answers required | Re-encryption work |
|---|---|---|
| Delete circle entirely | k | Mark `delete_pending_at`; compute `delete_purge_at`; tombstone tokens. After purge: cascade-delete. |
| Revoke per-recipient delivery | k | Browser regenerates canary (new `recipients_hash`), updates manifest, re-signs. Server deletes the recipient's `delivery_tokens` and `circle_recipients` rows. |
| Add a recipient | k | Same as remove. |
| **Lower or raise `threshold_k`** | **All n** (browser needs `H_i` for every question to encrypt new shares under the new polynomial) | Generate new polynomial of new degree with `f(0) = K_circle`. Encrypt new shares under existing per-question `H_i`. Regenerate canary, manifest, re-sign. Replace all `circle_envelopes` rows. |
| **Add a question** | **k + new question's answer** (browser interpolates the existing polynomial at the new index) | Compute `f(new_index)` via Lagrange interpolation from k existing share points. Encrypt new share under `H_new`. Update manifest with new question entry; re-sign. Insert new envelope row. |
| Remove a question | k | Just delete the envelope row + manifest entry. K_circle and other shares unchanged. (Threshold k must still be ≤ remaining n.) Re-sign manifest. |
| **Change `kdf_params`** | **All n** (every share must be re-encrypted with new KDF derivation) | Regenerate every `H_i` with new params; re-encrypt every share. Regenerate canary, manifest, re-sign. |
| Change `inactivity_threshold_days` | k | Just metadata; manifest doesn't bind it. Recompute `delete_purge_at` for any pending-delete circles. |
| Pause scheduler | k | Account-level flag. |
| Change notification email | k | Account-level. |
| Change secondary email | k | Account-level. |
| Disable reminders | k | Account-level. |

**Stored `answer:N` wraps reduce typing burden.** If the owner
opted to store wraps for all answers at creation, the browser can
unwrap them automatically and only prompt for any not-yet-stored.
For "all n" operations, a fully-wrapped circle requires zero typing
beyond the passkey ceremony; a partially-wrapped circle prompts
only for missing answers.

#### 7.14.3 Tombstone deletion (dynamic window)

Same as v3.

#### 7.14.4 Recipient notification on deletion (opt-in default OFF)

Same as v3.

#### 7.14.5 Long-delay passkey-only deletion (escape hatch)

Same as v3.

### 7.15 Per-passkey rotation (revised in v4)

Rotation is now per-passkey, not per-user. Eliminates the v3.1 #2
multi-device lockout.

1. Owner triggers "rotate keys for [Passkey Name]".
2. UI confirms: *"This will re-encrypt your circle keys for this
   passkey only. Other passkeys are unaffected."*
3. Owner authenticates with the target passkey (PRF assertion).
4. Server generates `prf_salt_new = random(32)` for this passkey.
5. Browser performs PRF assertion with old `prf_salt` →
   `K_root_old`.
6. Browser performs PRF assertion with new `prf_salt_new` →
   `K_root_new`.
7. For each `circle_owner_wraps` row with `passkey_id = this
   passkey`: decrypt under `K_root_old`-derived `K_wrap`,
   re-encrypt under `K_root_new`-derived `K_wrap` with fresh HKDF
   salt.
8. Atomically: server updates `passkeys.prf_salt` for this passkey
   only; replaces this passkey's wraps. Other passkeys' wraps
   unchanged.
9. Server appends `key_rotated` event with `passkey_id`.

**Residual risk** (preserved from v3):

Rotation invalidates wraps for the **current** stored data. It does
NOT retroactively invalidate:

- Old DB backups containing pre-rotation wraps
- Already-exfiltrated `K_root` material in attacker's possession

Rotation is a forward-looking control. For full backup hygiene,
combine with periodic backup re-encryption — out of scope for this
design.

### 7.16 Heartbeat (revised in v4)

**Two timestamps in `users`:**

- `last_session_at` — updated on any successful authentication
  (login). Used for session timeout, audit. **Not** used for
  inactivity countdown.
- `last_heartbeat_at` — updated only on credential-asserted
  operations OR (for password-only owners) explicit "I'm here"
  click after login.

#### 7.16.1 Operations that update `last_heartbeat_at`

**For passkey-mode owners:**

- Any WebAuthn assertion (PRF or signing): creating a circle,
  adding a secret to a signed circle, modifying a circle (§7.14),
  rotating keys, **normal** passkey registration (§7.6)
- Any answer-typing operation that reaches canary verification:
  recovery via answers (§7.9), destructive op authorization
  (§7.14)
- The "I'm here" link in inactivity reminder emails: link goes to
  the app and triggers a passkey assertion

**For password-only owners (NEW v4 explicit):**

- Successful password login + click on the persistent "I'm here"
  button or click on the link in an inactivity reminder email
- Any answer-typing operation that reaches canary verification

#### 7.16.2 Operations that do NOT update `last_heartbeat_at`

- Login alone without an "I'm here" click (passkey-mode users have
  this implicit via PRF on first owner-side operation; password-only
  users must click)
- Viewing dashboard / browsing UI without a credential-asserted
  action
- Account recovery completion (per §7.12)
- **Recovery-authenticated** passkey registration — i.e., passkeys
  enrolled via the §7.12 confirm flow. The new passkey's first
  normal use (creating a circle, adding a secret, etc.) triggers
  heartbeat reset.

#### 7.16.3 Reminder schedule

When `now - last_heartbeat_at > inactivity_threshold_days * 0.5`:
send reminder emails at 50%, 75%, 90% of threshold. Each reminder
includes the "I'm here" link.

#### 7.16.4 Password-only mode acknowledged weakness

Per §7.10, password-only owners' heartbeat is just login + click.
An attacker with the password can fake heartbeats indefinitely,
preventing delivery from firing. **This is an accepted residual
risk in v4.** Mitigations:

- The persistent UI banner urges passkey enrollment.
- Optional: owner can enable TOTP 2FA on their account; if enabled,
  heartbeat requires both factors. (Out of scope for v4 delivery
  schedule but documented as a recommended extension.)
- Optional: owner can configure a "secondary heartbeat email" — if
  more than X days pass without a heartbeat ALSO arriving from a
  recognized device fingerprint, send a notification to that
  secondary address. (Out of scope for v4; documented.)

### 7.17 Migrating existing legacy-encrypted secrets

Out of scope. Existing secrets stay on the legacy scheme (after
the immediate env-var fix from implementation step 1) until owner
explicitly re-creates them in a circle.

## 8. Online rate limiting

Same as v3.

## 9. Honest framing of online rate limiting and link compromise

Same as v3.

## 10. Honest entropy framing

Same as v3.

## 11. Answer normalization

Same as v3.

## 12. Question authoring guidelines

Same as v3.

## 13. Static delivery bundle and bootstrap (revised CSP/loading detail)

The recipient delivery flow runs on a separate origin from the app
server. Trigger emails contain content-addressable URLs:

```
https://deliver.example/v1/<bundle_hash>/?token=<TOKEN>
```

`<bundle_hash>` is `sha384-<base64url>` of the bundle's HTML body,
**located in the URL path between `/v1/` and `/?`** (corrected from
v3 email-text bug).

### 13.1 Bootstrap inert until self-check (NEW v4 detail)

**Strict CSP and dynamic loading rules:**

- The HTML page contains exactly **one** `<script>` element: the
  inline bootstrap (~50 lines, audited per release).
- HTTP response includes:
  ```
  Content-Security-Policy:
    default-src 'none';
    script-src 'self' 'sha384-<inline-bootstrap-hash>'
               <SRI-hashes-of-bundle-resources>;
    style-src 'self';
    connect-src https://app.example.com;
    frame-ancestors 'none';
  ```
- The bootstrap, on load, performs the self-check:
  1. Read `<bundle_hash>` from `window.location.pathname`
  2. Re-fetch `window.location.pathname` via `fetch()`
  3. Compute SHA-384 of the response body
  4. Compare to expected hash
- **On mismatch:** bootstrap calls `document.body.innerHTML = "..."`
  with an error message and **never appends bundle scripts**.
- **On match:** bootstrap dynamically appends `<script
  integrity="sha384-..." src="bundle.js"></script>` for the actual
  bundle code. The CSP `script-src` whitelist permits only the
  inline bootstrap (by hash) and the SRI-pinned bundle resources.
  No other scripts can execute.
- The bundle code is hosted at SRI-pinned URLs on the same CDN.
  The bootstrap source contains the SRI hashes.

This makes the self-check load-bearing rather than decorative: even
if `deliver.example` serves modified HTML, the modified HTML cannot
include any executable script other than the bootstrap (CSP
enforces this), and the bootstrap will detect modification of its
own page contents.

### 13.2 What the bootstrap defends against

- Accidental tampering (e.g., proxy injecting analytics)
- Stale-cache poisoning
- Partial CDN compromise where attacker can change one file but not
  the URL routing
- Subresource modification (CSP + SRI catch this)

### 13.3 What it does NOT defend against (honest disclaimer)

- **Full origin RCE on `deliver.example`** that serves modified HTML
  AND modified bootstrap. The bootstrap is part of the HTML it's
  verifying. If the attacker can rewrite the HTML, they can rewrite
  the bootstrap.
- The only real defense against full origin RCE is **out-of-band
  verification by the recipient**: the URL in the email contains
  the bundle hash; the recipient (or someone who knew the sender)
  can compare to the known-good hash for the release the sender was
  on. This is best-effort.

### 13.4 Operational

- Bundle releases are tagged. Each release has a unique
  `bundle_hash`. Old hashes remain servable indefinitely.
- The static origin is separate from the app server, ideally on a
  CDN with immutable content storage.
- App server's delivery API is configured with CORS to allow the
  bundle's origin.
- Bundle code is open source and reviewable.

### 13.5 Email body text (corrected from v3)

Trigger email includes a verification line:

> *To verify this message hasn't been tampered with, the URL above
> has a version identifier between `/v1/` and `/?`. It should match
> what the sender expects, and ideally what other recipients of the
> sender's messages also see.*

### 13.6 Public-key fetch caveat

Same as v3: full app-server RCE that swaps the public key defeats
manifest verification. Recipient sees integrity failure on success
mismatch but cannot detect attacker-forged-and-passed verification.
External CT-style log is the real fix; deferred.

## 14. Why not PAKE / OPAQUE

Same as v3 §14.

## 15. What the server stores in plaintext

Same as v3, with the schema correction:

- Users: email, password hash, secondary email,
  `last_session_at`, `last_heartbeat_at`,
  `inactivity_threshold_days`, `reminders_enabled`. **No
  `app_prf_salt`** (moved to `passkeys`).
- Passkeys: credential IDs, public keys (incl. tombstoned),
  `is_active`, `prf_supported`, **`prf_salt`** (per-passkey).
- Recipients: names, email addresses.
- Question text, type, KDF salt per question; KDF salt per alternate.
- AES nonces, HKDF salts, KDF parameters.
- Manifest JSON, manifest signature, WebAuthn assertion auxiliaries
  (signed circles only).
- Delivery token state and metadata (token hash, not raw).
- Account recovery request state.
- Audit log entries.
- Tombstone metadata.

## 16. Open questions

- **Multi-recipient circles:** UX for "this question must be
  answerable by all members of this circle". v4 may default to one
  recipient per circle.
- **Owner-side backup export:** sealed offline copy encrypted with a
  passphrase. Useful but adds attack surface.
- **CT-style log for owner public keys:** would close the residual
  hot-RCE-with-public-key-tampering gap (§13.6). Deferred to v5+.
- **Optional TOTP 2FA for password-only owners:** would close the
  password-only heartbeat weakness (§7.16.4). Documented as a
  recommended extension; out of scope for the v4 implementation
  schedule.
- **Secondary heartbeat-anomaly notifications:** would let
  password-only owners detect abnormal heartbeat patterns even if
  they don't enroll a passkey. Out of scope for v4.

## 17. Implementation order

Each step is independently shippable.

1. **Replace hardcoded master key with env-var-derived key.**
   Independent fix to the current scheme.
2. **Add WebAuthn PRF support.** Store `prf_supported` flag and
   per-passkey `prf_salt`.
3. **Schema migrations.** All v4 tables, including:
   - `passkeys.prf_salt` (NEW v4)
   - tombstone fields, hashed delivery tokens, dynamic
     `delete_purge_at`
   - `last_heartbeat_at` / `last_session_at`
   - `circle_audit`
   - `kdf_salt` on `circle_envelope_alternates`
4. **Crypto library, browser side.** Argon2id (WASM, three named
   tiers; no client-side benchmark), AES-GCM and AES-CTR
   (WebCrypto), Shamir SSS, normalization pipeline, HKDF, PRF
   helpers, combinatorial search Web Worker (debounce + button
   fallback + mobile detection).
5. **Crypto library, server side.** WebAuthn assertion
   verification per §5.3 with full check list, AAD construction,
   per-envelope KDF parameter handling, KDF tier enforcement per
   §5.1 (corrected v4 logic).
6. **Owner password-only flow** (§7.10) with explicit weakness
   warnings.
7. **Owner passkey mode** (§7.3 with manifest signing including
   `owner_intro` plain text, per-passkey PRF ceremonies).
8. **Static delivery bundle** with CSP-enforced inert bootstrap
   and dynamic loading (§13.1).
9. **Recipient delivery flow** end-to-end with signed branch
   (§7.8.3, source-of-truth enforcement, sender banner above
   plain-text intro), unsigned branch (§7.8.4, soft warning),
   combinatorial search with debounce (§7.8.5).
10. **Owner recovery via answers** (§7.9).
11. **Account recovery** (§7.12) with 48-h delay, dual
    notification, recovery-authenticated passkey marking, no
    auto-heartbeat reset.
12. **Destructive operations** with full re-encryption mechanics
    per §7.14.2 (with the all-n vs k+1 vs k requirements per
    operation type); dynamic tombstone window per §7.14.3; opt-in
    recipient notification per §7.14.4; long-delay passkey-only
    escape hatch per §7.14.5.
13. **Per-passkey rotation** (§7.15).
14. **Heartbeat semantics** (§7.16) with reminder emails and the
    "I'm here" link.
15. **Unsigned-to-signed circle upgrade** (§7.6.1) with
    per-field verification UI.
16. Question template library and tiered-mode UI.

## Appendix: notes for challengers

If you are reviewing this document adversarially, please consider:

- **Per-passkey `prf_salt` (§7.1, §7.15):** does moving the salt
  to per-passkey introduce any new attack surface? Specifically:
  can an attacker enumerate users by querying which passkey IDs
  exist? Does the rotation flow correctly handle the case where
  the rotated passkey was the signing passkey for some circles
  (passkey is preserved by tombstoning, salt is rotated; do we
  correctly distinguish "this passkey's `prf_salt` for new wraps"
  vs "this passkey's `prf_salt` at the time it signed the
  manifest"? Note: manifest signing does not use PRF — it uses
  WebAuthn assertion over the manifest hash — so rotation should
  not affect past signatures.)
- **Threshold/question-set re-encryption (§7.14.2):** is the
  "all-n answers" requirement for threshold changes the right
  call? The alternative is requiring all `answer:N` wraps stored
  at creation, which forces a UX decision at creation time the
  owner may not anticipate.
- **Password-only heartbeat = login (§7.10, §7.16.4):** is the
  documented weakness acceptable, or does the
  attacker-with-password can-prevent-delivery scenario warrant
  a stronger mechanism even at cost of UX?
- **Completeness gap (§1, §7.4):** is the accepted gap — that a
  DB attacker can silently omit secrets — adequately documented?
  Are there practical scenarios where this matters more than we
  acknowledge?
- **Manifest signing is over the canonical JSON; `owner_intro`
  is part of it.** What happens if a malicious app server presents
  the recipient with a manifest where `owner_intro` is unicode
  trickery (RTL override, zero-width spaces, homoglyphs)? Should
  the bundle additionally normalize/sanitize the displayed intro?
- **Bootstrap CSP (§13.1):** is the CSP correctly preventing all
  scripts other than the bootstrap from loading? Specifically,
  consider: inline event handlers in any HTML the bootstrap
  appends, `javascript:` URLs in displayed content, data URIs.
- **Unsigned-delivery soft warning (§7.8.4):** does the friendly
  copy adequately convey the verification gap? Does it underplay
  the risk for sophisticated phishing scenarios?
- **`owner_intro` rendered via `textContent`:** does this prevent
  all HTML injection? What about CSS injection if the intro is
  placed inside a styled container that respects whitespace?
- **Unsigned-to-signed upgrade per-field verification (§7.6.1):**
  is asking the owner to verify every field practical for circles
  with many questions? Does it create a rubber-stamp risk where
  owners click through without actually reading?
- **Recovery-authenticated passkey marking (§7.12):** when does
  the marking get cleared? After first non-recovery use,
  permanently? After explicit owner action? Specify.
- **All-n answers for threshold changes (§7.14.2):** if the owner
  can answer all n questions, they could already brute-force the
  circle themselves. Does requiring all-n create a scenario where
  the owner is locked out of legitimate threshold changes by
  forgetting one answer?
- **Performance:** `n=8, k=5` Vault circle, all-n answer typing
  for KDF param change, with Argon2id at Vault tier (256 MiB,
  t=6) — initial all-n typing would compute 8 derivations
  totaling ~40 seconds on a slow device. Acceptable for a rare
  operation? Need a "this will take a while" warning?

We welcome counter-examples and concrete attack scenarios; please
file them as `secret-encryption-challenger-v4-X.md` in `docs/`.
