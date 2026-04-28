# Secret Encryption — Design (v6)

> **Status:** design proposal, ready for adversarial review. Supersedes
> v5 (`secret-encryption-design-v5.md`, retained as a historical
> record). Incorporates fixes for issues raised in challenger reviews
> v0.1, v0.2, v1.1, v1.2, v2.1, v2.2, v3.1, v3.2, v4.1, v4.2, v5.1,
> and v5.2 (all retained as `*-challenger-*.md`). The current
> implementation uses a hardcoded master key (see
> `internal/crypto/crypto.go` and
> `internal/web/handlers/secrets.go:714`); this document describes the
> replacement architecture.

## Changes from v5 (summary)

For challengers comparing against v5:

**Critical bug fixes:**

- **Heartbeat reset requires successful unwrap, not just PRF**
  (§7.14). Closes the v5.1 #1 ghost-passkey exploit (a passkey
  with no wraps could PRF-assert and reset heartbeat without
  decrypting anything).
- **QR-paired passkey starts in `pending_approval`** (§7.2). Primary
  device must approve with PRF assertion + 6-digit code match.
  Closes the v5.1 #2 bearer-token vulnerability.
- **Per-passkey recovery promotion** (§7.14.3). The
  `enrolled_via_recovery` flag is cleared per passkey, only when
  the answer-typing canary verification was performed using THAT
  specific passkey. Closes the v5.1 #3 / v5.2 #1 account-wide
  promotion exploit.
- **QR-paired passkey inherits the recovery flag** of the
  initiating passkey (§7.2). Closes the v5.2 #1 laundering
  exploit.
- **Lost-single-passkey path clarified** (§7.4 and Goal #5).
  Removed contradiction between Goal #5 and §7.4/§7.11.
- **Mandatory PRF relaxed** (§7.1, §7.6). Account registration
  requires any passkey for sign-in. PRF-capable passkey is
  required only when the user creates their first circle. Closes
  the v5.1 #5 / v5.2 #4 PRF-landscape concern.
- **Owner recovery runs on static delivery origin** (§7.10). Was
  ambiguous in v5; now explicit. Closes v5.1 #7.
- **Trusted Types policy spelled out** (§13.1). Closes v5.1 #8.
- **Unicode normalization for `owner_intro` drops bidi/zero-width
  stripping** (§5.3). Replaced with CSS `unicode-bidi: isolate` +
  layout containment. Closes the v5.2 #2 cultural-exclusion
  concern (was breaking RTL languages and emoji).
- **Alternates require wrap storage** as a hard prerequisite
  (§7.6, §7.12.2). Wrap kind extended to
  `answer:N:alt:M`. Closes the v5.2 #3 immutable-circle bug.
- **CT-style public-key log moved from "open question" to
  acknowledged v7 priority** (§16, §13.7). Closes v5.1 #9.
- **`answer:N` wrap default-on wording revised** to honestly
  state the trade-off (§7.6). Closes v5.1 #6.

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
5. **Loss of any single passkey is recoverable.** With remaining
   passkeys: tombstone the lost one and enroll a replacement
   (§7.2). With all passkeys lost but email/password retained:
   §7.11 account recovery, then §7.10 per-circle answer recovery.
6. **Account takeover cannot silently destroy or pause pending
   deliveries.** Destructive operations require answer proof
   (§7.12). Heartbeat reset requires not only PRF capability but
   actual decryption of an existing owner_wrap (§7.14).

### What goal #1 does **not** promise

A live RCE attacker can serve malicious JS to a legitimate owner
session and exfiltrate plaintext, answers, or `K_root` during
normal use. We mitigate via the static delivery bundle on a
separate origin (§13) but cannot fully eliminate this when the
owner uses the app server's web interface.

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
- **Password-only operation** for circle creation/use. (Password
  remains a sign-in factor — see §7.1.)
- Defense against full hot RCE that also tampers with the static
  delivery bundle origin and public-key fetch. Scheduled to be
  addressed in v7 via CT-style log (§13.7, §16).
- Cryptographic completeness of the secret list per circle.

## 3. Terminology

| Term | Meaning |
|---|---|
| **Owner** | Authenticates via passkey (required) for sign-in; PRF-capable passkey additionally required to create circles. |
| **Recipient** | Receives secrets if owner becomes inactive. No account, no passkey, no prior visit. |
| **Secret** | Data the owner wants delivered. Plaintext exists only in the owner's browser at upload, and the recipient's browser at delivery. |
| **Circle** | A set of personal questions plus an associated `K_circle`. |
| **Envelope** | The set of CTR-encrypted Shamir shares (one per question, plus optional alternates) and the AES-GCM canary. |
| **Canary** | AES-GCM-authenticated short blob encrypted under `K_circle`. The only mechanism by which the recipient (or owner during recovery) verifies correct reconstruction. |
| **Manifest** | Owner-signed JSON describing every cryptographic and displayed parameter of the circle. |
| **K_S** | Per-secret random key (32 bytes). |
| **K_circle** | Per-circle random key (32 bytes). Wraps `K_S`; recovered by Shamir + canary. |
| **K_root** | Per-passkey root key, derived from one PRF call per session per passkey. |
| **prf_salt** | Per-passkey 32-byte value. NULL when tombstoned. |
| **PRF** | WebAuthn `prf` extension (CTAP2 `hmac-secret`). |
| **Tombstoned passkey** | `is_active=0`, `prf_salt=NULL`. Public key retained for past manifest verification. |
| **Recovery-enrolled passkey** | `enrolled_via_recovery=1`. Cleared **per-passkey** by canary-verified answer-typing performed using that specific passkey (§7.14.3). |
| **Pending-approval passkey** | `pending_approval=1`. Result of QR pairing (§7.2). Cannot sign in or do crypto until approved by an existing passkey. |
| **Heartbeat-reset operation** | An operation that includes successful unwrap of an existing owner_wrap (proves pre-existing access), OR canary-verified answer-typing on an existing circle. PRF assertion alone does not qualify. |
| **Destructive operation** | Any operation that reduces deliverability or correctness. Requires answer proof (§7.12). |
| **QR pairing** | Short-lived QR-mediated handoff for enrolling a passkey on a different device, with mandatory primary-device approval (§7.2). |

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
| **Account-recovery attacker** | Completes recovery + enrolls a passkey after 48 h | Cannot read secrets without answers. Cannot extend heartbeat (§7.14: requires successful unwrap or answer-typing — neither possible without answer knowledge). Cannot launder via QR (§7.2: QR-enrolled passkey inherits recovery flag). |
| **Password thief** | Has owner's password | Can sign in to dashboard. Cannot perform any crypto operation, modify circles, or extend heartbeat. |
| **QR token thief** | Briefly observes QR (camera, screen share, malicious extension, shoulder-surfing) | Can complete WebAuthn registration on a controlled device, but the resulting passkey is `pending_approval=1` and cannot do anything until primary device approves with PRF + 6-digit code match (§7.2). |
| **Malicious server JS** (RCE on app server) | Ships arbitrary code via app origin | Owner sessions exposed (can exfiltrate `K_root`, plaintext, answers including any stored `answer:N` wraps). Recipient delivery bundle and owner recovery bundle on **separate origin** (§13). **Caveat:** bundle fetches manifest signing public key from app server — full RCE that swaps the public key produces a forged manifest with no recipient-facing warning. Closed only by external trust anchor (v7 work item). |
| **Hot RCE with origin tampering** (full pipeline) | Compromises app + bundle origins + public-key fetch | No defense. Documented residual; v7 CT log target. |
| **Network MITM (post-TLS)** | Modifies in-flight traffic | Can DoS heartbeats / corrupt envelope uploads. Cannot recover plaintext. |
| **Compelled disclosure** | Subpoena | Server holds no decryption keys. Same as DB theft. |
| **Malicious recipient** | Has envelope, knows some answers | Decrypts their own delivery (intended). Cannot share before trigger. |

### Out of scope

- Owner-device compromise (passkey + browser RCE on owner's machine).
- Recipient-mailbox compromise + recipient knowledge.
- Quantum adversaries.

### Accepted residual risks

1. **Secret-list completeness:** DB attacker can omit individual
   secrets from a recipient's delivery. No mitigation in v6.
2. **Hot RCE with full pipeline tampering:** v7 work item.
3. **Targeted OSINT-augmented brute force on low-entropy answers:**
   strong question design is the only real defense.
4. **Account recovery completion by an attacker who controls the
   primary email AND no secondary email is configured.** Mitigated
   by strongly recommending secondary email at registration; not
   eliminated.
5. **Stored `answer:N` wraps expose normalized answers** (not raw)
   if `K_root` is exfiltrated by malicious owner-session JS.
   Documented opt-out at circle creation (§7.6).

## 5. Cryptographic primitives

| Use | Primitive | Parameters |
|---|---|---|
| Symmetric encryption (most uses) | AES-256-GCM | 96-bit nonce (random), 128-bit tag, AAD always populated (§5.2) |
| Share encryption | AES-256-CTR | 128-bit nonce (random); integrity via manifest envelope-hash binding (§5.3) |
| KDF from low-entropy answers | Argon2id | Default: `time=4, memory=128 MiB, threads=1`. See §5.1. |
| Threshold sharing | Shamir Secret Sharing | byte-wise GF(2^8); 32-byte secret → N 32-byte shares |
| Owner-side root key derivation | WebAuthn `prf` | salt = `passkeys.prf_salt` (per-passkey, 32 bytes); one assertion per session per passkey |
| Wrap-key derivation from K_root | HKDF-SHA256 | per-wrap salt + info string (§5.4) |
| Manifest signing | WebAuthn assertion | full assertion verification per §5.3 |
| Random number generation | `crypto/rand` (server) and `crypto.getRandomValues` (browser) | all keys, salts, nonces |
| Token storage | SHA-256 | tokens hashed at rest |
| Bundle integrity | SHA-384 | content-addressable URL + bootstrap self-check (§13) |
| Owner-intro display safety | CSS `unicode-bidi: isolate` + length cap | applied at render time (§5.3); no character stripping |

### 5.1 KDF tier policy

(Same as v5: Lite / Standard / Vault tiers with server-enforced
acknowledgement requirements.)

### 5.2 AAD format

```
"v6|" + role + "|" + sorted_kv_pairs
```

```
secret_payload:    owner_id, secret_id, version=v6
wrapped_K_S:       owner_id, circle_id, secret_id, version=v6
canary:            owner_id, circle_id, threshold_k, normalize_version,
                   kdf_params_hash, recipients_hash, question_set_hash,
                   version=v6
owner_wrap:        owner_id, circle_id, passkey_id, wrap_kind, version=v6
```

### 5.3 Manifest scope and signing

(Largely as v5; revised `owner_intro` rules.)

```json
{
  "version": "v6",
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
        {"alternate_index": 1, "kdf_salt": "...", "envelope_hash": "..."}
      ]
    }
  ],
  "recipient_emails_sorted": ["lowercase@example"],
  "canary_nonce": "base64",
  "owner_intro": "plain-text intro, NFKC-normalized, max 4 KiB"
}
```

#### `owner_intro` normalization (revised v6)

Browser normalizes the intro before canonicalization for signing:

1. **Unicode NFKC.** That's it — no character class stripping.
2. Cap consecutive newlines at 2.
3. Cap total length at 4 KiB after NFKC.

Specifically NOT done in v6 (changed from v5):

- **No stripping of bidi controls** (U+202A–U+202E, U+2066–U+2069).
  These are required for legitimate mixed-direction text in
  Arabic, Hebrew, Farsi, Urdu, etc.
- **No stripping of zero-width characters** (U+200B–U+200F,
  U+FEFF). ZWJ is required for emoji families/professions and
  Indic scripts (Devanagari, Bengali, Tamil, etc.).
- **No stripping of `Cf` category.** Cultural exclusion risk
  outweighs minimal spoofing benefit.

The bundle handles spoofing risk via **layout containment + bidi
isolation in CSS**, not by mutating user data:

```css
.owner-intro-container {
  unicode-bidi: isolate;        /* bidi context cannot escape */
  isolation: isolate;           /* visual stacking context cannot escape */
  direction: ltr;               /* the container itself is LTR */
  max-height: 200px;            /* cannot push other UI off-screen */
  overflow: auto;               /* scrollable */
  contain: layout style;        /* layout-affecting CSS cannot escape */
}
```

The sender-identity banner has `position: sticky; top: 0;` and is
positioned OUTSIDE the intro container, so layout in the intro
cannot displace it.

For visibility (not security), the bundle highlights characters in
the Unicode confusables list with a yellow underline + tooltip
("unusual character"). This is informational; the underlying text
is unchanged.

#### `envelope_hash` definition

(Same as v5.)

#### WebAuthn assertion signing & verification

(Same as v5; full WebAuthn spec compliance.)

**On any verification failure: FAIL CLOSED.** Every circle is
signed (no unsigned branch); failure means tampering.

### 5.4 HKDF info-string format

```
K_wrap = HKDF-SHA256(
  ikm = K_root,
  salt = 32 random bytes (per-wrap, stored alongside ciphertext),
  info = "v6|wrap|" + circle_id + "|" + wrap_kind,
  L = 32 bytes
)
```

`wrap_kind` values:
- `K_circle` — wraps the circle key
- `answer:N:alt:M` — wraps the normalized plaintext of question N's
  alternate M, where M=0 is the primary answer and M=1..k are
  alternates (NEW v6 — was `answer:N` in v5; expanded to support
  per-alternate storage)

## 6. Data model

### `users`

(Same as v5.)

### `passkeys` (revised v6)

| Column | Type | Notes |
|---|---|---|
| `id` | TEXT (uuid) | PK |
| `owner_id` | TEXT | FK |
| `credential_id` | BLOB | WebAuthn credential ID |
| `public_key` | BLOB | retained even after `is_active=0` |
| `prf_supported` | INTEGER (bool) | from registration response |
| `prf_salt` | BLOB (32) NULL | NULL when tombstoned |
| `is_active` | INTEGER (bool) | 0 = tombstoned |
| `pending_approval` | INTEGER (bool) | **NEW v6**: 1 if QR-paired and not yet approved by primary device. Cannot sign in or do crypto. |
| `enrolled_via_recovery` | INTEGER (bool) | Set at recovery-flow enrollment OR if QR-paired by a recovery-enrolled passkey. **Cleared per-passkey** (§7.14.3). |
| `device_label` | TEXT | user-supplied name |
| `created_at` | INTEGER | |
| `tombstoned_at` | INTEGER NULL | |
| `approved_at` | INTEGER NULL | when `pending_approval` was cleared |

### Other tables

(Same as v5: `circles`, `circle_questions`, `circle_envelopes`,
`circle_envelope_alternates`, `circle_canary`,
`circle_secret_keys`, `circle_owner_wraps`, `recipients`,
`circle_recipients`, `delivery_tokens`, `device_pairing_tokens`,
`account_recovery_requests`, `circle_audit`.)

`circle_owner_wraps.wrap_kind` now uses extended format
`answer:N:alt:M` (where M=0 is primary).

### `delivery_tokens` (revised v6)

| Column | Type | Notes |
|---|---|---|
| `token_hash` | BLOB (32) | PK |
| `purpose` | TEXT | **NEW v6**: `recipient_delivery` or `owner_recovery` |
| `circle_id` | TEXT | FK |
| `recipient_id` | TEXT NULL | FK; NULL for owner_recovery tokens |
| `owner_id` | TEXT NULL | FK; NULL for recipient_delivery tokens |
| `state` | TEXT | as v5 |
| `created_at` | INTEGER | |
| `expires_at` | INTEGER | |
| `attempts` | INTEGER | |
| `last_attempt_at` | INTEGER | |
| `consumed_at` | INTEGER NULL | |
| `opened_at` | INTEGER NULL | |

The `purpose` field unifies recipient delivery and owner recovery
under one token table; both run on the static delivery origin
(§7.10).

## 7. Flows

### 7.1 Registration with mandatory passkey (revised v6)

**Step 1: email + password** (sign-in factors).

**Step 2: mandatory passkey enrollment.** The user must enroll at
least one passkey to complete registration.

The passkey does **not** need to support PRF at registration. UI
surfaces `prf_supported` per passkey. If the user enrolls a
non-PRF passkey, they can sign in but cannot create circles until
they add a PRF-capable passkey.

UI copy at enrollment:

> **Set up your secure key**
>
> A passkey on this device (fingerprint, face, or PIN) protects
> your account.
>
> Some features — specifically setting up encrypted messages —
> require a passkey that supports a feature called PRF. Most
> hardware security keys (YubiKey, etc.) and password managers
> (1Password, Bitwarden) support it. Some built-in OS passkeys
> may not.
>
> *We'll detect support automatically and let you know.*
>
> [Enroll a passkey now]

After enrollment, server records `prf_supported = (response
indicates PRF enabled)`. UI shows the result and, if no PRF,
recommends adding a PRF-capable key.

**Step 3 (only if first enrolled passkey supports PRF): strongly
nudge backup device.** Same as v5 §7.1 step 3 → leads into §7.2.

**Step 4 (only if no PRF-capable passkey): blocked from circle
creation.** UI shows: *"To set up encrypted messages, you'll need
to add a passkey that supports PRF. We tested your current device
and it doesn't appear to support this. [Add a different device or
key]"*

### 7.2 QR pairing with primary-device approval (revised v6)

**On primary device:**

1. Owner clicks "Add a device". Owner authenticates with an
   existing passkey (fresh PRF assertion if possible; bare
   assertion if not).
2. Server generates `raw_token = random(32)`, stores
   `SHA256(raw_token)` in `device_pairing_tokens` with
   `expires_at = now + 5 minutes`, state `active`,
   `creating_session_id`, `initiating_passkey_id` (NEW v6).
3. Server also generates a 6-digit confirmation code, stores it
   alongside.
4. Browser displays QR code with URL
   `https://app.example.com/pair/<base64url(raw_token)>`, and
   the 6-digit code prominently below it.

**On secondary device:**

5. Owner opens URL.
6. Page displays: *"Add this device to [owner.email]'s account?"*
   with the 6-digit code that the user expects to see.
7. On Continue, server validates token and begins WebAuthn
   registration ceremony.
8. New device performs WebAuthn registration. Server stores new
   passkey row with:
   - `pending_approval = 1`
   - `is_active = 0`
   - `enrolled_via_recovery = (initiating_passkey.enrolled_via_recovery)`
     **(NEW v6: inherits parent's flag)**
   - `prf_salt = random(32)` (only if PRF supported)
   - `device_label = "<provided by user>"`
9. Server marks pairing token `consumed`, sets
   `consumed_by_passkey_id`.
10. Secondary device displays its info (device type, IP,
    location-from-IP, the 6-digit code) and a message:
    *"Now ask your other device to confirm this enrollment."*

**On primary device (approval ceremony):**

11. Primary polls server, sees pending passkey, displays
    side-by-side the code + secondary's device info.
12. Owner verifies the code matches (out-of-band: looking at the
    secondary device or the user themselves operating both).
13. Owner clicks "I confirm this is my device". Primary performs
    a fresh PRF assertion (proves continuous possession).
14. Server clears `pending_approval = 0`, sets `is_active = 1`,
    `approved_at = now`. Until this point, the new passkey
    cannot sign in or do anything.
15. Server appends `passkey_approved` audit event.

**Wraps for new passkey:** the primary is offered to perform the
wrap-creation ceremony per §7.3 either now or later.

**If primary doesn't approve within 10 minutes:** server marks
the new passkey `is_active = 0` permanently (effectively
deletes it).

**Token-thief defense:** an attacker who briefly observed the
QR can complete the secondary-device enrollment but cannot
complete the approval ceremony (which requires physical access to
the primary device + matching the 6-digit code). Their pending
passkey times out and is deleted.

### 7.3 Adding wraps for a passkey

(Same as v5 §7.3.)

### 7.4 Tombstoning a passkey (revised v6 — clarified)

1. Owner triggers "remove this device".
2. **If this is the only active passkey:** UI shows: *"This is
   your only device. Removing it will lock you out of crypto
   operations. To recover, you'll need to use the 'Lost all
   passkeys' flow which takes 48 hours by email. Continue?"*
   - If owner confirms: tombstone proceeds. Owner is then in
     the §7.11 flow.
   - If owner cancels: tombstone refused.
3. **If other active passkeys exist:** standard tombstone flow:
   - `is_active = 0`, `tombstoned_at = now`, `prf_salt = NULL`
   - Delete `circle_owner_wraps` for this passkey
   - Public key retained for past manifest verification

**Lost-single-passkey path (resolves Goal #5 ambiguity):**

- If you have **another active passkey** on a different device:
  use it to tombstone the lost one (§7.4) and enroll a
  replacement (§7.2 QR pairing or direct enrollment from primary).
- If you have **no other passkey** but still have email +
  password access: use the §7.11 account recovery flow (48-hour
  delay, dual-channel notifications), then enroll a new passkey.
  Run §7.10 per circle to recover crypto access.

### 7.5 Creating a secret

(Same as v5.)

### 7.6 Creating a new circle (revised v6)

**Pre-check:** if owner has zero PRF-capable active passkeys, UI
blocks circle creation:

> **You need a PRF-capable passkey to create a circle.**
>
> Your current passkeys can sign you in but don't support the
> cryptographic feature needed for encrypted messages. Most
> hardware security keys (YubiKey, etc.) and password managers
> (1Password, Bitwarden) support it.
>
> [Enroll a PRF-capable passkey]

If the owner has at least one PRF-capable active passkey, proceed.

(Steps 1-3 same as v5: questions, answers, "type as recipient
would" check.)

**Step 4: answer wrap storage prompt (revised wording v6).**

> **Save your answers for easier maintenance?**
>
> Storing your answers (encrypted under your passkey) lets you
> later modify this circle — change threshold, rotate keys, add
> alternates — without re-typing.
>
> *What this means:* your normalized answers are encrypted on
> the server using a key only your passkey can derive. We never
> see them. The trade-off: if your browser session is compromised
> by malicious code, that code could decrypt your answers in
> addition to the circle key, potentially using them against
> you elsewhere.
>
> Without storage, modifications require re-typing answers, and
> *you cannot use alternate answers* (which require storage).
>
> [☑ Store answer wraps (recommended)]
> [I prefer not to (no alternates; modifications require
> re-typing)]

**Step 4a: alternates require storage (NEW v6).** If the owner
opted out of wrap storage, the alternate-answer UI is disabled
with a tooltip: *"Alternates require answer wrap storage so we
can re-derive them when needed. Enable storage above to use
alternates."*

(Steps 5-9 same as v5: KDF tier, derive H_i, generate K_circle,
Shamir, encrypt envelopes, compute envelope hashes.)

10. Browser computes canary.
11. Browser builds JCS-canonicalized `manifest_json` per §5.3,
    including NFKC-normalized `owner_intro`.
12. Browser performs WebAuthn assertion with `challenge =
    SHA256(manifest_bytes_canonical)`.
13. Browser performs **one PRF assertion per active PRF-capable
    enrolled passkey** sequentially. For each:
    a. PRF → `K_root[passkey_id]`
    b. Derive `K_wrap` for `K_circle` via HKDF; encrypt and
       upload as `wrap_kind = "K_circle"`.
    c. **If owner opted in to wrap storage:** for each question N
       and each answer (M=0 primary, M=1..k alternates), derive
       `K_wrap` for `wrap_kind = "answer:N:alt:M"`, encrypt the
       normalized answer plaintext, upload.
14. Browser uploads atomically. Server inserts rows; runs KDF
    tier enforcement.
15. Browser zeroes sensitive material.
16. Server appends `created` event. **Updates
    `last_heartbeat_at`** (this is a heartbeat-reset operation
    only because we used PRF AND created K_circle — actually
    creating a new circle is NOT heartbeat-reset under the v6
    rule; see §7.14 — we update only the `last_session_at` here.
    The first ADD of a secret to an existing circle is the first
    heartbeat-reset operation).

Wait — clarification: under v6 §7.14, heartbeat resets only on
**successful unwrap** of an existing wrap. Circle creation
includes WRAPPING (not unwrapping), so it does NOT reset
heartbeat.

(Updated step 16: server appends `created` event; heartbeat is
NOT updated by circle creation. The first time the owner
adds a secret to an existing circle — which involves unwrapping
that circle's `K_circle` wrap — is when heartbeat updates.)

This closes the dummy-circle-resets-heartbeat loophole at the
root: creating a circle never resets heartbeat, regardless of
which passkey is used.

### 7.7 Adding a secret to an existing circle

(Same as v5; this is a heartbeat-reset operation because it
unwraps `K_circle`.)

### 7.8 Adding a recipient to a new circle that re-uses some questions

(Same as v5, with v6 wrap_kind format.)

### 7.9 Delivery to a recipient

(Same as v5 §7.9, with the `unicode-bidi: isolate` CSS for
`owner_intro` per §5.3.)

### 7.10 Owner recovery via answers (revised v6 — explicit static origin)

When owner has lost all `circle_owner_wraps` for a circle (e.g.,
after enrolling a new passkey via §7.11 account recovery, or
otherwise being unable to unwrap):

1. Owner clicks "Restore access to this circle" in the dashboard
   (on `app.example.com`).
2. App server creates a `delivery_tokens` row with
   `purpose = "owner_recovery"`, `owner_id = current owner`,
   `circle_id = target circle`, `recipient_id = NULL`.
3. App server emails the owner (primary email) a URL:

   ```
   https://deliver.example/v1/<bundle_hash>/?token=<owner-recovery-token>
   ```

   **Same static delivery origin as recipient delivery.** This is
   critical: answer entry happens on the hardened static origin,
   not the app origin. Even if the app server is compromised by
   malicious JS, owner recovery answer typing is not exposed to
   it.

4. Owner clicks the link in their email. Bundle loads on the
   static origin per §13.
5. Bundle calls app API for circle data + manifest, performs
   manifest verification (§7.9.3), shows questions.
6. Owner types answers. Combinatorial search per §7.9.4.
7. On canary verification success: bundle **POSTs to the app
   server**:
   - The new wraps to insert (`K_circle` wrap and any `answer:N:
     alt:M` wraps if the owner is re-enabling storage), encrypted
     under the owner's new passkey's `K_root` (PRF assertion
     happens in the bundle on the static origin)
   - **Note:** PRF assertion on the static origin is for the
     owner's currently-active passkey, which was enrolled on the
     app origin. WebAuthn allows credentials registered on any
     origin under the same RP ID to assert on any other origin
     under that RP ID. We need both `app.example.com` and
     `deliver.example.com` to use the same RP ID (probably
     `example.com`) for this to work. Document explicitly.
8. App server inserts new wraps, marks token `consumed`, appends
   `recovery_succeeded` event.
9. **Per §7.14.3:** the answer-typing canary verification clears
   `enrolled_via_recovery = 0` for THIS specific passkey.
10. Old wraps not auto-deleted; owner cleans up later.

### 7.11 Account recovery (lost all passkeys)

(Same as v5 §7.11. The newly enrolled passkey is flagged
`enrolled_via_recovery = 1`. Per §7.14.3, this flag is cleared
per-passkey only by canary-verified answer-typing using that
specific passkey, which happens during §7.10 owner recovery.)

### 7.12 Destructive operations

#### 7.12.1 Authorization flow

(Same as v5.)

#### 7.12.2 Re-encryption mechanics per operation (revised v6)

| Operation | With stored wraps | Without stored wraps (opt-out) |
|---|---|---|
| Delete circle | k answers (canary) | k answers |
| Revoke per-recipient | k answers | k answers |
| Add a recipient | k answers | k answers |
| Lower or raise `threshold_k` | All n primary + all alternates auto-unwrapped from `answer:N:alt:M` wraps | **Locked out if any answer forgotten or alternates exist.** UI: "You opted out of answer storage and have alternates. To change threshold, recreate the circle." |
| Add a question | k existing + new question's primary (+ alternates if any) | k existing (typed) + new question's primary (typed) — alternates require storage so opt-out users have none |
| Remove a question | k answers | k answers |
| Change `kdf_params` | All n primary + all alternates auto-unwrapped | Same lockout as threshold change |
| Change `inactivity_threshold_days` | k answers | k answers |
| Pause scheduler / change emails / disable reminders | k answers | k answers |

For threshold or KDF changes with stored wraps:
1. Owner authenticates (PRF on active passkey).
2. Browser unwraps `K_circle` AND every `answer:N:alt:M` value
   from `circle_owner_wraps`.
3. Browser regenerates Shamir polynomial / re-derives every
   `H_i` per the new params.
4. Browser re-encrypts every primary share AND every alternate
   share with the new `H_i` values.
5. Browser recomputes every `envelope_hash`, regenerates canary,
   updates manifest, re-signs.
6. Atomic upload replaces old envelope rows.

#### 7.12.3 Tombstone deletion (dynamic window)

(Same as v5: `delete_purge_at = max(now+30d,
scheduled_trigger+7d)`.)

#### 7.12.4 Recipient notification on deletion (opt-in default OFF)

(Same as v5.)

#### 7.12.5 Long-delay passkey-only deletion (escape hatch)

(Same as v5: 90-day delay, recipient notification forced ON.)

### 7.13 Per-passkey rotation

(Same as v5.)

### 7.14 Heartbeat (revised v6 — successful-unwrap rule)

**Two timestamps in `users`:**

- `last_session_at` — updated on any successful authentication.
- `last_heartbeat_at` — updated only on **heartbeat-reset
  operations** as defined below.

#### 7.14.1 Heartbeat-reset operations (NEW v6 stricter rule)

A heartbeat-reset operation is one that:

1. Includes at least one **successful unwrap of an existing
   `circle_owner_wraps` row using a passkey with
   `enrolled_via_recovery = 0` AND `pending_approval = 0`**, OR
2. Reaches **canary verification on an existing circle** via
   answer-typing (this proves pre-existing knowledge regardless
   of which passkey is used)

In other words:
- PRF assertion alone: not heartbeat-reset
- Creating a new circle (PRF + wrap creation, no unwrap): not
  heartbeat-reset
- Adding a secret to an existing circle (PRF + unwrap of
  K_circle): heartbeat-reset
- Modifying a circle (PRF + unwrap): heartbeat-reset
- §7.10 owner recovery (canary verification): heartbeat-reset
- §7.12 destructive operation authorization (canary
  verification): heartbeat-reset
- Account recovery completion (no PRF, no unwrap, no canary):
  not heartbeat-reset
- QR-paired passkey before approval: cannot do anything
- QR-paired passkey after approval, before wraps exist: PRF
  works but no unwrap target → not heartbeat-reset

#### 7.14.2 Why this closes multiple exploits

- **Ghost-passkey exploit (v5.1 #1):** a passkey with no wraps
  cannot perform an unwrap → cannot reset heartbeat.
- **Recovery-laundering via QR (v5.2 #1):** QR-paired passkey
  inherits parent's `enrolled_via_recovery`. A
  recovery-flagged passkey cannot reset heartbeat via unwrap
  even if it has wraps (the rule excludes
  `enrolled_via_recovery = 1` passkeys from the unwrap path).
  Only canary-verified answer-typing can promote.
- **Dummy-circle exploit (v4.2 #1):** circle creation does not
  involve unwrap → not heartbeat-reset.

#### 7.14.3 Per-passkey recovery promotion (revised v6)

`enrolled_via_recovery` is cleared **per passkey**, not
account-wide. The flag is cleared on a passkey when:

- Canary-verified answer-typing succeeds AND
- The session is authenticated by THAT specific passkey (i.e.,
  the PRF assertion that gates the operation was on this
  passkey)

After clearing, the passkey can perform heartbeat-reset
operations normally.

If an attacker has Passkey A (recovery-enrolled) and the legitimate
owner later enrolls Passkey B (also via recovery, since they had
no other passkeys), and Passkey B successfully completes
answer-typing on a circle:

- Passkey B's `enrolled_via_recovery` clears (legitimate user
  proved knowledge with this specific passkey).
- Passkey A's `enrolled_via_recovery` does NOT clear (was not
  used for the canary verification).
- Attacker's Passkey A remains heartbeat-ineligible.

#### 7.14.4 Reminder schedule

(Same as v5.)

#### 7.14.5 Why password alone can't extend heartbeat

(Same as v5: password sign-in does not produce PRF, no unwrap
possible, no canary.)

### 7.15 Delivery token state machine

(Same as v5.)

### 7.16 Migrating existing legacy-encrypted secrets

Out of scope.

## 8. Online rate limiting

(Same as v5.)

## 9. Honest framing of online rate limiting and link compromise

(Same as v5.)

## 10. Honest entropy framing

(Same as v5.)

## 11. Answer normalization

(Same as v5.)

## 12. Question authoring guidelines

(Same as v5, with the v6 rule that alternates require wrap
storage — UI disables alternate options if storage is opted out.)

## 13. Static delivery bundle and bootstrap

### 13.1 Strict CSP with explicit Trusted Types policy (revised v6)

HTTP response includes:

```
Content-Security-Policy:
  default-src 'none';
  script-src 'sha384-<bootstrap-hash>' 'sha384-<bundle-script-hash-1>' ...;
  style-src 'sha384-<stylesheet-hash-1>' ...;
  img-src 'self';
  connect-src https://app.example.com;
  form-action 'none';
  frame-ancestors 'none';
  base-uri 'none';
  require-trusted-types-for 'script';
  trusted-types bundle-bootstrap;
```

**Trusted Types policy (NEW v6 — explicit):**

The bootstrap defines the only Trusted Types policy permitted by
the CSP, named `bundle-bootstrap`:

```javascript
const policy = trustedTypes.createPolicy('bundle-bootstrap', {
  createScriptURL(url) {
    if (KNOWN_BUNDLE_URLS.has(url)) return url;
    throw new TypeError('Disallowed script URL: ' + url);
  },
  createHTML(html) {
    if (KNOWN_BOOTSTRAP_HTML.has(html)) return html;
    throw new TypeError('Disallowed HTML');
  },
  createScript(_) {
    throw new TypeError('No inline scripts allowed');
  }
});
```

`KNOWN_BUNDLE_URLS` is a hardcoded set of the SRI-pinned bundle
script URLs. `KNOWN_BOOTSTRAP_HTML` is a hardcoded set of
specific error/loading HTML strings the bootstrap may need.

The bootstrap appends bundle scripts using:
```javascript
const url = policy.createScriptURL('https://deliver.example/v1/<hash>/bundle-main.js');
const script = document.createElement('script');
script.integrity = 'sha384-<bundle-main-hash>';
script.src = url;
script.crossOrigin = 'anonymous';
document.head.appendChild(script);
```

For error UI:
```javascript
errorContainer.innerHTML = policy.createHTML(KNOWN_BOOTSTRAP_HTML.INTEGRITY_FAIL);
```

Any DOM API call in the bootstrap that takes a string accepted by
the browser as code (`innerHTML`, `outerHTML`, `script.src`,
`document.write`, etc.) must go through this policy or the browser
will block it.

### 13.2 Bootstrap inert until self-check

(Same as v5.)

### 13.3 What the bootstrap defends against

(Same as v5.)

### 13.4 What it does NOT defend against (honest disclaimer)

(Same as v5.)

### 13.5 Operational

(Same as v5.)

### 13.6 Email body text

(Same as v5.)

### 13.7 Public-key fetch caveat (revised v6)

The bundle fetches the manifest signing public key from the app
server. A full app-server RCE that swaps the public key produces
a forged manifest signed by the swapped key; the bundle's
signature check succeeds against the swapped key; **no
recipient-facing warning**.

**This is the largest residual risk in v6 and is the planned
v7 work item:** a Certificate-Transparency-style append-only
public log of owner public keys, hosted on a third-party
infrastructure independent of both `app.example.com` and
`deliver.example.com`. Bundle would verify the public key
against the log entry before accepting a signature.

Out of scope for v6. Tracked.

## 14. Why not PAKE / OPAQUE

(Same as v5 §14.)

## 15. What the server stores in plaintext

- Users: as v5
- Passkeys: as v5 plus `pending_approval`, `approved_at`
- All other tables: as v5 with `delivery_tokens` extended for
  `purpose` and `owner_recovery` flow

## 16. Open questions

- **Multi-recipient circles:** UX for "this question must be
  answerable by all members of this circle". v6 may default to
  one recipient per circle.
- **Owner-side backup export:** sealed offline copy encrypted
  with a passphrase. Useful but adds attack surface.
- **Optional TOTP 2FA for sign-in:** while password is no longer
  used for crypto, adding TOTP to sign-in would harden against
  password thieves accessing the dashboard.
- **Recovery edge cases when owner has both a normal passkey AND
  a recovery-enrolled passkey:** is the per-passkey promotion
  rule sufficient if the user mostly uses one and rarely the
  other?
- **QR pairing UX for visually-impaired users:** the 6-digit
  code visual matching may not work; need an audio alternative.
- **Authenticator selection guidance:** maintain a public
  knowledge-base page listing authenticators known to support
  PRF reliably across sync (especially iCloud Keychain status
  in 2026).

### Acknowledged v7 priorities (NEW v6)

- **CT-style public-key log** for owner manifest signing keys
  (§13.7). Eliminates the largest residual risk in v6.
- **Optional 2FA at sign-in** to harden against password
  compromise allowing dashboard access.

## 17. Implementation order

Each step is independently shippable.

1. **Replace hardcoded master key with env-var-derived key.**
2. **Add WebAuthn PRF support.** Store `prf_supported` and
   per-passkey `prf_salt`.
3. **Schema migrations.** All v6 tables and columns:
   - `passkeys.prf_salt`, `passkeys.enrolled_via_recovery`,
     `passkeys.pending_approval`, `passkeys.approved_at`,
     `passkeys.device_label`
   - Drop `circles.is_signed`
   - Drop `users.app_prf_salt`
   - `device_pairing_tokens` with `initiating_passkey_id` and
     6-digit code
   - `delivery_tokens.purpose`
   - `circle_owner_wraps.wrap_kind` extended to `answer:N:alt:M`
4. **Mandatory passkey at registration** (§7.1) with PRF
   detection and clear messaging.
5. **QR pairing with primary-device approval** (§7.2) including
   6-digit code, `pending_approval` state, parent-flag
   inheritance.
6. **Crypto library, browser side.** Argon2id WASM tiers,
   AES-GCM/CTR (WebCrypto), Shamir, normalization (NFKC only —
   no character class stripping for `owner_intro`), HKDF, PRF
   helpers, combinatorial search Web Worker.
7. **Crypto library, server side.** WebAuthn assertion
   verification per §5.3, AAD construction, KDF tier
   enforcement.
8. **Owner circle creation** with mandatory manifest signing,
   per-passkey PRF ceremonies, default-on `answer:N:alt:M` wrap
   storage, alternate-requires-storage UX.
9. **Static delivery bundle** with revised CSP + Trusted Types
   policy + stylesheet SRI + `unicode-bidi: isolate` for
   `owner_intro` rendering.
10. **Recipient delivery flow** end-to-end with mandatory
    manifest verification.
11. **Owner recovery via answers** (§7.10) on the static
    delivery origin (cross-origin RP ID setup).
12. **Account recovery** (§7.11) with per-passkey
    `enrolled_via_recovery` flag handling.
13. **Destructive operations** with full re-encryption mechanics
    per §7.12.2 including alternate handling.
14. **Per-passkey rotation** (§7.13).
15. **Heartbeat semantics** (§7.14) with successful-unwrap rule
    and per-passkey promotion.
16. Question template library and tiered-mode UI.

## Appendix: notes for challengers

If you are reviewing this document adversarially, please consider:

- **Successful-unwrap heartbeat rule (§7.14.1):** are there other
  PRF-only operations that effectively act as heartbeat extensions
  we missed? Specifically: rotating a passkey, removing other
  passkeys, changing account-level settings (which are now
  destructive ops requiring answer-typing — does that close
  everything?).
- **QR pairing approval (§7.2):** is the 6-digit code resistant to
  shoulder surfing if both devices are next to each other (which is
  the intended use case — owner pairing their own phone)? Should we
  use a graphical confirmation (QR-on-secondary scanned by primary)
  instead/additionally?
- **Per-passkey recovery promotion (§7.14.3):** if an attacker has
  recovered Passkey A and the owner returns and recovers Passkey B,
  but the owner's first action is to use Passkey B to delete
  Passkey A (a tombstone), is that operation answer-gated? (Yes,
  via §7.4 and §7.12.) Is the answer-typing during tombstoning
  enough to promote Passkey B? (Yes per §7.14.3.) Does it
  inadvertently promote A before A is tombstoned? (No — promotion
  is per-passkey, only on the asserting one.)
- **Owner recovery on static origin (§7.10):** does the
  cross-origin WebAuthn RP ID setup (single RP ID covering both
  app and delivery origins) introduce any attack surface? In
  particular: can a phishing site under `something.example.com`
  trigger WebAuthn assertions that the user thinks are for our
  app?
- **Alternates require wrap storage (§7.6, §7.12.2):** does the
  forced coupling create a wrong incentive (users opt in to
  storage just to use alternates, increasing OSINT exposure)? Is
  there a meaningful subset of users for whom alternates without
  storage would be acceptable (e.g., they accept eventual
  immutability)?
- **`unicode-bidi: isolate` (§5.3):** is this CSS property
  sufficient on all modern browsers? Are there any combinations
  of CSS injection that could escape the isolate context (e.g.,
  via `position: fixed` inside the intro)? `contain: layout
  style` should help — verify.
- **Trusted Types policy (§13.1):** does the `KNOWN_BUNDLE_URLS`
  set need updates per release? How is the bootstrap kept in sync
  with bundle releases — is there a mechanism, or is this
  manually maintained per release?
- **Wrap storage threat model (§7.6, residual #5):** the v6 copy
  honestly states that stored answers are exfiltratable on K_root
  compromise. Is this enough to inform owners, or does it bury
  the trade-off? Should there be a more prominent default-OFF
  option for security-paranoid users?
- **PRF detection at registration (§7.1):** can a malicious
  authenticator falsely claim PRF support? What happens if the
  user enrolls, the server records `prf_supported=true`, and
  later PRF calls fail?
- **Performance:** with stored `answer:N:alt:M` wraps for `n=8,
  k=5` Vault circle with 3 alternates per question, that's `8 *
  (1+3) = 32` wraps per passkey. For a user with 4 passkeys,
  `32 * 4 = 128` wrap rows per circle. Practical?

We welcome counter-examples and concrete attack scenarios; please
file them as `secret-encryption-challenger-v6-X.md` in `docs/`.
