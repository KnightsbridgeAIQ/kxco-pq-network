# Changelog

## 1.3.0 (2026-12-23)

Security hardening.

- **`registryUrl` and `relayUrl` must be https.** The registry's answer decides whether a revoked key is still accepted, and the licence key travels with every request. `networkConfig` accepted any `http://` URL, so a registry configured over plain http would send the licence in clear text and let anyone on the path turn "revoked" into "active". A plain-http URL is now refused with `BAD_CONFIG`, except on the loopback interface (`localhost`, `127.0.0.1`, `[::1]`), where a mock or a local node runs. The defaults were already https, so a configuration that kept them is unaffected.

## 1.2.3 (2026-12-23)

Dependencies. No change to the API or its behaviour.

- **`kxco-post-quantum` floor moves from `^1.15.0` to `^1.16.2`.** 1.16.1 refuses to sign with a `pqKid` that is not its key's fingerprint, and 1.16.2 takes `@noble/post-quantum` 0.8.1 through the NIST ACVP gate. With the floor raised, this package can no longer be installed beside an older core.
- **`fast-check` 4.11.1 to 5.0.1 (development only).** In 5.0, `fc.assert` returns a promise and the default export is gone. `test/property.test.js` now imports the namespace and awaits every assertion; without that, a property that failed would have passed unnoticed. The harness self-test, which requires a false property to fail, now awaits the rejection.
- **CI.** `github/codeql-action/upload-sarif` moves to its current pinned commit.

## 1.2.2 (2026-12-20)

Dependencies. No source file changed and the API is the same.

- `kxco-post-quantum` dependency floor moves from `^1.13.0` to `^1.15.0`, the current release. It pins `@noble/post-quantum` 0.8.0, and its own `verify` functions still return false on a signature of the wrong length.
- Development dependency fast-check 4.11.0 to 4.11.1.

## 1.2.1 (2026-10-29)

Dependencies and documentation. No source file changed and the API is the same.

- `kxco-post-quantum` dependency floor moves from `^1.6.0` to `^1.13.0`, the current release.
- SALES-SKU.md says Armature L1 verifies ML-DSA-87 and ML-DSA-65 in consensus, ML-DSA-87 at precompile `0x4b58434f00000000000000000000000000000087` and ML-DSA-65 at `0x0b`. It named ML-DSA-65 only.

## 1.2.0 (2026-10-09)

Runtime support. No change to the API or its behaviour.

**Node.js 22.12 or later is required.** `engines.node` moves from `>=20.19`
to `>=22.12`. Node 20 reached end of life on 30 April 2026. 22.12 is the
first Node 22 release that loads ES modules through `require()` without a
flag, the same property the 20.19 floor provided.

**CI tests every change on Node 22, 24 and 26.** It tested Node 20, 22 and 24 before.

**Releases are built on Node 26**, where they were built on Node 22.
Node 26 ships npm 11.20, which already carries Trusted Publishing, so the
release job no longer downloads npm 11 separately.

## 1.1.1 (2026-10-07)

Documentation. No source change.

ML-DSA-87 is the parameter set KXCO recommends for every new key, so the README,
the type declarations and SALES-SKU.md name it first wherever they name both
sets. The Security section names ML-DSA-87 beside ML-DSA-65, as the package has
handled both since 1.1.0.

`DEFAULT_ALG` stays `ML-DSA-65`. It is how a registry record with no `alg`
reads, and how `applyVerifyMode()` reads a caller that names no set. Both
predate the field, when every registered key was ML-DSA-65. It never picks the
set for a new key, and its comment now says so.

## 1.1.0
**Registry records carry the algorithm.** `KidRecord` gains `alg`, the ML-DSA
parameter set the registry holds the key under (`ML-DSA-65` or `ML-DSA-87`). A
record without the field means ML-DSA-65, since every key registered before it
existed is one, and `KeyRegistry.lookup()` returns it that way. A non-string
`alg` is a malformed record (`REGISTRY_BAD_RECORD`). New export: `DEFAULT_ALG`.

**`anchored+live` refuses a set mismatch.** `applyVerifyMode()` takes an
optional `alg`, the parameter set the caller verified the signature under. On an
active record, if that or the envelope's `alg` disagrees with the record's, the
result is invalid with the new reason `alg_mismatch` (`FAILURE.ALG_MISMATCH`).
A caller that passes neither is taken to have verified ML-DSA-65, so every
existing integration verifying an ML-DSA-65 key behaves as before. Revoked,
rotated, expired and unknown keys keep their own reasons.

## 1.0.6

Documentation. No source change.

A NOTICE file names the copyright owner, Knightsbridge Financial Ltd, trading
as KXCO, and ships in the package, so anyone who redistributes it carries the
attribution, as section 4(d) of the Apache License requires.

SALES-SKU.md gives admin@kxco.ai for commercial terms.

## 1.0.5

Documentation. No source change.

**The npm page leads with what the package proves.** The first screen now sets
out the three levels of proof, from a signature checked offline to a live
registry answer that fails closed by design, the evidence underneath and the
migration dates set by NIST, Executive Order 14412, OMB M-26-15 and the UK NCSC.

A family table maps every KXCO package to the job it does, and a new For
institutions section sets out the operated services and how to reach us. The
evidence documents are unchanged and linked from the page.

The registry section describes the live endpoint at `chain.kxco.ai/kids/<kid>`,
which answers in the shape this client reads.

Every GitHub Action in CI is now pinned by commit SHA, as the page states.

## 1.0.4

Documentation. No source change.

**ASSESSMENT.md rewritten.** The previous version led with what the package
does not do and worked back from there, which described the product as a set of
gaps and buried what it actually proves. It now states the capabilities, the
evidence behind them, and where each concern is owned across the stack.

Nothing has been softened away. Facts a buyer needs are still here, stated as
scope rather than deficiency: which package owns what, what a deployment has to
supply, and what a claim is measured against. The change is which way round they
are told.

## 1.0.3

This release carries a SLSA provenance attestation. No source change.

**`--provenance` is back on.** It was deliberately omitted while this repository
was private, because npm signs provenance only for builds from a public source
repository and a private one is refused with `E422 ... Unsupported GitHub
Actions source repository visibility`. The repository is public now, so the
constraint is gone. The flag outlived the reason for it, and 1.0.2 shipped
without an attestation it could have had.

Verify it with `npm audit signatures kxco-pq-network`. Until now the README
pointed at `kxco-post-quantum` for the provenance claim, because that was the
only package in the pair that could make it. This one makes its own from here.

## 1.0.2

Documentation and a dependency refresh. No source change.

**ASSESSMENT.md.** Where this package's boundary falls, what cryptographic
agility it has beyond what the primitives provide, and what constrains its
lifecycle. It references the `kxco-post-quantum` evidence rather than restating
it, because a second copy of a conformance claim invites the reader to count it
twice.

**`npm run evidence` now exists.** The README already told you to run it and
there was no such script, so the command failed for anyone who followed it.
The bundle records identity, this package's own tests, its SBOM, registry
signature verification, and the `kxco-post-quantum` version actually installed
rather than the range declared.

**`kxco-post-quantum` refreshed to 1.7.2**, from 1.6.0 in the previous
lockfile. Within the existing range, so no declared dependency changed. Tests
pass unchanged.

## 1.0.0

First release. This package is the boundary between what is free and what is
sold, and it exists because that boundary needed a name.

The maths stays free. `kxco-post-quantum` and `kxco-verify` are Apache-2.0,
chain-agnostic, and work with the network unplugged. Nothing here changes that.

What this adds is the answer to a question offline cryptography cannot answer:
is this key still allowed to sign, today. A signature made by a key that was
revoked an hour ago is still a perfectly valid signature, and a verifier that
only checks the maths will accept it forever.

### The three modes

- `signature` — the maths. Offline, free, no server in the path.
- `anchored` — plus an Armature L1 anchor carried by the envelope. Still no
  HTTP at verify time, so an air-gapped verifier can check it.
- `anchored+live` — plus a live registry lookup. Needs a licence.

`applyVerifyMode` does no cryptography. Each package owns its own envelope
shape and signing message, and a second definition of "valid signature" here
would be one definition too many. The caller checks the maths and hands the
outcome in.

### It fails closed

An unreachable registry makes `anchored+live` return **invalid**, not
valid-with-a-warning. A mode whose entire purpose is to catch a revoked key
must not degrade into the mode that cannot, precisely when the network is
behaving oddly — which is precisely when an attacker would arrange for it to
be.

A **JSON** 404 is treated as an **answer**, not a failure: the registry was
reached and has never heard of that key. That reports as `kid_unknown`, not
`registry_unreachable`. The distinction is the whole design.

A 404 that is not JSON is the opposite, and this was found by probing the live
endpoint rather than by reasoning about it. `https://chain.kxco.ai/kids/<kid>`
currently serves the marketing site's HTML 404 page, and an earlier draft of
this client read that as a confident "this key is unknown" — stating a fact
about a key on the strength of a misconfigured URL. The content type now
decides which of the two a 404 is.

### Caching, and what it costs

Lookups are cached by kid for `registryTtlMs`, 60 seconds by default, and
concurrent lookups of one kid collapse into a single request. **At the default,
a revoked key stays accepted for up to a minute.** That is a real limit, it is
stated in the README rather than buried, and `registryTtlMs: 0` or
`clearCache()` trades it away.

### Refusals

`chainId` is not configurable. Anything but 1111111 throws at construction:
accepting another chain would mean an anchor written elsewhere could satisfy a
KXCO verify, which is the one thing the anchor exists to prove.

A registry record whose kid does not match what was asked for is refused, using
the constant-time comparison from `kxco-post-quantum`. A status this build does
not recognise becomes `unknown` rather than passing through, so a status added
in a later release cannot fall out of the "is it active" check as though it
were active.

### Metering

`meter()` and `usageEvent()` emit structured records. They emit; they do not
aggregate, invoice, or phone home. **The licence key is never emitted in full**
— only its first 8 characters, which is enough to attribute an event and
useless to whoever reads the log. The test suite asserts a full key never
appears in a record.

### Why a separate package

`kxco-pq-sdk` already depends on `kxco-pq-attest`. Putting this module inside
the SDK and having attest import it would make a dependency cycle. It is
separate because it has to be, not for tidiness.

### Not assessed

No third party has assessed this code. `@noble/post-quantum`, reached through
`kxco-post-quantum`, has been self-audited by its maintainer only — The other Noble packages have been audited, but separately and at different times: `@noble/hashes` by Cure53 in January 2022, `@noble/curves` by Trail of Bits in February 2023, Kudelski in September 2023 and Cure53 in September 2024, and `@noble/ciphers` by Cure53 in September 2024. None of those engagements covered the post-quantum package.
