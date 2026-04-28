# Secret Encryption — Challenger Analysis (v12.2)

> **Status:** read-only artifact. External critique of the v12 design
> (`secret-encryption-design-v12.md`). Companion to v12.1. Do not
> edit; respond in subsequent design docs.

This v12 iteration is a remarkably sophisticated design. Adding
the `authorized_by` provenance chain and explicitly defining the
CT log checkpoint model transforms the system into a highly
resilient, enterprise-grade architecture.

However, addressing the specific implementation realities of CT
logs, verifiable data structures, and the adversarial prompts in
your Appendix reveals a few critical cryptographic paradoxes and
client-side execution cliffs. Here is the challenge against the
v12 design, which blocks it from becoming the final consensus.

## 1. The Genesis Non-Inclusion Paradox (Cryptographic Flaw)

You asked how the bundle searches the log for "any earlier entry
with the same pseudonym" and noted it is a potentially expensive
query.

**The Problem:** It is not just computationally expensive; in
standard Certificate Transparency (RFC 6962) architecture, it is
**cryptographically impossible** for a client to verify.

**The Context:** To verify a `genesis` claim, the client bundle
must prove that *no earlier entry exists* for that
`log_pseudonym_id`.

**The Breach:** Standard CT logs use append-only Merkle trees,
which provide proofs of *inclusion* (this entry exists in the
tree). They cannot provide proofs of *non-inclusion* (no other
entry exists). If the bundle asks the app server, "Are there any
older entries?", a compromised app server will simply say, "No,"
and the bundle has no cryptographic way to prove the server is
lying.

**The Verdict:** To securely prove a genesis claim, you cannot use
a standard CT log. You must use a **Verifiable Log-Backed Map**
(like Google's Trillian Map mode or Key Transparency), which uses
a sparse Merkle tree to provide cryptographically verifiable
proofs of non-inclusion. If you stick to standard CT, the genesis
validation is entirely bypassable by a malicious server.

## 2. The Pseudonym Correlation Attack (Privacy)

You asked if the random `log_pseudonym_id` prevents mapping the
log to specific emails.

**The Context:** The system uses a random 32-byte ID for each
user's CT log entries to preserve privacy.

**The Breach:** While it prevents immediate reverse-lookup from
the DB, it enables massive OSINT correlation attacks.

**The Exploit:** If a log natively supports pseudonym-keyed
queries (which you require for the lineage check), then *anyone
in the world* can query the entire history of an anonymous
pseudonym. If an attacker knows a target was hospitalized on a
specific date (and therefore likely triggered an account
recovery), they can scan the public CT log for `recovery_flow`
events on that date. By correlating real-world events, trigger
dates, or known passkey rotation schedules, the attacker can link
the pseudonym to the human. Once linked, the attacker has a
permanent, public surveillance feed of every time that user
updates their high-security dead-man's switch.

## 3. Schema Version Downgrade Attacks (Security)

You suggested in the Appendix that the server should support old
`schema_versions` for a minimum 90-day overlap.

**The Context:** The server will accept a window of supported
versions (e.g., `v12.1` and `v12.2`).

**The Breach:** This inherently creates a downgrade attack
vulnerability if schema versions are used to enforce new security
invariants.

**The Exploit:** Imagine `v12.2` introduces a critical new
required field in the `operation_context` to fix a bypass. An
attacker executing a malicious mutation simply sets their
payload's `schema_version` to `v12.1` and omits the new field.
Because the server is in the 90-day overlap window, it accepts
the `v12.1` schema as perfectly valid, completely bypassing the
security fix deployed in `v12.2`.

**The Verdict:** If a schema bump is for a security fix,
overlapping support cannot be allowed for sensitive mutations.

## 4. Safari iOS Wake Lock Phantom Failure (UX Cliff)

You asked about the Safari iOS support status for the Wake Lock
API in 2026.

**The Problem:** The Apple ecosystem's implementation of PWA and
hardware APIs remains heavily fragmented across WebViews.

**The UX Cliff:** If a recipient opens the delivery link directly
from the iOS Mail app or Gmail app, the link opens in an in-app
browser (`SFSafariViewController` or `WKWebView`). In these
contexts, the `navigator.wakeLock.request('screen')` promise often
**resolves successfully** (tricking the bundle into thinking the
lock is active), but the host OS still forces the screen to sleep
after 30 seconds to preserve battery.

**The Result:** The recipient puts their phone down, trusting the
UI that says "we'll automatically request that your device keeps
the screen awake". The screen sleeps, the Web Worker is
frozen/killed by iOS, and the 4-minute Vault-tier threshold
operation is destroyed. The fallback message must be shown
**unconditionally** on iOS devices.

## 5. Resolution LRU Race Conditions (Operational/DoS)

You asked if the concurrent renewal cap of "max 2 active" is the
right number.

**The Context:** When a third request comes in, the server
deletes the oldest resolution and creates a new one.

**The Breach:** If an attacker sends 10 concurrent HTTP requests
for a new resolution, the server processes them simultaneously.

**The Exploit:** In a highly concurrent environment, all 10
threads query the DB, see `count = 2`, attempt to delete the
oldest, and then all 10 insert a new resolution. Unless this
specific sequence is wrapped in a strict serialized transaction
with row-level locks (e.g., `SELECT ... FOR UPDATE`), the DB
will end up with **12 active resolutions**, completely blowing
past the cap. If exploited at scale, it re-introduces the v10
database bloat vulnerability.
