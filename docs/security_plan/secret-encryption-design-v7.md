# Secret Encryption — Design (v7)

> **Status:** design proposal, ready for adversarial review. Supersedes
> v6 (`secret-encryption-design-v6.md`, retained as a historical
> record). Incorporates fixes for issues raised in challenger reviews
> v0.1 through v6.2 (all retained as `*-challenger-*.md`). The current
> implementation uses a hardcoded master key (see
> `internal/crypto/crypto.go` and
> `internal/web/handlers/secrets.go:714`); this document describes the
> replacement architecture.

## Changes from v6 (summary)

For challengers comparing against v6:

**Critical bug fixes:**

- **Heartbeat rule simplified** (§7.14). Resolves the v6.2 #1
  contradiction (line 579 vs 587-595) and the v6.2 #2 first-use
  break. New rule: PRF on a `(non-recovery, non-pending, active)`
  passkey resets heartbeat; canary on existing circle resets
  heartbeat. The earlier "successful unwrap" rule is replaced —
  the simpler rule is equivalent under the existing recovery and
  QR-approval gates.
- **QR pairing requires PRF on both ends** (§7.2). Resolves v6.2
  #3: if the primary device's passkey has no PRF capability, QR
  pairing is unavailable.
- **CSS horizontal containment** (§5.3). `word-wrap: break-word`,
  `overflow-wrap: break-word`, `max-width: 100%`. Closes the v6.1
  #3 horizontal-blowout attack.
- **Subdomain trust boundary explicit** (§13.8 NEW). Operational
  requirements documented: no third-party SaaS under the RP ID
  domain, HSTS preload, CT monitoring, etc. Closes v6.1 #1 / v6.2
  #4.
- **Server-side bundle revocation** (§13.6 revised). Bundles have
  `valid_until` (default 90 days); revocation list for
  CVE-affected versions; server returns HTTP 410 Gone for revoked
  bundles. Closes the v6.1 #2 forever-vulnerable issue.
- **Alternates re-typing UI** (§7.12.2). For owners who opted out
  of wrap storage, threshold/KDF changes prompt for primary +
  alternates the owner remembers; forgotten alternates dropped.
  No artificial lockout. Closes v6.1 #4.
- **Per-passkey promotion uses explicit credential ID** (§7.10,
  §7.14.3). Bundle submits `promoted_passkey_credential_id` in
  the post-canary upload. Closes v6.2 #5.
- **`owner_intro` direction is `dir="auto"`** (§5.3). Drops
  `direction: ltr`. Renders Arabic/Hebrew naturally. Security
  labels stay outside the intro container with `dir="ltr"`.
  Closes v6.2 #6.
- **Trusted Types is defense-in-depth, not primary invariant**
  (§13.1). Documented: real invariant is no
  server-controlled-data construction in bootstrap source.
  Closes v6.2 #7.
- **PRF UX copy validation noted** in implementation order (§17).
  Closes v6.2 #8.

## 1. Goals

(Same as v6.)

## 2. Non-goals

(Same as v6, plus:)

- **Hosting any non-`app`/non-`deliver` services under the
  `example.com` root** (the RP ID domain). See §13.8.

## 3. Terminology

(Same as v6, plus:)

- **Heartbeat-reset operation** revised: see §7.14.1.
- **Bundle revocation** (NEW): server can mark specific
  `bundle_hash` values as deprecated or revoked; old bundles
  cannot be used past their validity window or after revocation.

## 4. Threat model

(Same as v6, with the threat-table row for "Authenticated session
thief" updated to note that sessions on any subdomain under the RP
ID are equally credential-phishing-relevant per §13.8.)

## 5. Cryptographic primitives

(Same as v6.)

### 5.1 KDF tier policy

(Same as v6.)

### 5.2 AAD format

```
"v7|" + role + "|" + sorted_kv_pairs
```

(All AAD fields same as v6 with version bumped to v7.)

### 5.3 Manifest scope and signing (revised v7 — CSS for `owner_intro`)

(Manifest JSON structure same as v6 with `version: "v7"`.)

#### `owner_intro` normalization

Same as v6: NFKC only, no character class stripping. Length cap
4 KiB.

#### `owner_intro` display rules (revised v7)

The bundle wraps the intro in a container with the following CSS:

```css
.owner-intro-container {
  unicode-bidi: isolate;        /* contains bidi context */
  isolation: isolate;           /* contains visual stacking */
  /* direction NOT set in CSS; use dir="auto" attribute on element */
  max-height: 200px;            /* vertical containment */
  max-width: 100%;              /* horizontal containment (NEW v7) */
  overflow: auto;               /* scrollable in both directions */
  word-wrap: break-word;        /* wrap long unbroken strings (NEW v7) */
  overflow-wrap: break-word;    /* same, modern property (NEW v7) */
  word-break: break-word;       /* fallback for older engines (NEW v7) */
  contain: layout style;        /* contains layout-affecting CSS */
  padding: 1em;
  border: 1px solid;
}
```

HTML structure:

```html
<div class="sticky-banner" dir="ltr">
  Message from owner@example. Verify links/requests through another
  channel before acting.
</div>

<div class="owner-intro-container" dir="auto">
  [normalized owner_intro text via textContent]
</div>

<div class="questions-section" dir="ltr">
  [questions and answer inputs]
</div>
```

Security labels (`sticky-banner`, `questions-section`) are OUTSIDE
the intro container with explicit `dir="ltr"`. The intro container
uses `dir="auto"` so the browser detects direction from the first
strong directional character (Arabic/Hebrew render RTL naturally;
English renders LTR).

The combination of `unicode-bidi: isolate`, `isolation: isolate`,
`contain: layout style`, `max-height`, `max-width`, and word-break
properties prevents the intro from affecting surrounding layout
regardless of its content (length, direction, missing word boundaries).

For visibility, characters in the Unicode confusables list are
highlighted with a yellow underline + tooltip ("unusual character").
This is informational; the underlying text is unchanged.

#### `envelope_hash` definition

(Same as v6 with `v7|envelope_hash|` prefix.)

#### WebAuthn assertion signing & verification

(Same as v6.)

### 5.4 HKDF info-string format

```
K_wrap = HKDF-SHA256(
  ikm = K_root,
  salt = 32 random bytes,
  info = "v7|wrap|" + circle_id + "|" + wrap_kind,
  L = 32 bytes
)
```

## 6. Data model

(Same as v6, plus:)

### `bundle_releases` (NEW v7)

For server-side bundle revocation (§13.6).

| Column | Type | Notes |
|---|---|---|
| `bundle_hash` | TEXT | PK; SHA-384 of the bundle HTML |
| `released_at` | INTEGER | unix ms |
| `valid_until` | INTEGER | default `released_at + 90 days` |
| `revoked_at` | INTEGER NULL | set when CVE found |
| `revocation_reason` | TEXT NULL | human-readable, shown to recipients on rejection |

## 7. Flows

### 7.1 Registration with mandatory passkey

(Same as v6.)

### 7.2 QR pairing with primary-device approval (revised v7 — PRF required)

**Pre-check (NEW v7):** the primary device's currently-active
passkey must support PRF. If not, QR pairing is unavailable. UI
message: *"QR pairing requires a PRF-capable passkey on this
device. You currently have only sign-in passkeys. To add a backup
device, please first add a PRF-capable passkey to this account."*

If PRF available, proceed.

**On primary device:**

1. Owner clicks "Add a device". Owner authenticates with an
   existing PRF-capable passkey (**fresh PRF assertion required**).
2. Server generates `raw_token = random(32)`, stores
   `SHA256(raw_token)` in `device_pairing_tokens` with
   `expires_at = now + 5 minutes`, state `active`,
   `creating_session_id`, `initiating_passkey_id`.
3. Server also generates a 6-digit confirmation code, stores it
   alongside.
4. Browser displays QR code with URL
   `https://app.example.com/pair/<base64url(raw_token)>`, plus the
   6-digit code prominently below it.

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
   - `prf_salt = random(32)` (only if PRF supported)
   - `device_label`
9. Server marks pairing token `consumed`.
10. Secondary device displays its info + 6-digit code, prompts
    user to ask primary device to confirm.

**On primary device (approval ceremony):**

11. Primary polls server, sees pending passkey, displays
    side-by-side the code + secondary's device info.
12. Owner verifies code matches.
13. Owner clicks "I confirm this is my device". **Primary performs
    a fresh PRF assertion** (proves continuous possession; required
    in v7).
14. Server clears `pending_approval = 0`, sets `is_active = 1`,
    `approved_at = now`.
15. Server appends `passkey_approved` audit event.

**Wraps for new passkey:** offered immediately or later (§7.3).

### 7.3 Adding wraps for a passkey

(Same as v6.)

### 7.4 Tombstoning a passkey

(Same as v6 with the lost-single-passkey clarification.)

### 7.5 Creating a secret

(Same as v6.)

### 7.6 Creating a new circle

(Same as v6, with the v7 wording for `owner_intro` rendering hints
shown to the owner during creation: "Your intro will be displayed
in the recipient's natural reading direction. If you write in
Arabic or Hebrew, it will render right-to-left automatically.")

### 7.7 Adding a secret to an existing circle

(Same as v6. This operation includes PRF assertion on a
non-recovery non-pending active passkey, so under v7 §7.14.1 it
DOES reset heartbeat.)

### 7.8 Adding a recipient to a new circle that re-uses some questions

(Same as v6.)

### 7.9 Delivery to a recipient

(Same as v6 §7.9, with the v7 CSS for `owner_intro` rendering and
v7 bundle-revocation check at `POST /v1/begin/<token>`.)

#### 7.9.x Bundle revocation check (NEW v7)

Before granting access, server checks the bundle hash from the
request URL against `bundle_releases`:

- If `bundle_hash` not found in releases → reject as
  "unrecognized client".
- If `revoked_at` is set OR `now > valid_until` → reject with
  HTTP 410 Gone:

  > *"This delivery link uses an outdated client that we've
  > deprecated for security reasons. Please contact the sender to
  > generate a new link. (Reason: [revocation_reason])"*

- Otherwise: proceed with the request.

Senders are notified by the app server when any of their
outstanding delivery tokens reference a revoked bundle, so they can
regenerate.

### 7.10 Owner recovery via answers (revised v7 — credential ID submitted)

(Same as v6 §7.10 with one change in step 7:)

7. On canary verification success: bundle POSTs to the app server:

```json
{
  "circle_id": "...",
  "new_wraps": [...],
  "promoted_passkey_credential_id": "<base64url credential id of passkey used for PRF>"
}
```

App server uses `promoted_passkey_credential_id` to identify which
passkey to promote (clear `enrolled_via_recovery=0`). Other
recovery-enrolled passkeys keep their flag.

### 7.11 Account recovery (lost all passkeys)

(Same as v6.)

### 7.12 Destructive operations

#### 7.12.1 Authorization flow

(Same as v6.)

#### 7.12.2 Re-encryption mechanics per operation (revised v7 — alternates re-typing)

| Operation | With stored wraps | Without stored wraps (opt-out) |
|---|---|---|
| Delete circle | k answers (canary) | k answers |
| Revoke per-recipient | k answers | k answers |
| Add a recipient | k answers | k answers |
| Lower or raise `threshold_k` | All n primary + all alternates auto-unwrapped from `answer:N:alt:M` wraps | Owner prompted to type primary + alternates per question (NEW v7 — UI built); forgotten alternates dropped from new envelope |
| Add a question | k existing + new question's primary (+ alternates if any) | k existing typed + new question's primary typed (+ alternates typed) |
| Remove a question | k answers | k answers |
| Change `kdf_params` | All n primary + all alternates auto-unwrapped | Same prompt-for-everything UI as threshold change |
| Change `inactivity_threshold_days` | k answers | k answers |
| Pause scheduler / change emails / disable reminders | k answers | k answers |

**Opt-out re-typing UX (NEW v7):**

For threshold/KDF changes when wraps are not stored, UI shows:

```
To change threshold/KDF, please type the answers you originally set.

Question 1: "What dessert did we order at our anniversary?"
  Primary answer: [..............]
  Alternates (optional): [..............] [..............] [+]

  Tip: alternates are alternative spellings or phrasings you set
  originally. If you don't remember an alternate, leave blank — it
  will be dropped from the new envelope.

Question 2: "..."
  ...

[Apply changes]
```

After successful canary on the typed primary answers:
- New envelope encrypted under typed primary `H_i` values
- New envelope alternates encrypted only under typed alternate
  `H_i` values (forgotten ones dropped)
- Manifest updated to reflect the new alternate count per question

This eliminates the v6 artificial lockout for opt-out owners.

#### 7.12.3 Tombstone deletion (dynamic window)

(Same as v6.)

#### 7.12.4 Recipient notification on deletion (opt-in default OFF)

(Same as v6.)

#### 7.12.5 Long-delay passkey-only deletion (escape hatch)

(Same as v6.)

### 7.13 Per-passkey rotation

(Same as v6.)

### 7.14 Heartbeat (revised v7 — simplified rule)

**Two timestamps in `users`:** `last_session_at` and
`last_heartbeat_at`. (Unchanged.)

#### 7.14.1 Heartbeat-reset operations (REVISED v7 — simpler rule)

A heartbeat-reset operation is one that:

1. Includes a **PRF assertion** on a passkey with all of
   `enrolled_via_recovery=0`, `pending_approval=0`,
   `is_active=1`, OR
2. Reaches **canary verification on an existing circle** via
   answer-typing.

That's it. The earlier "successful unwrap" v6 rule is replaced —
this simpler rule is equivalent under the existing protections:

- **Recovery-enrolled passkey creating a dummy circle:** excluded
  by `enrolled_via_recovery=0`. ✓
- **Pending QR-paired passkey:** excluded by
  `pending_approval=0`. ✓
- **Tombstoned passkey:** excluded by `is_active=1`. ✓
- **Normal passkey creating their first circle:** not excluded →
  resets heartbeat. ✓ (closes the v6.2 #2 first-use issue)
- **Normal passkey adding a secret to an existing circle:** not
  excluded → resets heartbeat. ✓
- **Account recovery completion (no PRF, just enrollment):** does
  not satisfy condition 1 (no PRF) → does NOT reset. ✓
- **Pure sign-in (password only, no passkey assertion):** does not
  satisfy either condition → does NOT reset. ✓

The contradiction between v6 lines 579 and 587-595 is resolved: in
v7, circle creation by a normal passkey **does** reset heartbeat
(via condition 1).

#### 7.14.2 Per-passkey recovery promotion (revised v7 — credential ID)

`enrolled_via_recovery` is cleared **per passkey**. The passkey is
identified by:

- The credential ID of the passkey whose PRF assertion gated the
  canary-verified operation, OR
- The credential ID submitted by the static-origin recovery bundle
  in `promoted_passkey_credential_id` (§7.10 step 7)

Server clears the flag only on the explicitly-identified passkey;
other recovery-enrolled passkeys keep their flag.

#### 7.14.3 Reminder schedule

(Same as v6.)

#### 7.14.4 Why password alone can't extend heartbeat

Password sign-in does not produce a PRF assertion and does not
enable answer-typing canary verification. Both heartbeat-reset
conditions in §7.14.1 require credentials beyond just the password.

### 7.15 Delivery token state machine

(Same as v6.)

### 7.16 Migrating existing legacy-encrypted secrets

(Out of scope.)

## 8. Online rate limiting

(Same as v6.)

## 9. Honest framing of online rate limiting and link compromise

(Same as v6.)

## 10. Honest entropy framing

(Same as v6.)

## 11. Answer normalization

(Same as v6.)

## 12. Question authoring guidelines

(Same as v6, with the v7 rule that alternates can now be re-entered
during threshold/KDF changes for opt-out owners — alternate
storage is no longer a hard prerequisite, just a UX convenience.)

## 13. Static delivery bundle and bootstrap

### 13.1 Strict CSP with explicit Trusted Types policy (revised v7 — defense-in-depth framing)

(CSP and Trusted Types policy same as v6.)

**Documentation update (NEW v7):**

> Trusted Types is a defense-in-depth mechanism, not the primary
> guarantee. Browser support varies (notably absent in some
> Firefox versions and older Safari). The real invariant is that
> the bootstrap source code never constructs HTML or script URLs
> from server-controlled data — only from hardcoded constants
> (`KNOWN_BUNDLE_URLS`, `KNOWN_BOOTSTRAP_HTML`).
>
> This invariant is enforced by code review of the bootstrap
> source. Trusted Types is an additional browser-side enforcement
> that catches mistakes in the source review. Static delivery
> remains safe even when Trusted Types is ignored, provided the
> source-code invariant holds.

### 13.2 Bootstrap inert until self-check

(Same as v6.)

### 13.3 What the bootstrap defends against

(Same as v6, with the addition that bundle revocation (§13.6)
prevents indefinite use of vulnerable old bundles.)

### 13.4 What it does NOT defend against (honest disclaimer)

(Same as v6.)

### 13.5 Operational

(Same as v6, plus:)

- Bundle releases registered in `bundle_releases` with default
  `valid_until = released_at + 90 days`.
- CVE-affected releases marked `revoked_at = now` immediately.

### 13.6 Bundle revocation (NEW v7)

Server-side bundle revocation prevents the v6.1 #2
forever-vulnerable issue.

**Validity window:** every bundle release has `valid_until`,
default 90 days from release. After that, the server returns HTTP
410 Gone for any `POST /v1/begin/<token>` that references the
deprecated bundle hash.

**Revocation list:** if a bundle is found to have a
security-relevant bug, server admins set `revoked_at = now` on
that release. Subsequent bundle requests return 410 Gone with the
revocation reason.

**Token-side impact:** when a bundle is revoked, the app server
identifies all outstanding `delivery_tokens` whose URLs were
generated against the now-revoked bundle hash. Senders are
notified to regenerate.

**Recipient experience:** if a recipient opens a link to a
revoked bundle:

```
This delivery link uses an outdated client that we've deprecated for
security reasons. The sender has been notified to send you a new
link. If you don't receive one within 7 days, you can contact them
directly.

(Technical reason: [revocation_reason])
```

**Trade-off:** senders may need to re-trigger emails after a
security incident. This is an acceptable cost compared to leaving
exploitable old code permanently usable.

### 13.7 Email body text

(Same as v6.)

### 13.8 Subdomain trust boundary (NEW v7)

The shared RP ID `example.com` (covering `app.example.com` and
`deliver.example.com`) means **any subdomain of `example.com` can
potentially trigger WebAuthn assertions for the same credentials**.
This includes the PRF extension, which can derive `K_root` if the
user is tricked into completing a biometric prompt.

The operator MUST:

1. **Strictly control all DNS records** for `example.com` and
   every subdomain. **No third-party SaaS, marketing/blog/forum,
   or unrelated services under this domain.** Use a separate root
   domain (e.g., `examplecorp.com`) for any service that does not
   need credential access.
2. **Enforce HSTS with preload** on `example.com` and all
   subdomains, including the apex domain.
3. **Use strict TLS configuration:** modern ciphers only, OCSP
   stapling, automated certificate renewal.
4. **Subscribe to Certificate Transparency monitoring** for the
   apex domain to detect unauthorized certificate issuance.
5. **Monitor for subdomain takeovers:** automated checks for DNS
   records pointing to third-party services that have been
   deprovisioned (e.g., dangling CNAMEs to deleted Heroku apps,
   GitHub Pages, etc.).
6. **Treat any compromise of any subdomain under the RP ID as a
   credential-phishing security incident.** This includes XSS,
   subdomain takeover, or any RCE on subdomain hosts.

These are operational requirements, not code-level. Failure to
maintain them can compromise the encryption system regardless of
how strong the cryptographic design is.

### 13.9 Public-key fetch caveat (revised numbering — was 13.7)

(Same as v6 §13.7. CT-style log remains the v8 priority.)

## 14. Why not PAKE / OPAQUE

(Same as v6 §14.)

## 15. What the server stores in plaintext

(Same as v6, plus `bundle_releases` table with non-secret bundle
hash, validity, and revocation metadata.)

## 16. Open questions

(Same as v6, with one resolved:)

- ~~Recovery edge cases when owner has both a normal passkey AND a
  recovery-enrolled passkey~~ — **resolved in v7** by
  per-passkey credential-ID-bound promotion (§7.14.2).

### Acknowledged v8 priorities

- **CT-style public-key log** for owner manifest signing keys
  (§13.9). Still the largest residual risk.
- **Optional 2FA at sign-in.**
- **Audio alternative for QR pairing 6-digit code matching**
  (visually-impaired UX).
- **Authenticator selection guidance** as a maintained
  knowledge-base page.

## 17. Implementation order

(Same as v6 with the additions:)

3. Schema migrations: add `bundle_releases`.
9. Static delivery bundle: include bundle revocation check at
   `POST /v1/begin/<token>`. CSS uses `dir="auto"` on intro
   container; security labels outside container with `dir="ltr"`.
   Add horizontal containment properties (`max-width`,
   `word-wrap`, `overflow-wrap`).
17. **NEW step**: Validate PRF UX copy against current platform
    behavior on iOS, Android, Windows, macOS before shipping
    (§7.1, §7.2, §7.6).
18. **NEW step**: Document and codify the §13.8 subdomain trust
    boundary as part of operational onboarding for any deployment.

## Appendix: notes for challengers

If you are reviewing this document adversarially, please consider:

- **Simplified heartbeat rule (§7.14.1):** is the four-condition
  exclusion list (`enrolled_via_recovery=0 AND pending_approval=0
  AND is_active=1`) complete? Any other state that should exclude
  heartbeat reset?
- **Bundle revocation (§13.6):** what happens if the
  `bundle_releases` table itself is corrupted (e.g., a
  poorly-designed migration accidentally marks all releases
  revoked)? Should there be an emergency override?
- **Subdomain trust boundary (§13.8):** are these operational
  requirements practically enforceable? Should the design provide
  programmatic checks (e.g., a startup check that verifies HSTS
  preload status of the deployed domain)?
- **`dir="auto"` on intro (§5.3):** can a malicious intro use a
  leading invisible RTL character to flip direction unexpectedly?
  (Probably yes; this is intentional — the user gets to control
  their intro's direction.) Does this enable any new spoofing
  beyond layout containment?
- **Opt-out alternates re-typing (§7.12.2):** what's the worst
  case if a user creates a circle with 8 questions and 5
  alternates each, opts out of storage, then needs to change KDF
  3 years later? They face typing 40 fields. Acceptable for a
  rare maintenance op?
- **QR pairing PRF requirement (§7.2):** does forbidding
  non-PRF-primary pairing block any legitimate flow? Specifically:
  user with only a non-PRF passkey wants to add a PRF-capable
  device — they can't via QR. They must use direct enrollment on
  the new device with their existing-passkey login. Documented?
- **Per-passkey promotion via credential ID (§7.10, §7.14.2):**
  could the bundle lie about which credential ID it used? Server
  has no cryptographic proof beyond "this credential ID exists
  for this owner." Is this a real concern?
- **Performance:** with the alternates-re-typing UI for opt-out
  owners, an n=8 circle with 5 alternates each requires the
  Argon2id Web Worker to compute 8*(1+5) = 48 derivations on
  threshold change. At Vault tier on a slow mobile, that's ~4
  minutes. Acceptable for a rare maintenance op? Should there be
  a "this will take a while" warning?

We welcome counter-examples and concrete attack scenarios; please
file them as `secret-encryption-challenger-v7-X.md` in `docs/`.
