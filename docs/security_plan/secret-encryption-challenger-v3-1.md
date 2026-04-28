# Secret Encryption — Challenger Analysis (v3.1)

> **Status:** read-only artifact. External critique of the v3 design
> (`secret-encryption-design-v3.md`). Do not edit; respond in
> subsequent design docs.

## 1. The "Completeness" Vulnerability (Manifest Re-sign Elimination)

You asked if removing `linked_secret_ids` from the signed manifest
opens any practical attacks.

**The Breach:** It opens a silent, partial data destruction attack.
While it is true that the AAD binds the `wrapped_K_S` to the
`circle_id` so an attacker cannot inject or swap secrets from other
circles, the manifest no longer provides a guarantee of completeness.

**The Scenario:** A DB thief or malicious server operator cannot read
the secrets, but they can silently delete a specific
`circle_secret_keys` row. When the inactivity trigger fires, the
recipient downloads the bundle, verifies the manifest perfectly
(because the manifest only covers questions and circle metadata
now), decrypts the `K_circle`, and decrypts the remaining secrets.
The recipient has no cryptographic mechanism to know that a secret
was withheld. You have effectively bypassed the rule that
"destructive operations require answer proof" for the specific
action of deleting individual secrets.

## 2. The K_root Rotation Lockout (Multi-Device Reality)

The `K_root` rotation flow requires the owner to authenticate with
each of their active passkeys in turn.

**The Breach:** The server updates the user's `app_prf_salt` to a
new random value atomically at the end of the rotation. If an owner
has three passkeys (e.g., one on their phone, one on their laptop,
and a hardware YubiKey in a safe), they are highly unlikely to have
all three present during a rotation event.

**The Result:** If the user only authenticates with their laptop and
phone, the server generates the new salt and updates the DB. The
`circle_owner_wraps` for the laptop and phone are successfully
re-encrypted. However, the wraps for the YubiKey are now permanently
bricked. The next time the YubiKey is used, it will derive a new
`K_root` using the new `app_prf_salt`, which will fail to decrypt
the wraps that were encrypted under the old salt. This leads to
silent data loss on backup credentials.

## 3. Password-Only Heartbeat Exhaustion (Answer Leakage)

You asked if the heartbeat semantics cover all realistic active-user
patterns.

**The Breach:** For password-only owners, updating the heartbeat
requires them to type the answer to one randomly-chosen question
from their circles via an "I'm here" link.

**The Scenario:** Password-only mode already degrades security
because answers are typed into the web interface, exposing them to
malicious JS. If an attacker compromises the app origin, or if the
user has a local keylogger, every single inactivity reminder forces
the user to leak one of their answers. Over the course of a few
years, a long-term attacker will capture enough answers to
reconstruct the Shamir polynomial without ever triggering a
delivery. The heartbeat mechanism itself accelerates the compromise
of the k-of-n threshold.

## 4. Phishing via owner_intro (Addressing the Appendix Question)

You explicitly asked whether `owner_intro` should be plain text or
restricted Markdown.

**The Verdict:** It must be strictly plain text. If restricted
Markdown allows hyperlinks (e.g.,
`[My Bank](http://malicious-site.com)`), you are handing attackers
a weaponized, cryptographically-verified phishing platform.

**The Scenario:** An attacker could convince a victim to set up a
circle with them. The attacker then waits for the delivery to
trigger. The bundle perfectly verifies the manifest signature,
establishing massive trust with the recipient. The UI displays:
*"Here is my bank info. Please log in here to claim the funds:
[Link]"*. Because the system inherently trains users to trust the
green "verified" state, the recipient is highly likely to click and
be compromised.

## 5. Unsigned Delivery Branch "Scare" UX

You asked if the warning on the unsigned delivery branch is strong
enough to deter harm without scaring legitimate users into deleting
their deliveries.

**The Problem:** The warning states: *"The sender did not protect
their account with a passkey. We cannot guarantee this message is
from them."*

**The Verdict:** To a non-technical recipient (who has no idea what
a passkey is), this reads exactly like a standard spam/phishing
warning from Gmail. If a deceased parent leaves a password-only
message for their children, the children will likely click "I'd
rather not" purely out of fear that they are being hacked. Relying
on out-of-band verification after the owner is dead is impossible.
This UX will likely result in a high rate of legitimate, end-of-life
secrets being abandoned by frightened recipients.
