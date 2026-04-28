# Secret Encryption — Design (v13)

> **Status:** design proposal incorporating v12 challenger fixes,
> including the Verifiable Log-Backed Map (VLBM) switch and isolated
> recovery signer architecture. **Not yet claimed as consensus.**
> v14 is targeted as the consensus version IF v13 challengers find
> only spec/UX/ops issues.

## Changes from v12 (summary)

For challengers comparing against v12:

**Critical architectural:**

- **CT log replaced with Verifiable Log-Backed Map (VLBM)**
  (§13.9.1, §13.9.3). Closes v12.1 #2 + v12.2 #1 — standard CT
  logs (RFC 6962) cannot prove non-inclusion, so genesis claims
  were not verifiable. v13 uses Trillian Map mode (or
  equivalent Key Transparency architecture) which provides
  cryptographic proofs of non-inclusion via sparse Merkle trees
  keyed by `log_pseudonym_id`.
- **Recovery_flow signer isolated behind policy-enforcing
  service** (§13.9.5, §7.11). Closes v12.1 #1 — recovery_flow
  log entries can no longer be minted by app-server RCE. The
  recovery signer runs on independent infrastructure, has its
  own HSM-backed key, and verifies recovery evidence (48h
  delay, notification receipts) from append-only audit logs
  before signing.
- **`previous_key` authorization is full WebAuthn assertion**
  (§13.9.3). Closes v12.1 #3 — explicit checks for clientData,
  authenticatorData, RP ID hash, UV/UP flags, signature
  verification against the previous log entry's public key.
- **Revocation entries in the log** (§13.9.6, §7.4). Closes
  v12.1 #4 — when a passkey is tombstoned, server publishes a
  `key_revocation` entry. Bundle rejects manifests with
  `created_at > revocation.revoked_at`.
- **iOS Wake Lock unconditional fallback** (§7.12.2). Closes
  v12.2 #4 — iOS in-app browsers lie about wakeLock; v13
  detects iOS and shows the fallback warning regardless of
  wakeLock promise resolution.

**Critical spec/operational:**

- **Pseudonym correlation explicitly documented as accepted
  residual** (§4, §13.9.4). Closes v12.2 #2 honestly: random
  pseudonyms prevent direct identification, but
  pseudonym-keyed log queries enable OSINT correlation by
  targeted attackers. Privacy-preserving verifiable maps
  deferred to future work.
- **Schema versions distinguish additive vs security_fix bumps**
  (§5.5). Closes v12.2 #3 — security fixes have IMMEDIATE
  cutoff for old versions; only additive bumps get the 90-day
  overlap.
- **SELECT FOR UPDATE row locks for resolution operations**
  (§7.9.2). Closes v12.2 #5 race condition.
- **`mutation_request_hash` REQUIRED for ALL modify_circle
  mutations** (§5.5). Closes v12.1 #5.
- **Schema overlap policy normative in §5.5** (was appendix in
  v12). Closes v12.1 #6.
- **`UNIQUE` constraint on `log_pseudonym_id`** (§6). Closes
  v12.1 #7.
- **Lineage depth cap (50) + cycle detection +
  server-provided chain bundle** (§13.9.3). Closes v12.1 #8.

## 1. Goals

(Same as v12.)

## 2. Non-goals

(Same as v12.)

## 3. Terminology

(Same as v12, plus:)

- **Verifiable Log-Backed Map (VLBM):** a sparse Merkle tree
  keyed by `log_pseudonym_id` that can prove BOTH inclusion AND
  non-inclusion. Replaces v12's RFC 6962 CT log architecture.
  Implementations: Trillian in Map mode, Google Key
  Transparency, or equivalent (§13.9.1).
- **Key revocation entry:** a log entry of type
  `key_revocation` recording that a manifest-signing key was
  tombstoned at a specific time. Bundle rejects manifests
  signed after this time (§13.9.6).
- **Recovery signer:** an isolated service holding the
  recovery-attestation signing key, independent of the main app
  server, that verifies recovery evidence from append-only
  storage before signing recovery_flow entries (§13.9.5).
- **Schema version kind:** every `schema_version` is tagged
  `additive` (90-day overlap) or `security_fix` (immediate
  cutoff for old versions) (§5.5).
- **Chain bundle:** a server-provided pre-fetched bundle of the
  full key lineage from a manifest's signing key back to genesis,
  letting the recipient bundle verify the chain in one round
  trip rather than many (§13.9.3).

## 4. Threat model

(Same as v12, with two row updates:)

| Adversary | Capability | Defense / residual risk (v13 update) |
|---|---|---|
| **Malicious server JS** (RCE on app server) | Ships arbitrary code via app origin | Owner sessions exposed (residual). Recipient delivery: closed against unlogged AND logged-without-authorization key swaps. v13 adds: cannot mint `recovery_flow` entries (recovery signer is isolated and verifies independent evidence). Cannot bypass revocation (bundle checks revocation entries). |
| **Pseudonym correlation observer** | Reads public log; correlates pseudonym activity with external knowledge | Can identify owners via timing correlation (e.g., known recovery event date → recovery_flow log entry). Mitigation: none in v13. Privacy-preserving verifiable maps deferred to future work. |

(Other rows same as v12.)

### Accepted residual risks (revised v13)

(Same as v12, plus:)

7. **Pseudonym correlation residual** (NEW v13): pseudonyms in
   the public log are random and not directly tied to identity,
   but pseudonym-keyed lookups enable a targeted attacker with
   external knowledge to correlate log activity to a specific
   person. Privacy-preserving verifiable maps (research-grade)
   could close this; deferred.

## 5. Cryptographic primitives

(Same as v12.)

### 5.1–5.4

(Same as v12 with version `v13`.)

### 5.5 Purpose-bound + context-bound WebAuthn challenges (revised v13 — schema kinds, mutation_request_hash REQUIRED for ALL)

#### Schema versioning kinds (NEW v13)

Every `schema_version` belongs to one of two kinds:

- **`additive`** — new version adds optional fields; old fields
  unchanged. Old version remains accepted for **90 days**
  (normative — moved from v12 appendix to spec).
- **`security_fix`** — new version closes a security gap. Old
  version is **rejected immediately** on rollout. Clients on old
  versions get HTTP 426 with mandatory refresh.

The schema version registry on the server records:

```
{
  structure_type: "new_circle_request" | "modify_circle:lower_threshold" | ...,
  version: "v13.1",
  kind: "additive" | "security_fix",
  released_at: "...",
  accepted_until: "..."  // null means "currently accepted"
}
```

When a `security_fix` version is deployed:
- All older versions of the same `structure_type` get
  `accepted_until = now`.
- Server immediately rejects them.

When an `additive` version is deployed:
- Older versions remain accepted for 90 days.
- After 90 days, they're rejected with HTTP 426.

Per-`structure_type` versioning: a security fix to (say)
`modify_circle:lower_threshold` doesn't affect
`modify_circle:add_question`'s overlap window.

This closes v12.2 #3 downgrade attacks.

#### `mutation_request_hash` REQUIRED for ALL mutations (revised v13)

Every `modify_circle` operation_context now requires
`mutation_request_hash`, regardless of risk tier. The risk-tiered
table from v12 is removed.

```
mutation_request_hash = SHA256(
  JCS_canonicalize({
    "schema_version": "v13.1",
    "circle_id": "...",
    "mutation_type": "...",
    ...all mutation-specific fields including any new ones added in future...
  })
)
```

Server validates: request body canonicalizes to that hash.
Mismatch = reject. Future fields cannot drift outside binding.

#### Operation type → required `operation_context` fields

(Same table as v12 with `mutation_request_hash` required across
the board.)

## 6. Data model

(Same as v12 with these revisions:)

### `users` (revised v13 — UNIQUE on log_pseudonym_id)

```sql
log_pseudonym_id BLOB(32) NOT NULL UNIQUE
```

Generated as 32 random bytes at user registration. Server
retries on collision (extremely unlikely with 256 bits of
entropy but defensive). UNIQUE constraint at DB level enforces.

### `passkeys` (revised v13 — revocation tracking)

Add columns:
- `revoked_log_entry_id` TEXT NULL — when this passkey is
  tombstoned (§7.4), server publishes a key_revocation log entry
  and stores its ID here.
- `revoked_at_logged` INTEGER NULL — timestamp from the
  revocation log entry (used by bundle to compare against
  manifest.created_at).

(Other tables same as v12.)

### `delivery_tokens` (unchanged from v12)

Still uses concurrent renewal cap (§7.9.2 v13 with row locks).

### `bundle_resolutions` (unchanged from v12)

### `recovery_signer_audit_log` (NEW v13)

| Column | Type | Notes |
|---|---|---|
| `id` | TEXT (uuid) | PK |
| `recovery_request_id` | TEXT | FK → account_recovery_requests |
| `event_type` | TEXT | `initiated` / `notification_sent_primary` / `notification_sent_secondary` / `cancelled` / `signer_attestation_issued` |
| `event_at` | INTEGER | unix ms |
| `evidence_blob` | BLOB | event-specific (e.g., DKIM-signed delivery confirmation hash, server signature on cancellation, etc.) |
| `previous_id` | TEXT NULL | hash chain — each event references previous, append-only |
| `chain_hash` | BLOB | `SHA256(previous_id_hash || serialized event)` |

This table is append-only (enforced by triggers); it's the
evidence store the recovery signer (§13.9.5) reads to verify
recovery legitimacy before issuing a recovery_flow attestation.

## 7. Flows

### 7.1 Registration with mandatory passkey

(Same as v12, with the v13 changes that the genesis log entry
goes into the VLBM instead of the RFC 6962 log. The genesis
entry is the FIRST entry for a `log_pseudonym_id` in the map;
verifiable via VLBM's non-inclusion proofs.)

### 7.2 QR pairing

(Same as v12.)

### 7.3 Adding wraps for a passkey

(Same as v12.)

### 7.4 Tombstoning a passkey (revised v13 — publishes revocation entry)

When a passkey is tombstoned (per existing §7.4 flow):

(All v12 steps remain, plus:)

5. Server publishes a `key_revocation` entry to the VLBM:

```json
{
  "log_entry_version": "v13",
  "type": "key_revocation",
  "log_pseudonym_id": "...",
  "revoked_credential_id_hash": "...",
  "revoked_at": "<ISO 8601>",
  "authorized_by": {
    "type": "previous_key" | "recovery_flow",
    ...
  }
}
```

The revocation must itself be authorized by a current
non-revoked key (or via recovery flow). This prevents an attacker
from spuriously revoking a victim's keys.

6. Server stores the resulting log entry ID and `revoked_at`
   timestamp on the `passkeys` row (`revoked_log_entry_id`,
   `revoked_at_logged`).

### 7.5 Creating a secret

(Same as v12.)

### 7.6 Creating a new circle

(Same as v12.)

### 7.7 Adding a secret to an existing circle

(Same as v12.)

### 7.8 Adding a recipient to a new circle that re-uses some questions

(Same as v12.)

### 7.9 Delivery to a recipient (revised v13 — VLBM verification + revocation check + chain bundle + row locks)

#### 7.9.1 Token resolution and bundle redirect

(Same as v12.)

#### 7.9.2 Begin (revised v13 — row locks for atomic LRU)

When the bundle issues `POST /v1/begin/<token>`, the resolution
counting/eviction must be atomic. Use SELECT ... FOR UPDATE on
the `delivery_tokens` row to serialize concurrent requests:

```sql
BEGIN;
  -- Acquire row lock on the delivery token (serializes all
  -- concurrent renewals for this specific token)
  SELECT * FROM delivery_tokens WHERE token_hash = X FOR UPDATE;

  -- Now safely query active resolutions
  SELECT COUNT(*) AS active FROM bundle_resolutions
    WHERE token_hash = X
      AND consumed_at IS NULL
      AND expires_at > NOW();

  -- If >=2 active: delete the oldest (LRU)
  IF active >= 2 THEN
    DELETE FROM bundle_resolutions WHERE id = (
      SELECT id FROM bundle_resolutions
        WHERE token_hash = X AND consumed_at IS NULL
        ORDER BY created_at ASC LIMIT 1
    );
  END IF;

  -- Insert the new resolution
  INSERT INTO bundle_resolutions (...) VALUES (...);
COMMIT;
```

The `SELECT ... FOR UPDATE` on `delivery_tokens` serializes all
operations on that token. Concurrent requests block until
predecessor commits. Cap of 2 active resolutions is enforced
atomically.

This closes v12.2 #5 race condition.

#### 7.9.3 Manifest verification (revised v13 — VLBM + revocation + chain bundle)

After standard manifest signature verification, bundle additionally
verifies:

1. **Fetch claimed signing key** from app server.
2. **Fetch chain bundle** from app server: a pre-computed
   bundle containing every log entry in the lineage from the
   signing key back to genesis, plus all VLBM proofs needed
   for verification. Server-provided for latency; bundle
   verifies all proofs independently.
3. **Verify VLBM checkpoint**:
   - Bundle has baked-in trusted checkpoint (signed map root +
     tree size + signature).
   - Bundle fetches current signed map head from VLBM.
   - Verify signature on current map head against pinned VLBM
     public key.
   - Verify consistency proof from baked-in checkpoint to
     current head.
4. **Verify VLBM lookup for the signing key's pseudonym**:
   - Bundle queries `map[log_pseudonym_id]` → expects current
     state including the lineage head (most recent enrollment)
     and any revocation entries.
   - Verify Merkle inclusion proof of map[pseudonym] against
     current map head.
5. **Verify lineage chain** (using chain bundle):
   - Walk backward through `authorized_by.previous_key`
     references; for each step, verify:
     - Inclusion proof of prior entry in VLBM
     - Public key match
     - Full WebAuthn assertion verification of
       `authorization_signature` (clientData, authData, RP ID
       hash, UV/UP flags, signature against prior entry's
       public key — see §13.9.3 below)
     - `credential_id_hash` matches prior entry
   - **Cycle detection**: maintain a set of seen
     `credential_id_hash`es; if any repeats, fail closed.
   - **Depth cap**: maximum 50 entries in chain. If exceeded,
     fail closed.
   - Recurse until reaching a `genesis` entry.
6. **Verify genesis claim** via VLBM:
   - Bundle requests a non-inclusion proof for any earlier entry
     with the same `log_pseudonym_id` than the genesis.
   - VLBM provides cryptographic proof that no earlier map
     entry exists for that pseudonym.
   - **This is the core capability VLBM provides over RFC 6962
     CT** (closes v12.1 #2 / v12.2 #1).
7. **Verify recovery_flow entries**:
   - For any `authorized_by.type = "recovery_flow"` in the
     chain, verify the recovery signer's signature using the
     pinned recovery signing public key (baked into bundle
     release).
   - Verify the referenced `recovery_request_id` is logged in
     the recovery_signer_audit_log (chain bundle includes the
     audit log entries; bundle verifies append-only chain
     integrity).
8. **Verify NO REVOCATION** of the signing key:
   - Bundle queries VLBM for any `key_revocation` entry
     referencing the signing key's `credential_id_hash`.
   - If revocation exists AND
     `manifest.created_at > revocation.revoked_at`:
     **fail closed** ("This message was signed with a key that
     was revoked at the time of signing.").
9. **Verify** `log_entry.public_key == claimed key` and
   `registered_at < manifest.created_at` (per v12).
10. **Fail closed on any failure.** No degraded mode (per
    §13.9.8).

#### 7.9.4 Validation against actual question_index set

(Same as v12.)

(Other §7.9 sub-sections same as v12.)

### 7.10 Owner recovery via answers

(Same as v12.)

### 7.11 Account recovery (lost all passkeys) (revised v13 — recovery signer interaction)

(Same as v12 §7.11 with the v13 addition: the new passkey's CT
log entry is signed by the recovery signer, which independently
verifies the audit chain before issuing the attestation.)

Detailed flow:

1. Owner initiates recovery as before (§7.11 v12 steps 1-5).
2. Server records EVERY recovery event in
   `recovery_signer_audit_log`:
   - `initiated` with the request details
   - `notification_sent_primary` with DKIM-signed delivery
     confirmation hash from the email provider
   - `notification_sent_secondary` (if applicable)
   - `cancelled` (if applicable)
3. After 48h, owner clicks confirm link. Server enrolls the new
   passkey as before.
4. **Server requests a recovery_flow attestation from the
   recovery signer** (the isolated service):
   - Server sends `recovery_request_id` to recovery signer
   - Recovery signer queries `recovery_signer_audit_log`
     directly (independent connection to append-only storage)
   - Verifies audit chain integrity (each entry's `chain_hash`
     matches `SHA256(previous_id_hash || serialized event)`)
   - Verifies all required events present:
     - `initiated` exists and is at least 48h old
     - At least one notification sent (preferably both)
     - No `cancelled` event
   - If all verified: signs the recovery_flow attestation with
     its HSM-backed key; returns to server
   - If anything fails: refuses to sign; alerts ops

5. Server submits the new passkey's log entry (with
   recovery_flow attestation) to the VLBM.

If the app server is RCE-compromised:
- Attacker can write fake events to `recovery_signer_audit_log`,
  but the recovery signer verifies the **append-only chain
  integrity** AND requires DKIM-signed evidence (which the
  attacker can't forge without compromising the email provider).
- Attacker can't directly call the recovery signer without
  compromising it separately.
- Owner sees notifications and can cancel within 48h.

### 7.12 Destructive operations

#### 7.12.1 Authorization flow

(Same as v12, with `mutation_request_hash` REQUIRED for all
mutation_types per §5.5.)

#### 7.12.2 Re-encryption mechanics + iOS Wake Lock fallback (revised v13)

(Same as v12, with the v13 fix:)

**iOS Wake Lock detection (NEW v13):**

```javascript
function shouldShowWakeLockFallback() {
  const ua = navigator.userAgent;
  // iOS detection (covers iPhone, iPad, iPod, modern iPad masquerading as Mac)
  const isIOS = /iPad|iPhone|iPod/.test(ua) ||
                (navigator.platform === 'MacIntel' && navigator.maxTouchPoints > 1);
  if (isIOS) return true;  // ALWAYS show fallback on iOS
  if (!navigator.wakeLock) return true;  // API absent
  return false;
}
```

If `shouldShowWakeLockFallback()` returns true: ALWAYS show the
"keep screen awake" fallback warning AND attempt
`navigator.wakeLock.request('screen')` as best-effort. **Do not
trust the wakeLock promise resolving on iOS** — iOS in-app
browsers (Mail, Gmail) often resolve the promise but still let
the screen sleep.

UI:

> *"Keep your screen on for the next ~N minutes. If your screen
> sleeps, the operation will pause and resume from where it left
> off when you wake the device. If you're using iOS, please tap
> the screen periodically — even with our automatic request, iOS
> may still let the screen sleep in some situations."*

(Other §7.12 sub-sections same as v12.)

### 7.13–7.15

(Same as v12.)

### 7.16

(Out of scope.)

## 8. Online rate limiting

(Same as v12.)

## 9. Honest framing of online rate limiting and link compromise

(Same as v12.)

## 10. Honest entropy framing

(Same as v12.)

## 11. Answer normalization

(Same as v12.)

## 12. Question authoring guidelines

(Same as v12.)

## 13. Static delivery bundle and bootstrap

### 13.1–13.7

(Same as v12.)

### 13.8 Subdomain trust boundary

(Same as v12.)

### 13.9 Verifiable Log-Backed Map (VLBM) public-key transparency (revised v13 — replaces v12's RFC 6962 log)

#### 13.9.1 Architecture

The transparency mechanism is a **Verifiable Log-Backed Map
(VLBM)** keyed by `log_pseudonym_id`. Properties:

- Sparse Merkle tree provides proofs of BOTH inclusion AND
  non-inclusion.
- Map entries are themselves logged in an append-only log
  (the VLBM's underlying write log), so any change to the map
  is publicly auditable.
- Map state at any version can be cryptographically verified
  against a signed map head.

**Recommended implementations:**

- **Trillian Map mode** (Google) — open-source, deployable.
- **Google Key Transparency** — built atop Trillian, designed
  for exactly this use case (user identifier → key history).
- Custom implementation following the Sigstore Rekor v2
  patterns (in development).

#### 13.9.2 Pinned checkpoints

Bundle releases bake in:
- VLBM public key (pinned).
- Trusted map checkpoint (signed map head + tree size at
  release time).
- Pinned ed25519 keys for `genesis` server signatures.
- Pinned ed25519 key for `recovery_flow` signatures (from the
  ISOLATED recovery signer — see §13.9.5).

At delivery time, bundle verifies:
1. Current map head signature against pinned VLBM key.
2. Consistency proof from baked-in checkpoint to current head.
3. Inclusion (or non-inclusion) proofs as needed for chain
   verification.

#### 13.9.3 Verification flow at delivery (revised v13 — full lineage with WebAuthn binding)

(Per §7.9.3.)

`previous_key` authorization checks (load-bearing):
- Parse `clientDataJSON`. Verify:
  - `type == "webauthn.get"`
  - `challenge == base64url(SHA256(authorization_payload))`
  - `origin == app_origin`
- Parse `authenticatorData`. Verify:
  - First 32 bytes (`rpIdHash`) `== SHA256(rp_id)`
  - Flags byte: UP=1, UV=1
- Compute `signedData = authenticatorData || SHA256(clientDataJSON)`
- Verify signature over `signedData` against the **previous log
  entry's public key**
- Verify the assertion's `credentialId` matches the previous log
  entry's `credential_id_hash`

This is the standard WebAuthn assertion verification (§5.3) but
applied to the lineage chain. Each link is a real WebAuthn
ceremony, not just a public-key signature.

Closes v12.1 #3.

#### 13.9.4 Privacy: random per-owner pseudonym (revised v13 — accepted residual)

(Same as v12 with the v13 honest framing:)

`users.log_pseudonym_id` is random and not directly tied to
identity. However, **anyone in the world can query the public
VLBM by pseudonym** to read its full history. This is required
for verifiable lineage but creates a correlation residual:

> A targeted attacker with external knowledge of the owner can
> correlate pseudonym activity to a specific person. For
> example: knowing that someone was hospitalized on a specific
> date (and thus likely triggered account recovery), an attacker
> can scan recent recovery_flow log entries and identify the
> small set of pseudonyms with that activity, narrowing the
> identity.

**Mitigation in v13: none.** Privacy-preserving verifiable maps
(research-grade — e.g., Coniks, SEEMless) could close this. They
are not yet production-ready and are deferred.

This is now an explicit accepted residual in §4.

#### 13.9.5 Isolated recovery signer (NEW v13)

The recovery_flow signing key is held by an **isolated recovery
signer service**, NOT the main app server. Properties:

- Runs on **separate infrastructure** (different host, different
  ops team, different network segment).
- Uses an HSM-backed (or TPM-backed) signing key for
  recovery_flow attestations.
- Reads from `recovery_signer_audit_log` via a connection
  independent of the app server (e.g., direct DB read replica
  with own credentials, or dedicated API endpoint with append-
  only enforcement).
- Refuses to sign unless:
  - Audit log chain integrity verified (each `chain_hash`
    matches expected derivation)
  - `initiated` event exists and is ≥ 48h old
  - At least one notification event with cryptographically-
    verifiable evidence (DKIM-signed delivery confirmation, or
    cryptographic receipt from email provider)
  - No `cancelled` event in the chain
- Logs every sign request (success or failure) to a separate
  ops audit log.

If the app server is RCE-compromised:
- Attacker can submit fake events to
  `recovery_signer_audit_log`, but cannot forge DKIM signatures
  without compromising the email provider's signing key.
- Attacker can't call the recovery signer with arbitrary
  parameters without compromising the signer's API
  authentication.
- 48h delay still applies.
- Owner sees notifications and can cancel.

If the recovery signer's key is stolen:
- Attacker can mint recovery_flow attestations.
- Mitigation: HSM-backed key (theft requires physical or strong
  network access to the HSM).
- Detection: ops audit log shows unexpected sign requests.

Closes v12.1 #1.

#### 13.9.6 Revocation/tombstone semantics (NEW v13)

When a passkey is tombstoned (§7.4), server publishes a
`key_revocation` entry to the VLBM:

```json
{
  "log_entry_version": "v13",
  "type": "key_revocation",
  "log_pseudonym_id": "...",
  "revoked_credential_id_hash": "...",
  "revoked_at": "<ISO 8601>",
  "authorized_by": {
    "type": "previous_key" | "recovery_flow",
    ...
  }
}
```

The revocation entry MUST be authorized by a current
non-revoked key (or via recovery_flow). Prevents spurious
revocation by an attacker.

Bundle verification (added to §7.9.3 step 8):
- For each manifest signed by key K: query VLBM for any
  `key_revocation` entry with `revoked_credential_id_hash ==
  K.credential_id_hash`.
- If revocation exists AND `manifest.created_at >
  revocation.revoked_at`: fail closed.

Closes v12.1 #4.

#### 13.9.7 What this defends against

(Same as v12 plus:)

- App-server RCE that mints `recovery_flow` log entries:
  closed by isolated recovery signer.
- Manifest signed after a key was tombstoned: closed by
  revocation entries.
- Genesis claim fraud: closed by VLBM non-inclusion proofs.

#### 13.9.8 Failure mode (same as v12 — fail closed always)

(Same as v12 — no degraded warning-and-proceed.)

### 13.10 Browser AEAD failure handling

(Same as v12.)

## 14. Why not PAKE / OPAQUE

(Same as v12.)

## 15. What the server stores in plaintext

(Same as v12, plus:)

- `users.log_pseudonym_id` (now `UNIQUE NOT NULL`)
- `passkeys.revoked_log_entry_id`, `passkeys.revoked_at_logged`
- `recovery_signer_audit_log` (append-only chain)

## 16. Open questions

(Same as v12.)

### Acknowledged future priorities (post-v13)

- **Privacy-preserving verifiable maps** (closes v13's
  pseudonym correlation residual): research-grade, deferred
  until mature implementations available.
- (Other items same as v12.)

## 17. Implementation order

(Same as v12 with these v13 additions:)

3. Schema migrations: add `users.log_pseudonym_id UNIQUE`;
   add `passkeys.revoked_log_entry_id`, `revoked_at_logged`;
   add `recovery_signer_audit_log` table with append-only
   triggers.
6. **Choose VLBM implementation**: Trillian Map mode self-hosted
   vs Google Key Transparency vs custom. Decision criteria:
   ops capacity, performance requirements, audit requirements.
7. **Recovery signer service**: deploy on separate
   infrastructure with HSM-backed key. Define API for sign
   requests; integrate with append-only audit log.
8. CT log integration → VLBM integration: server-side enrollment
   uses VLBM put/get APIs; bundle-side uses VLBM proof
   verification.
9. **Revocation flow**: §7.4 publishes revocation log entries;
   bundle verification queries for revocations.
10. Static delivery bundle: VLBM proofs (consistency, inclusion,
    non-inclusion); chain bundle pre-fetching; full WebAuthn
    assertion verification for `previous_key` authorization;
    iOS Wake Lock detection.
11. Schema versioning policy: track `kind` per version;
    immediate cutoff for `security_fix` bumps.
12. Destructive operations: enforce `mutation_request_hash`
    REQUIRED for ALL mutations.
13. Resolution operations: `SELECT ... FOR UPDATE` row locks
    per §7.9.2.

## Appendix: notes for challengers

If you are reviewing this document adversarially, please consider:

- **VLBM choice (§13.9.1):** Trillian Map mode vs Key
  Transparency vs custom — operational tradeoffs?
  Maintenance? Audit requirements?
- **Recovery signer compromise (§13.9.5):** what's the realistic
  threat model for the recovery signer's HSM key? Theft
  scenarios? Insider risk?
- **Append-only audit log (§13.9.5):** how is "append-only"
  enforced operationally? Database triggers? Separate write
  service? Insider with DB access can still tamper.
- **Notification evidence (§13.9.5):** DKIM-signed delivery
  confirmations require email provider cooperation. If the
  email provider is compromised, this breaks. Backup
  notification channels (SMS, push)?
- **VLBM query rate (§7.9.3):** delivery requires multiple VLBM
  queries (chain walk, revocation check, non-inclusion). What's
  the latency budget? Caching policy?
- **Chain bundle trust (§13.9.3):** server-provided chain
  bundle is for latency, but bundle independently verifies. Are
  there optimization shortcuts that might inadvertently trust
  the server-provided bundle?
- **Schema kind classification (§5.5):** who decides if a bump
  is `additive` or `security_fix`? Process for security fixes
  that look like additive (e.g., adding a now-required field)?
- **iOS detection (§7.12.2):** the heuristic may have edge cases
  (Mac with touch screen, future iOS versions). Test plan?
- **`recovery_signer_audit_log` chain integrity:** if the chain
  is tampered with, the recovery signer detects via
  `chain_hash` mismatch. But it can't recover from tampering;
  it can only refuse to sign. Is "refuse forever" the right
  behavior? Or alert + manual investigation?
- **Pseudonym correlation residual (§13.9.4):** is the
  documented mitigation ("none in v13") acceptable for the
  product? Or does this need to be addressed before launch?

If review reveals only spec/UX/ops items, **v14 becomes the
consensus**. The architectural items in v13 (VLBM, recovery
signer, revocation, full WebAuthn binding for lineage) close
the load-bearing gaps from v12.

We welcome counter-examples and concrete attack scenarios; please
file them as `secret-encryption-challenger-v13-X.md` in `docs/`.
