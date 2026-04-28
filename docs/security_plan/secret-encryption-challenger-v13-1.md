# Secret Encryption — Challenger Analysis (v13.1)

> **Status:** read-only artifact. External critique of the v13 design
> (`secret-encryption-design-v13.md`). Do not edit; respond in
> subsequent design docs.

## 1. The Email Provider "DKIM Receipt" Reality (Ops/Implementation)

In §13.9.5, the isolated recovery signer requires "DKIM-signed
delivery confirmations" from the email provider as evidence
before issuing an attestation.

**The Discrepancy:** Standard Email Service Providers (ESPs like
SendGrid, Mailgun, or AWS SES) do **not** issue portable,
DKIM-signed receipts for successful deliveries. Instead, they
fire asynchronous Webhooks to an endpoint you control. These
Webhooks are typically authenticated via an HMAC signature using
a shared secret.

**The Fix:** Update the spec to reflect that the
`recovery_signer_audit_log` must capture the raw ESP Webhook
payload alongside its HMAC signature. The isolated recovery
signer must possess a read-only copy of the ESP's webhook secret
to independently verify the HMAC signature of the delivery event
before trusting it.

## 2. iOS Detection `navigator.platform` Deprecation (UX/Implementation)

In §7.12.2, the Wake Lock fallback relies on
`navigator.platform === 'MacIntel'` to detect modern iPads
masquerading as desktop Macs.

**The Discrepancy:** The `navigator.platform` property is
officially **deprecated** in modern web standards and is
increasingly unreliable or hidden by anti-fingerprinting privacy
features (especially in WebKit/Safari).

**The Fix:** Update the code snippet to utilize
`navigator.userAgentData` where available, combined with a
broader feature-detection fallback (like checking for touch
capability `ontouchstart` in window alongside Apple-specific
vendor properties), rather than relying strictly on the
deprecated platform string.

## 3. VLBM Chain Bundle Self-Containment (Ops/Latency)

In §7.9.3, the delivery bundle verifies the lineage chain. You
wisely introduced a "chain bundle" provided by the server to
reduce latency.

**The Discrepancy:** The spec notes the bundle "fetches the CT
log entry... from the separate-origin CT log" and then later
says it verifies the lineage "using the chain bundle".

**The Fix:** To strictly meet latency budgets on mobile networks,
explicitly clarify that the server-provided chain bundle must be
**entirely self-contained**. It should include the current
signed map head, every intermediate log entry, and all necessary
cryptographic inclusion/non-inclusion proofs. The client should
only make a **single outbound network request** to the VLBM
origin to fetch the pinned map head (to verify freshness),
performing all other tree math locally against the provided
chain bundle.
