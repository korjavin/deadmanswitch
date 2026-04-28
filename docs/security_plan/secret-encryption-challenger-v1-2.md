# Secret Encryption — Challenger Analysis (v1.2)

> **Status:** read-only artifact. External critique of the v1 design
> (`secret-encryption-design-v1.md`). Companion to `v1-1`. Do not edit;
> respond in subsequent design docs.

## Hard Blockers

### Password-only mode cannot produce a signed manifest

§7.3 requires a WebAuthn assertion to sign `manifest_json` (line 415),
but password-only mode only skips owner-wrap creation (line 589). A
user with no passkey has no way to sign the manifest, so recipient
delivery integrity is undefined. Either password-only circles cannot
use manifest protection, or you need a separate owner signing key
story.

### Creating wraps for every enrolled passkey is not possible from one active K_root

`K_root` is per-passkey (line 127), but §7.3 says one PRF call, then
"for each enrolled passkey" create wraps (line 419). The active
passkey's `K_root` cannot derive keys decryptable by other passkeys.
You need either one PRF ceremony per passkey, or create wraps only
for the active passkey and later backfill when other passkeys are
used.

### Deleting passkeys can break future delivery verification

Manifests store `signing_passkey_id` (line 246), and delivery fetches
that public key (line 504). But passkey removal deletes the passkey
row (line 484). If the signing passkey is removed, old manifests may
become unverifiable. Tombstone passkeys and retain verification
public keys forever, or copy the signing public key/material needed
for verification into the circle manifest record.

### The manifest does not bind enough displayed/cryptographic data

It signs recipients, params, version, indices, and canary nonce
(line 410), but not question text, question type, salts, envelope
hashes, alternate counts, or linked secret IDs. A compromised app
API serving the clean delivery bundle can rewrite question text/types
and cause failure or social-engineer the recipient via owner-looking
prompts. The bundle should only display question text that is covered
by the owner signature.

### Attempt-counting contradicts "answers never leave browser"

§7.8 says the bundle never sends answers or derived values to the
server (line 539), but §7.13 says every POST of answers increments
attempts (line 676). If the POST is just "attempt happened," say
that. Also acknowledge malicious clients can skip it, so it is
UX/accounting, not a security boundary.

## Security Challenges

The `K_root` design has broad blast radius. One malicious owner-session
JS event can exfiltrate deterministic `K_root` (line 369) and decrypt
all current owner-wraps for that passkey, plus future wraps if the
root never rotates. This is acknowledged generally, but the
persistence deserves explicit treatment.

The AAD examples are too thin. `wrapped_K_S` lacks `owner_id`;
`canary` lacks `threshold_k`, `kdf_params`, and question-set identity;
`owner_wrap` lacks `owner/version`. UUIDs reduce practical
substitution risk, but the design asks AAD to carry context, so
include all stable identity and version fields.

Storing delivery tokens as plaintext is avoidable. DB theft already
gives offline ciphertexts, but plaintext tokens let an attacker
mutate delivery state or impersonate opens. Store only a token hash.

The "cost is `2^(k × min_entropy)`" framing (line 148) is still
optimistic shorthand. Attackers target the easiest `k` questions,
alternates reduce entropy, and OSINT correlation makes answers
non-independent. I'd phrase this as a target model, not an expected
guarantee.

## UX / Reliability Traps

`active → opened` on first GET (line 670) will be hit by mail
scanners, link previews, and security tools. That can shrink the
recipient window before a human sees it. Delay "opened" until an
explicit user gesture or first API fetch from the bundle, and still
expect scanners.

"I've saved them" controls `consumed` (line 537). Many recipients
will close the tab without clicking it, leaving the token usable for
24h. Consider auto-consuming after successful decrypt plus offering
a short grace/export window.

Permissive date parsing is dangerous UX (line 763). `10/05` is
locale-dependent; including or omitting year changes canonical
output. For recovery secrets, deterministic boring inputs beat
clever parsing.

Express mode `k=2,n=3` (line 850) is likely too weak for anything
called "secret encryption." If you keep it, visually label it as
weak/convenience, not just "lower-stakes."

## One Correction To §13

The OPAQUE deferral says DB compromise lets the attacker simulate the
server (line 931). That is only necessarily true if the OPAQUE/OPRF
server secret is also in the DB. If kept in an env secret, HSM, or
separate service, PAKE can improve DB-theft resistance too, at the
cost of reintroducing server-held key material. The tradeoff is
valid, but the rationale should be more precise.
