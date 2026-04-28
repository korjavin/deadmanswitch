# Secret Encryption — Challenger Analysis (v1.1)

> **Status:** read-only artifact. External critique of the v1 design
> (`secret-encryption-design-v1.md`). Do not edit; respond in subsequent
> design docs.

## 1. The Manifest Verification Hole (Recipient Substitution)

The design attempts to stop a Hot RCE attacker from substituting a
recipient by having the owner sign a `manifest_json`.

**The Breach:** The delivery bundle fetches the owner's public key
directly from the app server (step 2f). If an attacker has Hot RCE on
`app.example.com`, they can completely bypass this protection. The
attacker changes the recipient email to their own, generates a fake
manifest, signs it with their own passkey, and configures the
compromised server to return the attacker's public key when the
delivery bundle asks for it.

**The Verdict:** Without an external anchor of trust (like the
Certificate-Transparency-style log mentioned as future work), the
manifest signature is purely security theater against a live RCE.

## 2. Account Recovery vs. The Deceased Owner (Denial of Service)

The account recovery flow requires a 48-hour delay and notifies the
owner so they can cancel it. You asked to consider the scenario where
the attacker controls the primary email and the owner is dead.

**The Breach:** The inactivity scheduler takes weeks to fire. If the
owner dies, an attacker who compromises their email can immediately
initiate account recovery. Since the owner is dead, they will not
click the cancel link. After 48 hours, the attacker confirms the
recovery and enrolls a new passkey. While the attacker still doesn't
know the answers and therefore cannot read the secrets (a win for
confidentiality), they do have the ability to explicitly "revoke
pending deliveries" or "delete the circle entirely".

**The Verdict:** This is a permanent Denial of Service (DoS). The
attacker can silently destroy the dead-man's switch before the
legitimate recipients ever get their emails.

## 3. Argon2id Defaults & Express Mode Vulnerability

You asked if the Argon2id defaults (`time=4, memory=64 MiB,
threads=1`) are defensible against offline brute force.

**The Breach:** For a well-resourced attacker with a stolen database,
64 MiB of memory per hash is trivial to parallelize on modern GPU
clusters. The security relies entirely on the multiplicative cost of
guessing `k` answers: `2^(k × min_entropy) × Argon2id_cost`. However,
the "Express mode" defaults to `k=2`. If an owner uses Express mode
with two relatively weak questions (e.g., "What city did we meet in?"
+ "What is my cat's name?"), the combined entropy might be under 30
bits.

**The Verdict:** `2^30` hashes at 64 MiB is absolutely crackable
offline by a dedicated adversary. The baseline memory parameter
should ideally be higher, or dynamic based on the owner's device
capabilities at creation.

## 4. UX Failure Mode: The Combinatorial Frustration

The v1 design brilliantly removes the per-share auth tag, meaning the
recipient gets no per-question feedback, only a single binary
success/fail based on the canary.

**The Problem:** In a Standard mode setup (`n=6, k=4`), the recipient
types 6 answers. If the canary fails, the UI simply says: "Not enough
correct answers yet — review and try again".

**The Verdict:** The recipient now has to guess which of their
answers is wrong. If they are highly confident in 3 answers but
slightly fuzzy on the other 3, they will have to try various
permutations of spelling, synonyms, or alternate memories without any
clue if they are getting warmer or colder. This combinatorial
explosion of guessing will likely lead to extreme frustration and
abandonment.

## 5. Missing AAD on Shamir Shares

You requested an adversarial review of the AAD formats.

**The Breach:** The `circle_envelopes` (which hold the Shamir shares)
are encrypted using AES-CTR. AES-CTR has no authentication tag and
accepts no AAD. While the overall reconstruction is protected by the
AES-GCM canary, the shares themselves are entirely malleable. A MITM
or DB thief could theoretically flip bits in the CTR ciphertext,
which predictably flips bits in the underlying share.

**The Verdict:** While Shamir reconstruction will likely just result
in garbage that fails the canary check, leaving ciphertext malleable
is generally an anti-pattern. If two different envelopes happen to
use the exact same normalized answer (and thus the same KDF output),
a lack of AAD binding the share specifically to its `question_index`
and `circle_id` could theoretically allow an attacker to swap shares
across envelopes.
