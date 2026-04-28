# Secret Encryption — Challenger Analysis (v8.1)

> **Status:** read-only artifact. External critique of the v8 design
> (`secret-encryption-design-v8.md`). Do not edit; respond in
> subsequent design docs.

## 1. The Two-Assertion Substitution Attack (Defeating Deceased-Owner Protection)

You explicitly asked in the Appendix if an attacker could substitute
a different passkey's promotion assertion while keeping the PRF
assertion untouched.

**The Context:** In §7.10, the bundle performs TWO assertions: a
PRF assertion (to derive `K_root` and encrypt `new_wraps`) and a
plain WebAuthn assertion (the `promotion_assertion` to prove
identity to the server).

**The Breach:** Yes, an attacker can absolutely substitute the
promotion assertion, effectively stealing the heartbeat-reset
capability.

**The Exploit:**

1. An attacker completes the 48-hour account recovery and enrolls
   Passkey A (flagged as `enrolled_via_recovery=1`).
2. The legitimate owner realizes this, logs in, and initiates
   owner recovery using their own Passkey B.
3. The owner types the correct answers. The bundle decrypts
   `K_circle` and creates `new_wraps` using Passkey B's `K_root`.
4. The attacker (via MITM or malicious app-origin JS) concurrently
   requests a `promote_after_recovery` challenge from the server
   and signs it with Passkey A.
5. The attacker intercepts the owner's POST request to the server.
   They leave the owner's `new_wraps` intact but **swap the
   owner's `promotion_assertion` with Passkey A's assertion**.
6. **The Server's Blind Spot:** The server cannot cryptographically
   verify which passkey created the `new_wraps` (it is symmetric
   AES-GCM). The server successfully verifies Passkey A's
   assertion and clears the recovery flag for the attacker's
   passkey.

**The Verdict:** The attacker now has a fully promoted passkey and
can reset the heartbeat indefinitely, permanently disabling the
dead-man's switch without ever knowing the answers.

## 2. Supply-Chain DoS via Deploy-Time Checks

You asked if relying on `hstspreload.org` introduces supply-chain
risk.

**The Problem:** By making a synchronous call to a third-party API
(`hstspreload.org/api/v2/status`) a blocking requirement for
production deploys (§13.8.1), you have created a self-inflicted
Denial of Service vulnerability for your operations team.

**The UX/Ops Cliff:** If a critical zero-day CVE is discovered in
the delivery bundle, your team must immediately deploy a revocation
update to the `bundle_releases` table. If `hstspreload.org` happens
to be down, rate-limiting your CI/CD IPs, or returning 500s during
that exact window, your automated deployment pipeline will
hard-fail. You are physically prevented from patching your own
system because an unrelated transparency site is experiencing
downtime.

## 3. Exhaustion of the `webauthn_challenges` Table

You asked if the 60/session/min limit is sufficient to prevent
exhaustion of the challenges table.

**The Breach:** No, because session IDs are entirely
client-controlled.

**The Exploit:** An attacker writes a simple script that drops its
session cookie, sends a request to the server to establish a new
anonymous session, requests a challenge, and drops the cookie
again. By parallelizing this across a botnet or even a single
high-bandwidth connection, the attacker can generate millions of
unique sessions per minute.

**The Verdict:** Since each challenge is stored in the database
with a 5-minute TTL, the attacker will rapidly exhaust database
storage or connection pools, causing a massive DoS. Rate limiting
must be bound to IP addresses or owner IDs (for authenticated
routes), not easily-discarded session IDs.

## 4. The Thermal Throttling Lie (UX Cliff)

You asked if the upfront cost estimate for long-running mobile
operations is accurate, and what happens during thermal throttling.

**The Problem:** The design mandates computing one Argon2id
derivation to estimate the total time for the remaining chunked
derivations.

**The UX Cliff:** Modern mobile CPUs employ aggressive "burst"
clock speeds for the first few seconds of a heavy workload before
severely thermal-throttling to prevent overheating. The first
derivation might take 0.8 seconds, leading the UI to estimate
"approx. 38 seconds remaining" for 48 derivations. However, by
derivation 10, the CPU throttles. Derivations 10 through 48 now
take 4 seconds each. The UI will sit at "20 seconds remaining" for
three minutes. The user will assume the background Web Worker has
silently crashed, and they will force-refresh the page, abandoning
the vital KDF security upgrade.

## 5. IndexedDB Ephemerality in Incognito Mode

You asked if IndexedDB resume relies entirely on the same browser
session/origin and if that is acceptable.

**The Problem:** While acceptable for normal browsing, users
dealing with high-security operations (like modifying Vault-tier
secrets) frequently use Private/Incognito windows to prevent
leaving local traces.

**The UX Cliff:** In Incognito mode across most modern browsers
(especially Safari and Chrome), IndexedDB is strictly memory-backed
and heavily quota-limited. If the 4-minute operation saturates the
aggressive Incognito memory quota, the browser will silently evict
the database, or simply crash the Web Worker. When the user tries
to resume, the state is entirely gone despite the UI promising it
would be saved.
