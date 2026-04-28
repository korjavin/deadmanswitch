# Secret Encryption — Challenger Analysis (v5.2)

> **Status:** read-only artifact. External critique of the v5 design
> (`secret-encryption-design-v5.md`). Companion to v5.1. Do not edit;
> respond in subsequent design docs.

## 1. The QR-Pairing Heartbeat Bypass (Account Takeover Loophole)

You asked if there are other PRF-only operations that effectively
act as heartbeat extensions, specifically mentioning the
`enrolled_via_recovery` flag.

**The Context:** To prevent an attacker who recovers a deceased
owner's account from pausing the dead-man's switch, a passkey
enrolled via recovery is flagged with `enrolled_via_recovery = 1`.
This flag prevents the passkey from updating the
`last_heartbeat_at` timestamp.

**The Breach:** An attacker can launder this flag through the new
QR-based device pairing flow.

**The Exploit:**
1. The attacker completes the 48-hour account recovery and enrolls
   "Passkey A" (`enrolled_via_recovery = 1`).
2. The attacker uses Passkey A to initiate a QR pairing session
   (§7.2).
3. The attacker scans the QR code with a second device they own
   and completes the enrollment of "Passkey B".
4. According to §7.2 step 9, when a new passkey is enrolled via QR
   pairing, the server automatically sets
   `enrolled_via_recovery = 0`.
5. The attacker now performs a normal PRF assertion using Passkey B
   (e.g., creating a dummy circle). Because Passkey B has the flag
   set to 0, the server updates `last_heartbeat_at`. The dead-man's
   switch is defeated.

## 2. The Unicode Normalization Trap (Cultural Exclusion)

You asked if stripping bidi controls and zero-width characters
breaks legitimate uses, specifically for Arabic and Hebrew.

**The Problem:** The v5 design strips Unicode bidi control
characters (U+202A–U+202E) and zero-width characters
(U+200B–U+200F) from the `owner_intro` to prevent visual spoofing.

**The UX Cliff:** In 2026, languages written right-to-left (RTL)
like Arabic, Hebrew, Farsi, and Urdu absolutely require these
directional formatting characters to properly render
mixed-direction text (e.g., an Arabic introduction that contains
an English name, a URL, or a phone number). Furthermore,
Zero-Width Joiners (ZWJ) are structurally required to render
complex emojis and certain Indic scripts (like Devanagari).

**The Verdict:** By aggressively stripping the `Cf` category, you
will corrupt the text rendering for billions of potential users.
Instead of stripping them, the bundle should rely on the CSS
`unicode-bidi: isolate` property on the container, which securely
isolates the intro's text direction from the surrounding UI
without mutating the user's data.

## 3. The "All-n Alternates" Lockout

You asked about the lockout scenario for owners who opted out of
`answer:N` wraps and need to change KDF/threshold parameters.

**The Context:** To change parameters, the browser must re-encrypt
every primary share AND every alternate share. If wraps are
missing, the owner must type the answers.

**The Breach:** The UI flow only prompts the owner to type one
answer per question to reconstruct the circle. However, if the
owner originally created 3 alternate answers for a question (e.g.,
"tiramisu", "tiramisú", "cake"), the browser requires the
plaintext of all those alternates to re-derive their specific
`H_i` values and re-encrypt the alternate shares.

**The Verdict:** The owner is mathematically locked out of
maintaining their circle because the UI does not prompt them to
enter their historical alternates, nor could most users remember
exactly which alternates they provided years ago. If a circle has
alternates and no owner-wraps, it is completely immutable.

## 4. PRF Support Landscape in 2026 (Accessibility Cliff)

You asked if requiring PRF support at registration excludes any
reasonable user population.

**The Context:** Password-only mode is entirely removed. A passkey
with the `prf` extension is now a hard requirement to create an
account.

**The UX Cliff:** While passkey adoption is ubiquitous in 2026,
the WebAuthn `prf` extension is highly specialized. It is heavily
supported by hardware tokens (YubiKeys) and third-party password
managers (1Password, Bitwarden), but historically, native OS-level
sync fabrics (like Apple's iCloud Keychain) have either lagged in
implementation, gated it behind specific hardware enclaves, or
failed to sync PRF salts reliably across devices.

**The Verdict:** By making PRF a hard blocker at registration, you
will likely encounter a massive drop-off rate from standard mobile
users attempting to use their default biometric passkeys.
