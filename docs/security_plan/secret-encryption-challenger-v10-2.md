# Secret Encryption — Challenger Analysis (v10.2)

> **Status:** read-only artifact. External critique of the v10 design
> (`secret-encryption-design-v10.md`). Companion to v10.1. Do not
> edit; respond in subsequent design docs.

## 1. The `wrap_kind` Schema Mismatch (Logic Error)

You explicitly asked in the Appendix to confirm if the server has
read access to `threshold_n` and `alternates_for_question_N` for
the bounds checking in §7.10 step f.4.

**The Context:** The server validates the `wrap_kind` string
against the rule: `1 ≤ N ≤ threshold_n`.

**The Breach:** The schema does not enforce `question_index` to be
strictly sequential without gaps. If an owner creates a circle
with 4 questions, then later uses the §7.12.2 destructive
operation to remove question 2, the remaining indices in the
database are 1, 3, and 4. The total number of questions
(`threshold_n`) is now 3.

**The Exploit:** During recovery, the browser submits
`wrap_kind: "answer:4:alt:0"`. The server applies the validation
rule `4 ≤ 3` (since `threshold_n` is 3). The validation fails, the
request is rejected, and the owner is permanently locked out of
recovering their wraps because the server's validation logic
assumes a contiguous sequence that the database schema does not
guarantee. The server must validate `N` against the exact
`question_index` set returned by querying `circle_questions`, not
a simple `< n` integer bound.

## 2. The `go-webauthn` Double-Decode Trap (Implementation Cliff)

You asked to verify how the `go-webauthn` library exposes
`clientDataJSON.challenge`.

**The Problem:** The design explicitly specifies the server lookup
logic as: `incoming_challenge_bytes =
base64url_decode(clientDataJSON.challenge)`.

**The Implementation Cliff:** In the standard `go-webauthn`
package, when you call `webauthn.FinishLogin()`, the library
parses the raw JSON and **automatically decodes** the base64url
challenge into a standard Go `[]byte` array. If your backend
engineers strictly follow the v10 spec document and attempt to
`base64url_decode` the value that the library hands them, the
decoding will fail (or return garbage bytes), and **100% of
WebAuthn assertions will be rejected in production**. The spec
must be adjusted to match the library's internal parsing
behavior.

## 3. CGNAT CAPTCHA API Blackout (UX)

You asked about the UX impact of the CAPTCHA fallback for the
recipient delivery flow.

**The Context:** Anonymous routes exceeding 500/min per IP trigger
a CAPTCHA fallback. The delivery flow begins when the static
bundle issues an anonymous `POST /v1/begin/<token>` to the app
server.

**The UX Cliff:** If a recipient is on a large corporate or
university network (sharing a CGNAT IP) that hits the threshold,
the app server will return an HTTP 429 or 403 with a CAPTCHA
requirement. However, the static bundle making this request is
expecting a JSON response containing cryptographic material. The
client-side bundle has no UI programmed to intercept an API-level
CAPTCHA challenge, render the HTML/iframe for the user to solve
it, and resubmit the token. The bundle will simply throw a generic
network error, and the non-technical recipient will have no idea
how to proceed, effectively breaking the dead-man's switch for
institutional IP addresses.

## 4. Resolution Auto-Renewal Table Bloat (DoS)

You asked if the auto-renewal of resolutions opens any new attack
surface, noting the 30/min rate limit.

**The Context:** When the bundle issues
`POST /v1/begin/<token>` with an expired or missing resolution,
the server transparently creates a fresh resolution.

**The Breach:** The spec dictates creating a fresh resolution, but
it does not specify aggressively deleting the old unconsumed
resolution for that specific token.

**The Exploit:** An attacker with a stolen link can script a loop
to hit the endpoint 29 times per minute. Each request generates a
new active resolution with a 30-minute TTL. Over 24 hours, a
single attacker can generate ~41,000 active, unconsumed resolution
rows in the database. If distributed across just a few tokens or
IPs, this will rapidly bloat the `bundle_resolutions` table,
causing index degradation and slowing down legitimate delivery
queries before the 1-minute cron cleanup job can catch up with the
sheer volume of TTL-valid rows.

## 5. Shared Device Plaintext Leak (Privacy)

You asked if removing IndexedDB encryption-at-rest meaningfully
expands the adversary's capability.

**The Problem:** The derived Argon2id results are stored in
plaintext in IndexedDB with a 1-hour TTL.

**The UX Cliff:** While a remote attacker is out of scope, a local
attacker on a shared family computer or a public library terminal
is a highly realistic threat model for vulnerable users. If an
owner begins a 4-minute Vault-tier threshold upgrade, gets
impatient, and simply closes the browser tab without clicking
"Discard", the exact Argon2id derivations of their highly personal
answers sit in plaintext in the browser profile for a full hour.
The next person to sit at that computer and open Developer Tools
has direct access to the cryptographic keys necessary to bypass
the circle's threshold.
