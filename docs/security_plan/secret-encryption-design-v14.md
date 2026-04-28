# Secret Encryption — Design (v14)

> **Status:** design proposal incorporating v13 challenger fixes.
> **B1 (pseudonym binding) is acknowledged as the inherent
> architectural limit** of server-mediated cryptographic protection
> for this use case — no further iteration eliminates it without
> external trust infrastructure (recipient-held key data, name-to-key
> directory, etc.). v14 implements practical mitigations
> (pre-emptive introduction email + manifest `owner_email` visual
> verification) and adds the trusted-signing-time fix for
> revocation. **v15 is the freeze target if v14 challengers find
> only spec/UX/ops items.**

## Changes from v13 (summary)

For challengers comparing against v13:

**Architectural:**

- **Pseudonym binding acknowledged as inherent residual** (§4,
  §13.9.4, §7.1.1 NEW). Closes v13.2 #1 honestly: no purely
  cryptographic solution exists without external trust
  anchors. Practical mitigations: (a) pre-emptive
  introduction email at circle creation, (b) prominent
  display of `owner_email` for recipient visual
  verification, (c) explicit user education about the
  residual.
- **Trusted signing time via `manifest_signed` VLBM entries**
  (§7.6, §13.9.6). Closes v13.2 #2 — revocation comparison
  now uses VLBM-side append time, not attacker-controllable
  `manifest.created_at`. Manifests without a corresponding
  `manifest_signed` log entry are rejected.

**Implementation corrections:**

- **ESP webhook reality** (§13.9.5). v13 incorrectly assumed
  DKIM-signed delivery receipts; corrected to ESP webhook +
  HMAC verification by isolated recovery signer. Closes v13.1 #1.
- **iOS detection updated for `navigator.userAgentData`**
  (§7.12.2). Drops deprecated `navigator.platform`. Closes
  v13.1 #2.
- **Chain bundle fully self-contained; one VLBM call per
  delivery** (§7.9.3, §13.9.3). Closes v13.1 #3.

**Operational:**

- **Recovery signer uses DB-side append timestamps + VLBM
  timestamping** for the 48h delay check (§13.9.5). Closes
  v13.2 #3.
- **SQLite-compatible locking** (`BEGIN IMMEDIATE` or
  application-level mutex) replaces `SELECT FOR UPDATE`
  (§7.9.2). Closes v13.2 #4.
- **VLBM split-view monitoring** as explicit ops requirement
  (§13.9.9 NEW). Closes v13.2 #5.

## 1. Goals

(Same as v13.)

## 2. Non-goals

(Same as v13, with one addition:)

- **Cryptographic identification of "this specific owner"
  without external trust anchors.** v14 acknowledges this is
  beyond the reach of server-mediated crypto and provides
  practical visual mitigations only.

## 3. Terminology

(Same as v13, plus:)

- **`manifest_signed` log entry:** a VLBM entry of type
  `manifest_signed` recording the signing of a specific
  manifest by a specific credential. The VLBM's append
  timestamp is the trusted signing time used for revocation
  comparisons (§13.9.6).
- **Pre-emptive introduction email:** an opt-in (strongly
  recommended) email that the owner sends to each recipient at
  circle creation, while alive, containing the owner's expected
  signing-key fingerprint. Provides an out-of-band trust anchor
  the recipient can later compare at delivery time (§7.1.1).

## 4. Threat model

(Same as v13, with the row update for malicious server JS:)

| Adversary | Capability | Defense / residual risk (v14 update) |
|---|---|---|
| **Malicious server JS** (RCE on app server) | Ships arbitrary code via app origin; can substitute manifest, pseudonym, lineage | Forged manifest signed by attacker's own valid lineage will pass all VLBM proofs (closes B1 honestly: this is **the inherent limit of server-mediated crypto**). Mitigations: pre-emptive introduction email gives recipients an out-of-band fingerprint to compare; `owner_email` displayed prominently for visual verification; user education at circle creation. **Recipient must visually verify the sender identity** — the cryptography alone cannot prove "this key belongs to Alice", only "this is a valid signature by some account in the system". |

(Other rows same as v13.)

### Accepted residual risks (revised v14)

(Same as v13, plus:)

8. **Pseudonym binding residual (NEW v14, the inherent limit):**
   App-server RCE that substitutes its own valid pseudonym +
   lineage + manifest will pass all cryptographic verification
   in the recipient bundle. The bundle proves "valid signature
   by a logged key", not "valid signature by THIS owner's key".
   Practical mitigations:
   - Owner sends pre-emptive introduction email at circle
     creation containing key fingerprint
   - Manifest binds and bundle prominently displays `owner_email`
     for visual sender verification
   - User education about the residual at all relevant flows
   No purely cryptographic fix exists without external trust
   anchors (recipient-held key data, name-to-key DNS directory,
   browser extension that pins per-sender keys, etc.). All such
   anchors are out of scope for this design.

## 5. Cryptographic primitives

(Same as v13.)

### 5.1–5.4

(Same as v13 with version `v14`.)

### 5.5 Purpose-bound + context-bound WebAuthn challenges

(Same as v13.)

## 6. Data model

(Same as v13.)

## 7. Flows

### 7.1 Registration with mandatory passkey

(Same as v13.)

### 7.1.1 Pre-emptive introduction email at circle creation (NEW v14)

When the owner creates a circle (§7.6), the UI strongly recommends
sending a pre-emptive introduction email to each recipient
immediately, while the owner is alive.

**Owner-facing UI:**

> **Strongly recommended: send your recipient a heads-up now**
>
> When this message eventually delivers (after your inactivity
> trigger fires), your recipient will receive an email from
> `[Service Name]`. To help them recognize that future email is
> really from you, send them a heads-up email today.
>
> We've drafted this for you (you can edit before sending):
>
> > *"Hi [Recipient Name],*
> >
> > *I'm setting up a service that will email you a private
> > message from me if I ever become unable to reach you for
> > [N days]. The future email will come from
> > deliver.example.com and will reference my email address
> > [your.email@example.com] and the following verification
> > fingerprint:*
> >
> > *`AB12-CD34-EF56-7890-1234-5678` (truncated public-key hash)*
> >
> > *If you ever get an email from this service, please verify
> > the displayed sender email and fingerprint match what I'm
> > sending you now before entering any personal answers. If
> > anything looks off, contact someone close to me to verify
> > before proceeding.*
> >
> > *— [Your name]"*
>
> [Send via email] [Send via my own channel] [Skip (not
> recommended)]

If "Send via email": app server queues the email through the
standard ESP. The fingerprint is the truncated SHA-256 of the
owner's current manifest-signing public key.

If "Send via my own channel": UI displays the message text for
copy/paste. Owner can SMS, print, deliver in person.

If "Skip": persistent reminder banner: "X recipients haven't
received an introduction. Without it, they may not be able to
verify the future delivery is really from you." Owner can return
later.

**Why this is the practical mitigation for B1:**

The recipient now has an out-of-band fingerprint (in their email
archive or paper) that they can compare at delivery time. The
attacker who substitutes a forged manifest cannot also retroactively
modify this introduction email already sitting in the recipient's
inbox.

This is **TOFU (Trust On First Use) at sender's-living-time**, not
at delivery. It's the realistic ceiling without external trust
infrastructure.

### 7.2 QR pairing

(Same as v13.)

### 7.3 Adding wraps for a passkey

(Same as v13.)

### 7.4 Tombstoning a passkey

(Same as v13.)

### 7.5 Creating a secret

(Same as v13.)

### 7.6 Creating a new circle (revised v14 — manifest_signed log entry + intro email)

(Same as v13, with two v14 additions:)

After successful manifest signing (existing step 13 in v12/v13):

13a. **Server submits a `manifest_signed` entry to the VLBM:**

```json
{
  "log_entry_version": "v14",
  "type": "manifest_signed",
  "log_pseudonym_id": "...",
  "manifest_hash": "<SHA256(canonical manifest)>",
  "signing_credential_id_hash": "...",
  "circle_id": "..."
  // Note: no signed_at field — VLBM's append timestamp is authoritative
}
```

This entry establishes a **trusted signing time** (the VLBM
append timestamp). Closes v13.2 #2: a revoked key cannot
backdate forged manifests because the trusted timestamp comes
from the log, not the manifest.

13b. **UI prompts owner to send pre-emptive introduction email**
per §7.1.1 (recommended, not required).

(Other §7.6 steps same as v13.)

### 7.7 Adding a secret to an existing circle

(Same as v13.)

### 7.8 Adding a recipient to a new circle that re-uses some questions

(Same as v13.)

### 7.9 Delivery to a recipient (revised v14 — fingerprint display + trusted-time revocation + chain bundle clarity)

#### 7.9.1 Token resolution and bundle redirect

(Same as v13.)

#### 7.9.2 Begin (revised v14 — SQLite-compatible locking)

When the bundle issues `POST /v1/begin/<token>`:

The resolution counting/eviction must be atomic. Implementation
options for SQLite (the project's storage backend):

**Option A: SQLite `BEGIN IMMEDIATE` transaction** — acquires a
write lock immediately, serializing concurrent writes:

```sql
BEGIN IMMEDIATE;
  SELECT COUNT(*) AS active FROM bundle_resolutions
    WHERE token_hash = X
      AND consumed_at IS NULL
      AND expires_at > strftime('%s', 'now') * 1000;

  -- If >=2 active: delete the oldest (LRU)
  DELETE FROM bundle_resolutions WHERE id IN (
    SELECT id FROM bundle_resolutions
      WHERE token_hash = X AND consumed_at IS NULL
      ORDER BY created_at ASC
      LIMIT MAX(0, active - 1)
  );

  -- Insert the new resolution
  INSERT INTO bundle_resolutions (...) VALUES (...);
COMMIT;
```

**Option B: application-level per-token mutex:**

```go
mu := tokenMutexes.GetOrCreate(tokenHash)  // sync.Mutex map
mu.Lock()
defer mu.Unlock()
// ... same logic, no SQL transaction needed beyond normal write
```

Application-level mutex is preferred when the project has higher
concurrency requirements. `BEGIN IMMEDIATE` is preferred when
simplicity and DB-level guarantees matter.

Closes v13.2 #4 (`SELECT FOR UPDATE` is not SQLite syntax).

#### 7.9.3 Manifest verification (revised v14 — trusted signing time + chain bundle clarity + fingerprint display)

After standard manifest signature verification, bundle additionally:

1. **Fetch claimed signing key** from app server.

2. **Fetch self-contained chain bundle** from app server. The
   chain bundle MUST include (NEW v14 explicit):
   - The current signed VLBM map head (with VLBM operator's
     signature)
   - Every log entry in the lineage from signing key back to
     genesis, with their inclusion proofs against the current
     map head
   - Non-inclusion proof for the genesis claim (proves no
     earlier entry exists for the pseudonym)
   - Any revocation entries for any key in the chain, with
     inclusion proofs
   - **The `manifest_signed` log entry** for this specific
     manifest, with inclusion proof
   - VLBM-side append timestamp for the `manifest_signed` entry
     (the trusted signing time)

3. **Make ONE outbound request to the VLBM origin** to fetch
   the latest signed checkpoint independently. Verify the chain
   bundle's map head is consistent with the latest checkpoint
   (VLBM operator publishes signed tree heads; bundle verifies
   the chain bundle's claimed head matches what the VLBM
   currently presents).

4. All other tree math performed locally against the chain
   bundle. No further outbound requests.

5. **Verify VLBM proofs:**
   - Map head signature against pinned VLBM public key
   - Inclusion proof of `map[log_pseudonym_id]` (the lineage
     head pointer)
   - Lineage chain walk per §7.9.3 v13 with full WebAuthn
     verification at each step
   - Non-inclusion proof for genesis (cryptographic, not
     server-trust)

6. **Verify trusted signing time (revised v14):**
   - Fetch the `manifest_signed` log entry's
     **VLBM-append-timestamp**
   - This is the **trusted signing time** — it's set by the
     VLBM at the moment the manifest_signed entry was appended,
     not by the manifest itself
   - For each key in the lineage, check VLBM for any
     `key_revocation` entry referencing that key
   - **If revocation exists AND
     `manifest_signed.append_time > revocation.revoked_at`:
     fail closed.** ("This message was signed with a key that
     was revoked at the time of signing.")
   - Manifest's own `created_at` field is informational only;
     not used for revocation comparison

   Closes v13.2 #2 backdating attack: attacker with revoked key
   cannot forge a manifest with old `created_at` because the
   VLBM-side timestamp is the trusted source.

7. **B1 mitigation: display `owner_email` and key fingerprint
   prominently to recipient (NEW v14):**

   Bundle displays a banner at the top of the delivery page:

   > *Message from: **alice@example.com***
   >
   > *Sender's verification fingerprint:* `AB12-CD34-EF56-7890`
   >
   > *Did the sender ever email you with this fingerprint
   > before? If yes, verify it matches.*
   >
   > *If no fingerprint match, or if the sender's email looks
   > unfamiliar, do not enter answers below. Verify with
   > someone who knew them through another channel first.*

   The fingerprint is the truncated SHA-256 of the verified
   signing key (the same fingerprint sent in the §7.1.1
   pre-emptive intro email).

   The bundle does NOT enforce fingerprint match — it cannot,
   because the recipient may not have a saved intro email.
   But it DISPLAYS the fingerprint, making mismatch visible to
   recipients who DO have the intro email.

8. Other verifications (per v13): `circle_id` matches,
   `recipients_hash` matches canary AAD, `envelope_hash` per
   share matches, etc.

9. **Fail closed on any failure.** No degraded mode.

#### 7.9.4 Validation against actual question_index set

(Same as v13.)

(Other §7.9 sub-sections same as v13.)

### 7.10 Owner recovery via answers

(Same as v13.)

### 7.11 Account recovery (lost all passkeys)

(Same as v13 with the v14 ESP webhook correction in §13.9.5.)

### 7.12 Destructive operations

#### 7.12.1 Authorization flow

(Same as v13.)

#### 7.12.2 Re-encryption mechanics + iOS Wake Lock (revised v14 — modern iOS detection)

(Same as v13, with the v14 fix:)

**iOS detection updated (replaces v13's deprecated
`navigator.platform` check):**

```javascript
function isIOSish() {
  // Modern API: User-Agent Client Hints
  if (navigator.userAgentData) {
    const platform = navigator.userAgentData.platform || '';
    if (/iOS|iPadOS/i.test(platform)) return true;
  }
  // UA-string fallback (covers iPhone, iPad, iPod)
  if (/iPad|iPhone|iPod/.test(navigator.userAgent)) return true;
  // iPad masquerading as Mac: touch + Apple vendor signals + Safari
  if (navigator.maxTouchPoints > 1 &&
      'ontouchstart' in window &&
      /Apple/.test(navigator.vendor || '') &&
      /Safari/.test(navigator.userAgent)) {
    return true;
  }
  return false;
}
```

If `isIOSish()` returns true: ALWAYS show the "keep screen
awake" fallback warning AND attempt
`navigator.wakeLock.request('screen')` as best-effort.

(Other §7.12 sub-sections same as v13.)

### 7.13 Per-passkey rotation

(Same as v13.)

### 7.14 Heartbeat

(Same as v13.)

### 7.15 Delivery token state machine

(Same as v13.)

### 7.16 Migrating existing legacy-encrypted secrets

(Out of scope.)

## 8. Online rate limiting

(Same as v13.)

## 9. Honest framing of online rate limiting and link compromise

(Same as v13.)

## 10. Honest entropy framing

(Same as v13.)

## 11. Answer normalization

(Same as v13.)

## 12. Question authoring guidelines

(Same as v13.)

## 13. Static delivery bundle and bootstrap

### 13.1–13.7

(Same as v13.)

### 13.8 Subdomain trust boundary

(Same as v13.)

### 13.9 Verifiable Log-Backed Map (VLBM) public-key transparency

#### 13.9.1 Architecture

(Same as v13.)

#### 13.9.2 Pinned checkpoints

(Same as v13.)

#### 13.9.3 Verification flow at delivery (revised v14 — chain bundle self-contained)

(Per §7.9.3 v14.)

The chain bundle is **fully self-contained**. The bundle makes
exactly ONE outbound network request to the VLBM origin: fetching
the latest signed checkpoint to verify freshness. All other
verification is local against the server-provided chain bundle.

This is critical for mobile latency: per-delivery verification
is bounded by one VLBM round-trip plus local crypto, regardless
of chain depth.

#### 13.9.4 Privacy: random per-owner pseudonym + B1 residual (revised v14)

(Same as v13, with the v14 explicit framing of B1 as inherent
limit.)

The pseudonym design provides:
- Random pseudonyms prevent direct identification from log
  alone.
- Pseudonym-keyed lookups required for verification enable
  OSINT correlation by targeted attackers (residual).
- **App-server RCE substituting an entirely different pseudonym
  + lineage + manifest will pass all VLBM proofs** (the inherent
  limit). The bundle has no cryptographic way to know which
  pseudonym SHOULD be the owner. Mitigations are out-of-band
  (pre-emptive intro email, visual `owner_email`
  verification) — see §7.1.1 and §7.9.3 step 7.

#### 13.9.5 Isolated recovery signer (revised v14 — ESP webhook + HMAC reality)

The recovery_flow signing key is held by an isolated recovery
signer service (per v13 architecture), with these v14
implementation corrections:

**Notification evidence (revised v14):**

The recovery signer requires **ESP webhook + HMAC verification**
as evidence of notification delivery, not DKIM-signed delivery
receipts (which standard ESPs don't issue):

1. App server sends notification email via ESP (SendGrid,
   Mailgun, AWS SES, etc.).
2. ESP delivers (or attempts) to recipient inbox.
3. ESP fires asynchronous webhook to a server endpoint with the
   delivery event:
   ```json
   {
     "event": "delivered",
     "email": "owner@example.com",
     "timestamp": "...",
     "message_id": "...",
     ...
   }
   ```
   Plus an HMAC signature in a header (e.g.,
   `X-ESP-Signature: sha256=...`) using a webhook secret shared
   between app server and ESP.
4. App server records the **raw webhook payload + HMAC** in
   `recovery_signer_audit_log`:
   ```
   event_type = "notification_delivered_primary"
   evidence_blob = JSON({raw_payload, hmac_signature, esp_provider})
   ```
5. **Recovery signer holds a read-only copy of the ESP webhook
   secret** (deployed as a separate credential, isolated from
   the app server's primary credentials). Before trusting the
   delivery event, recovery signer:
   - Recomputes HMAC over raw_payload using the webhook secret
   - Compares to the recorded hmac_signature
   - Accepts only if match

**Trusted timestamps (revised v14):**

Recovery signer uses **DB-side append timestamps** (set by
SQLite's `CURRENT_TIMESTAMP` at insert time, not provided by the
app), AND optionally cross-references with VLBM cryptographic
timestamps (recovery initiation events also logged to VLBM at
append time).

The 48h delay check uses the DB-side `appended_at` of the
`initiated` event, not any app-provided timestamp.

Closes v13.1 #1 (DKIM reality) and v13.2 #3 (trusted append
time).

#### 13.9.6 Revocation/tombstone semantics + trusted signing time (revised v14)

(Same as v13 with the v14 trusted-signing-time addition.)

Every manifest signing creates a `manifest_signed` log entry
in the VLBM (§7.6 step 13a). The entry's VLBM-append timestamp
is the **trusted signing time**.

Bundle revocation check (revised v14):

```
trusted_signing_time = manifest_signed_log_entry.appended_at
                      (from VLBM, not from manifest body)

For each key K in the lineage:
  revocation = lookup(VLBM, "key_revocation", K.credential_id_hash)
  if revocation exists AND revocation.revoked_at < trusted_signing_time:
    fail closed
```

Manifests without a corresponding `manifest_signed` log entry are
**rejected** (no proof of signing time = no acceptable manifest).

Closes v13.2 #2 backdating attack.

#### 13.9.7 What this defends against

(Same as v13.)

#### 13.9.8 Failure mode (same as v13 — fail closed always)

(Same as v13.)

#### 13.9.9 Split-view monitoring (NEW v14 — explicit ops requirement)

The VLBM operator publishes signed tree heads. To catch
equivocation (the operator showing different views to different
clients), the system requires:

- **VLBM operator publishes signed checkpoints to ≥2
  independent gossip endpoints** (e.g., separate hosting
  providers, public archives like the Internet Archive,
  Sigstore monitors).
- **Independent monitors** fetch checkpoints from multiple
  endpoints and verify consistency. Discrepancy = published
  alert.
- **Bundle release process** periodically refreshes the baked
  checkpoint from a verified gossipped checkpoint (not just the
  VLBM operator's own publication).
- **The deadmanswitch project SHOULD operate one monitor
  itself**; ideally external auditors (security researchers,
  EFF-style organizations) run others.
- Documented in operational runbook; alerting policy for
  detected equivocation.

Closes v13.2 #5 explicit ops requirement.

### 13.10 Browser AEAD failure handling

(Same as v13.)

## 14. Why not PAKE / OPAQUE

(Same as v13.)

## 15. What the server stores in plaintext

(Same as v13, plus:)

- `manifest_signed` log entries published to VLBM (the entry
  payload is public; not secret).
- ESP webhook secrets (read-only copies held separately by
  recovery signer; primary copy in app server config).

## 16. Open questions

(Same as v13 with one note added:)

The v14 acknowledgment of the B1 architectural residual is
final unless someone designs a new external trust anchor
mechanism within the project's deployment scope.

### Acknowledged future priorities (post-v14)

(Same as v13.)

## 17. Implementation order

(Same as v13 with these v14 additions:)

7. Recovery signer service: configure with ESP webhook secret
   (read-only copy); implement HMAC verification of webhook
   payloads; use DB-side append timestamps.
8. **NEW v14: Pre-emptive introduction email infrastructure** —
   email templates with key fingerprint placeholders; UI flow
   at circle creation; tracking which recipients have received
   intros (for reminder banners).
9. **NEW v14: Sender identity banner in delivery bundle** —
   prominent display of `owner_email` and key fingerprint at
   §7.9.3 step 7.
10. Static delivery bundle: chain bundle handling MUST be
    fully self-contained per §13.9.3; one VLBM outbound call
    only.
11. **NEW v14: `manifest_signed` log entry workflow** — server
    submits per §7.6 step 13a; bundle verifies trusted signing
    time per §7.9.3 step 6 + §13.9.6.
12. SQLite-compatible locking: `BEGIN IMMEDIATE` or app-level
    mutex per §7.9.2; not `SELECT FOR UPDATE`.
13. iOS detection updated for `navigator.userAgentData` per
    §7.12.2.
14. **NEW v14: VLBM split-view monitoring** — set up gossip
    endpoints per §13.9.9; deploy own monitor; document for
    external auditors.

## Appendix: notes for challengers (v14 freeze target)

If you are reviewing this document adversarially, please consider:

- **Pre-emptive intro email (§7.1.1):** is the recommended copy
  clear enough for non-technical recipients? Will recipients
  actually save the email and refer back at delivery time? UX
  testing needed.
- **Owner_email visual verification (§7.9.3 step 7):** is
  visual verification a meaningful defense, or do recipients
  just click through? Could the bundle make it more disruptive
  (e.g., require explicit "I recognize this sender" click)?
- **Pre-emptive intro fingerprint truncation:** 8-char hex (32
  bits) shown in the email. Birthday collision space is small;
  is 64 bits (16 chars) more appropriate? Tradeoff: longer
  fingerprint = harder to copy/compare visually.
- **`manifest_signed` log entry volume:** every circle creation
  + every modify_circle + every recovery + every passkey
  enrollment generates a VLBM entry. For high-volume users,
  what's the cost? VLBM operator capacity planning.
- **ESP webhook secret distribution (§13.9.5):** how is the
  webhook secret rotated when it's held by both the app server
  AND the recovery signer (read-only)? Out-of-band coordination
  required.
- **DB-side append timestamps (§13.9.5):** SQLite's
  `CURRENT_TIMESTAMP` returns to second precision by default; is
  that sufficient for the 48h delay check? (Yes — 48h
  granularity is well above 1 second.)
- **Split-view monitoring (§13.9.9):** what's the realistic
  number of independent monitors? Is 2 enough? Best practice
  from CT log monitoring suggests at least 3.
- **B1 residual acceptance (§4 #8):** is it reasonable to
  ship with this residual, given the dead-man-switch use case?
  Or does the product need to wait for external trust
  infrastructure before launch?

If review reveals only spec/UX/ops items, **v14 is the
consensus and we move to implementation** per §17.

We welcome counter-examples and concrete attack scenarios; please
file them as `secret-encryption-challenger-v14-X.md` in `docs/`.
