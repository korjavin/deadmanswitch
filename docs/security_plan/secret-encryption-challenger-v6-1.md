# Secret Encryption — Challenger Analysis (v6.1)

> **Status:** read-only artifact. External critique of the v6 design
> (`secret-encryption-design-v6.md`). Do not edit; respond in
> subsequent design docs.

## 1. The RP ID Subdomain Takeover (Cross-Origin Setup)

You asked if the cross-origin WebAuthn RP ID setup introduces any
attack surface.

**The Context:** To allow the owner to recover on the static
`deliver.example.com` origin using a passkey originally enrolled on
`app.example.com`, the system must use the root domain
`example.com` as the WebAuthn Relying Party (RP) ID for both
origins.

**The Breach:** WebAuthn credentials scoped to a root domain can be
asserted by any subdomain. If the organization hosts a marketing
blog (`blog.example.com`), a support forum
(`forum.example.com`), or uses a third-party SaaS mapped to a
subdomain, a vulnerability in any of those unrelated properties
compromises the encryption system.

**The Exploit:** An attacker who finds an XSS vulnerability on
`blog.example.com` can execute JavaScript that calls
`navigator.credentials.get({ rpId: "example.com" })`. Because the
PRF extension requires no server-side coordination to generate
output, the malicious script can silently derive the owner's
`K_root` if the user is tricked into interacting with the biometric
prompt on the compromised blog.

## 2. The "Forever Vulnerable" Static Bundle

You asked if the `KNOWN_BUNDLE_URLS` set needs updates per release
and how the bootstrap stays in sync.

**The Context:** The design uses content-addressable URLs for the
static delivery bundle (e.g., `/v1/<bundle_hash>/`) which are
permanently hosted so old trigger emails continue to work
indefinitely.

**The Breach:** Content-addressable clients that must live forever
mean security bugs live forever.

**The Exploit:** If a severe DOM XSS or cryptographic flaw is
discovered in `bundle-main.js` next year, you will patch it in new
releases. However, an attacker who intercepts a newly generated
delivery link can simply rewrite the URL to point to an old,
vulnerable `<bundle_hash>`. Since the old HTML, old bootstrap, and
old bundle scripts perfectly validate each other's SRI hashes and
Trusted Types, the app server has no mechanism to force the
recipient's browser to use the patched client. The attacker
exploits the recipient using your own deprecated code.

## 3. CSS Horizontal Blowout (`owner_intro` Spoofing)

You asked if `max-height: 200px` and `contain: layout style` are
sufficient on mobile, or if CSS injection could escape.

**The Context:** The `owner_intro` is constrained vertically and
structurally isolated to prevent it from pushing the
sender-identity banner off-screen.

**The Breach:** The CSS completely ignores horizontal constraints.
It lacks properties like `word-wrap: break-word`,
`overflow-wrap: break-word`, or `word-break: break-all`.

**The Exploit:** An attacker (or malicious server) can input a
4,000-character string containing absolutely no spaces. This will
cause the browser's rendering engine to blow out the layout
horizontally. On a mobile device, this horizontal overflow will
stretch the viewport or create a massive horizontal scroll area,
effectively pushing the actual question-answering UI far off-screen
sideways, allowing the attacker to simulate a fake UI in the
resulting empty space.

## 4. Artificial Lockout on Alternates (UX vs. Security False Dichotomy)

You asked if forcing owners to opt in to wrap storage just to use
alternate answers creates a wrong incentive, and if there is a
meaningful subset of users who would accept eventual immutability.

**The Context:** The design dictates that if an owner opts out of
answer wrap storage, they are mathematically locked out of changing
threshold or KDF parameters if they have alternate answers, because
the browser cannot auto-unwrap the alternates to re-encrypt them.

**The Verdict:** This is an artificial UX constraint, not a
cryptographic one. The browser could simply prompt the owner:
*"Please type your primary answer AND your alternate answers for
Question 1"* during the threshold upgrade. By refusing to build a
slightly more tedious UI for the upgrade flow, the design forces
highly privacy-conscious users to choose between typographic
forgiveness (having alternates) and maximum forward secrecy (no
wrap storage).
