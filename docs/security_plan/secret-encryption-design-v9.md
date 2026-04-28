# Secret Encryption — Design (v9)

> **Status:** design proposal, ready for adversarial review. Supersedes
> v8 (`secret-encryption-design-v8.md`, retained as a historical
> record). Incorporates fixes for issues raised in challenger reviews
> v0.1 through v8.2 (all retained as `*-challenger-*.md`). The current
> implementation uses a hardcoded master key (see
> `internal/crypto/crypto.go` and
> `internal/web/handlers/secrets.go:714`); this document describes the
> replacement architecture.

## Changes from v8 (summary)

For challengers comparing against v8:

**Critical fixes:**

- **AAD `passkey_id` cross-check at promotion** (§5.2, §7.10).
  Closes the v8.1 #1 / v8.2 #4 catastrophic two-assertion
  substitution attack. Server now requires every new wrap's AAD
  `passkey_id` to equal the verified credential ID from the
  promotion assertion. Substitution by MITM is detected
  cryptographically.
- **Operation context binding in WebAuthn challenges** (§5.5).
  Challenges now embed an `operation_context` (target IDs,
  mutation type, etc.) and `operation_context_hash`. Server
  rejects assertions whose endpoint context doesn't match what
  the challenge committed to. Closes v8.2 #1.
- **Challenge lookup by `challenge_hash`** (§5.5, §6). v8 stored
  challenges by `nonce_hash` but WebAuthn returns the canonical
  `challenge` bytes (= the SHA-256 of the payload). Lookup table
  now keyed by `challenge_hash`. Closes v8.2 #2.
- **Concrete bundle redirect binding via `bundle_resolutions`
  table** (§13.6, §6 NEW table). HTTP 302 alone doesn't create
  cryptographic binding; v9 introduces a server-side resolution
  record that the bundle must reference in its
  `POST /v1/begin/<token>`. Closes v8.2 #3.
- **IP/owner/token/operation_type rate limits** (§8). v8's
  per-session limit was bypassable with disposable sessions. v9
  rate-limits across multiple axes. Closes v8.1 #3 / v8.2 #6.
- **Partial unique index for `is_current_safe`** (§6, §13.6).
  Bundle release atomicity is now a database invariant, not
  admin discipline. Closes v8.2 #7.
- **Signed preflight manifest, no live external APIs at startup**
  (§13.8.1). Closes v8.1 #2 / v8.2 #8.
- **Rolling time estimate + thermal throttle detection** (§7.12.2).
  Closes v8.1 #4.
- **Incognito mode detection with honest warning** (§7.12.2).
  Closes v8.1 #5.
- **IndexedDB TTL + explicit resume/forget UX + no derived
  material in cross-device handoff** (§7.12.2). Closes v8.2 #5.
- **Explicit acknowledgment: v9 is NOT complete against app-server
  key-substitution attacks** (§13.9). CT-style log is the v10
  blocker. Closes v8.2 #9.

## 1. Goals

(Same as v8.)

## 2. Non-goals

(Same as v8, plus:)

- **Completeness against app-server-controlled manifest signing
  public key swap.** Documented residual risk; v10 work item
  (§13.9).

## 3. Terminology

(Same as v8, plus:)

- **Operation context:** a structured object embedded in WebAuthn
  challenges describing the target of the operation
  (`circle_id`, `mutation_type`, `credential_id_to_be_promoted`,
  etc.). Bound by `operation_context_hash` in the signed challenge
  payload (§5.5).
- **Bundle resolution:** a server-side, one-shot record linking a
  delivery token to the specific bundle hash served at request
  time. Required for the bundle's `POST /v1/begin/<token>` to
  succeed (§13.6).

## 4. Threat model

(Same as v8, with two row updates:)

| Adversary | Capability | Defense / residual risk (v9 update) |
|---|---|---|
| **MITM on owner-recovery POST** | Modifies the recovery completion request | Cannot substitute promoted credential — every new wrap's AAD includes `passkey_id`; server rejects if the verified `promotion_assertion` credential ID does not equal every wrap's `passkey_id`. AAD tampering breaks AEAD. New wrap forging requires `K_circle` (which requires answers). |
| **DoS via session-disposable challenge requests** | Drops session, requests challenge, repeats | Multi-axis rate limits (IP, account, token, anon session creation) cap throughput regardless of session disposability (§8). Cron cleanup keeps `webauthn_challenges` size bounded. |

(Other rows same as v8.)

### Accepted residual risks (revised v9)

1. Secret-list completeness — DB attacker can omit individual
   secrets.
2. **Hot RCE with manifest-key substitution: NOT closed in v9.**
   App-server compromise that swaps the owner's manifest signing
   public key produces a forged manifest with no recipient-facing
   warning. **CT-style log is the v10 blocker for this.** v9 is
   not described as complete against this adversary class.
3. Targeted OSINT-augmented brute force on low-entropy answers.
4. Account recovery completion by an attacker who controls the
   primary email AND no secondary email is configured.
5. Stored `answer:N` wraps expose normalized answers (not raw) on
   `K_root` exfiltration.

## 5. Cryptographic primitives

(Same as v8 with version strings bumped to `v9`.)

### 5.1 KDF tier policy

(Same as v8.)

### 5.2 AAD format (revised v9)

```
"v9|" + role + "|" + sorted_kv_pairs
```

```
secret_payload:    owner_id, secret_id, version=v9
wrapped_K_S:       owner_id, circle_id, secret_id, version=v9
canary:            owner_id, circle_id, threshold_k, normalize_version,
                   kdf_params_hash, recipients_hash, question_set_hash,
                   version=v9
owner_wrap:        owner_id, circle_id, passkey_id, wrap_kind, version=v9
```

The `owner_wrap` AAD continues to include `passkey_id`. **NEW v9
enforcement** (§7.10): at promotion time, server requires the
verified credential ID from the promotion assertion to equal every
new wrap's AAD `passkey_id`. Mismatch = reject.

### 5.3 Manifest scope and signing

(Same as v8.)

### 5.4 HKDF info-string format

```
K_wrap = HKDF-SHA256(
  ikm = K_root,
  salt = 32 random bytes,
  info = "v9|wrap|" + circle_id + "|" + wrap_kind,
  L = 32 bytes
)
```

### 5.5 Purpose-bound + context-bound WebAuthn challenges (revised v9)

Every challenge issued by the server includes both an operation
type AND an operation context. The challenge payload is:

```json
{
  "version": "v9",
  "operation_type": "<enum value>",
  "operation_context": {
    "circle_id": "...",         // when applicable
    "mutation_type": "...",     // for modify_circle
    "credential_id_to_be_promoted": "...", // for promote_after_recovery
    "secret_id": "...",         // for add_secret_to_circle
    ...
  },
  "operation_context_hash": "<base64url SHA256(JCS(operation_context))>",
  "issued_at": <unix ms>,
  "expires_at": <unix ms>,
  "session_id": "<server session id>",
  "nonce": "<base64url 32 random bytes>"
}

challenge_payload_canonical = JCS_canonicalize(payload)
challenge_hash = SHA256(challenge_payload_canonical)
challenge (returned to client) = base64url(challenge_hash)
```

Server stores by `challenge_hash` (NEW v9 — was `nonce_hash` in
v8) so lookup matches what WebAuthn returns in the assertion.

When the bundle/browser submits the assertion back, the server:

1. Computes `challenge_hash = SHA256(clientDataJSON.challenge bytes)`.
   Looks up by that hash.
2. Verifies the challenge has not expired and has not been
   consumed.
3. **Verifies the API endpoint's request context matches the
   challenge's `operation_context`.** Specifically: if endpoint
   says "modify circle X", the challenge's `operation_context.circle_id`
   must equal X.
4. Performs standard WebAuthn assertion verification.
5. Marks the challenge consumed (one-shot).
6. Updates `last_heartbeat_at` only if the operation type is in
   the heartbeat-eligible allowlist.

This prevents replay/cross-context misuse (a `modify_circle`
challenge issued for circle X cannot be used to modify circle Y).

#### Operation-type enum

(Same as v8, with the v9 clarification that
`promote_after_recovery` requires
`operation_context.credential_id_to_be_promoted` and
`operation_context.circle_id`.)

## 6. Data model

(Same as v8 with these revisions:)

### `webauthn_challenges` (revised v9)

| Column | Type | Notes |
|---|---|---|
| `challenge_hash` | BLOB (32) | PK; **renamed v9 from `nonce_hash`**; matches `SHA256(canonical_payload)` which is what WebAuthn returns |
| `owner_id` | TEXT NULL | NULL during pre-auth challenges |
| `operation_type` | TEXT | from §5.5 enum |
| `operation_context_json` | TEXT | the JCS-canonicalized `operation_context` (NEW v9) |
| `operation_context_hash` | BLOB (32) | `SHA256(operation_context_json)` (NEW v9) |
| `session_id` | TEXT | server session that issued |
| `issued_at` | INTEGER | unix ms |
| `expires_at` | INTEGER | default `issued_at + 300_000` |
| `consumed_at` | INTEGER NULL | one-shot |

### `bundle_releases` (revised v9 — DB invariant)

(Same columns as v8.) Add partial unique index:

```sql
CREATE UNIQUE INDEX bundle_releases_one_current_safe
  ON bundle_releases (is_current_safe)
  WHERE is_current_safe = 1;
```

This makes "exactly one current safe bundle" a database invariant,
not admin discipline. Promote/revoke MUST be wrapped in a
transaction:

```sql
BEGIN;
  UPDATE bundle_releases SET is_current_safe = 0
    WHERE bundle_hash = OLD_HASH;
  UPDATE bundle_releases SET is_current_safe = 1
    WHERE bundle_hash = NEW_HASH;
COMMIT;
```

If the COMMIT fails (e.g., due to the unique index), the table
stays consistent.

### `bundle_resolutions` (NEW v9)

| Column | Type | Notes |
|---|---|---|
| `resolution_id_hash` | BLOB (32) | PK; `SHA256(raw_resolution_id)` |
| `token_hash` | BLOB (32) | matches `delivery_tokens.token_hash` |
| `bundle_hash` | TEXT | the bundle hash served at resolution |
| `created_at` | INTEGER | |
| `expires_at` | INTEGER | default `created_at + 300_000` (5 min) |
| `consumed_at` | INTEGER NULL | one-shot |
| `client_ip_hash` | BLOB (32) NULL | optional, for rate limit attribution |

(All other tables same as v8.)

## 7. Flows

### 7.1 Registration with mandatory passkey

(Same as v8.)

### 7.2 QR pairing (no PRF requirement)

(Same as v8.)

### 7.3 Adding wraps for a passkey

(Same as v8.)

### 7.4 Tombstoning a passkey

(Same as v8.)

### 7.5 Creating a secret

(Same as v8.)

### 7.6 Creating a new circle

(Same as v8.)

### 7.7 Adding a secret to an existing circle

(Same as v8.)

### 7.8 Adding a recipient to a new circle that re-uses some questions

(Same as v8.)

### 7.9 Delivery to a recipient (revised v9 — bundle resolution binding)

Trigger email: `https://deliver.example/d/<TOKEN>` (no bundle
hash).

#### 7.9.1 Token resolution and bundle redirect (revised v9)

1. Recipient opens URL.
2. Server validates token state.
3. Server queries `bundle_releases WHERE is_current_safe = 1`
   (exactly one row by partial unique index).
4. **Server creates `bundle_resolutions` row** (NEW v9):
   - `raw_resolution_id = random(32)`
   - `resolution_id_hash = SHA256(raw_resolution_id)`
   - `token_hash`, `bundle_hash`, `created_at`,
     `expires_at = now + 5 min`
   - `client_ip_hash = SHA256(request IP)`
5. Server returns HTTP 302 to:
   ```
   https://deliver.example/v1/<bundle_hash>/?token=<TOKEN>&r=<base64url(raw_resolution_id)>
   ```
6. Browser follows redirect; static landing page loads.

#### 7.9.2 Begin (explicit user gesture, with resolution proof)

7. Recipient clicks "Begin". Bundle issues:
   ```
   POST /v1/begin/<token>
   Content-Type: application/json
   Body: { "resolution_id": "<base64url(raw_resolution_id)>",
           "bundle_hash_from_url": "<bundle_hash from window.location.pathname>" }
   ```
8. Server verifies:
   - Looks up `bundle_resolutions` by `SHA256(decoded resolution_id)`.
   - Resolution exists, not expired, not consumed.
   - Resolution's `token_hash` matches the request's token.
   - Resolution's `bundle_hash` equals `bundle_hash_from_url`.
   - Resolution's `bundle_hash` is currently safe (not revoked
     since the resolution was created — if revoked, server
     returns HTTP 410 with "refresh the page to get the new
     safe bundle").
9. Server consumes the resolution (one-shot) and transitions
   token state to `opened`.
10. Bundle proceeds to fetch circle data per existing flow.

**Why this binds the bundle to the redirect:** direct loads of
`/v1/<arbitrary_hash>/?token=X` would have no valid
`resolution_id` for that hash, so step 8 lookup fails. Each
opening of `/d/<TOKEN>` creates a fresh resolution; tampered
URLs can't reuse resolutions for different bundles.

#### 7.9.3 Manifest verification

(Same as v8.)

#### 7.9.4–7.9.7

(Same as v8.)

### 7.10 Owner recovery via answers (revised v9 — AAD-bound promotion)

When owner has lost their wraps for a circle:

1. Owner clicks "Restore access" in dashboard. App server creates
   a `delivery_tokens` row with `purpose = "owner_recovery"`.
2. Server emails owner: `https://deliver.example/d/<TOKEN>`.
3. Owner opens link; bundle loads via §7.9.1 (auto-upgrade +
   resolution binding).
4. Bundle calls app API for circle data + manifest, performs
   manifest verification, shows questions.
5. Owner types answers. Combinatorial search.
6. **On canary verification success, two-ceremony binding (revised
   v9):**

   a. Bundle requests a server challenge for
      `operation_type = "promote_after_recovery"` with
      `operation_context = { circle_id, credential_id_to_be_promoted }`.
   b. Bundle performs WebAuthn assertion using the passkey to be
      promoted (the same passkey that holds the PRF capability for
      this session). The assertion's `clientDataJSON.challenge`
      is the server-issued challenge_hash.
   c. Bundle ALSO performs a separate PRF assertion (same passkey)
      with `operation_type = "unwrap_for_recovery"` for K_root
      derivation. Both challenges are issued in the same session,
      with `operation_context.circle_id` matching, and
      `operation_context.credential_id_to_be_promoted` (in the
      promotion challenge) matching the credential used.
   d. Bundle constructs new wraps with **AAD `passkey_id =
      credential_id_to_be_promoted`** (NEW v9 explicit binding).
   e. Bundle POSTs:
      ```json
      {
        "circle_id": "...",
        "new_wraps": [
          { "wrap_kind": "K_circle", "ciphertext": "...",
            "nonce": "...", "hkdf_salt": "..." },
          ...
        ],
        "promotion_assertion": {
          "credentialId": "<base64url>",
          "clientDataJSON": "<base64url>",
          "authenticatorData": "<base64url>",
          "signature": "<base64url>"
        }
      }
      ```
   f. **Server verification (revised v9):**
      - Look up the promotion challenge; verify
        `operation_type = "promote_after_recovery"`,
        `operation_context.circle_id` matches the request's
        `circle_id`,
        `operation_context.credential_id_to_be_promoted` is set.
      - Verify the WebAuthn assertion against the public key of
        the credential identified by the assertion's
        `credentialId`.
      - **Extract `verified_credential_id` from the assertion.**
      - **Verify `verified_credential_id` equals
        `operation_context.credential_id_to_be_promoted`.**
      - **For each entry in `new_wraps`: parse the AAD that will
        be used for AEAD verification. Verify AAD `passkey_id`
        equals `verified_credential_id`.** If any wrap's AAD
        `passkey_id` differs, reject the entire request.
      - Insert new wraps; clear `enrolled_via_recovery = 0` on
        the verified credential.

   **Substitution attack from v8.1 #1: closed.** If MITM
   substitutes `promotion_assertion` for a different credential A
   while keeping owner's wraps (encrypted with B's K_root and AAD
   `passkey_id = B`):
   - Server verifies A's assertion (passes — assertion is valid)
   - Server checks AAD `passkey_id` of wraps == verified
     credential A → mismatch (wraps say B, assertion says A)
   - Server rejects entire request

   If MITM tries to also swap wraps' AAD to A: AAD change makes
   AEAD tag invalid (attacker doesn't have K_root_B to recompute) →
   rejected at AEAD verification.

   If MITM forges entirely new wraps with their own AAD and own
   K_root_A: requires K_circle (from answers, which they don't
   have) → can't.

7. Server marks delivery token `consumed`, appends
   `recovery_succeeded` event with the verified credential ID.

### 7.11 Account recovery (lost all passkeys)

(Same as v8.)

### 7.12 Destructive operations

#### 7.12.1 Authorization flow

(Same as v8, but the challenge now embeds
`operation_context.circle_id` and
`operation_context.mutation_type` so server can verify the API
endpoint's request matches.)

#### 7.12.2 Re-encryption mechanics with rolling estimate + throttle detection (revised v9)

(Re-encryption matrix same as v8 §7.12.2.)

**Rolling estimate (NEW v9 — replaces v8's first-derivation
benchmark):**

1. Bundle starts computation, displays initial UI: *"Starting
   computation. Time estimate will appear after the first few
   derivations."*
2. After each completed derivation, browser records the elapsed
   time.
3. After the **first 3 derivations**: compute initial estimate
   from average of those.
4. After every 5 subsequent completions: recompute estimate from
   rolling average of the last 5 completion times.
5. UI displays:
   - Progress bar (current/total)
   - "Estimated time remaining: ~N minutes (updates as we go)"
   - "Speed: M derivations/second"
6. **Throttle detection:** if `derivation_N` time exceeds 2× the
   initial 3-derivation average, show banner:

   > *"Your device is slowing down — this is normal under
   > sustained load. The remaining-time estimate has been updated.
   > If your device feels hot, you can pause and resume in a
   > cooler state."*
   > [Pause] [Continue]

7. **Pause/resume controls** (NEW v9): user-triggered pause stops
   the worker between derivations. Resume continues from
   IndexedDB state.

**Incognito mode detection (NEW v9):**

Before starting a long operation:

```javascript
async function isLikelyIncognito() {
  if (!navigator.storage?.estimate) return false;
  const { quota } = await navigator.storage.estimate();
  return quota < 200 * 1024 * 1024;  // <200 MiB suggests incognito
}
```

If detected:

> *"You're using Private/Incognito mode. We can't reliably save
> progress here — if your browser runs low on memory or closes,
> you'll lose progress and need to start over.*
>
> *For long operations like this one (~N minutes), consider using
> a regular browser window.*
>
> *[Continue in private mode (no progress save)]*
> *[Open in regular window (recommended)]"*

If user continues in private mode: UI says "saved (best-effort,
may not survive a crash)" instead of "saved".

**IndexedDB hygiene (revised v9):**

- Stored derivation results have a TTL of 1 hour. On bundle load,
  any state older than TTL is auto-deleted.
- On user return to an interrupted operation, explicit prompt:

  > *"You have an unfinished operation from N minutes ago. The
  > derived material is stored locally on this device.*
  > *[Resume from where you left off] [Discard and start over]"*

- On operation completion, all derivation state cleared.
- On operation failure (AAD mismatch, network failure), state
  retained briefly with explicit "discard or retry?" prompt.
- **Cross-device handoff** (the "send myself a link to do this on
  another device" feature): the link contains only the delivery
  token. The new device starts computation from scratch — no
  derived material is transmitted to the server or to the new
  device.
- Stored derivation results are encrypted at rest in IndexedDB
  using a session-bound key (cleared on tab close), so even local
  attackers reading IndexedDB after the tab is closed see
  ciphertext only.

#### 7.12.3 Tombstone deletion (dynamic window)

(Same as v8.)

#### 7.12.4 Recipient notification on deletion (opt-in default OFF)

(Same as v8.)

#### 7.12.5 Long-delay passkey-only deletion (escape hatch)

(Same as v8.)

### 7.13 Per-passkey rotation

(Same as v8.)

### 7.14 Heartbeat (revised v9 — context-bound challenges)

(Same as v8 §7.14.1 rule, with the v9 enhancement that the
challenge's `operation_context_hash` is also verified against the
endpoint's request context. A heartbeat-eligible operation type
plus matching context plus assertion = heartbeat reset.)

### 7.15 Delivery token state machine

(Same as v8.)

### 7.16 Migrating existing legacy-encrypted secrets

(Out of scope.)

## 8. Online rate limiting (revised v9 — multi-axis)

Server-side rate limits on `webauthn_challenges` issuance:

| Axis | Limit |
|---|---|
| Per IP | 100/min |
| Per authenticated owner | 60/min |
| Per delivery token | 30/min |
| Per session | 10/min (was the only v8 limit) |
| Per anonymous-session creation per IP | 10/min |
| Per (owner, operation_type) for sensitive ops (`unwrap_for_recovery`, `promote_after_recovery`, `tombstone_passkey`) | 5/min |

Rate limit responses use HTTP 429 with `Retry-After` header.

**Cleanup:** cron job runs every minute, deletes
`webauthn_challenges WHERE expires_at < now`. Same for
`bundle_resolutions WHERE expires_at < now`.

**Hard cap:** if `webauthn_challenges` row count exceeds 1M,
server starts refusing new challenge requests with HTTP 503 until
cleanup catches up. Alert raised.

Other rate limits: token discovery, account recovery initiation,
failed answer submissions, destructive-op answer attempts (same
as v8).

## 9. Honest framing of online rate limiting and link compromise

(Same as v8.)

## 10. Honest entropy framing

(Same as v8.)

## 11. Answer normalization

(Same as v8.)

## 12. Question authoring guidelines

(Same as v8.)

## 13. Static delivery bundle and bootstrap

### 13.1 Strict CSP with Trusted Types policy

(Same as v8.)

### 13.2 Bootstrap inert until self-check

(Same as v8.)

### 13.3 What the bootstrap defends against

(Same as v8.)

### 13.4 What it does NOT defend against

(Same as v8 §13.4 plus the explicit v9 §13.9 acknowledgment.)

### 13.5 Operational

(Same as v8.)

### 13.6 Bundle resolution and revocation (revised v9)

#### 13.6.1 Resolution with binding (revised v9)

When recipient opens `https://deliver.example/d/<TOKEN>`:

1. Server validates token state.
2. Server queries `bundle_releases` for the row with
   `is_current_safe = 1` (exactly one row by DB invariant).
3. **Server creates a `bundle_resolutions` row** (NEW v9) with
   `raw_resolution_id`, `token_hash`, `bundle_hash`, expiry.
4. Server returns HTTP 302 to
   `https://deliver.example/v1/<bundle_hash>/?token=<TOKEN>&r=<raw_resolution_id>`.
5. Browser follows redirect; standard bundle loading proceeds.
6. Bundle's `POST /v1/begin/<token>` includes
   `{ resolution_id, bundle_hash_from_url }` (per §7.9.2).
7. Server validates the resolution per §7.9.2 step 8.

The `<current_safe_bundle_hash>` is server-determined; clients
cannot pick a bundle. The resolution record cryptographically
binds (token, bundle hash served) for that specific opening.

#### 13.6.2 Revocation flow

(Same as v8 §13.6.2, with the addition that the partial unique
index makes the promote/revoke transaction atomic at the DB
level.)

#### 13.6.3–13.6.4

(Same as v8.)

### 13.7 Email body text

(Same as v8.)

### 13.8 Subdomain trust boundary

(Same as v8.)

#### 13.8.1 Deploy-time programmatic checks (revised v9 — signed manifest, no startup external calls)

The following checks MUST run before any production deploy. Server
startup MUST NOT make live external API calls.

**CI preflight (`/ops/preflight.sh`):**

Runs before deploy. Makes external API calls:

1. HSTS preload status of the apex domain via
   `https://hstspreload.org/api/v2/status?domain=...`.
2. DNS inventory cross-referenced against
   `/ops/dns-allowlist.txt`.
3. Dangling CNAME scan against all known subdomains.
4. CT monitor enrollment verified via the chosen provider's API.

Writes a signed manifest to `/srv/preflight-manifest.json`:

```json
{
  "checks": {
    "hsts_preload": "active",
    "dns_inventory_match": true,
    "dangling_cname_scan": "clean",
    "ct_monitor_subscribed": true
  },
  "checked_at": "2026-04-28T...",
  "expires_at": "2026-04-29T...",
  "signature": "<by ops signing key>"
}
```

Manifest TTL: 24 hours.

**Server startup (NO live external calls):**

1. Read `/srv/preflight-manifest.json`.
2. Verify signature against the embedded ops public key.
3. Verify `expires_at > now`.
4. Verify all checks are marked passing.
5. Run **local-only** consistency checks:
   - Subdomain allowlist matches the local config.
   - TLS certificates exist for all allowlisted subdomains
     (filesystem check).
6. Refuse to launch only if any of the above fails.
7. If `expires_at` is within 1 hour, raise an alert (manifest
   needs refresh) but allow startup.

**Emergency deploy** (e.g., security incident): `--skip-preflight`
flag bypasses preflight manifest validation.

- Logged with a critical audit event.
- Alerts posted to ops channel.
- Manifest re-validated on next normal deploy; failures investigated.

This eliminates the v8.1 #2 self-inflicted DoS — server startup
never depends on `hstspreload.org` being reachable.

### 13.9 Public-key fetch caveat (revised v9 — explicit non-completion)

The bundle fetches the manifest signing public key from the app
server. **A full app-server RCE that swaps the public key produces
a forged manifest signed by the swapped key; the bundle's
signature check succeeds against the swapped key; no
recipient-facing warning appears.**

**v9 does NOT claim completeness against this adversary class.**
It is the v10 blocker.

The planned v10 work item is a Certificate-Transparency-style
append-only log of owner public keys, hosted on third-party
infrastructure independent of both `app.example.com` and
`deliver.example.com`. The bundle would verify the public key
against the log entry before accepting a signature.

Out of scope for v9. **Tracked as a release blocker for v10, not
as an open question.**

## 14. Why not PAKE / OPAQUE

(Same as v8.)

## 15. What the server stores in plaintext

(Same as v8, plus:)

- `bundle_resolutions` (resolution metadata; not secret).
- `webauthn_challenges` now stores `operation_context_json` and
  `operation_context_hash` (not secret).

## 16. Open questions

(Same as v8 with one resolved and one moved:)

- ~~Recovery edge cases when owner has both a normal passkey AND a
  recovery-enrolled passkey~~ — resolved (per-passkey
  cryptographically-bound promotion via §7.10 v9).
- ~~CT-style public-key log~~ — **moved from open question to
  v10 blocker** (§13.9).

### Acknowledged v10 priorities

- **CT-style public-key log** (§13.9). **v10 release blocker.**
- Optional 2FA at sign-in.
- Audio alternative for QR pairing 6-digit code matching.
- Authenticator selection guidance KB.
- "Send myself a link to do this on another device" cross-device
  handoff for low-resource devices (§7.12.2).

## 17. Implementation order

(Same as v8 with these additions/revisions:)

3. Schema migrations: add `bundle_resolutions`; revise
   `webauthn_challenges` (rename to `challenge_hash`, add
   `operation_context_json` and `operation_context_hash`); add
   partial unique index on `bundle_releases (is_current_safe)`.
5. Crypto library, server side: enforce challenge `operation_context`
   matching at endpoint receipt; enforce AAD `passkey_id`
   cross-check at promotion (§7.10).
8. Static delivery bundle: implement `bundle_resolutions` flow
   (§13.6.1, §7.9).
12. Destructive operations: implement rolling estimate, throttle
    detection, pause/resume, incognito detection, IndexedDB
    hygiene per §7.12.2.
13. Per-passkey rotation: unchanged.
14. Heartbeat semantics: now also enforces context match.
17. Validate PRF UX copy.
18. Document and codify §13.8 + §13.8.1 with signed preflight
    manifest workflow.

## Appendix: notes for challengers

If you are reviewing this document adversarially, please consider:

- **AAD `passkey_id` cross-check (§7.10):** is the server able to
  parse the AAD before AEAD verification? In Go's standard AES-GCM
  API the AAD is passed to the verification call, not extracted
  from the ciphertext. Implementation must read `passkey_id` from
  the bundle's request body (alongside the wrap ciphertext) and
  use it as both the AAD input AND the cross-check value. The
  bundle must commit to which `passkey_id` it claims; AEAD verify
  succeeds only if that's the same value baked in at encryption.
- **Operation context binding (§5.5):** is the
  `operation_context` schema flexible enough for all current
  operation types? Will future operation types fit?
- **Bundle resolution one-shot (§13.6.1):** what happens if the
  recipient closes the tab between the redirect and the Begin
  click? Resolution sits unconsumed for 5 minutes. Refresh
  generates a new resolution; old one expires. UX impact?
- **Multi-axis rate limiting (§8):** are all the limits
  reasonable? Specifically the 5/min for sensitive ops — could
  a legitimate owner doing serial recovery hit it?
- **Partial unique index (§6, §13.6):** does SQLite's partial
  unique index actually enforce on UPDATE the way we expect? (It
  does, but verify with the project's specific SQLite version.)
- **Signed preflight manifest (§13.8.1):** how is the ops signing
  key managed? Loss of the key blocks deploys; theft of the key
  enables forged "all checks pass" manifests. Recommend HSM or
  hardware-backed signing key.
- **Rolling estimate (§7.12.2):** does the throttle-detection
  banner cause user panic ("device is slowing down" sounds
  alarming)? Wording test.
- **Incognito detection (§7.12.2):** the 200 MiB heuristic may
  fail on browsers that don't expose `navigator.storage.estimate`,
  or on Firefox's quota implementation. Edge cases?
- **CT-style log as v10 blocker (§13.9):** is "v9 not complete
  against app-server key swap" acceptable for an MVP launch, or
  should v9 remain unimplemented until v10 is also designed and
  ready?

We welcome counter-examples and concrete attack scenarios; please
file them as `secret-encryption-challenger-v9-X.md` in `docs/`.
