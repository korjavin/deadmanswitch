# Secret Encryption — Challenger Analysis (v4.2)

> **Status:** read-only artifact. External critique of the v4 design
> (`secret-encryption-design-v4.md`). Companion to v4.1. Do not edit;
> respond in subsequent design docs.

## 1. The "Heartbeat Reset" Loophole (Defeating Account Recovery Protection)

The design attempts to stop an attacker who has taken over a deceased
owner's account from pausing the dead-man's switch.

**The Context:** The design states that a new passkey enrolled via
the recovery flow is explicitly flagged as "recovery-authenticated"
and does not update `last_heartbeat_at`.

**The Breach:** The document also specifies that the **first normal
use** of this new passkey (like creating a circle or adding a
secret) will trigger a heartbeat reset.

**The Exploit:** An attacker completes the 48-hour recovery on a
dead owner's account and enrolls a passkey. To bypass the
protection, the attacker simply creates a brand-new, dummy circle,
which qualifies as a "normal credential-asserted operation". The
server immediately updates `last_heartbeat_at`, successfully
delaying the delivery of the legitimate circles. The dead-man's
switch is defeated.

## 2. The "All-n" Threshold Lockout (Breaking the Promise of Shamir Secret Sharing)

You specifically asked in the Appendix if requiring all `n` answers
for threshold/KDF changes creates a lockout scenario.

**The Context:** In §7.14.2, changing the threshold `k` or the KDF
parameters requires the owner to type all `n` answers. This is
required because the browser needs to regenerate every `H_i` to
re-encrypt every new share.

**The Problem:** This fundamentally breaks the UX promise of
`k`-of-`n` threshold sharing, which exists precisely so users only
have to remember `k` items.

**The UX Cliff:** If an owner creates a Vault mode circle (`n=8,
k=5`) and remembers 7 answers but forgets 1, they can perfectly
decrypt their secrets because they exceed the threshold. However,
because they lack the 8th answer to satisfy the "All n" requirement,
they are permanently locked out of upgrading their KDF parameters,
lowering their threshold, or performing vital security maintenance.

## 3. CSS Keylogging on the Static Origin

You asked if the CSP correctly prevents scripts other than the
bootstrap from loading.

**The Context:** The bootstrap mechanism uses a strict
Content-Security-Policy (CSP) to prevent the execution of
unauthorized scripts, defining `style-src 'self'` in the policy.

**The Breach:** While the design explicitly notes that Subresource
Integrity (SRI) and CSP catch script modification, it leaves a
massive blind spot for CSS-based attacks.

**The Exploit:** An attacker with a partial CDN compromise could
alter a stylesheet (allowed by `style-src 'self'`). Using advanced
CSS attribute selectors (e.g.,
`input[value$="a"] { background-image: url(...) }`), the attacker
can track keystrokes and exfiltrate typed answers to an external
server **without executing a single line of JavaScript**. Unless
SRI is strictly enforced on `<link rel="stylesheet">` tags as well,
the answers are compromised.

## 4. Visual Spoofing via owner_intro

You asked what happens if a malicious server presents Unicode
trickery in the `owner_intro`.

**The Context:** The design specifies that `owner_intro` is rendered
as plain text via `textContent` to prevent HTML injection. It also
dictates that a sender-identity banner is displayed above this
intro.

**The Breach:** Because the manifest JSON (including the intro) is
strictly canonicalized but explicitly **not** sanitized for
malicious Unicode, an attacker can weaponize control characters.

**The Exploit:** A malicious server (or a compromised owner account
writing the intro) could craft an `owner_intro` containing massive
block-padding or Right-to-Left Override (RTLO) characters. This can
be used to push the legitimate identity banner completely off-screen,
replacing it visually with spoofed ASCII-art banners that trick the
recipient into trusting a malicious payload or visiting a typed-out
URL.
