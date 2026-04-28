# Secret Encryption — Challenger Analysis (v7.1)

> **Status:** read-only artifact. External critique of the v7 design
> (`secret-encryption-design-v7.md`). Do not edit; respond in
> subsequent design docs.

## 1. The Bundle Revocation DoS (Dead-Man's Switch Killer)

The introduction of server-side bundle revocation explicitly breaks
the primary use case of the platform.

**The Breach:** The `valid_until` window defaults to 90 days after
release. If a bundle expires, the server returns an HTTP 410 Gone
and instructs the recipient to *"contact the sender to generate a
new link"*.

**The Scenario:** A dead-man's switch is designed to trigger months
or years after the owner is incapacitated. If an owner dies, and
the inactivity scheduler fires 6 months later, the trigger email
will contain a link with a `bundle_hash` pointing to an outdated,
expired bundle release. When the legitimate recipient clicks the
link, they are denied access. Because the sender is deceased, they
cannot generate a new link. The cryptographic data is permanently
lost due to lifecycle expiration.

## 2. Credential ID Spoofing for Recovery Promotion

You asked in the Appendix if the bundle could lie about the
credential ID. The answer is yes, and it breaks the deceased-owner
protection.

**The Context:** To clear the `enrolled_via_recovery` flag on a
passkey, the static delivery bundle POSTs the
`promoted_passkey_credential_id` to the app server upon successful
canary verification.

**The Breach:** The app server relies entirely on this
client-provided string to identify which passkey to promote. It
lacks cryptographic proof connecting the ID to the passkey that
actually performed the PRF assertion.

**The Exploit:** An attacker completes the 48-hour account recovery
and enrolls Passkey A (flagged as recovery). The legitimate owner
realizes this, regains access, and completes recovery themselves,
enrolling Passkey B. The owner uses Passkey B to answer questions
and restore their circles. An attacker with network MITM
capabilities or compromised server JS can intercept the POST
request and **replace Passkey B's credential ID with Passkey A's
ID**. The server unknowingly promotes the attacker's passkey,
granting them full ability to reset the heartbeat and permanently
pause the dead-man's switch.

## 3. QR Pairing Deadlock (UX)

You asked if forbidding non-PRF-primary pairing blocks any
legitimate flows.

**The Problem:** Requiring the primary device to have a PRF-capable
passkey to initiate QR pairing creates a massive onboarding trap.

**The UX Cliff:** If a user registers their account on an older
mobile phone that lacks PRF support, the system instructs them to
"first add a PRF-capable passkey". If the user's only PRF-capable
authenticator is a USB-A hardware key (like a YubiKey), and their
phone only has a USB-C port, they are physically unable to attach
it. They likely intended to use the QR flow to pair their laptop
(which has USB-A ports) to register the key. By blocking the QR
flow, you force them to abandon the seamless pairing process and
execute a manual, disjointed login on the secondary device.

## 4. The "4-Minute Thermal Throttle" on Vault Alternates (UX)

You asked if computing 48 Argon2id derivations for an opt-out owner
is acceptable for a rare maintenance operation.

**The Problem:** The v7 design removes the alternate-answer lockout
by forcing opt-out owners to re-type all primary and alternate
answers during a threshold or KDF change.

**The UX Cliff:** For an `n=8` circle with 5 alternates each, the
Web Worker must process 48 Argon2id derivations. On the Vault tier
(256 MiB memory, time=6), this will saturate a mobile CPU for
several minutes.

**The Verdict:** While it is a rare operation, saturating a mobile
device's memory and CPU for ~4 uninterrupted minutes will cause
extreme thermal throttling and battery drain. Because the user
receives no incremental progress feedback during an atomic
threshold change, they will inevitably assume the application has
crashed and force-quit the browser, preventing them from
performing vital security maintenance.
