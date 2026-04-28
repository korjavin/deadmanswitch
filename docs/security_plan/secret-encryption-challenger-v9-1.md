# Secret Encryption — Challenger Analysis (v9.1)

> **Status:** read-only artifact. External critique of the v9 design
> (`secret-encryption-design-v9.md`). Do not edit; respond in
> subsequent design docs.

## 1. The `wrap_kind` AAD Substitution Attack (Security)

You successfully closed the `passkey_id` substitution attack by
forcing the server to construct the AAD using the cryptographically
verified credential ID. However, you left a similar substitution
vector open on the `wrap_kind` field.

**The Context:** In §7.10 step 6e/f, the client submits an array
of `new_wraps`, each containing a `wrap_kind` (e.g., `K_circle` or
`answer:1:alt:0`) and the corresponding ciphertext.

**The Breach:** If the server dynamically constructs the expected
AAD for AEAD verification by trusting the `wrap_kind` string
provided in the JSON payload, an attacker can manipulate the
database state.

**The Exploit:** An attacker intercepts the owner's valid POST
request during recovery. The attacker swaps the JSON `wrap_kind`
labels — relabeling the `K_circle` ciphertext as
`answer:1:alt:0`. The server reads the attacker's modified JSON,
constructs the AAD using `"answer:1:alt:0"`, and the AES-GCM
verification succeeds (because the attacker didn't change the
ciphertext, they just gave the server the matching label to build
the AAD).

**The Result:** The server stores the highly sensitive `K_circle`
under the guise of an answer alternate. Later, the owner's browser
fetches this wrap, decrypts it, and potentially displays the raw
`K_circle` bytes in the UI, thinking it is just recovering a typed
answer.

## 2. The CGNAT / Corporate Rate-Limit Blackout (DoS / UX)

You asked if the multi-axis rate limits are reasonable.

**The Problem:** A limit of 100/min per IP for challenge issuance
and 10/min for anonymous session creation per IP is fatally low
for the modern internet.

**The UX Cliff:** Mobile networks (via Carrier-Grade NAT) and
large corporate/university networks routinely route hundreds or
thousands of users through a single public IP address. If one
attacker (or even just a few legitimate users) on a university
Wi-Fi network requests challenges, they will instantly hit the
100/min cap. This will trigger HTTP 429s for every other user on
that network, completely blacking out their ability to log in,
recover accounts, or trigger dead-man switches.

## 3. The Tab-Restore Resolution Death (UX Cliff)

You specifically asked what happens if the recipient closes the
tab between the redirect and the Begin click, noting the resolution
sits unconsumed for 5 minutes.

**The Problem:** Mobile browsers aggressively suspend and unload
background tabs to save memory.

**The UX Cliff:** A recipient clicks the link in their email, is
redirected, and the static pre-Begin page loads. They get a text
message, switch apps, and return 10 minutes later. The browser
reloads the suspended tab from the URL
`.../v1/<hash>/?token=X&r=<resolution>`. The user clicks "Begin".
The server looks up the resolution ID, sees it has expired (past
the 5-minute TTL), and fails the request.

**The Result:** The UI displays a terminal error. The user has no
"Refresh" button that regenerates a resolution, because the
resolution generation only happens at the `/d/<TOKEN>` endpoint.
Non-technical recipients will assume the link is permanently
broken and abandon the delivery.

## 4. Incognito Heuristic False Positives (UX/Accessibility)

You asked if the 200 MiB quota heuristic for detecting Incognito
mode has edge cases.

**The Problem:** It will trigger massive false positives on
low-end devices.

**The UX Cliff:** The system relies on
`navigator.storage.estimate().quota < 200 * 1024 * 1024` to warn
users about Incognito mode. However, cheap Android devices (which
are explicitly the target for your "cross-device handoff" feature)
often have entirely full storage disks. Browsers dynamically
calculate the quota based on available system disk space. A user
on a cheap mobile phone in a standard, non-Incognito tab will
constantly be hit with the alarming warning: *"You're using
Private/Incognito mode... you'll lose progress"*. This trains
users to ignore security warnings.

## 5. Preflight Manifest TTL Bypass (Ops/Security)

You asked how the ops signing key is managed and noted the 24-hour
TTL on the preflight manifest.

**The Breach:** The server only verifies the `expires_at > now`
condition at server startup.

**The Exploit:** If a server starts up when the manifest is 23.9
hours old, it successfully validates and begins serving traffic.
Ten minutes later, the manifest expires. Because the design
specifies no live external calls and only checks the file on
startup, that server instance can run for months without ever
re-validating the preflight checks. If an admin intended to revoke
a deploy by letting the preflight manifest expire, the running
instances simply ignore the expiration, completely bypassing the
intended 24-hour supply-chain security limit.
