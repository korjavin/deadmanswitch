# Secret Encryption — Design (v11) — Intended Consensus Version

> **Status:** **intended consensus version, ready for implementation
> planning.** Supersedes v10. Incorporates fixes for all challenger
> reviews v0.1 through v10.2 (all retained as
> `*-challenger-*.md`). Includes the CT-style public-key
> transparency log (§13.9) that has been deferred since v6 — this
> closes the last major architectural gap. Future iterations are
> expected to be spec-tightening only, not architectural.

## Changes from v10 (summary)

For challengers comparing against v10:

**Critical fixes:**

- **`create_circle` is now context-bound** via
  `new_circle_request_hash` (§5.5, §7.6). Closes v10.1 #1.
- **`modify_circle` mutation schemas exhaustive** — explicit
  required fields per `mutation_type` (§5.5). Closes v10.1 #2.
- **Resolution renewal cap + DELETE-on-renewal** prevents
  table bloat AND attacker spam (§7.9.2, §6). Closes v10.1 #3 +
  v10.2 #4.
- **`wrap_kind` validation against actual `question_index`
  set**, not integer bound. Closes v10.2 #1 (owner lockout
  after question removal).
- **Implementation-agnostic challenge lookup spec** with
  explicit `go-webauthn` note (§5.5). Closes v10.2 #2.
- **CAPTCHA dropped from JSON API endpoints**; restricted to
  user-facing HTML routes (§8). Closes v10.2 #3 CGNAT API
  blackout.
- **Threat model separates two distinct residuals** — CT log
  vs owner-session JS — explicitly (§4, §13.9). Closes v10.1
  #5.
- **`account_setting_change` uses HMAC with server secret**
  for stable identification; raw value confined to short-lived
  challenge row (§5.5, §7.12). Closes v10.1 #6.
- **IndexedDB TTL reduced to 15 min** + always-visible
  Discard + explicit scoping + optional no-save mode (§7.12.2).
  Closes v10.1 #7 + v10.2 #5.
- **Preflight 503 now structured with user-friendly message
  and retry hint** (§13.8.1). Closes v10.1 #8.

**The big architectural addition:**

- **§13.9 Public-key transparency log (NEW v11)** — closes the
  app-server-key-substitution residual that has been deferred
  since v6. v11 is the first version to claim completeness
  against this adversary class (with the limit that owner-session
  JS exfiltration remains a separate, fundamental residual not
  addressable by transparency).

## Convergence note

This design has gone through 11 adversarial-review iterations.
The trend in challenger findings:

- v0–v3: architectural rethinks (heartbeat model, signing scheme,
  recovery flow, password-only mode)
- v4–v6: additions (QR pairing, Trusted Types, recovery promotion)
- v7–v9: spec contradictions and operational hardening
- v10: spec tightening (challenge lookup, AAD binding, schemas)
- **v11: spec tightening + final architectural gap (CT log)**

After v11, future iterations are expected to find spec bugs,
implementation traps, and UX polish — not architectural redesigns.
**v11 is the intended freeze point unless a challenger surfaces a
new architectural class of issue.**

## 1. Goals

(Same as v10.)

## 2. Non-goals

(Same as v10, with the v11 addition that the public-key swap
attack is now in scope and addressed by §13.9, not a non-goal.)

Updated explicit residuals:

- Owner-session malicious JS (whether from app-origin RCE or
  device compromise) can exfiltrate `K_root`, plaintext, or
  answers during legitimate use. **Not addressable by the CT log
  or any other server-side mechanism** — this is fundamental to
  web-based crypto operations. Documented and accepted.

## 3. Terminology

(Same as v10, plus:)

- **CT log entry / inclusion proof:** an append-only log entry
  recording an owner's manifest-signing public key + a Merkle
  inclusion proof. Used by the recipient delivery bundle to
  verify the public key was registered BEFORE the manifest was
  signed (§13.9).

## 4. Threat model

(Same as v10, with the malicious-server-JS row updated:)

| Adversary | Capability | Defense / residual risk (v11 update) |
|---|---|---|
| **Malicious server JS** (RCE on app server) | Ships arbitrary code via app origin | Owner sessions: exposed (can exfiltrate `K_root`, plaintext, answers). **Recipient delivery: now addressed** — bundle on separate origin (§13) AND public key verified against CT log (§13.9). App-server key swap produces no log entry → bundle refuses to display. |
| **Hot RCE with origin tampering + CT log compromise** | Compromises app server + bundle origin + CT log infrastructure | No defense. Out of scope. |
| **Owner-session JS** (regardless of source) | Runs in owner's browser tab | Can exfiltrate K_root, plaintext, answers. **Not mitigated by CT log** — transparency addresses public-key swap, not owner-side code execution. Accepted residual; mitigation is owner discipline (clean device for high-stakes operations). |

(All other rows same as v10.)

### Accepted residual risks (revised v11)

1. Secret-list completeness: DB attacker can omit
   `circle_secret_keys` rows.
2. **Owner-session JS exfiltration**: not addressable in this
   design. Accepted.
3. Targeted OSINT-augmented brute force on low-entropy answers.
4. Account recovery completion by attacker controlling primary
   email AND no secondary email.
5. Stored `answer:N` wraps expose normalized answers on `K_root`
   exfiltration.
6. **Hot RCE with simultaneous CT log compromise**: assumed
   infeasible operationally; not defended.

## 5. Cryptographic primitives

(Same as v10.)

### 5.1–5.4

(Same as v10 with version `v11`.)

### 5.5 Purpose-bound + context-bound WebAuthn challenges (revised v11 — exhaustive schemas)

**Lookup spec (revised v11 — implementation-agnostic):**

Server compares its issued `challenge_hash` (= raw 32-byte
`SHA256(canonical_payload)`) against the challenge bytes from
the WebAuthn assertion's client data. Different libraries expose
this differently:

- Some return raw bytes (already base64url-decoded internally)
- Some return a base64url-encoded string requiring decoding

Implementation MUST verify what the chosen library returns and
compare against the stored 32-byte `challenge_hash`. Comparison
is byte-equality.

**Implementation note for `github.com/go-webauthn/webauthn`:**
the assertion's challenge field is of type `URLEncodedBase64`,
whose `.Bytes()` method returns already-decoded raw bytes. **Do
NOT base64-decode again.** Verify by direct byte comparison.

#### Operation type → required `operation_context` fields (revised v11 — exhaustive)

| operation_type | Required `operation_context` fields |
|---|---|
| `create_circle` | `new_circle_request_hash` (= `SHA256(canonical_new_circle_request)`; the request body is canonicalized server-side and matched) |
| `add_secret_to_circle` | `circle_id`, `secret_id` |
| `modify_circle` | `circle_id`, `mutation_type` (from enum below), plus mutation-specific fields per the table below |
| `unwrap_for_recovery` | `circle_id` |
| `rotate_keys` | `passkey_id` |
| `manifest_sign` | `manifest_hash` |
| `pair_device_initiate` | (none) |
| `pair_device_approve` | `pending_passkey_id` |
| `promote_after_recovery` | `circle_id`, `credential_id_to_be_promoted` |
| `account_setting_change` | `setting_name`, `new_value_hmac` (= `HMAC-SHA256(server_secret, "v11" \|\| setting_name \|\| canonical_value)`) |
| `tombstone_passkey` | `target_passkey_id` |

#### `modify_circle` mutation type → required additional context fields (NEW v11 — exhaustive)

| `mutation_type` | Required additional fields |
|---|---|
| `lower_threshold` / `raise_threshold` | `old_threshold_k`, `new_threshold_k`, `new_kdf_params_hash`, `new_envelope_hashes_sorted` (sorted SHA-256 list of every new primary + alternate envelope ciphertext) |
| `add_question` | `new_question_index`, `new_question_text_hash`, `new_question_type`, `new_kdf_salt`, `new_envelope_hash`, `new_alternates_hashes_sorted` |
| `remove_question` | `removed_question_index` |
| `add_recipient` | `new_recipient_email_hash` (SHA-256 of lowercase normalized email) |
| `remove_recipient` | `removed_recipient_email_hash` |
| `change_kdf_params` | `old_kdf_params_hash`, `new_kdf_params_hash`, `new_envelope_hashes_sorted_all` |
| `revoke_pending_delivery` | `target_recipient_email_hash` |
| `delete_circle` | (none beyond circle_id) |
| `change_inactivity_threshold` | `old_threshold_days`, `new_threshold_days` |
| `pause_scheduler` | (none beyond circle_id) |

Server validates all required fields are present in
`operation_context` BEFORE issuing a challenge. The endpoint
receiving the assertion validates the same fields match the
request body byte-for-byte.

## 6. Data model

(Same as v10 with these additions:)

### `delivery_tokens` (revised v11)

Add column:
- `resolution_renewal_count` INTEGER DEFAULT 0 — incremented
  on each transparent resolution renewal (§7.9.2). Capped at
  20; beyond → token marked `revoked` and owner notified.

### `passkeys` (revised v11 — for CT log)

Add columns:
- `signing_key_log_entry_id` TEXT NULL — the CT log entry ID
  recording this passkey's manifest-signing public key, set at
  passkey enrollment (§13.9).
- `signing_key_log_proof` TEXT NULL — the inclusion proof
  fetched from the log at enrollment time, stored for fast
  verification at delivery.
- `signing_key_logged_at` INTEGER NULL — timestamp from the log
  entry, used for the "logged before signed" check at delivery.

(Other tables same as v10.)

## 7. Flows

### 7.1 Registration with mandatory passkey (revised v11 — log enrollment)

(Same as v10, plus:)

After successful PRF-capable passkey enrollment, the server
asynchronously publishes the passkey's manifest-signing public
key to the CT log (§13.9):

1. Server constructs the log entry payload:
   ```json
   {
     "log_entry_version": "v11",
     "owner_pseudonym": "<HMAC-SHA256(server_secret, owner_id)>",
     "credential_id_hash": "SHA256(credential_id)",
     "public_key": "<base64url DER>",
     "registered_at": "<ISO 8601>"
   }
   ```
   (Owner email is NOT included; pseudonym preserves privacy.)
2. Server submits to CT log; receives entry ID and inclusion
   proof.
3. Server stores `signing_key_log_entry_id`,
   `signing_key_log_proof`, `signing_key_logged_at` on the
   passkey row.
4. If the log is briefly unreachable, server retries with
   exponential backoff. Until the log entry exists, the passkey
   cannot be used to sign manifests (UI shows "passkey ready to
   sign manifests in a few seconds").

### 7.2 QR pairing

(Same as v10. The newly-paired passkey also gets its public key
published to the log per §7.1.)

### 7.3–7.5

(Same as v10.)

### 7.6 Creating a new circle (revised v11 — context binding via new_circle_request_hash)

(Same as v10, with these specific changes to the challenge-issuing
step:)

Before performing the manifest-signing assertion, the bundle:

1. Constructs the canonical `new_circle_request` (per §5.5
   `create_circle` schema): includes circle_id, threshold_k,
   normalize_version, kdf_params, kdf_tier_label, questions
   (with hashes), recipient_emails_sorted, owner_intro_hash.
2. Computes `new_circle_request_hash = SHA256(canonical bytes)`.
3. Requests a `create_circle` challenge with
   `operation_context = { new_circle_request_hash }`.
4. Performs WebAuthn assertion with that challenge.
5. POSTs the create-circle request body PLUS the assertion. Server
   re-canonicalizes the request body, computes its hash, verifies
   it equals `operation_context.new_circle_request_hash`. Mismatch
   = reject before any DB writes.

This binds the assertion to a specific circle configuration. MITM
mutation of any field → hash mismatch → reject.

### 7.7 Adding a secret to an existing circle

(Same as v10.)

### 7.8 Adding a recipient to a new circle that re-uses some questions

(Same as v10.)

### 7.9 Delivery to a recipient (revised v11 — CT log verification + renewal cap)

(Same as v10 §7.9, with these specific additions:)

#### 7.9.2 Begin (revised v11 — renewal cap + DELETE-on-renewal)

When server creates a new resolution due to stale-Begin:

```sql
BEGIN;
  -- Aggressively delete all existing resolutions for this token
  DELETE FROM bundle_resolutions WHERE token_hash = X;
  -- Insert new resolution
  INSERT INTO bundle_resolutions (...) VALUES (...);
  -- Increment per-token renewal counter
  UPDATE delivery_tokens
    SET resolution_renewal_count = resolution_renewal_count + 1
    WHERE token_hash = X;
  -- Cap renewals
  IF (SELECT resolution_renewal_count FROM delivery_tokens WHERE token_hash = X) > 20
    THEN ROLLBACK;
COMMIT;
```

Per-token resolution generation rate limit: 5/min. Beyond → HTTP
429 with retry-after; legitimate users (returning after sleep)
are within this limit; attacker spam is throttled.

Lifetime cap: 20 renewals per token. Beyond → token marked
`revoked`; owner notified that suspicious activity was detected
on this delivery; owner can issue a new token from the dashboard.

This combines:
- Table-bloat protection (one resolution per token at any time)
- Attacker spam protection (per-token rate + lifetime cap)

#### 7.9.3 Manifest verification (revised v11 — CT log check)

After standard manifest signature verification, bundle ALSO
verifies:

1. Bundle fetches the public key for `signing_passkey_id` from
   the app server. (Used as the "claimed" public key.)
2. Bundle fetches the CT log entry for that `credential_id_hash`
   from the **separate-origin CT log** (§13.9).
3. Bundle verifies the log entry's inclusion proof against the
   log's current Merkle root (root signature pre-baked into the
   bundle release; updated per release).
4. Bundle verifies `log_entry.public_key == claimed public key`.
   If different → app server has swapped the key. Bundle FAILS
   CLOSED with: *"This message has been tampered with at the
   sender's account level. The signing key does not match what
   was registered. Do not enter any answers."*
5. Bundle verifies `log_entry.registered_at <
   manifest.created_at`. If signing happened before logging →
   signature is from a key not yet trusted; reject.

This closes the v6+ "app-server can swap public key" residual.
The CT log is on a separate origin, on separate infrastructure,
operated independently of the app server.

#### 7.9.4 Bundle ALSO validates `wrap_kind` correctly (revised v11)

When bundle later requests `circle_owner_wraps` for owner
recovery (§7.10), it uses the actual `question_index` set
returned by the server (queried from `circle_questions`), not a
contiguous integer range. Validation:

- `K_circle` → always valid
- `answer:N:alt:M` → `N` MUST be in `circle_questions` for this
  circle; `M` MUST be in `0..(SELECT MAX(alternate_index) FROM
  circle_envelope_alternates WHERE circle_id = X AND
  question_index = N)`

This closes v10.2 #1 owner lockout after question removal.

(Other §7.9 sub-sections same as v10.)

### 7.10 Owner recovery via answers

(Same as v10, with the v11 wrap_kind validation per §7.9.4.)

### 7.11 Account recovery (lost all passkeys)

(Same as v10. The newly-enrolled passkey at recovery completion
also gets its public key published to the CT log per §7.1.)

### 7.12 Destructive operations

#### 7.12.1 Authorization flow

(Same as v10. The exhaustive operation_context schemas per §5.5
mean that every mutation is bound by the challenge to its exact
intended effect.)

#### 7.12.2 Re-encryption mechanics with shared-device-aware UX (revised v11)

(Re-encryption matrix same as v10.)

**Browser save messaging (revised v11 — explicit scoping):**

Before starting a long operation:

> *"This operation will take approximately N minutes. Your
> progress is saved in **this browser on this device only** so
> you can resume if interrupted.*
>
> *Anyone with access to this browser profile may be able to
> read your saved progress until:
> - You click **Discard** (always visible at top), OR
> - **15 minutes** pass, OR
> - The operation completes (auto-deleted).*
>
> ***If you're using a shared or public computer***, *consider
> switching to a personal device. If that's not possible, you
> can choose 'no-save mode' below — but if your browser closes,
> you'll need to start over.*
>
> *[Continue with save] [Continue without save] [Cancel]*"

**Always-visible Discard button** (NEW v11): top-right of the
operation UI for the entire duration. Clicking immediately
deletes IndexedDB state and returns user to operation start.

**No-save mode** (NEW v11): in-memory-only computation. Crash =
restart. No IndexedDB writes.

**TTL reduced to 15 minutes** (was 1 hour in v10). Shorter
shared-device exposure window.

(Other §7.12 sub-sections same as v10.)

### 7.13 Per-passkey rotation

(Same as v10. Rotation does NOT publish a new log entry — the
public key for manifest signing is stable across `prf_salt`
rotation. Only `prf_salt` changes; the WebAuthn credential and
its public key remain.)

### 7.14 Heartbeat

(Same as v10.)

### 7.15 Delivery token state machine

(Same as v10.)

### 7.16 Migrating existing legacy-encrypted secrets

(Out of scope.)

## 8. Online rate limiting (revised v11 — CAPTCHA only on HTML routes)

| Route type | Rate limit | DoS protection at threshold |
|---|---|---|
| Authenticated routes (per owner) | 60/min normal, 5/min sensitive | HTTP 429; per-owner is binding |
| Bundle JSON API (`/v1/begin/<token>`, `/v1/attempt/<token>`, etc.) | per-token 30/min, per-IP 1000/min | HTTP 429 with retry-after; bundle UI displays "many users sharing this network — please wait and retry"; **NO CAPTCHA** (bundle can't render it) |
| User-facing HTML routes (`/d/<TOKEN>`, account recovery initiation, sign-in) | per-IP 1000/min | HTTP 429; falls through to inline CAPTCHA above 5000/min per IP (HTML page renders the CAPTCHA inline) |
| Bundle resolution renewal | per-token 5/min, lifetime cap 20 | per §7.9.2 |

CAPTCHA appears only on routes that return HTML. Bundle's JSON
API never returns CAPTCHA challenges; bundle handles 429s by
showing a user-friendly retry UI.

(Other rate limits same as v10.)

## 9. Honest framing of online rate limiting and link compromise

(Same as v10.)

## 10. Honest entropy framing

(Same as v10.)

## 11. Answer normalization

(Same as v10.)

## 12. Question authoring guidelines

(Same as v10.)

## 13. Static delivery bundle and bootstrap

### 13.1–13.7

(Same as v10.)

### 13.8 Subdomain trust boundary

(Same as v10.)

#### 13.8.1 Deploy-time programmatic checks (revised v11 — structured 503)

(Same as v10, with one revision:)

When preflight manifest is expired and sensitive ops are
blocked, server returns:

```
HTTP/1.1 503 Service Unavailable
Content-Type: application/json
Retry-After: 600

{
  "error": "temporary_security_maintenance",
  "user_message": "We're briefly refreshing our security checks. This is not a problem with your account or this delivery. Please try again in a few minutes.",
  "retry_after_seconds": 600
}
```

Bundle/UI displays the `user_message` text with a "Retry" button
that auto-retries after `retry_after_seconds`. Distinguishes from
generic infrastructure failure.

### 13.9 Public-key transparency log (NEW v11 — closes the residual)

This section addresses the largest residual that has been deferred
since v6: an app-server compromise that swaps a circle's manifest
signing public key, presenting a forged manifest to the recipient
with no warning.

#### 13.9.1 Architecture

A separate **append-only transparency log** records every
manifest-signing public key registered in the system. The log:

- Runs on **separate infrastructure** from `app.example.com` and
  `deliver.example.com`. Recommended: a self-hosted Trillian
  instance, or Sigstore Rekor as a SaaS dependency.
- Is publicly readable; entries are not secret. (Owner identity
  is pseudonymized — see §13.9.4.)
- Provides cryptographic proofs (Merkle inclusion proofs)
  that an entry is included in the log.
- Has a Merkle root signed by the log operator's offline key,
  published periodically.

#### 13.9.2 Enrollment flow

When a passkey is enrolled (§7.1, §7.2 secondary, §7.11
recovery):

1. Server constructs the log entry payload (per §7.1 step 1).
2. Server submits to the CT log API; receives entry ID + log root
   + Merkle inclusion proof.
3. Server stores on the `passkeys` row:
   - `signing_key_log_entry_id`
   - `signing_key_log_proof`
   - `signing_key_logged_at` (timestamp from the log entry)
4. Until the log entry exists, the passkey CANNOT be used to
   sign manifests (UI shows brief "passkey activating" state,
   typically <5 seconds).

If the CT log is unreachable for an extended period:
- Passkey enrollment succeeds for SIGN-IN purposes
- Passkey is BLOCKED from manifest signing until log entry is
  registered (server retries indefinitely; UI shows status)
- Existing passkeys/circles unaffected

#### 13.9.3 Verification flow at delivery

(Per §7.9.3.)

1. Bundle fetches signing passkey's `public_key` (claimed) from
   app server.
2. Bundle fetches `log_entry` from CT log for the corresponding
   `credential_id_hash`.
3. Bundle verifies `log_entry`'s Merkle inclusion proof against
   the **log's current Merkle root**. The current root is
   fetched from the CT log's signed-tree-head endpoint.
   - For freshness: the bundle release bakes in a minimum
     acceptable root timestamp; if the fetched root is older,
     bundle warns or refuses.
4. Bundle compares `log_entry.public_key` to the claimed public
   key. **Must be byte-equal.**
5. Bundle compares `log_entry.registered_at` to
   `manifest.created_at`. **Logged must be earlier than signed.**

Any failure → bundle FAILS CLOSED with a clear user-facing
message about tampering.

#### 13.9.4 Privacy: pseudonymous owner identifier

The log entry includes a `owner_pseudonym = HMAC-SHA256(server_secret, owner_id)`.
This:

- Allows the server to consistently locate log entries for one
  owner without revealing the email
- Does NOT allow public observers to enumerate owners
  (HMAC requires the server secret)
- Does allow the SERVER to look up its own owners' entries
- Does enable an attacker who steals the server secret to
  correlate owner_id → pseudonym (acceptable: that attacker
  already has DB access)

Log entries do NOT include owner email, recipient information,
question text, or any circle-specific data. Only:
`owner_pseudonym`, `credential_id_hash`, `public_key`,
`registered_at`, and the log entry version.

#### 13.9.5 Operational concerns

- **Log operator independence:** the CT log infrastructure
  MUST be operated independently of the main app team. Recommend:
  third-party SaaS (Sigstore Rekor) OR a separately-staffed
  ops team OR cross-organizational governance.
- **Log compromise:** the threat model assumes an attacker who
  can compromise BOTH the app server AND the CT log
  infrastructure simultaneously is out of scope. CT logs are
  designed to be append-only and tamper-evident; entries cannot
  be removed silently.
- **Public auditability:** anyone can read the log and verify
  inclusion proofs. Researchers can scan for anomalies (e.g., an
  unexpected key swap appearing in the log would be globally
  visible).
- **Log root publication:** the log operator publishes signed
  Merkle roots periodically (e.g., every hour). Bundle releases
  bake in a minimum acceptable root.

#### 13.9.6 What this defends against

- App-server RCE that swaps `passkeys.public_key`: server can
  change the DB, but cannot retroactively add a matching log
  entry without the log operator's cooperation. Bundle detects
  the public-key mismatch and refuses delivery.
- Server-side substitution at any time: even if the attacker
  registers a brand-new passkey via legitimate enrollment AND
  swaps it in, the new entry would have `registered_at >
  manifest.created_at`, violating §13.9.3 step 5.

#### 13.9.7 What this does NOT defend against

- Attacker compromise of BOTH app server AND CT log
  infrastructure. Out of scope.
- **Owner-session JS exfiltration of K_root, plaintext, or
  answers during legitimate use.** This is fundamental to web
  crypto and is NOT addressed by transparency. Documented as
  separate, accepted residual.
- App-server-side enrollment of a passkey to a victim's
  account WITHOUT the victim's consent (would require
  account-recovery compromise per §7.11; mitigated by the 48-h
  delay and dual-channel notifications).

#### 13.9.8 Failure mode

If the CT log is permanently unreachable at delivery time (e.g.,
the log operator is down):

- Bundle can fall back to a **read-only cached log root** if
  freshness within last 24h is acceptable
- Otherwise, bundle warns the recipient: *"We could not
  independently verify the sender's signing key. The decryption
  may still be safe (the sender's account hasn't been
  tampered with as far as we can tell from cached data), but
  full verification is currently unavailable."*
- This is a degraded mode; logged for ops attention.

### 13.10 Browser AEAD failure handling

(Same as v10.)

## 14. Why not PAKE / OPAQUE

(Same as v10.)

## 15. What the server stores in plaintext

(Same as v10, plus:)

- `passkeys.signing_key_log_entry_id`
- `passkeys.signing_key_log_proof`
- `passkeys.signing_key_logged_at`
- `delivery_tokens.resolution_renewal_count`

## 16. Open questions

(Same as v10 with all v11-priority items moved into §13.9 design
or implemented.)

### Acknowledged future priorities (post-v11)

- Optional 2FA at sign-in.
- Audio alternative for QR pairing 6-digit code matching.
- Authenticator selection guidance KB.
- "Send myself a link to do this on another device" cross-device
  handoff.
- Deeper log operator decentralization (e.g., gossip protocol
  between multiple logs).

## 17. Implementation order

(Same as v10 with these additions:)

3. Schema migrations: add `passkeys.signing_key_*` columns,
   `delivery_tokens.resolution_renewal_count`.
5. Crypto library, server side: add CT log enrollment +
   verification helpers; HMAC-based `new_value_hmac` for
   account_setting_change.
6. **NEW:** CT log integration: choose log operator (Trillian
   self-hosted vs Sigstore SaaS); set up log instance; integrate
   server-side enrollment in §7.1; integrate bundle-side
   verification in §7.9.3.
8. Static delivery bundle: implement CT log root caching, log
   entry verification (Merkle proof checking), failure-mode
   warnings.
9. Browser bundle: shared-device UX (Discard button, no-save
   mode, 15-min TTL).
12. Destructive operations: implement the exhaustive
    `modify_circle` mutation context schemas (§5.5).

## Appendix: notes for challengers (intended consensus)

This document is intended as the **consensus design** ready for
implementation planning. Future challenger reviews are welcome,
but we expect findings to be:

- Spec bugs (unclear wording, contradictions, missing edge cases)
- Implementation traps (library-specific gotchas)
- UX polish (wording, flow improvements)
- Operational concerns (deployment, monitoring)

…rather than architectural redesigns. If a challenger surfaces an
**architectural** issue not addressed by v11 (i.e., requiring a
new structural element rather than a tightening of existing
mechanisms), please flag it explicitly so we can reopen
architectural review.

Specific questions for v11 review:

- **CT log operator choice (§13.9):** Trillian self-hosted vs
  Sigstore Rekor SaaS — pros/cons for our use case? Cost, ops
  burden, trust assumptions, performance?
- **`new_circle_request_hash` (§7.6):** is the canonical request
  body schema fully specified? What about future field
  additions — does the schema need a version field?
- **Modify_circle mutation table (§5.5):** are all the listed
  mutations actually used by §7.12? Are there mutations we
  perform that don't need answer-gating but should still be
  context-bound?
- **Renewal cap of 20 (§7.9.2):** is 20 the right number?
  Calculated to cover legitimate mobile use over a 24h window
  with periodic tab restores. Any user pattern that exceeds 20
  legitimately?
- **Pseudonymous owner ID (§13.9.4):** is HMAC of `owner_id`
  sufficient for privacy? Should we use a per-owner random
  pseudonym instead (stored on the user row)?
- **CT log degraded mode (§13.9.8):** is 24h cache freshness too
  permissive? Too restrictive?
- **No-save mode (§7.12.2):** does anyone actually want this? Or
  is it just security theater for paranoid users?
- **Deferred items (post-v11):** are any of these actually
  blockers we should reconsider for v11 inclusion?

If review reveals only items in the spec-bug / implementation-trap
/ UX-polish categories, **v11 is the freeze point** and we move
to implementation planning per §17.

We welcome counter-examples and concrete attack scenarios; please
file them as `secret-encryption-challenger-v11-X.md` in `docs/`.
