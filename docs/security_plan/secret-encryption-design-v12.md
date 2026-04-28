# Secret Encryption — Design (v12)

> **Status:** design proposal incorporating the v11 challenger fixes,
> including the CT log key-lineage architectural addition. **NOT
> claimed as consensus** — v11's "intended consensus" framing was
> premature per challenger v11.1. v13 is targeted as the consensus
> version IF v12 challengers find only spec/UX/ops issues. Future
> iterations after v12 are expected to be tightening only, not
> architectural.

## Changes from v11 (summary)

For challengers comparing against v11:

**Critical (architectural):**

- **CT log entries include `authorized_by` chain** (§13.9, §7.1).
  Closes the v11.1 #1 gap — the CT log now proves owner
  authorization (not just inclusion). Each new manifest-signing
  key must be one of: `genesis` (first-ever for this pseudonym),
  `previous_key` (signed by prior logged key), or
  `recovery_flow` (server attestation linking to the 48-h
  recovery row with notifications). Bundle verifies the chain
  back to a `genesis` entry.
- **CT degraded warning-and-proceed dropped** (§13.9.8). Closes
  v11.1 #2 + v11.2 #3 (24-h replay attack on revoked keys).
  Bundle ALWAYS fails closed if the log is unverifiable for
  delivery flows. Acceptable degraded behavior is wait-and-retry
  with bounded TTL, never proceed-with-stale.
- **Explicit log checkpoint model** (§13.9.2). Closes v11.1 #3.
  Bundle pins log public key, bakes in trusted checkpoint, fetches
  signed tree head + consistency proof + inclusion proof at every
  delivery. Standard CT/Trillian patterns.

**Critical (spec/UX):**

- **Concurrent renewal cap (max 2 active per token, LRU
  eviction)** (§7.9.2, §6). Closes v11.1 #4 + v11.2 #1 — attacker
  refreshing a stolen link can no longer permanently brick the
  token. No lifetime cap; no permanent revocation from refresh
  count.
- **Random per-owner `log_pseudonym_id`** (§6, §13.9.4). Closes
  v11.2 #2 — server compromise no longer allows mapping the
  entire public log forever to specific emails.
- **wrap_kind validation against actual `(N, M)` set** (§7.10).
  Closes v11.1 #5.
- **`mutation_request_hash` for high-risk mutations** (§5.5).
  Closes v11.1 #6 — modify_circle context-binding is now
  future-proof against new fields.
- **`schema_version` everywhere; HTTP 426 for unknown versions**
  (§5.5). Closes v11.1 #7 + v11.2 #5 — frontend version drift
  no longer breaks crypto.
- **Drop no-save mode; Wake Lock API + IndexedDB resume**
  (§7.12.2). Closes v11.2 #4 — no-save was structurally broken
  on mobile (screen-lock = Web Worker freeze without IndexedDB
  resume).
- **Drop "intended consensus" framing** (this header). Closes
  v11.1 #8.

## 1. Goals

(Same as v11.)

## 2. Non-goals

(Same as v11.)

## 3. Terminology

(Same as v11, plus:)

- **`authorized_by` chain:** the cryptographic provenance of a
  manifest-signing public key, recorded in the CT log entry. One
  of: `genesis`, `previous_key`, `recovery_flow` (§13.9.1).
- **Pinned log checkpoint:** a signed Merkle tree head + tree
  size baked into the bundle release at build time. Used as the
  trust anchor for consistency proofs (§13.9.2).
- **Concurrent renewal cap:** at most 2 active (unconsumed,
  unexpired) `bundle_resolutions` per `delivery_token` at any
  time. New resolution evicts the oldest via LRU (§7.9.2). No
  lifetime cap.
- **Schema version:** an explicit `schema_version` string baked
  into every canonical-hash-bound structure
  (`new_circle_request`, modify_circle bodies, manifest, etc.).
  Server supports a window of versions; unknown versions return
  HTTP 426 (§5.5).

## 4. Threat model

(Same as v11, with one row updated:)

| Adversary | Capability | Defense / residual risk (v12 update) |
|---|---|---|
| **Malicious server JS** (RCE on app server) | Ships arbitrary code via app origin | Owner sessions exposed (residual). **Recipient delivery: now closed even against attacker who logs their own substitute key** — the CT log requires `authorized_by` chain back to the owner's `genesis` entry; attacker without owner's prior-key signature or completed recovery flow cannot create a valid lineage. |

(Other rows same as v11.)

### Accepted residual risks (revised v12)

(Same as v11.)

## 5. Cryptographic primitives

(Same as v11.)

### 5.1–5.4

(Same as v11 with version `v12`.)

### 5.5 Purpose-bound + context-bound WebAuthn challenges (revised v12)

#### Lookup spec

(Same as v11 implementation-agnostic guidance + go-webauthn
note.)

#### Schema versioning (NEW v12)

Every canonical-hash-bound structure now includes
`schema_version`. The structure schemas are:

| Structure | Field | Example |
|---|---|---|
| `new_circle_request` | `schema_version` | `"v12.1"` |
| `modify_circle` request body | `schema_version` | `"v12.1"` |
| `account_setting_change` value canonicalization | `schema_version` | `"v12.1"` |
| Manifest (already had `version`) | `version` | `"v12"` |
| WebAuthn challenge payload | `version` (already present) | `"v12"` |
| Operation context | `schema_version` | `"v12.1"` |

Server maintains a list of supported schema versions per structure
type. If the client submits an unknown version → HTTP 426 Upgrade
Required with body:

```json
{
  "error": "client_outdated",
  "user_message": "Your version of the application is outdated. Please refresh the page to load the latest version.",
  "supported_schema_versions": ["v12.1", "v12.2"],
  "submitted_schema_version": "v11.0"
}
```

Bundle/UI displays the message with a "Refresh now" button.

This eliminates the v11.2 #5 brittleness on minor feature updates.

#### Operation type → required `operation_context` fields (revised v12 — schema_version added everywhere)

Every operation_context now has `schema_version`. The required
fields per operation type are unchanged from v11 except:

- `add_secret_to_circle` adds `schema_version`
- `modify_circle`: now requires `mutation_request_hash` for
  high-risk mutation_types (see below)
- All others: include `schema_version`

#### `modify_circle` mutation type → required additional context fields (revised v12)

For high-risk mutations (which materially affect circle integrity
or recipient set), `mutation_request_hash` is REQUIRED. For
low-risk mutations, optional but recommended.

| `mutation_type` | Risk | Required additional fields |
|---|---|---|
| `lower_threshold` / `raise_threshold` | High | `old_threshold_k`, `new_threshold_k`, `new_kdf_params_hash`, `new_envelope_hashes_sorted`, **`mutation_request_hash` REQUIRED** |
| `add_question` | Medium | `new_question_index`, `new_question_text_hash`, `new_question_type`, `new_kdf_salt`, `new_envelope_hash`, `new_alternates_hashes_sorted`, `mutation_request_hash` recommended |
| `remove_question` | Medium | `removed_question_index`, `mutation_request_hash` recommended |
| `add_recipient` / `remove_recipient` | High | recipient email hash, **`mutation_request_hash` REQUIRED** |
| `change_kdf_params` | High | `old_kdf_params_hash`, `new_kdf_params_hash`, `new_envelope_hashes_sorted_all`, **`mutation_request_hash` REQUIRED** |
| `revoke_pending_delivery` | High | `target_recipient_email_hash`, **`mutation_request_hash` REQUIRED** |
| `delete_circle` | High | **`mutation_request_hash` REQUIRED** |
| `change_inactivity_threshold` | Medium | `old_threshold_days`, `new_threshold_days`, `mutation_request_hash` recommended |
| `pause_scheduler` | Medium | `mutation_request_hash` recommended |

```
mutation_request_hash = SHA256(
  JCS_canonicalize({
    "schema_version": "v12.1",
    "circle_id": "...",
    "mutation_type": "...",
    ...all mutation-specific fields...
  })
)
```

Server validates: if `mutation_request_hash` present in the
challenge's operation_context, the request body must canonicalize
to that hash byte-for-byte.

## 6. Data model

(Same as v11 with these revisions:)

### `users` (revised v12)

Add column:
- `log_pseudonym_id` BLOB (32 random bytes, generated at user
  registration, immutable). Used for all CT log entries for this
  owner. Replaces v11's HMAC-of-owner_id. Closes v11.2 #2.

### `delivery_tokens` (revised v12)

Drop column:
- ~~`resolution_renewal_count`~~ — REMOVED v12. The renewal cap
  is now concurrent (max 2 active resolutions per token), not
  cumulative. No lifetime tracking needed.

### `passkeys` (revised v12 — authorized_by tracking)

Add columns:
- `signing_key_authorized_by_type` TEXT — `"genesis"` /
  `"previous_key"` / `"recovery_flow"`.
- `signing_key_authorized_by_credential_id_hash` BLOB NULL —
  for `previous_key` type, the SHA-256 of the prior credential's
  ID.
- `signing_key_authorized_by_recovery_request_id` TEXT NULL —
  for `recovery_flow` type, links to `account_recovery_requests`.
- `signing_key_log_entry_authorization_signature` BLOB —
  the cryptographic proof matching `authorized_by_type` (e.g.,
  prior key's signature for `previous_key`, server signature
  for `genesis` / `recovery_flow`).

(All other tables same as v11.)

## 7. Flows

### 7.1 Registration with mandatory passkey (revised v12 — genesis log entry)

(Same as v11, plus the v12 lineage handling:)

When the FIRST PRF-capable passkey is enrolled for a new
`owner_id`:

1. Server generates `users.log_pseudonym_id = random(32)` if not
   already set (set on first PRF-capable enrollment).
2. Server constructs the log entry with `authorized_by = {
   type: "genesis", server_signature: ed25519_sign(server_genesis_key,
   canonical_payload) }`.
3. Server submits to CT log; receives entry ID + inclusion proof.
4. Bundle verification at delivery (per §13.9.3) checks the
   genesis claim by searching the log for any earlier entry with
   the same `log_pseudonym_id`; if any exists, the genesis claim
   is fraudulent and bundle rejects.

For subsequent passkey enrollments (§7.2 QR pairing, §7.6.1
unsigned-to-signed upgrade, etc.) on an EXISTING account:

1. Server requires the enrollment to be authenticated by an
   existing PRF-capable passkey.
2. The existing passkey signs an authorization payload over the
   new key:
   ```
   authorization_payload = JCS_canonicalize({
     "schema_version": "v12.1",
     "type": "key_authorization",
     "log_pseudonym_id": "<base64url>",
     "new_credential_id_hash": "...",
     "new_public_key": "...",
     "registered_at": "..."
   })
   authorization_signature = WebAuthn_assertion(existing_passkey, SHA256(authorization_payload))
   ```
   The bundle prompts the user with a clear message:
   *"You're adding a new device. Authorizing this device with
   your existing passkey ensures it cannot be added without your
   approval."*
3. Server constructs the log entry with `authorized_by = {
   type: "previous_key", credential_id_hash: <existing>,
   signature_over_new_key: <authorization_signature>,
   ...WebAuthn assertion fields... }`.
4. Server submits to CT log.

For passkeys enrolled via the §7.11 account recovery flow:

1. Recovery flow completes (48-h delay + dual-channel notifications
   per §7.11).
2. Server constructs the log entry with `authorized_by = {
   type: "recovery_flow", request_id: <account_recovery_requests.id>,
   completed_at: ..., notifications_sent_to: [primary, secondary],
   server_signature: ed25519_sign(server_recovery_key, canonical_payload) }`.
3. Server submits to CT log.

### 7.2 QR pairing (revised v12 — authorized_by chaining)

QR pairing flow (same as v11) PLUS:

After the secondary device's passkey is approved (§7.2 step 14),
the primary device performs an authorization assertion over the
new credential's public key. This assertion's signature is
included in the new passkey's CT log entry as
`authorized_by.previous_key.signature_over_new_key`.

The primary device's passkey is the "previous key" that authorizes
the new one. The chain back to genesis is preserved.

### 7.3–7.5

(Same as v11.)

### 7.6 Creating a new circle (revised v12 — schema_version + canonical request)

(Same as v11 §7.6, with the canonical `new_circle_request`
including `schema_version: "v12.1"`.)

### 7.7 Adding a secret to an existing circle

(Same as v11.)

### 7.8 Adding a recipient to a new circle that re-uses some questions

(Same as v11.)

### 7.9 Delivery to a recipient (revised v12 — concurrent cap + lineage verification)

#### 7.9.1 Token resolution and bundle redirect

(Same as v11.)

#### 7.9.2 Begin (revised v12 — concurrent renewal cap)

When the bundle issues `POST /v1/begin/<token>`:

1. Server looks up `bundle_resolutions` by hashed `resolution_id`.
2. If resolution exists, valid, not consumed: standard flow.
3. If resolution missing/expired/consumed AND token is still
   `active` or in 24-h `opened` window:
   - Server checks how many active (unconsumed, unexpired)
     resolutions exist for this token.
   - If ≥ 2 active resolutions: **delete the OLDEST** (LRU
     eviction). Then proceed to step 4.
   - Otherwise proceed.
4. Server creates a new resolution (within per-token rate limit:
   5/min), returns HTTP 307 redirect to the new resolution URL.
5. Bundle reloads transparently.

**Concurrent cap, not cumulative:**

- Max 2 active resolutions per token at any time.
- Old resolutions evicted via LRU when new ones are created.
- No lifetime cap; no permanent token revocation from refresh
  counts.
- Per-token rate limit (5/min) prevents attacker spam from
  creating many resolutions in rapid succession.

This closes v11.1 #4 + v11.2 #1 — attacker refreshing 20 times
just churns through the LRU; legitimate recipient still gets a
working delivery.

If the token itself is expired/consumed/revoked (for reasons
unrelated to refresh count): standard terminal error.

#### 7.9.3 Manifest verification (revised v12 — full CT lineage check)

After standard manifest signature verification, bundle additionally
verifies:

1. **Fetch the claimed `signing_passkey` public key** from the
   app server.
2. **Fetch the CT log entry** for that credential's
   `credential_id_hash` from the separate-origin CT log.
3. **Verify inclusion proof** of the log entry against the
   current signed tree head (per §13.9.2 checkpoint model).
4. **Verify `log_entry.public_key == claimed key`.** Mismatch →
   fail closed.
5. **Verify `log_entry.registered_at < manifest.created_at`.**
6. **(NEW v12) Verify `authorized_by` chain back to a genesis
   entry:**

   - If `log_entry.authorized_by.type == "genesis"`: bundle
     queries the CT log for any earlier entry with the same
     `log_pseudonym_id`. If any exists → false-genesis claim;
     fail closed. Otherwise verify the server's `genesis_proof`
     signature using the server's pinned ed25519 genesis key
     (also pre-baked into the bundle release).
   - If `log_entry.authorized_by.type == "previous_key"`:
     bundle fetches the previous key's log entry by its
     `credential_id_hash`. Verifies the previous entry's
     inclusion proof. Verifies the previous entry's public key.
     Verifies `signature_over_new_key` using the previous key's
     public key. **Recursively verifies the previous entry's
     `authorized_by`** until reaching a `genesis` entry (or a
     cycle/depth limit, in which case fail closed).
   - If `log_entry.authorized_by.type == "recovery_flow"`:
     verify the server's `server_signature` using the server's
     pinned ed25519 recovery key. (Trust assumption: the
     server's recovery flow with delay/notifications is
     authoritative. Bounded server trust is acceptable here
     because the alternative is owner-authentication-via-
     passkeys-they-don't-have-anymore.)

7. **Fail closed on any failure.** No degraded mode.

This closes the v11.1 #1 architectural gap. App-server RCE
attacker who tries to substitute a key:
- Their key needs an `authorized_by` entry.
- `genesis`: bundle checks for prior entries with same
  pseudonym; rejected.
- `previous_key`: requires owner's prior key signature; attacker
  doesn't have it.
- `recovery_flow`: requires a real recovery row with notifications
  sent; owner sees notifications and can cancel within the 48-h
  window.

#### 7.9.4 Validation against actual question_index set (revised v12)

For owner-recovery wraps (§7.10):

```sql
-- Server queries actual sets:
SELECT question_index FROM circle_questions WHERE circle_id = X
  → primary_index_set
SELECT question_index, alternate_index FROM circle_envelope_alternates
  WHERE circle_id = X
  → alternate_index_set (set of (N, M) pairs)
```

For each `wrap_kind` in the request:
- `K_circle`: always valid
- `answer:N:alt:0`: validate `N ∈ primary_index_set`
- `answer:N:alt:M` with M > 0: validate `(N, M) ∈ alternate_index_set`

Sparse alternates (e.g., 0, 2, 5 after edits) are correctly
handled; non-existent indices are rejected.

This closes v11.1 #5.

(Other §7.9 sub-sections same as v11.)

### 7.10 Owner recovery via answers (revised v12 — actual-set validation)

(Same as v11 with §7.9.4 actual-set validation for `wrap_kind`
during the new-wraps verification step.)

### 7.11 Account recovery (lost all passkeys)

(Same as v11. The newly-enrolled passkey at recovery completion
gets a CT log entry with `authorized_by = { type: "recovery_flow",
... }` per §7.1.)

### 7.12 Destructive operations

#### 7.12.1 Authorization flow

(Same as v11. Challenges now include `schema_version` per §5.5;
high-risk mutations require `mutation_request_hash` in
operation_context per §5.5.)

#### 7.12.2 Re-encryption mechanics + Wake Lock + drop no-save mode (revised v12)

(Re-encryption matrix + rolling estimate + throttle detection
same as v11.)

**No-save mode dropped (v12):**

The v11 "no-save mode" was structurally broken on mobile
(screen-lock = Web Worker freeze without IndexedDB resume).
Removed.

Single-path UX:

> *"This operation will take approximately N minutes. We'll save
> your progress in this browser on this device only, encrypted
> nowhere — anyone with access to this browser profile may be
> able to read it until you click Discard or 15 minutes pass.*
>
> *Keeping your screen on:* we'll automatically request that
> your device keeps the screen awake during this operation. If
> your device or browser doesn't support that, please tap the
> screen periodically to prevent it from sleeping (sleep will
> pause the operation; it will resume when you wake the
> screen).*
>
> *[Continue] [Cancel]*"

**Wake Lock implementation:**

```javascript
let wakeLock = null;
try {
  wakeLock = await navigator.wakeLock.request('screen');
} catch (e) {
  // Wake Lock unavailable; show fallback warning
}
// ... long operation ...
if (wakeLock) await wakeLock.release();
```

If Wake Lock unavailable, show warning before starting:

> *"Your browser doesn't support keeping the screen on
> automatically. Please ensure your screen stays awake (tap
> periodically) for the next ~N minutes. If your screen sleeps,
> the operation will pause and resume from where it left off
> when you wake it."*

**IndexedDB save remains the single resumability mechanism.**
TTL 15 min; always-visible Discard button per v11.

(Other §7.12 sub-sections same as v11.)

### 7.13 Per-passkey rotation

(Same as v11. Note: rotation changes `prf_salt` but not the
WebAuthn credential or its public key. The CT log entry remains
valid. No new log entry created on rotation.)

### 7.14 Heartbeat

(Same as v11.)

### 7.15 Delivery token state machine

(Same as v11.)

### 7.16 Migrating existing legacy-encrypted secrets

(Out of scope.)

## 8. Online rate limiting

(Same as v11 + the v12 concurrent cap on bundle_resolutions.)

## 9. Honest framing of online rate limiting and link compromise

(Same as v11.)

## 10. Honest entropy framing

(Same as v11.)

## 11. Answer normalization

(Same as v11.)

## 12. Question authoring guidelines

(Same as v11.)

## 13. Static delivery bundle and bootstrap

### 13.1–13.7

(Same as v11.)

### 13.8 Subdomain trust boundary

(Same as v11.)

### 13.9 Public-key transparency log (revised v12 — authorized_by chain)

#### 13.9.1 Architecture

(Same as v11.)

**Log entry payload (revised v12):**

```json
{
  "log_entry_version": "v12",
  "log_pseudonym_id": "<base64url, 32 random bytes from users.log_pseudonym_id>",
  "credential_id_hash": "<SHA256(credential_id)>",
  "public_key": "<base64url DER>",
  "authorized_by": {
    "type": "genesis" | "previous_key" | "recovery_flow",
    // type-specific fields per §7.1
  },
  "registered_at": "<ISO 8601>"
}
```

#### 13.9.2 Pinned log checkpoint model (NEW v12)

Bundle releases bake in:
- The CT log's **public key** (pinned at release time).
- A **trusted checkpoint**: signed Merkle tree head + tree size
  at release time, signed by the log's public key.
- The server's **pinned ed25519 genesis key** (for verifying
  `authorized_by.type = "genesis"` server signatures).
- The server's **pinned ed25519 recovery key** (for verifying
  `authorized_by.type = "recovery_flow"` server signatures).

At delivery time, bundle:

1. Fetches **current signed tree head** from the CT log.
2. **Verifies** signature on current tree head against pinned log
   public key.
3. Fetches **consistency proof** from the baked-in checkpoint to
   the current tree head.
4. **Verifies** consistency proof (no rollback; current tree
   contains baked-in tree as a prefix).
5. Fetches the specific log entry being verified along with its
   **inclusion proof** anchored to the current tree head.
6. **Verifies** inclusion proof.
7. Proceeds to lineage verification (§13.9.3).

Any signature/proof failure → fail closed.

This follows standard CT/Trillian (RFC 6962) patterns.

#### 13.9.3 Verification flow at delivery (revised v12 — full lineage)

(Per §7.9.3 — bundle performs the full chain verification.)

#### 13.9.4 Privacy: random per-owner pseudonym (revised v12)

`users.log_pseudonym_id` is generated as 32 random bytes at user
registration (see §6). Used in all CT log entries for this owner.

**Properties:**

- Cryptographically isolated from `owner_id`. No deterministic
  relationship.
- Server stores the mapping in `users.log_pseudonym_id`.
- DB compromise: attacker gets the mapping for current/future
  entries (no worse than DB compromise already gives them).
- Stolen secret without DB: cannot derive pseudonym from owner_id
  (no algorithm to invert).
- Past entries' privacy: protected by lack of mapping function;
  attacker who steals server secret AFTER the fact cannot
  retroactively map historic log entries.

This closes v11.2 #2 (HMAC deanonymization).

#### 13.9.5 Operational concerns

(Same as v11.)

#### 13.9.6 What this defends against (revised v12)

- App-server RCE that swaps `passkeys.public_key` (closed by v11
  CT log basics).
- **App-server RCE that submits attacker's own key to the log**
  (closed by v12 `authorized_by` chain — attacker can't forge
  prior key signature, can't fake genesis when one exists, can't
  bypass recovery flow's delay/notifications).

#### 13.9.7 What this does NOT defend against

(Same as v11.)

#### 13.9.8 Failure mode (revised v12 — fail closed always)

If the CT log is unreachable at delivery time:

- Bundle waits/retries up to 60 seconds.
- If still unreachable: bundle displays user-facing error:
  *"We can't currently verify the integrity of this message. The
  sender's account may be temporarily inaccessible. Please try
  again in a few minutes. If this persists, contact us."*
- **No proceeding with cached or stale proofs for delivery
  flows.** Any cached proof must still cryptographically verify
  against a fresh pinned tree head.
- For owner recovery (which is also via the static origin): same
  fail-closed behavior.

Drops the v11.8 warning-and-proceed mode that allowed the v11.2
#3 24-h replay attack.

### 13.10 Browser AEAD failure handling

(Same as v11.)

## 14. Why not PAKE / OPAQUE

(Same as v11.)

## 15. What the server stores in plaintext

(Same as v11, with the v12 changes:)

- `users.log_pseudonym_id` (random per-owner).
- `passkeys.signing_key_authorized_by_*` columns.
- (Removed: `delivery_tokens.resolution_renewal_count`.)

## 16. Open questions

(Same as v11.)

### Acknowledged future priorities (post-v12)

(Same as v11.)

## 17. Implementation order

(Same as v11 with these v12 additions:)

3. Schema migrations: add `users.log_pseudonym_id`,
   `passkeys.signing_key_authorized_by_*`; drop
   `delivery_tokens.resolution_renewal_count`.
6. CT log integration: implement `authorized_by` chain
   construction at server; implement bundle-side recursive
   lineage verification with cycle/depth detection.
8. Static delivery bundle: implement pinned log key + baked
   checkpoint + consistency proof verification per §13.9.2;
   implement Wake Lock API (§7.12.2).
12. Destructive operations: enforce required
    `mutation_request_hash` for high-risk mutations per §5.5.
17. Validate PRF UX copy + Wake Lock fallback messaging.
19. **NEW v12 implementation step:** schema versioning
    workflow — define how new `schema_version` values are
    coordinated between server and client releases. Version
    rollouts must be additive (new version supported alongside
    old) for at least one full release cycle to allow client
    cache propagation.

## Appendix: notes for challengers

If you are reviewing this document adversarially, please consider:

- **`authorized_by` recursive verification (§7.9.3):** what's
  the depth limit? What if the chain is artificially long? Is
  the bundle's CT-log-fetch budget sufficient for a long chain?
  Recommendation: cap at 50 enrollments per owner; reject longer
  chains as anomalous.
- **Genesis claim verification (§7.1):** the bundle searches the
  log for "any earlier entry with the same pseudonym". This is a
  potentially expensive log query. Does the chosen log
  implementation (Trillian / Rekor) support efficient
  pseudonym-keyed queries? If not, server may need to provide
  an indexed mirror; what's its trust posture?
- **Server-pinned genesis/recovery keys (§13.9.2):** how are
  these keys managed? Loss = inability to register new owners
  or process recoveries. Theft = attacker can forge genesis or
  recovery entries. Recommend hardware-backed (HSM or YubiKey).
- **Concurrent renewal cap (§7.9.2):** is "max 2 active" the
  right number? Could an attacker observe the LRU eviction
  pattern to time their tampering? (Probably not — eviction is
  a server-side detail; attacker only sees their own request
  succeed or fail.)
- **Schema version evolution (§5.5):** how long does the server
  keep supporting old schema_versions? Stale browsers may keep
  cached old code for weeks. Suggest minimum 90-day overlap.
- **Wake Lock API support (§7.12.2):** Safari iOS support
  status as of 2026? Fallback messaging may be the primary
  experience for iPhone users.
- **`log_pseudonym_id` random generation (§13.9.4):** what
  happens if RNG is broken at user registration time and
  pseudonyms collide? Add server-side check on insert (UNIQUE
  constraint) to detect.
- **CT log fail-closed strictness (§13.9.8):** what if a
  legitimate sender's CT log entry was published 5 minutes
  before the log temporarily went down for maintenance, and a
  recipient tries to open delivery 30 seconds later?
  Fail-closed wait-and-retry seems right but the user
  experience depends on log SLA.
- **Wake Lock drop no-save mode (§7.12.2):** is dropping no-save
  mode entirely right, or do truly paranoid users need it for
  some scenario? (Mobile users: definitely drop. Desktop power
  users: maybe useful but not for v12.)

If review reveals only spec-bug / implementation-trap / UX-polish
items, **v13 becomes the consensus**. The CT lineage architectural
gap was the last big structural item; v12 closes it.

We welcome counter-examples and concrete attack scenarios; please
file them as `secret-encryption-challenger-v12-X.md` in `docs/`.
