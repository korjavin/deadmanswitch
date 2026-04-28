# Secret Encryption — Challenger Analysis (v11.2)

> **Status:** read-only artifact. External critique of the v11 design
> (`secret-encryption-design-v11.md`). Companion to v11.1. Do not
> edit; respond in subsequent design docs.

## 1. The Token Renewal Cap DoS (Targeted Delivery Blackout)

You asked if the renewal cap of 20 (§7.9.2) is the right number
and if any legitimate pattern exceeds it.

**The Problem:** Setting a hard cap on resolution renewals to
prevent table bloat creates a trivial, targeted Denial of Service
vector against the recipient.

**The Exploit:** An attacker who intercepts the trigger email (or
briefly accesses the recipient's unlocked phone) does not need to
brute-force the answers to cause harm. They simply click the link
and refresh the page 20 times.

**The Verdict:** Because the cap is exhausted, the token is
permanently bricked. When the legitimate recipient later tries to
access the delivery, they receive a terminal HTTP 410 error.
**Because the sender is deceased, a new link can never be
generated.** The attacker has successfully and permanently
destroyed the dead-man's switch using only a refresh button. The
cap must be enforced concurrently (e.g., maximum 2 active
resolutions at a time per token) rather than cumulatively.

## 2. The CT Log Privacy Deanonymization (Pseudonymous ID Flaw)

You asked if using an HMAC of `owner_id` is sufficient for privacy
in the CT log, or if a random pseudonym should be used.

**The Context:** To avoid publishing user emails in the public
log, the design publishes an HMAC of the owner's UUID using a
server-side secret.

**The Breach:** This provides zero forward secrecy for metadata
privacy in the event of a server compromise.

**The Exploit:** If an attacker achieves hot RCE, they dump the
database (containing `owner_id`s and emails) and steal the
server's HMAC secret. The attacker can now trivially compute the
HMAC for every user and map the entire public, immutable CT log
back to specific email addresses.

**The Verdict:** The attacker forever possesses a
cryptographically verified, globally public timeline of exactly
when specific individuals updated their highest-security secrets,
even long after the vulnerability is patched. You must use a true
random, per-owner `log_pseudonym_id` generated at creation and
stored in the database, totally decoupled from deterministic
cryptographic generation.

## 3. The 24-Hour Degraded Mode Replay Attack (CT Log)

You asked if the 24-hour cache freshness in CT log degraded mode
is too permissive.

**The Context:** If the CT log is unreachable, the bundle accepts
a cached inclusion proof from the app server as long as it was
signed within the last 24 hours.

**The Breach:** It completely invalidates the immediate revocation
capabilities of the CT log in the event of an account takeover.

**The Exploit:**

1. An attacker compromises an owner's session, adds a malicious
   passkey, and the server registers this key in the CT log.
2. The legitimate owner spots this 10 minutes later, rotates their
   keys (§7.15), and the attacker's key is superseded in the log.
3. The attacker (who maintains hot RCE on the app server)
   intercepts a recipient attempting to open a delivery. The
   attacker serves the recipient the **old (compromised) public
   key**, the old manifest, and a cached inclusion proof from
   step 1.
4. Because the cached proof is only 1 hour old (well within the
   24-hour window), the recipient's bundle accepts it, completely
   bypassing the fact that the key was revoked 50 minutes ago.

## 4. "No-Save Mode" is a Guaranteed Failure on Mobile (UX Cliff)

You asked if anyone actually wants "no-save mode" or if it is just
security theater for paranoid users.

**The Problem:** For mobile users performing heavy KDF operations,
"no-save mode" guarantees failure.

**The UX Cliff:** If a privacy-conscious user selects "no-save" to
prevent IndexedDB writes during a 4-minute Vault-tier threshold
upgrade, they must keep the browser tab active, foregrounded, and
the screen awake for the entire duration. If their phone screen
times out after 30 seconds (standard iOS/Android default), the OS
will freeze the Web Worker. Without IndexedDB to resume the
chunked state, waking the phone back up will either restart the
process from 0% or crash the tab. The user is structurally blocked
from ever completing the operation.

## 5. `new_circle_request_hash` Brittleness (API Evolution)

You asked if the canonical request body schema for
`new_circle_request_hash` needs a version field.

**The Verdict:** It absolutely must have a version field.

**The Problem:** If you ever add a new feature to the platform
(e.g., `multi_recipient_mode: true` or `custom_theme_color: "blue"`),
you will update the client bundle to send this new JSON field in
the create request. The server will hash the new JSON schema.
However, if a user is running an older, cached version of the
frontend bundle, or using a third-party API client, they will send
the **old** JSON schema. The WebAuthn challenge they sign will
bind to the old schema hash, but the server (expecting the new
schema structure) will reject the signature. Without an explicit
schema version field embedded in the context, you will break
backwards compatibility for all cryptographic operations on every
minor feature update.
