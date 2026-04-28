# Secret Encryption — Design (v10)

> **Status:** design proposal, ready for adversarial review. Supersedes
> v9 (`secret-encryption-design-v9.md`, retained as a historical
> record). Incorporates fixes for issues raised in challenger reviews
> v0.1 through v9.2 (all retained as `*-challenger-*.md`). The current
> implementation uses a hardcoded master key (see
> `internal/crypto/crypto.go` and
> `internal/web/handlers/secrets.go:714`); this document describes the
> replacement architecture.

## Changes from v9 (summary)

For challengers comparing against v9:

**Critical fixes:**

- **Promotion now verifies BOTH WebAuthn ceremonies, same-credentialId
  is the load-bearing check** (§7.10). Closes the v9.2 #2 / #3
  concern that the AAD cross-check alone was metadata hygiene
  rather than security. The `unwrap_prf_assertion` is now uploaded
  alongside `promotion_assertion`; server verifies both, requires
  identical `credentialId`, same session, same circle, expected
  operation types. AAD `passkey_id` cross-check stays as
  defense-in-depth but is no longer load-bearing.
- **Challenge lookup is exact-match decode, no double-hashing**
  (§5.5). Closes v9.2 #1.
- **`wrap_kind` server-side enum validation + browser-fatal AEAD
  failure** (§7.10, §13.10 NEW). Closes v9.1 #1 even in the
  edge case where browsers might mishandle decryption errors.
- **"Exactly one current safe bundle" actually guaranteed** via
  affected-row checks + `revoked_at IS NULL` filter in resolution
  queries (§13.6). Closes v9.2 #4.
- **Rate limits redesigned for CGNAT-friendliness** (§8). Per-owner
  is primary; per-IP loose for authenticated routes;
  CAPTCHA-fallback for high-volume anonymous routes. Closes v9.1 #2.
- **Server-transparent resolution renewal on stale Begin** (§7.9.2).
  Resolution TTL extended to 30 minutes. Mobile users returning
  after browser tab suspension get a transparent re-redirect, not
  a terminal error. Closes v9.1 #3.
- **Incognito heuristic dropped** (§7.12.2). Replaced with a
  neutral "save reliability" message that doesn't try to detect
  specific browser modes. Closes v9.1 #4.
- **Hourly preflight manifest re-validation** (§13.8.1). Closes
  v9.1 #5 — the 24-hour TTL is now actually enforced even on
  long-running instances.
- **IndexedDB stores plaintext with explicit hygiene** (§7.12.2).
  v9's session-bound-encryption-but-also-survives-tab-close
  contradiction (v9.2 #6) is resolved: encryption-at-rest is
  dropped (out of scope per threat model); TTL + cleanup +
  resume/forget UX is the only protection.
- **Exhaustive operation_context schemas** (§5.5). Closes v9.2 #7.
- **Two-key signed break-glass token for emergency preflight
  bypass** (§13.8.1). Closes v9.2 #8.
- **Bundle resolution wording corrected** (§13.6). Documented as
  "server-side state with one-shot bearer ID", not "cryptographic
  binding". Logging/referrer hygiene requirements added. Closes
  v9.2 #5.

## 1. Goals

(Same as v9.)

## 2. Non-goals

(Same as v9.)

## 3. Terminology

(Same as v9.)

## 4. Threat model

(Same as v9, with two row updates:)

| Adversary | Capability | Defense / residual risk (v10 update) |
|---|---|---|
| **MITM on owner-recovery POST** | Modifies the recovery completion request | Cannot substitute promoted credential — server verifies BOTH `promotion_assertion` and `unwrap_prf_assertion`, requires identical `credentialId`, same session, same circle. Both challenges committed to same context (§7.10). AAD cross-check is defense-in-depth. |
| **DoS via session-disposable challenge requests** | Drops session, requests challenge, repeats | Multi-axis rate limits with per-owner primary control. CGNAT users no longer collateral-damaged because per-IP limits for authenticated routes are loose; per-owner is the binding constraint (§8). CAPTCHA-fallback for anonymous high-volume. |

(Other rows same as v9.)

### Accepted residual risks

(Same as v9.)

## 5. Cryptographic primitives

(Same as v9.)

### 5.1–5.4

(Same as v9 with version strings bumped to `v10`.)

### 5.5 Purpose-bound + context-bound WebAuthn challenges (revised v10)

Challenge payload structure same as v9. **Lookup mechanism
clarified (v10):**

```
challenge_payload_canonical = JCS_canonicalize(payload)
challenge_bytes = SHA256(challenge_payload_canonical)
WebAuthn challenge field (returned to client as the "challenge"
  parameter for navigator.credentials.{get,create}) =
  base64url(challenge_bytes)
```

Client browser computes WebAuthn assertion with this challenge.
The resulting `clientDataJSON.challenge` field IS
`base64url(challenge_bytes)` — the **same bytes**, not hashed
again.

**Server lookup (corrected v10):**

```
incoming_challenge_bytes = base64url_decode(clientDataJSON.challenge)
row = SELECT * FROM webauthn_challenges
        WHERE challenge_hash = incoming_challenge_bytes
```

`challenge_hash` is the column name; its value IS the SHA-256 of
the canonical payload. No double-hashing. Server-issued
`challenge_bytes` are the lookup key.

#### Operation-type enum + REQUIRED operation_context fields (NEW v10 — exhaustive table)

Operation context schemas are now fully specified per type, not
example-driven.

| operation_type | Required `operation_context` fields |
|---|---|
| `create_circle` | (none — circle does not yet exist; client request body identifies the new circle) |
| `add_secret_to_circle` | `circle_id` (UUID), `secret_id` (UUID) |
| `modify_circle` | `circle_id`, `mutation_type` ∈ {`lower_threshold`, `raise_threshold`, `add_question`, `remove_question`, `add_recipient`, `remove_recipient`, `change_kdf_params`, `revoke_pending_delivery`, `delete_circle`, `change_inactivity_threshold`, `pause_scheduler`}, plus mutation-specific fields (e.g., `new_threshold_k` for threshold mutations, `recipient_email` for recipient mutations) |
| `unwrap_for_recovery` | `circle_id` |
| `rotate_keys` | `passkey_id` (the credential whose `prf_salt` is being rotated) |
| `manifest_sign` | `manifest_hash` (the SHA-256 of the canonicalized manifest being signed) |
| `pair_device_initiate` | (none) |
| `pair_device_approve` | `pending_passkey_id` (UUID of the secondary passkey awaiting approval) |
| `promote_after_recovery` | `circle_id`, `credential_id_to_be_promoted` (base64url credential ID) |
| `account_setting_change` | `setting_name` ∈ {`notification_email`, `secondary_email`, `reminders_enabled`}, `new_value_hash` (SHA-256 of the canonicalized new value) |
| `tombstone_passkey` | `target_passkey_id` (UUID of passkey being tombstoned) |

Server validates required fields are present in
`operation_context` BEFORE issuing a challenge. The endpoint
receiving the assertion validates the same fields match the
request body. Mismatch = reject before WebAuthn verification.

This eliminates the v9.2 #7 example-driven drift.

## 6. Data model

(Same as v9.)

## 7. Flows

### 7.1 Registration with mandatory passkey

(Same as v9.)

### 7.2 QR pairing (no PRF requirement)

(Same as v9.)

### 7.3 Adding wraps for a passkey

(Same as v9.)

### 7.4 Tombstoning a passkey

(Same as v9.)

### 7.5 Creating a secret

(Same as v9.)

### 7.6 Creating a new circle

(Same as v9.)

### 7.7 Adding a secret to an existing circle

(Same as v9.)

### 7.8 Adding a recipient to a new circle that re-uses some questions

(Same as v9.)

### 7.9 Delivery to a recipient (revised v10 — server-transparent resolution renewal)

#### 7.9.1 Token resolution and bundle redirect

(Same as v9, with TTL extended from 5 min to 30 min for
`bundle_resolutions`.)

#### 7.9.2 Begin (with auto-renewal — NEW v10)

When the bundle issues `POST /v1/begin/<token>` with
`{ resolution_id, bundle_hash_from_url }`:

1. Server looks up `bundle_resolutions` by hashed `resolution_id`.
2. If resolution **does not exist OR is expired OR is consumed**:
   - Check the underlying `delivery_tokens` row for the request's
     `<token>`.
   - If the token is `active` (not yet opened): create a fresh
     resolution and return HTTP 307 redirect to
     `https://deliver.example/v1/<current_safe_hash>/?token=<TOKEN>&r=<new_raw_id>`.
     Bundle reloads transparently; user does not see an error.
   - If the token is `opened` and within its 24-hour window:
     same auto-renewal as above.
   - If the token is `consumed`/`expired`/`revoked`: return
     HTTP 410 with terminal message.
3. If resolution exists, valid, not consumed:
   - Verify `token_hash`, `bundle_hash_from_url == resolution.bundle_hash`.
   - Verify resolution's `bundle_hash` is currently
     `is_current_safe = 1 AND revoked_at IS NULL`.
   - If revoked since resolution: return HTTP 410 instructing user
     to refresh (which will resolve to new safe bundle via §7.9.1).
   - Otherwise: consume resolution; transition token to `opened`;
     proceed.

This closes the v9.1 #3 tab-restore death: mobile users returning
after long suspension get a fresh resolution transparently.

#### 7.9.3 Manifest verification

(Same as v9.)

#### 7.9.4–7.9.7

(Same as v9.)

### 7.10 Owner recovery via answers (revised v10 — both ceremonies verified)

When owner has lost their wraps for a circle:

1. Owner clicks "Restore access" in dashboard. App server creates
   `delivery_tokens` row with `purpose = "owner_recovery"`.
2. Server emails owner: `https://deliver.example/d/<TOKEN>`.
3. Owner opens link; bundle loads via §7.9.1 (auto-upgrade +
   resolution binding + auto-renewal on stale).
4. Bundle calls app API for circle data + manifest, performs
   manifest verification, shows questions.
5. Owner types answers. Combinatorial search.
6. **On canary verification success, dual-ceremony binding (revised
   v10):**

   a. Bundle requests TWO challenges, both in the same session:
      - Challenge A: `operation_type = "promote_after_recovery"`,
        `operation_context = { circle_id, credential_id_to_be_promoted }`.
      - Challenge B: `operation_type = "unwrap_for_recovery"`,
        `operation_context = { circle_id }`.
   b. Bundle performs ONE WebAuthn assertion with PRF for the
      passkey to be promoted, signing Challenge B (returns PRF
      output for K_root derivation + assertion signature).
   c. Bundle performs a SECOND WebAuthn assertion (no PRF) with
      the same passkey, signing Challenge A.
   d. Bundle constructs new wraps using K_root derived from step
      (b). AAD includes `passkey_id = credential_id_to_be_promoted`.
   e. Bundle POSTs:
      ```json
      {
        "circle_id": "...",
        "new_wraps": [
          {
            "wrap_kind": "K_circle",   // server-validated against enum
            "ciphertext": "...",
            "nonce": "...",
            "hkdf_salt": "..."
          },
          {
            "wrap_kind": "answer:1:alt:0",
            "ciphertext": "...",
            ...
          },
          ...
        ],
        "promotion_assertion": {
          "credentialId": "<base64url>",
          "clientDataJSON": "<base64url>",
          "authenticatorData": "<base64url>",
          "signature": "<base64url>"
        },
        "unwrap_prf_assertion": {
          "credentialId": "<base64url>",
          "clientDataJSON": "<base64url>",
          "authenticatorData": "<base64url>",
          "signature": "<base64url>"
          // PRF output NOT submitted; we only need the assertion
          // to prove credential possession in the same session
        }
      }
      ```
   f. **Server verification (revised v10 — load-bearing checks):**
      1. **Verify `promotion_assertion`:** WebAuthn-verify
         against `credentialId`'s public key. Look up its
         challenge by exact-match decode of
         `clientDataJSON.challenge` (no double-hashing). Verify
         `operation_type = "promote_after_recovery"`,
         `operation_context.circle_id` matches request,
         `operation_context.credential_id_to_be_promoted` set.
      2. **Verify `unwrap_prf_assertion`:** WebAuthn-verify
         against `credentialId`'s public key. Look up its
         challenge by exact-match decode. Verify
         `operation_type = "unwrap_for_recovery"`,
         `operation_context.circle_id` matches request.
      3. **Cross-check the two assertions:**
         - Same `credentialId` (verified, not just claimed)
         - Both challenges issued in the same `session_id`
         - Both challenges' `operation_context.circle_id` match
         - `operation_context.credential_id_to_be_promoted`
           (from Challenge A) equals the verified `credentialId`
      4. **Validate `wrap_kind` for each entry** against the
         server-side enum: `K_circle` or `answer:N:alt:M` with
         `1 ≤ N ≤ threshold_n`, `0 ≤ M ≤ alternates_for_question_N`.
         Reject any other value.
      5. **(Defense-in-depth) AAD `passkey_id` cross-check:**
         server constructs the canonical AAD for each wrap using
         the verified `credentialId` and the validated
         `wrap_kind`. Stores the wrap with these as authoritative
         labels.
      6. Insert new wraps; clear `enrolled_via_recovery = 0` on
         the verified `credentialId` (per-passkey).

   **Why this closes the v8.1 #1 substitution attack:**
   - MITM swaps `promotion_assertion` to credential A while
     leaving `unwrap_prf_assertion` for B → step f.3
     credentialId mismatch → reject.
   - MITM swaps BOTH assertions to credential A → both signed by
     attacker, but their challenges were issued in attacker's
     session (different `session_id`) → step f.3 session_id
     mismatch → reject.
   - MITM injects challenges into owner's session via app-origin
     RCE → that's the malicious-server-JS adversary class
     explicitly out of scope (§4 / §13.9). Owner-side device
     exposure is also out of scope.
   - MITM swaps `wrap_kind` labels → step f.4 enum validation +
     step f.5 server-canonical AAD construction means the
     ciphertext is stored with the label baked in at encryption.
     Browser later reconstructs AAD using the stored
     server-canonical label; if MITM attempted relabeling at
     storage time, browser's AEAD verification fails fatally
     (§13.10).

7. Server marks delivery token `consumed`, appends
   `recovery_succeeded` event with verified `credentialId`.

### 7.11 Account recovery (lost all passkeys)

(Same as v9.)

### 7.12 Destructive operations

#### 7.12.1 Authorization flow

(Same as v9.)

#### 7.12.2 Re-encryption mechanics with rolling estimate + neutral save messaging (revised v10)

(Re-encryption matrix same as v9.)

**Rolling estimate, throttle detection, pause/resume:** same as v9.

**Browser save messaging (revised v10 — drop incognito heuristic):**

Before starting a long operation, show:

> *"This operation will take approximately N minutes. We'll save
> your progress locally so you can resume if interrupted.*
>
> *Note: in some private browsing modes or low-storage
> situations, the save may not survive a browser crash. If
> you're concerned, do this in a regular browser window with
> sufficient free disk space."*
>
> *[Continue] [Cancel]*

No detection of incognito or quota — just an honest disclosure
that local save reliability varies. Closes v9.1 #4 false-positive
issue.

**IndexedDB hygiene (revised v10 — plaintext, no encryption):**

- Stored derivation results are PLAINTEXT in IndexedDB. The v9
  session-bound-encryption-but-also-survives-tab-close
  contradiction (v9.2 #6) is resolved by dropping the
  encryption-at-rest. Threat model already places local-device
  attackers (owner-device compromise) out of scope.
- TTL of 1 hour on stored derivation results. Auto-cleanup on
  bundle load; any state older than TTL is deleted.
- Explicit "Resume / Discard" UX on user return.
- Cleanup on operation completion or explicit failure.
- Cross-device handoff (the "send myself a link to do this on
  another device" feature) restarts computation on the new
  device — no derived material transmitted.

#### 7.12.3 Tombstone deletion (dynamic window)

(Same as v9.)

#### 7.12.4 Recipient notification on deletion (opt-in default OFF)

(Same as v9.)

#### 7.12.5 Long-delay passkey-only deletion (escape hatch)

(Same as v9.)

### 7.13 Per-passkey rotation

(Same as v9.)

### 7.14 Heartbeat

(Same as v9.)

### 7.15 Delivery token state machine

(Same as v9.)

### 7.16 Migrating existing legacy-encrypted secrets

(Out of scope.)

## 8. Online rate limiting (revised v10 — CGNAT-friendly)

The v9 per-IP limits would have collateral-damaged users behind
shared NAT (CGNAT, university Wi-Fi, corporate networks). v10
prefers per-owner control for authenticated routes.

Server-side rate limits on `webauthn_challenges` issuance:

| Axis | Limit | Notes |
|---|---|---|
| Per authenticated owner (normal ops) | 60/min | primary control for authenticated routes |
| Per authenticated owner (sensitive ops: `unwrap_for_recovery`, `promote_after_recovery`, `tombstone_passkey`, account-setting changes) | 5/min | tighter for sensitive |
| Per delivery token | 30/min | scoped to recipient's session |
| Per IP (anonymous routes) | 1000/min | high; covers CGNAT |
| Per IP (anonymous sensitive: account recovery initiation, etc.) | 30/min | tighter for unauth sensitive |
| Anonymous session creation per IP | 100/min | covers CGNAT |
| **CAPTCHA fallback** | triggered above 500/min anonymous from one IP | doesn't block; makes large-scale attacker pay |

For authenticated routes, per-IP limits are deliberately absent;
per-owner is the binding constraint. CGNAT users are not affected
by per-IP at all when authenticated.

For unauthenticated routes (recipient delivery initial open,
account recovery initiation), per-IP is loose to avoid CGNAT
collateral damage; CAPTCHA picks up the slack for genuinely
abusive volume.

Rate limit responses use HTTP 429 with `Retry-After` header.

**Cleanup:** cron job runs every minute, deletes expired rows from
`webauthn_challenges` and `bundle_resolutions`.

**Hard cap:** if `webauthn_challenges` row count exceeds 1M,
server returns HTTP 503 for new challenge requests until cleanup
catches up. Alert raised.

## 9. Honest framing of online rate limiting and link compromise

(Same as v9.)

## 10. Honest entropy framing

(Same as v9.)

## 11. Answer normalization

(Same as v9.)

## 12. Question authoring guidelines

(Same as v9.)

## 13. Static delivery bundle and bootstrap

### 13.1 Strict CSP with Trusted Types policy

(Same as v9.)

### 13.2 Bootstrap inert until self-check

(Same as v9.)

### 13.3 What the bootstrap defends against

(Same as v9.)

### 13.4 What it does NOT defend against

(Same as v9 + the v10 §13.10 fatal AEAD failure requirement.)

### 13.5 Operational

(Same as v9.)

### 13.6 Bundle resolution and revocation (revised v10 — corrected wording, atomicity)

#### 13.6.1 Resolution (revised v10 — server-side state, not crypto binding)

The mechanism is **server-side state with a one-shot bearer ID**,
not cryptographic binding. The wording "cryptographic binding" in
v9 was incorrect; the binding is via server-stored state plus a
random one-shot identifier.

Logging hygiene (NEW v10):
- Server access logs MUST redact the `token` and `r` URL
  parameters before storage.
- Bundle code MUST NOT include `token` or `r` in any analytics,
  external requests, or `Referer` headers (uses
  `Referrer-Policy: no-referrer` on the bundle origin).
- Internal observability (metrics, traces) must not record raw
  token or resolution IDs; use hashes if needed.

Resolution flow same as v9.1, with TTL extended to 30 minutes
(per v9.1 #3 fix).

#### 13.6.2 Revocation flow with strict atomicity (revised v10)

Promote/revoke transaction MUST verify affected rows:

```sql
BEGIN;
  -- Demote old current safe bundle
  UPDATE bundle_releases SET is_current_safe = 0
    WHERE bundle_hash = OLD_HASH;
  -- Verify exactly one row affected
  IF changes() != 1 THEN ROLLBACK;

  -- Promote new (must exist AND not be revoked)
  UPDATE bundle_releases SET is_current_safe = 1
    WHERE bundle_hash = NEW_HASH AND revoked_at IS NULL;
  IF changes() != 1 THEN ROLLBACK;

COMMIT;
```

If either UPDATE doesn't affect exactly one row (because the bundle
doesn't exist, or has been revoked, or is already in the requested
state), the transaction is rolled back. The previous state is
preserved.

All resolution queries (§7.9.1, §13.6.1) explicitly filter:

```sql
SELECT bundle_hash FROM bundle_releases
  WHERE is_current_safe = 1 AND revoked_at IS NULL
```

If this returns zero rows: server returns a maintenance page on
`/d/<TOKEN>` ("Deliveries are temporarily paused for a security
update; please return in a few hours").

#### 13.6.3 Revocation effects on existing tokens

(Same as v9.)

#### 13.6.4 Why this fixes v9.2 #4

The "exactly one current safe bundle" invariant is now enforced by
two complementary mechanisms:
- The partial unique index prevents accidentally setting two
  rows to `is_current_safe = 1` simultaneously.
- The transactional promote/revoke with affected-row checks
  prevents accidentally setting zero rows.

Combined, the system maintains exactly one
`is_current_safe = 1 AND revoked_at IS NULL` row at all times,
or zero plus a maintenance page.

### 13.7 Email body text

(Same as v9.)

### 13.8 Subdomain trust boundary

(Same as v9.)

#### 13.8.1 Deploy-time programmatic checks (revised v10 — periodic re-validation, two-key bypass)

**CI preflight** (`/ops/preflight.sh`): same as v9 — runs before
deploy, makes external API calls, writes signed manifest to
`/srv/preflight-manifest.json`. 24-hour TTL.

**Server startup:** reads manifest, verifies signature, refuses to
start if missing/invalid/expired/local-checks-fail.

**Periodic re-validation (NEW v10 — closes v9.1 #5):**

A background goroutine in the server re-reads and re-validates
the manifest **every hour**. If at any point the manifest has
expired (`expires_at < now`):

1. Raise critical alert to the ops channel.
2. **Refuse to issue new challenges** for sensitive operation
   types (`unwrap_for_recovery`, `promote_after_recovery`,
   `tombstone_passkey`, `modify_circle` with destructive
   mutations, `account_setting_change`). Affected endpoints
   return HTTP 503 with `Retry-After`.
3. Allow currently-running flows to complete (don't kill
   in-flight requests).
4. Allow normal sign-in, dashboard access, and read operations
   to continue.
5. After admin refreshes the manifest, normal operation resumes
   automatically (next hourly check passes; alert clears).

This actually enforces the 24-hour TTL on long-running
instances.

**Emergency deploy bypass with two-key signed break-glass token
(revised v10 — closes v9.2 #8):**

The `--skip-preflight` flag now requires a signed
`break_glass_token` payload:

```
break_glass_token = JCS_canonicalize({
  "purpose": "skip_preflight",
  "deploy_target": "production",
  "incident_id": "...",
  "issued_at": "...",
  "expires_at": "<issued_at + 4h>"
}) || ed25519_sign(ops_key_1, payload) || ed25519_sign(ops_key_2, payload)
```

Server validates:
- Both signatures verify against two DISTINCT registered ops
  public keys (configured in deployment config).
- Token has not expired.
- `deploy_target` matches the running server's environment.

Token is one-shot; consumed on use. Audit log records both
signers' identities, the `incident_id`, and the start time of the
bypass window.

After 4 hours OR on next normal preflight refresh, normal
validation resumes.

This raises the bar for emergency bypasses to require coordination
of two ops keyholders, not a single flag.

### 13.9 Public-key fetch caveat

(Same as v9 — CT-style log remains v11 release blocker.)

### 13.10 Browser AEAD failure handling (NEW v10)

The bundle MUST treat AEAD verification failure as fatal for any
operation involving owner wraps or secret payloads:

- WebCrypto's `decrypt(...)` API rejects with `OperationError` on
  AEAD tag mismatch. The bundle MUST NOT catch this and proceed
  with garbage bytes; it MUST surface a user-facing error.
- Specifically: in §7.10 owner recovery, if any `circle_owner_wraps`
  AEAD verification fails on later use, the bundle MUST display:
  *"Decryption error — the recovered wraps appear to have been
  tampered with. Please re-run recovery."* (No fallback decryption,
  no displaying raw bytes as text.)
- Same applies to recipient delivery (§7.9): AEAD failure on
  `wrapped_K_S` or `encrypted_payload` causes a fatal error
  message, never silent display of decryption output.

This closes the v9.1 #1 worst-case scenario where a `wrap_kind`
substitution might otherwise lead to displaying `K_circle` bytes
as if they were a recovered answer.

## 14. Why not PAKE / OPAQUE

(Same as v9.)

## 15. What the server stores in plaintext

(Same as v9.)

## 16. Open questions

(Same as v9.)

### Acknowledged v11 priorities

(Same as v9 with v10 → v11 numbering bump for the CT-style log.)

- **CT-style public-key log** (§13.9). **v11 release blocker.**
- Optional 2FA at sign-in.
- Audio alternative for QR pairing 6-digit code matching.
- Authenticator selection guidance KB.
- "Send myself a link to do this on another device"
  cross-device handoff.

## 17. Implementation order

(Same as v9 with these additions/revisions:)

5. Crypto library, server side: two-assertion verification at
   promotion (§7.10); challenge lookup by exact-match decode
   (§5.5); wrap_kind enum validation (§7.10 step f.4);
   server-canonical AAD construction (§7.10 step f.5).
8. Static delivery bundle: implement `bundle_resolutions` flow
   with auto-renewal on stale-Begin (§7.9.2) and 30-min TTL.
   Implement `Referrer-Policy: no-referrer` and access-log
   redaction for `token`/`r` URL parameters.
9. Browser bundle code: WebCrypto AEAD failure must be fatal
   (§13.10); UI must surface decryption errors, never display
   raw bytes.
12. Destructive operations: implement rolling estimate, throttle
    detection, neutral save-reliability messaging (no incognito
    detection); plaintext IndexedDB with 1-hour TTL and explicit
    resume/forget UX.
17. Validate PRF UX copy.
18. Ops procedures: signed preflight manifest workflow with HSM-
    or hardware-backed signing keys; two-key break-glass token
    issuance procedure (§13.8.1); hourly server-side re-validation
    of manifest TTL.

## Appendix: notes for challengers

If you are reviewing this document adversarially, please consider:

- **Two-assertion promotion (§7.10):** could an attacker who has
  app-origin RCE inject both challenges into the owner's session
  before the owner submits, then substitute both assertions with
  attacker's? (Yes, but that's the malicious-server-JS adversary
  class explicitly out of scope per §4. Owner-session JS
  exfiltration of K_root is separately documented as the largest
  in-scope residual that v11's CT log does not address either —
  CT log addresses public-key swap, not owner-side JS.)
- **Auto-renewal of resolution (§7.9.2):** does this open any new
  attack surface? Specifically: an attacker who steals a
  delivery token can repeatedly trigger resolution renewal
  without consuming. Is the per-token rate limit (30/min)
  sufficient?
- **Two-key break-glass (§13.8.1):** how is the two-keyholder
  ceremony actually performed in practice? If both keyholders
  are in the same Slack channel, is that really separation of
  duties?
- **Plaintext IndexedDB (§7.12.2):** does removing
  encryption-at-rest meaningfully expand any in-scope adversary's
  capability? (Owner-device compromise is out of scope; local
  attackers reading IndexedDB after tab close need device access
  which already grants worse capabilities.)
- **Per-owner rate limits (§8):** a malicious owner with
  legitimate sign-in credentials could attempt to exhaust their
  own rate limits to interfere with their own dead-man delivery.
  Useful attack? (No — they'd be DoSing themselves; the
  scheduler still fires.)
- **CAPTCHA fallback (§8):** what happens when the recipient
  delivery flow hits the CAPTCHA threshold? Recipients aren't
  technical and may not solve CAPTCHAs reliably. UX impact?
- **Challenge lookup correction (§5.5):** does the implementation
  in `go-webauthn` library expose `clientDataJSON.challenge` as
  raw bytes or already-decoded? Verify against library specifics.
- **`wrap_kind` enum bounds checking (§7.10 step f.4):** the
  validation requires knowing `threshold_n` and
  `alternates_for_question_N` for the circle. These are stored
  per circle. Confirm server has read access to these fields
  at the recovery endpoint.

We welcome counter-examples and concrete attack scenarios; please
file them as `secret-encryption-challenger-v10-X.md` in `docs/`.
