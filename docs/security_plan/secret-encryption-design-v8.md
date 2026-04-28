# Secret Encryption — Design (v8)

> **Status:** design proposal, ready for adversarial review. Supersedes
> v7 (`secret-encryption-design-v7.md`, retained as a historical
> record). Incorporates fixes for issues raised in challenger reviews
> v0.1 through v7.2 (all retained as `*-challenger-*.md`). The current
> implementation uses a hardcoded master key (see
> `internal/crypto/crypto.go` and
> `internal/web/handlers/secrets.go:714`); this document describes the
> replacement architecture.

## Changes from v7 (summary)

For challengers comparing against v7:

**Critical fixes:**

- **Auto-upgrade bundle on token open** (§7.9, §13.6). v7's
  90-day bundle expiry would have killed the dead-man use case
  (deceased sender can't regenerate links). v8: trigger email URL
  contains only the token (no `bundle_hash` in URL); server
  resolves to current safe bundle at request time via 302
  redirect. Old/expired/revoked bundle hashes never get served.
  Closes v7.1 #1 + v7.2 #2.
- **Bundle hash never trusted from client URL** (§13.6). Server's
  resolution of "current safe bundle" is server-side; clients
  cannot influence it. Closes v7.2 #1.
- **Cryptographically-bound recovery promotion** (§7.10, §7.14.2).
  Bundle no longer submits a credential ID as a trusted client
  field. Instead, bundle performs a fresh WebAuthn assertion with
  the passkey to be promoted; server extracts credential ID from
  the verified assertion. Closes v7.1 #2 + v7.2 #5.
- **QR pairing PRF requirement dropped** (§7.2). v7 required PRF
  on primary for QR initiation/approval; v8 requires only standard
  WebAuthn assertion. PRF is enforced only at wrap-transfer
  (§7.3) where it's actually needed. Closes v7.1 #3 + v7.2 #3 +
  v7.2 #6.
- **Purpose-bound WebAuthn challenges** (§5.5, §7.14.1). All
  WebAuthn challenges now embed an `operation_type` from a
  server-defined enum. Heartbeat eligibility is determined by the
  operation type via a server-side allowlist, not by which passkey
  asserted. Forward-safe against future PRF-using features
  accidentally extending heartbeat. Closes v7.2 #4.
- **Mandatory chunked computation with progress UI** (§7.12.2).
  Long-running Argon2id batches (e.g., Vault-tier opt-out
  alternates re-typing) now require a Web Worker that posts
  per-derivation progress, an upfront time estimate, and IndexedDB
  state-resumability if the user navigates away. Closes v7.1 #4.
- **Deploy-time programmatic subdomain checks** (§13.8.1 NEW).
  HSTS preload status, DNS inventory, dangling CNAME scan, CT
  monitor enrollment all verified pre-deploy and at server
  startup. Closes v7.2 #7.

## 1. Goals

(Same as v7.)

## 2. Non-goals

(Same as v7.)

## 3. Terminology

(Same as v7, plus:)

- **Operation type:** server-defined enum value embedded in
  WebAuthn challenges; gates heartbeat eligibility (§5.5).
- **Current safe bundle:** the bundle hash currently served by the
  delivery origin for any new or existing token. Determined
  server-side from `bundle_releases` (latest non-revoked release).
- **Bundle revocation:** marks a `bundle_hash` as no longer
  serveable. Existing tokens auto-upgrade to the next safe bundle.

## 4. Threat model

(Same as v7, with one row updated:)

| Adversary | Capability | Defense / residual risk (v8 update) |
|---|---|---|
| **MITM on owner-recovery POST** | Modifies the recovery completion request | Cannot substitute promoted credential ID — server derives it from a verified WebAuthn assertion (§7.10), not from a client-supplied field. |

## 5. Cryptographic primitives

(Same as v7.)

### 5.1–5.4

(Same as v7 with version strings bumped to `v8`.)

### 5.5 Purpose-bound WebAuthn challenges (NEW v8)

Every WebAuthn challenge issued by the server includes an explicit
operation type. The challenge format is:

```
challenge_payload = JCS_canonicalize({
  "version": "v8",
  "operation_type": "<enum value>",
  "issued_at": <unix ms>,
  "expires_at": <unix ms>,
  "session_id": "<server session id>",
  "nonce": "<base64url 32 random bytes>"
})

challenge = SHA256(challenge_payload)
```

Server stores the issued challenge by `nonce` (or a hash of it) in
a short-lived `webauthn_challenges` table with the operation type
attached. When the bundle/browser submits the WebAuthn assertion
back, the server:

1. Looks up the challenge by `nonce`.
2. Verifies it has not expired (default 5-minute TTL).
3. Verifies the `operation_type` matches the operation being
   requested by the API endpoint.
4. Performs the standard WebAuthn assertion verification (§5.3).
5. Marks the challenge consumed (one-shot).
6. Updates `last_heartbeat_at` only if the operation type is in
   the heartbeat-eligible allowlist (§7.14.1).

#### Operation-type enum

| Operation type | Heartbeat-eligible | Purpose |
|---|---|---|
| `create_circle` | ✓ | Creating a new circle |
| `add_secret_to_circle` | ✓ | Adding a secret to an existing circle |
| `modify_circle` | ✓ | §7.12 destructive op authorization |
| `unwrap_for_recovery` | ✓ | §7.10 owner recovery |
| `rotate_keys` | ✓ | §7.13 per-passkey rotation |
| `manifest_sign` | ✗ | Manifest signature ceremony (separate from PRF) |
| `pair_device_initiate` | ✗ | QR pairing initiation |
| `pair_device_approve` | ✗ | QR pairing approval |
| `promote_after_recovery` | ✓ | Promotion via §7.10 (also serves as proof-of-possession for §7.14.2) |
| `account_setting_change` | ✓ | Account-level destructive ops |
| `tombstone_passkey` | ✓ | §7.4 tombstoning (uses primary's assertion) |

New PRF-using features added later MUST register a new
`operation_type` value and explicitly opt into the
heartbeat-eligible allowlist if appropriate. Default: not
heartbeat-eligible.

## 6. Data model

(Same as v7, plus:)

### `webauthn_challenges` (NEW v8)

| Column | Type | Notes |
|---|---|---|
| `nonce_hash` | BLOB (32) | PK; `SHA256(nonce)` |
| `owner_id` | TEXT NULL | NULL during pre-auth challenges |
| `operation_type` | TEXT | from §5.5 enum |
| `session_id` | TEXT | server session that issued the challenge |
| `issued_at` | INTEGER | unix ms |
| `expires_at` | INTEGER | default `issued_at + 300_000` (5 minutes) |
| `consumed_at` | INTEGER NULL | one-shot |

### `bundle_releases` (revised v8)

| Column | Type | Notes |
|---|---|---|
| `bundle_hash` | TEXT | PK |
| `released_at` | INTEGER | |
| `is_current_safe` | INTEGER (bool) | **NEW v8**: server promotes one bundle as the "current safe" pick at any time. Switching to a new release clears the previous one's flag. |
| `revoked_at` | INTEGER NULL | set when CVE found; bundle no longer served |
| `revocation_reason` | TEXT NULL | |
| ~~`valid_until`~~ | — | **REMOVED v8** (auto-upgrade replaces time-based expiry) |

### `delivery_tokens` (revised v8)

| Column | Type | Notes |
|---|---|---|
| `token_hash` | BLOB (32) | PK |
| `purpose` | TEXT | `recipient_delivery` or `owner_recovery` |
| `circle_id` | TEXT | FK |
| `recipient_id` | TEXT NULL | |
| `owner_id` | TEXT NULL | |
| `state` | TEXT | as v7 |
| `created_at` | INTEGER | |
| `expires_at` | INTEGER | |
| `attempts` | INTEGER | |
| `last_attempt_at` | INTEGER | |
| `consumed_at` | INTEGER NULL | |
| `opened_at` | INTEGER NULL | |
| `bundle_hash_at_creation` | TEXT | **NEW v8**: informational only; what was the current safe bundle when this token was created. Not used for access control. |

(All other tables unchanged.)

## 7. Flows

### 7.1 Registration with mandatory passkey

(Same as v7.)

### 7.2 QR pairing (revised v8 — no PRF requirement)

**Pre-check (revised v8):** primary device's currently-active
passkey must support standard WebAuthn assertion. PRF capability
is NOT required.

**On primary device:**

1. Owner clicks "Add a device". Owner authenticates with an
   existing passkey via WebAuthn assertion using a server-issued
   challenge with `operation_type = "pair_device_initiate"` (NOT
   heartbeat-eligible per §5.5).
2. Server generates `raw_token = random(32)`, stores
   `SHA256(raw_token)` in `device_pairing_tokens` with
   `expires_at = now + 5 minutes`, state `active`,
   `creating_session_id`, `initiating_passkey_id`.
3. Server also generates a 6-digit confirmation code.
4. Browser displays QR code with URL
   `https://app.example.com/pair/<base64url(raw_token)>`, plus the
   6-digit code prominently below it.

**On secondary device:**

5. Owner opens URL.
6. Page displays the 6-digit code with confirmation prompt.
7. On Continue, server validates token, begins WebAuthn
   registration ceremony.
8. New device performs WebAuthn registration. Server stores new
   passkey row with:
   - `pending_approval = 1`, `is_active = 0`
   - `enrolled_via_recovery = (initiating_passkey.enrolled_via_recovery)`
   - `prf_supported = (registration response indicates PRF enabled)`
   - `prf_salt = random(32)` if `prf_supported`, else NULL
   - `device_label`
9. Server marks pairing token `consumed`.

**On primary device (approval ceremony):**

10. Primary polls server, sees pending passkey.
11. Owner verifies the 6-digit code matches.
12. Owner clicks "I confirm this is my device". **Primary performs
    a WebAuthn assertion (NOT PRF) with a server-issued challenge
    of `operation_type = "pair_device_approve"`** (NOT
    heartbeat-eligible per §5.5).
13. Server clears `pending_approval = 0`, sets `is_active = 1`,
    `approved_at = now`.
14. Server appends `passkey_approved` audit event.

**Wraps for new passkey (§7.3):** offered immediately or later.
Wrap transfer requires PRF on the existing passkey for the unwrap
step. If the existing passkey is non-PRF, no wraps to transfer
(non-PRF passkeys never had wraps in the first place); the new
passkey is sign-in-only until §7.3 is performed with a PRF-capable
existing passkey.

**Result for v7-1 #3 scenario:** user on non-PRF phone can now
QR-pair their PRF-capable laptop+YubiKey. The PRF capability of
the new passkey is recorded; subsequent §7.6 circle creation will
work because the new passkey supports PRF.

### 7.3 Adding wraps for a passkey

(Same as v7. Uses challenges with `operation_type = "create_circle"`
or `"add_secret_to_circle"` depending on context — these are
heartbeat-eligible.)

### 7.4 Tombstoning a passkey

(Same as v7. Tombstone uses challenge with
`operation_type = "tombstone_passkey"` — heartbeat-eligible.)

### 7.5 Creating a secret

(Same as v7.)

### 7.6 Creating a new circle

(Same as v7. Circle creation uses challenge with
`operation_type = "create_circle"` — heartbeat-eligible per §5.5.)

### 7.7 Adding a secret to an existing circle

(Same as v7. Uses `operation_type = "add_secret_to_circle"` —
heartbeat-eligible.)

### 7.8 Adding a recipient to a new circle that re-uses some questions

(Same as v7.)

### 7.9 Delivery to a recipient (revised v8 — auto-upgrade)

Trigger email contains a stable token URL (no bundle hash):

```
https://deliver.example/d/<TOKEN>
```

Plus an informational verification line referencing the bundle
hash that was current at email generation time:

> *At the time this email was sent, the expected delivery client
> version was `<bundle_hash_at_creation>`. The system may have
> upgraded since then for security; this is normal and the
> upgraded version is integrity-checked the same way.*

#### 7.9.1 Token resolution and bundle redirect

1. Recipient opens URL `https://deliver.example/d/<TOKEN>`.
2. **Server-side**: looks up token, validates state. Looks up
   `bundle_releases` for the current `is_current_safe = 1` row.
   Returns HTTP 302 to:

   ```
   https://deliver.example/v1/<current_safe_bundle_hash>/?token=<TOKEN>
   ```

3. Browser follows redirect; static landing page loads from the
   current safe bundle path. Bootstrap runs self-check (§13.2),
   uses the bundle hash from `window.location.pathname`.

The `<bundle_hash>` in the redirected URL is **not** trusted from
the client. The server-side redirect uses the server's current safe
bundle. If a client tries to load `/v1/<arbitrary_hash>/` directly
without going through `/d/<TOKEN>`, the bundle's `POST
/v1/begin/<token>` will be rejected (no token-token-source binding
established by the redirect).

#### 7.9.2 Bundle revocation handling

If the **current safe bundle** is revoked (CVE just discovered),
admin sets `revoked_at` and promotes a different release to
`is_current_safe = 1`. Subsequent `https://deliver.example/d/<TOKEN>`
requests resolve to the new safe bundle. Existing browser tabs
holding an old bundle continue to operate (server can't reach
into them) but new requests get the safe one.

If **all** bundles are revoked (worst case): server returns a
maintenance page on `/d/<TOKEN>`: *"Deliveries are temporarily
paused for a security update. Please return in a few hours."*

If a token's request would be served a bundle that is itself
revoked (race condition during a partial admin operation): server
returns 503 with retry-after. Tokens are never permanently broken
by revocation — only deferred.

#### 7.9.3 Pre-Begin (generic landing page)

(Same as v7 §7.9.1.)

#### 7.9.4 Begin (explicit user gesture)

(Same as v7 §7.9.2.)

#### 7.9.5 Manifest verification

(Same as v7 §7.9.3.)

#### 7.9.6 Combinatorial search

(Same as v7 §7.9.4.)

#### 7.9.7 On success / unsuccessful

(Same as v7 §7.9.5–7.9.6.)

### 7.10 Owner recovery via answers (revised v8 — cryptographically-bound promotion)

When owner has lost their wraps for a circle:

1. Owner clicks "Restore access to this circle" in the dashboard
   on `app.example.com`.
2. App server creates a `delivery_tokens` row with
   `purpose = "owner_recovery"`.
3. Server emails the owner a URL: `https://deliver.example/d/<TOKEN>`.
4. Owner opens link; bundle loads via §7.9.1 auto-upgrade redirect.
5. Bundle calls app API for circle data + manifest, performs
   manifest verification, shows questions.
6. Owner types answers. Combinatorial search per §7.9.6.
7. **On canary verification success: cryptographically-bound
   promotion ceremony (NEW v8):**

   a. Bundle requests a server challenge for
      `operation_type = "promote_after_recovery"`. Server returns
      challenge per §5.5.
   b. Bundle performs a fresh WebAuthn assertion using the
      passkey to be promoted (the same one used for PRF in this
      session). The challenge ensures freshness.
   c. Bundle ALSO performs the PRF assertion needed to derive
      `K_root_new` for wrap creation (separate ceremony with
      `operation_type = "unwrap_for_recovery"` since this is the
      PRF that does crypto).
   d. Bundle constructs new wraps under `K_root_new`.
   e. Bundle POSTs to app server:
      ```json
      {
        "circle_id": "...",
        "new_wraps": [...],
        "promotion_assertion": {
          "credentialId": "<base64url>",
          "clientDataJSON": "<base64url>",
          "authenticatorData": "<base64url>",
          "signature": "<base64url>"
        }
      }
      ```
   f. **Server verifies `promotion_assertion`:**
      - Looks up the challenge by nonce; checks expiry; checks
        `operation_type == "promote_after_recovery"`.
      - Verifies the assertion against the public key of the
        credential identified by the assertion's
        `credentialId`.
      - **Promotes ONLY the credential ID extracted from the
        verified assertion** (not from any other client field).
      - Inserts new wraps; clears `enrolled_via_recovery = 0`
        for the verified credential ID.
   g. MITM cannot substitute credential IDs — signature
      verification fails if they try.
8. Server marks token `consumed`, appends `recovery_succeeded`
   event.

### 7.11 Account recovery (lost all passkeys)

(Same as v7.)

### 7.12 Destructive operations

#### 7.12.1 Authorization flow

(Same as v7. Destructive ops use challenge with
`operation_type = "modify_circle"` or
`"account_setting_change"` — both heartbeat-eligible.)

#### 7.12.2 Re-encryption mechanics with mandatory progress UI (revised v8)

(Same matrix as v7 §7.12.2 — alternates can be re-typed; forgotten
ones dropped.)

**Mandatory progress UI for long operations (NEW v8):**

Any operation whose Argon2id work would exceed 5 seconds on a
typical device must:

1. **Show upfront cost estimate before starting:**

   > *"Changing parameters on this circle will require recomputing
   > **48 derivations** under your current KDF tier (Vault). On a
   > typical mobile device this will take **~4 minutes**. On a
   > desktop, ~30 seconds. Make sure your device is plugged in
   > and the tab will remain open. [Start] [Cancel]"*

   Estimate is computed by running ONE benchmark derivation at
   the chosen tier and extrapolating.

2. **Compute one derivation at a time in a Web Worker** with
   per-derivation progress messages to the main thread:

   ```js
   for (let i = 0; i < derivations.length; i++) {
     const result = await argon2id(derivations[i].input, params);
     postMessage({ progress: i + 1, total: derivations.length });
     // Optional: pause 50ms between derivations for thermal recovery
     await sleep(50);
   }
   ```

3. **UI shows progress bar and estimated time remaining**:

   > *"Computing answer 12 of 48 — about 3 minutes remaining."*

4. **State persistence in IndexedDB**: completed derivations'
   results stored locally. If the user navigates away or the
   browser crashes, returning to the operation resumes from the
   last completed derivation. Completed derivation results are
   ephemeral (deleted after the atomic upload completes).

5. **Atomic commit at the end**: only when all derivations
   complete does the bundle upload the new envelope. Partial
   uploads are not accepted by the server. If the operation fails
   mid-way (network, etc.), state in IndexedDB lets the user
   resume.

6. **Low-resource device suggestion**: if the bundle detects
   `navigator.deviceMemory < 4` OR `navigator.hardwareConcurrency < 4`
   AND the estimated time exceeds 60 seconds, UI suggests:

   > *"This operation will take a while on this device. You'll
   > get faster results by running it on a desktop or laptop.
   > [Continue here anyway] [Send myself a link to do this on
   > another device]"*

   The "send myself a link" option emails a one-time URL the
   owner can open on a more capable device.

#### 7.12.3 Tombstone deletion (dynamic window)

(Same as v7.)

#### 7.12.4 Recipient notification on deletion (opt-in default OFF)

(Same as v7.)

#### 7.12.5 Long-delay passkey-only deletion (escape hatch)

(Same as v7.)

### 7.13 Per-passkey rotation

(Same as v7. Uses `operation_type = "rotate_keys"` —
heartbeat-eligible.)

### 7.14 Heartbeat (revised v8 — purpose-bound)

#### 7.14.1 Heartbeat-reset operations (REVISED v8)

A heartbeat-reset operation is one that:

1. Successfully verifies a WebAuthn assertion against a
   server-issued challenge whose `operation_type` is in the
   **heartbeat-eligible allowlist** (§5.5), AND the asserting
   passkey has all of `enrolled_via_recovery=0`,
   `pending_approval=0`, `is_active=1`, OR
2. Reaches **canary verification on an existing circle** via
   answer-typing (any passkey state).

The v7 rule "any PRF assertion on a non-recovery non-pending
active passkey resets heartbeat" is replaced by "any
heartbeat-eligible operation type on a non-recovery non-pending
active passkey resets heartbeat".

Operations like `pair_device_initiate`, `pair_device_approve`,
`manifest_sign` — even though they involve PRF or assertions on
fully-active non-recovery passkeys — do NOT reset heartbeat
because their operation type is not in the allowlist.

#### 7.14.2 Per-passkey recovery promotion (revised v8)

`enrolled_via_recovery` is cleared **per passkey** based on the
**verified credential ID** from the WebAuthn assertion in §7.10
step 7f. The flag is cleared only on the credential ID
cryptographically proven to have signed the
`promote_after_recovery` challenge.

#### 7.14.3 Reminder schedule

(Same as v7.)

#### 7.14.4 Why password alone can't extend heartbeat

(Same as v7.)

#### 7.14.5 Future PRF features (NEW v8)

Any new feature that uses PRF MUST register a new `operation_type`
in §5.5. By default, new operation types are NOT
heartbeat-eligible. Adding a type to the heartbeat allowlist
requires explicit security review.

This protects against future footguns where a new feature might
accidentally become heartbeat-extending.

### 7.15 Delivery token state machine

(Same as v7.)

### 7.16 Migrating existing legacy-encrypted secrets

(Out of scope.)

## 8. Online rate limiting

(Same as v7, plus rate limiting on `webauthn_challenges` issuance:
no more than 60 per session per minute.)

## 9. Honest framing of online rate limiting and link compromise

(Same as v7.)

## 10. Honest entropy framing

(Same as v7.)

## 11. Answer normalization

(Same as v7.)

## 12. Question authoring guidelines

(Same as v7.)

## 13. Static delivery bundle and bootstrap

### 13.1 Strict CSP with Trusted Types policy

(Same as v7.)

### 13.2 Bootstrap inert until self-check

(Same as v7.)

### 13.3 What the bootstrap defends against

(Same as v7.)

### 13.4 What it does NOT defend against

(Same as v7.)

### 13.5 Operational

(Same as v7, except: bundle releases no longer have time-based
expiry. Bundles are revoked individually when CVEs found.)

### 13.6 Bundle resolution and revocation (revised v8)

#### 13.6.1 Resolution

The trigger email URL is `https://deliver.example/d/<TOKEN>`. No
bundle hash in the URL.

When recipient opens the URL:
1. Server validates token state.
2. Server queries `bundle_releases WHERE is_current_safe = 1 AND
   revoked_at IS NULL` — exactly one row should exist.
3. Server returns HTTP 302 to:
   ```
   https://deliver.example/v1/<current_safe_bundle_hash>/?token=<TOKEN>
   ```
4. Browser follows redirect; standard bundle loading proceeds.

The `<current_safe_bundle_hash>` is server-determined; clients
cannot pick a bundle.

#### 13.6.2 Revocation flow

When a CVE is found in a bundle:
1. Admin marks the affected `bundle_hash` with `revoked_at = now`,
   `revocation_reason`.
2. If that bundle was `is_current_safe = 1`, admin also promotes
   the next-safest bundle to `is_current_safe = 1` (clearing the
   flag on the revoked one).
3. New `/d/<TOKEN>` requests immediately resolve to the new safe
   bundle.
4. Existing browser tabs holding the revoked bundle: server
   refuses their `POST /v1/begin/<token>` requests by checking
   the `bundle_hash` from the request URL against the revocation
   list. Returns HTTP 410 with reason. The recipient is told to
   reload the page (which will redirect to the new safe bundle).

#### 13.6.3 Why this fixes the v7.1 #1 / v7.2 #2 dead-man DoS

The original sender does not need to re-send links. As long as
the server's `bundle_releases` table has a current safe bundle,
any token (including ones generated months ago) resolves to that
bundle on open. Deceased senders' deliveries continue to work.

#### 13.6.4 Why this fixes the v7.2 #1 client-supplied hash issue

The bundle hash served is determined exclusively by the server's
`is_current_safe` flag. The client never tells the server which
bundle it wants. The bundle hash in the URL after the 302 redirect
is server-set, and the bundle's `POST /v1/begin/<token>` request
is verified against the bundle hash in the request URL by checking
it's the current safe one (or that it was current at the moment
the user followed the redirect — small race window acceptable
because the server only refuses revoked bundles, not merely
no-longer-current ones).

### 13.7 Email body text

(Same as v7, plus the v8 informational verification line
referencing `bundle_hash_at_creation` for documentation.)

### 13.8 Subdomain trust boundary

(Same as v7 §13.8 with the addition of §13.8.1.)

#### 13.8.1 Deploy-time programmatic checks (NEW v8)

The following checks MUST run before any production deploy and
MUST block deployment if they fail:

1. **HSTS preload status** of the apex domain verified via the
   public preload list query
   (`https://hstspreload.org/api/v2/status?domain=...`).
   Production deploys blocked if not preloaded.
2. **DNS inventory** for `example.com` and all subdomains
   cross-referenced against `/ops/dns-allowlist.txt` in the repo.
   Any DNS records not in the allowlist block deployment until
   reviewed and either added to the allowlist (with code review
   approval) or removed from DNS.
3. **Dangling CNAME scanner** runs against all known subdomains;
   any CNAME pointing to an externally-controlled service that
   doesn't resolve to expected infrastructure blocks deployment.
4. **CT monitor enrollment** verified via the chosen
   CT-monitoring provider's API. Production deploys blocked if
   not subscribed.
5. **Server startup self-check**: refuses to launch if:
   - The local list of recognized subdomains diverges from the
     allowlist, OR
   - Any allowlisted subdomain has no valid TLS certificate, OR
   - HSTS preload is not active for the apex.

These checks live in CI/CD configuration. The repo includes
`/ops/preflight.sh` that runs them all and exits non-zero on any
failure. Production deploy pipelines (e.g., GitHub Actions for the
production environment) MUST run preflight as a required check.

### 13.9 Public-key fetch caveat

(Same as v7 §13.9. CT-style log remains the v9 priority.)

## 14. Why not PAKE / OPAQUE

(Same as v7.)

## 15. What the server stores in plaintext

(Same as v7, plus:)

- `webauthn_challenges` (table contents — challenges and operation
  types are not secret)
- `bundle_releases` (release metadata; bundle hashes are public)
- `delivery_tokens.bundle_hash_at_creation`

## 16. Open questions

(Same as v7, with one resolved:)

- ~~Recovery edge cases when owner has both a normal passkey AND a
  recovery-enrolled passkey~~ — resolved in v7 by per-passkey
  promotion, hardened in v8 by cryptographically-bound credential
  ID via verified WebAuthn assertion.

### Acknowledged v9 priorities

- **CT-style public-key log** for owner manifest signing keys
  (§13.9). Still the largest residual risk.
- **Optional 2FA at sign-in.**
- **Audio alternative for QR pairing 6-digit code matching**
  (visually-impaired UX).
- **Authenticator selection guidance** as a maintained
  knowledge-base page.
- **"Send myself a link to do this on another device"**
  cross-device handoff for low-resource devices (§7.12.2).

## 17. Implementation order

(Same as v7 with these additions/revisions:)

3. Schema migrations: add `webauthn_challenges` table; revise
   `bundle_releases` (`is_current_safe`, drop `valid_until`);
   revise `delivery_tokens` (`bundle_hash_at_creation`).
5. Crypto library, server side: add WebAuthn challenge issuance
   with `operation_type` binding (§5.5); enforce operation_type
   matching at assertion verification.
8. Static delivery bundle: implement `/d/<TOKEN>` endpoint with
   server-side resolution to current safe bundle (§13.6).
   Implement bundle revocation flow (admin tooling for marking
   `revoked_at` and promoting next safe bundle).
12. Destructive operations: implement chunked computation with
    progress UI, IndexedDB state persistence, and "send myself a
    link" cross-device handoff hook (§7.12.2).
17. Validate PRF UX copy against current platform behavior.
18. Document and codify §13.8 subdomain trust boundary AND
    §13.8.1 deploy-time programmatic checks. CI/CD `preflight.sh`
    script implemented and required.

## Appendix: notes for challengers

If you are reviewing this document adversarially, please consider:

- **Auto-upgrade bundle (§13.6):** what happens during the brief
  window when the server is mid-promotion (one bundle being
  marked unsafe, another being promoted)? Could a recipient be
  served a half-promoted bundle?
- **Operation-type allowlist (§5.5, §7.14.1):** is the current
  enum complete? Specifically, are there any heartbeat-eligible
  operations missing? Are any current heartbeat-eligible
  operations actually NOT proof of pre-existing access (potential
  footgun)?
- **Cryptographically-bound promotion (§7.10):** the bundle does
  TWO assertions during recovery — the PRF for unwrap and the
  plain assertion for promotion proof. Could an attacker substitute
  a different passkey's promotion assertion while keeping the PRF
  one untouched? (Should not work because both reference the same
  session and credential, but verify.)
- **Chunked computation (§7.12.2):** if the user starts a
  4-minute operation, navigates away, browser is killed, returns
  the next day — the IndexedDB resume relies on the same browser
  session/origin. Cross-browser/cross-device resume is not
  supported. Acceptable?
- **`bundle_hash_at_creation` (§6, §13.7):** does this leak
  anything? It's the bundle hash that was current at email
  generation time. An attacker reading the DB sees per-token which
  bundle was current then; not sensitive.
- **Deploy-time checks (§13.8.1):** do these checks themselves
  introduce supply-chain risk (relying on
  `hstspreload.org/api/v2/status` API)? What if the API is
  compromised or returns false negatives?
- **`webauthn_challenges` table:** could an attacker exhaust this
  by issuing many challenges? Rate limit is 60/session/min (§8) —
  is that the right number?
- **Long-running operations on mobile (§7.12.2):** is the upfront
  cost estimate accurate? What if the device thermal-throttles
  mid-computation, making the estimate wildly off?

We welcome counter-examples and concrete attack scenarios; please
file them as `secret-encryption-challenger-v8-X.md` in `docs/`.
