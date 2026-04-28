# Secret Encryption — Challenger Analysis (v5.1)

> **Status:** read-only artifact. External critique of the v5 design
> (`secret-encryption-design-v5.md`). Do not edit; respond in
> subsequent design docs.

## Hard Blockers

### QR-paired passkeys can reset heartbeat before they can decrypt anything

QR enrollment creates a normal passkey with `enrolled_via_recovery
= 0` (line 506), but wraps may be deferred until later (line 512).
§7.14 says PRF assertion on any non-recovery passkey updates
heartbeat (line 890). So a QR-token thief can enroll a
heartbeat-capable passkey that cannot decrypt circles but can keep
the owner "alive." Add a `wraps_ready` / `heartbeat_eligible`
state, and only clear it after wraps exist for all active circles
or after answer verification.

### QR pairing is bearer-token account enrollment

The QR URL alone authorizes adding a passkey to the account
(line 480, line 502). A malicious extension, camera app, screen
share, or nearby observer gets a 5-minute enrollment capability.
Require primary-device confirmation after the secondary displays a
short code/device info, or require the secondary passkey
enrollment to remain pending until the primary approves it.

### Account-wide recovery promotion is too broad

§7.14.3 clears `enrolled_via_recovery` on **all** recovery-enrolled
passkeys after one canary-verified answer flow (line 906). If an
attacker enrolled one recovery passkey and the real owner later
enrolls another, one legitimate answer proof promotes the
attacker's passkey too. Promotion should be per passkey, or at
least only for passkeys present in the same authenticated recovery
session/device context.

### "Lost single passkey" recovery wording is contradictory

Goal #5 says loss of a single passkey is recoverable via backup or
answer recovery (line 77), but tombstoning refuses removal of the
only active passkey (line 550) and account recovery is for **lost
all passkeys** (line 772). Clarify the actual path when the user
loses their only passkey but still has password/email.

## Security / UX Challenges

Mandatory PRF passkey support is a product risk. The design now
depends on PRF-capable authenticators at registration (line 438).
Before implementation, verify current browser/platform support and
define fallback messaging for users whose device passkey works for
login but not PRF.

Default-on `answer:N` wraps change the threat model. This is
pragmatic, but it means a malicious owner-session JS event that
obtains `K_root` can decrypt not only `K_circle`, but also
normalized answers for future social/OSINT reuse (line 611). The UI
should explain this as "maintenance convenience with additional
exposure," not just "recommended."

Owner recovery uses the delivery bundle "for the owner." §7.10 says
the delivery bundle is loaded for owner recovery (line 756). Make
sure this runs on the static delivery origin, not the app origin,
otherwise answer entry during recovery regains the
malicious-app-JS exposure that earlier versions tried to reduce.

CSP with Trusted Types may break the stated bootstrap behavior.
§13.1 adds `require-trusted-types-for 'script'` (line 1000). If the
bootstrap dynamically appends scripts, error UI, or any HTML
strings, specify the Trusted Types policy or require DOM API
construction only.

Public-key fetch caveat remains the main unsolved integrity hole.
V5 is honest about it (line 1040). If you want V5 to be the
implementation target, I'd explicitly label CT-style public-key
logging as the likely V6 priority, not just an open question.
