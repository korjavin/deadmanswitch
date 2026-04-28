# Secret Encryption — Challenger Analysis (v2.1)

> **Status:** read-only artifact. External critique of the v2 design
> (`secret-encryption-design-v2.md`). Do not edit; respond in subsequent
> design docs.

## 1. The Adaptive Argon2id Benchmark Manipulation (Downgrade Attack)

You asked if a malicious owner-side script could manipulate the
adaptive Argon2id benchmark.

**The Breach:** Yes. The benchmark runs entirely in the browser
(step 5 of §7.3) to pick the highest tier that completes in <1.5s.
If an attacker has compromised the app origin (malicious-server-JS),
they control the JavaScript executing the benchmark. The attacker's
script can artificially delay the benchmark or simply hardcode it to
always return the lowest tier (`time=3, memory=64 MiB, threads=1`)
regardless of the device's actual capabilities. The owner, seeing no
explicit warning because the UI suppresses it during "normal"
creation, will unknowingly create a weak circle.

**The Verdict:** Relying on client-side performance timing for a
security parameter choice is fundamentally vulnerable if the client
environment is untrusted. The server should ideally enforce a strict
floor or require explicit owner confirmation of the chosen
parameters.

## 2. The Manifest Re-signing Friction (UX/Security Tradeoff)

You asked if the UX cost of re-signing the manifest on every secret
addition (§7.4) is too high.

**The Problem:** Adding a new secret requires the owner to perform a
WebAuthn assertion to re-sign the manifest because
`linked_secret_ids` must be updated. If an owner is migrating 50
passwords into the system one by one, they will be prompted for
their passkey 50 times. While batching is suggested as a mitigation,
users often add secrets incrementally over time. This high friction
will likely cause users to fall back to the "Password-only mode"
just to avoid the constant prompts, thereby severely degrading their
overall security posture.

## 3. The Tombstone Deletion Window vs. Inactivity Scheduler Sync

You asked if 30 days is the right number for the tombstone deletion
window (§7.14) relative to typical inactivity grace periods.

**The Problem:** The design states that a destroyed circle enters a
30-day "pending-delete" window where the scheduler continues to
fire. However, if the owner's chosen inactivity trigger is longer
than 30 days (e.g., "email my recipients if I am inactive for 6
months"), an attacker who compromises the account and answers the
questions can initiate the delete. The 30-day window will expire,
and the circle will be permanently purged months before the
inactivity scheduler was supposed to fire. The legitimate recipients
will receive the "sender has initiated deletion" notification, but
they will have no way to access the actual secrets because the
trigger hasn't happened yet.

**The Verdict:** The `delete_pending_at` window must be dynamically
sized to be greater than or equal to the owner's configured
inactivity threshold. A static 30 days breaks the dead-man's switch
if the trigger is long.

## 4. Combinatorial Search Performance on Vault Mode

You asked about the realism of the in-browser combinatorial search
on mobile devices for `n=8, k=5` Vault-mode circles.

**The Problem:** The worst-case scenario isn't just `C(8,5) = 56`
Shamir reconstructions. If a user provides answers with typos, the
search continues as they correct them. If a user enters 8 answers,
realizes 4 are slightly misspelled, and starts editing them one by
one, the Web Worker is constantly trying to recompute the Argon2id
derivations for the new strings and then immediately testing all
new `C(8,5)` permutations. While Argon2id is cached, the constant
churn of editing on a mobile processor (especially if they hit the
tier-mid or tier-high KDF parameters) will lead to severe UI
freezing, battery drain, and thermal throttling, creating a
terrible user experience precisely when they are likely stressed or
confused.

## 5. `last_legit_activity_at` Ambiguity

You asked what counts as "legit activity" for passkey-asserted
operations vs answer-asserted vs neither.

**The Problem:** The design states that the inactivity scheduler
updates `last_legit_activity_at` only on passkey- or answer-asserted
operations. This creates a massive UX trap. If an owner logs in
(using their password), views their dashboard, organizes their
secrets into folders (assuming such a feature exists outside of
encryption), but doesn't explicitly trigger a passkey assertion
(like adding a new secret to a signed circle) or type answers, the
system considers them "inactive." Their dead-man's switch could
trigger while they are actively using the platform daily for
non-cryptographic tasks.
