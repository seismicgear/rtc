# Post-quantum migration roadmap: rtc

**Review date:** December 4, 2026, America/Denver.  
**Repository:** seismicgear/rtc.  
**Consolidation branch:** `release/consolidated`.  
**Source inspected:** [`99a9202cc4a142e3747b5b9a5e5e211eaed441fc`](https://github.com/seismicgear/rtc/commit/99a9202cc4a142e3747b5b9a5e5e211eaed441fc).  
**Execution revision:** December 5, 2026. Complete the implementation and required verification below.

## Execution

Implement this repository through compilation, tests and its authorized runtime workflow before advancing to unrelated work. Inspect the files needed for the current change and follow immediate dependencies as they are reached. Enter another repository only to implement a dependency this change needs, then return.

Reproduce failures, repair their cause and rerun the failing operation using existing authorized resources. Keep compiler errors, native bindings, toolchain setup and provider integration in the active task until they work. A checkpoint or dependency label never substitutes for the repair.

Use the specified cryptographic profile. Resolve implementation questions in source or a focused experiment, then continue the code. Preserve the required security, recovery and performance tests. Publish through existing branch policy and preserve custody, tenant isolation, owner Stop and spending controls. Report the changed commit, actual check result and next executable action concisely.


## Objective and preserved architecture

Maintain this owned dependency fork of webrtc-rs/rtc as the existing Rust protocol engine. Its custom DTLS implementation is the critical migration seam; a rustls dependency change alone cannot add a PQ handshake. Preserve upstream attribution, deterministic protocol state, parser limits, retransmission/replay handling and downstream interoperability. Do not advertise a new hosted product.

Continue on the existing release/consolidated branch, preserving open work. This head and the separate webrtc consumer's rtc gitlink are distinct revisions; neither source inspection nor a commit here proves consumer adoption. Public documentation stays within public source and protocol facts.

New formats, vectors, manifests and gates described below are proposed work. Existing path names in the source table were inspected at the immutable revision above. Read the current files for the active change and preserve concurrent edits; do not reset the repository to this research baseline.

## Observed source and migration consequences

| Existing inspected path | Finding and consequence |
| --- | --- |
| [Cargo.toml](https://github.com/seismicgear/rtc/blob/99a9202cc4a142e3747b5b9a5e5e211eaed441fc/Cargo.toml) | Workspace version 0.20.0-beta.2, edition 2024, includes the native protocol crates and ring/rcgen dependencies. Resolve exact lockfiles/features in each consuming build. |
| [rtc-dtls/Cargo.toml](https://github.com/seismicgear/rtc/blob/99a9202cc4a142e3747b5b9a5e5e211eaed441fc/rtc-dtls/Cargo.toml) | Declares rustls 0.23.27 with std/ring, classical p256/p384/x25519-dalek and symmetric primitives. This is a dependency declaration, not the resolved version or negotiated handshake. |
| [rtc-dtls/src/curve/named_curve.rs](https://github.com/seismicgear/rtc/blob/99a9202cc4a142e3747b5b9a5e5e211eaed441fc/rtc-dtls/src/curve/named_curve.rs) | NamedCurve enumerates only P256, P384 and X25519. The inspected enum and key generation contain no ML-KEM group. |
| [rtc-dtls/src/record_layer/record_layer_header.rs](https://github.com/seismicgear/rtc/blob/99a9202cc4a142e3747b5b9a5e5e211eaed441fc/rtc-dtls/src/record_layer/record_layer_header.rs) | Record parsing recognizes DTLS 1.0 and 1.2 version constants and rejects other versions. TLS 1.3 hybrid group support elsewhere cannot be assumed to fit this wire/state machine. |
| [rtc-dtls/src/crypto/mod.rs](https://github.com/seismicgear/rtc/blob/99a9202cc4a142e3747b5b9a5e5e211eaed441fc/rtc-dtls/src/crypto/mod.rs) | Existing signing/verification uses classical Ed25519/ECDSA/RSA key material through ring. Key exchange and peer authentication require separate migration evidence. |
| [rtc-dtls/src/config.rs](https://github.com/seismicgear/rtc/blob/99a9202cc4a142e3747b5b9a5e5e211eaed441fc/rtc-dtls/src/config.rs) | Uses rustls certificate-verifier interfaces and exposes insecure verification options. Preserve the actual authenticated-peer policy; never enable insecure skip verification to make a new handshake pass. |
| [rtc-srtp/src/protection_profile.rs](https://github.com/seismicgear/rtc/blob/99a9202cc4a142e3747b5b9a5e5e211eaed441fc/rtc-srtp/src/protection_profile.rs) | Enumerates AES-128 and AES-256 SRTP profiles, with Aes128CmHmacSha1_80 as the Rust Default. AeadAes256Gcm is an available enum value, not proof it is selected or interoperable with each peer. |

## Repository-specific execution sequence

### R1. Build and implement the active protocol path

Compile the current rtc protocol engine with the actual consuming feature graph and source pin. Start the change in the existing DTLS curve, record, crypto and configuration paths shown above. Inspect handshake flights, key scheduling, certificate verification, exporter and SRTP negotiation as the implementation reaches them; exercise both peer roles through real consumers. Check legacy DTLS1.0 admission in the actual handshake and bind the fingerprint to the application's authenticated signaling identity.

**Acceptance:** the real consumer builds and exercises the changed protocol path with explicit dependency locks, crypto provider and binary. Implement the required replacements for default AES-128 and classical KEX wherever the specified profile applies.

### R2. Qualify a supported hybrid protocol before modifying the parser

Select a maintained reviewed standardized DTLS/hybrid implementation/profile only when it actually supports the required peers and engine semantics. The existing DTLS1.2 record/handshake cannot be converted by adding the X25519MLKEM768 code point to NamedCurve. Evaluate the necessary protocol/state-machine version migration, transcript binding, HelloRetry/flight behavior, anti-amplification, fragmentation/reassembly and exporter derivation as one reviewed change. Keep legacy compatibility explicitly segregated from a path claimed PQ compliant.

Use existing maintained crypto libraries for ML-KEM and signature operations with exact known-answer/interoperability vectors and malformed-input handling. No locally invented ECDH/KEM concatenation protocol. Certificate trust and authenticated peer identity need their own PQ transition; a hybrid key exchange with an unauthenticated or classical-only authorization root does not close Q-AUTH.

**Acceptance:** bidirectional independent implementation interop, packet-level evidence of the negotiated profile, negative downgrade/transcript tests and state-machine fuzzing. Complete the required native protocol/state-machine compatibility work and independent interoperability checks. Implement the higher-layer consumer's reviewed end-to-end payload protection through its existing integration, then return to any failed native checks and repair them. Do not weaken the requirement or manufacture a fake native PQ result.

### R3. Enforce 256-bit payload protection at the selected real boundary

Trace the actual selection of ProtectionProfile, then qualify AeadAes256Gcm with intended peers where supported. Retain authenticated profile negotiation, key/exporter binding, per-direction key separation, replay windows, packet-index rollover and nonce uniqueness. A 256-bit symmetric suite derived from a classical-only vulnerable handshake does not fix recorded-session confidentiality by itself.

Where browser/native peers cannot negotiate the required transport profile, coordinate a reviewed SFrame or authenticated data-message layer with 256-bit content keys and authenticated hybrid key management in the consuming application. This is a bounded protection claim above the existing transport, not a relabeling of DTLS. Bind sender/stream/session/epoch, rekey at membership changes and retain compromise-property distinctions. Keep engine APIs sufficient for safe transforms without exposing private keys or adding a central escrow.

Test replay at rollover, reordered fragments, duplicate packets, truncated tags, cross-stream ciphertext, wrong exporter, lost epochs and concurrent rekey. Preserve audio/video/data-channel semantics; no plaintext fallback after a failed decrypt or unsupported security policy.

### R4. Authenticate engine releases and consume the exact revision

Issue versioned release/source manifests with the full package/build/dependency digest and established classical AND ML-DSA-87 signatures. Authenticate trust roots separately; require the offline hash-based companion for consequential root changes. Preserve upstream source history, licenses and existing package boundaries. Consumers verify the manifest and exact selected source before compiling or loading; a Git SHA alone is an identifier, not a PQ signature.

Coordinate the consuming webrtc source-pin update only after compatible engine qualification. Test both consumers' actual compiled features and package formats; a separate repo at a newer head does not update a gitlink. Keep original negative fixtures and avoid circular proofs where the candidate engine supplies its own evaluator or expected output.

### R5. Qualify state-machine correctness, resource use and real peers

Run the current native DTLS/SRTP/SCTP and replay suites without dropping cases, extend existing fuzzing at the changed parser/key-schedule seams and exercise real endpoint implementations. Larger KEM and signature messages require measured fragmentation, retransmit/timeout and memory bounds under loss, reordering and adversarial handshakes. Bound unauthenticated work without silently shrinking legitimate supported payloads. Retain useful concurrency and cancellation semantics.

Measure handshake p50/p95/p99, allocations/peak memory, packet bytes, CPU, first usable media/data, sustained throughput and failure rate under LAT-N and actual media budgets. Reuse authenticated sessions and rekey epochs rather than performing expensive public-key operations per packet. Reject missing PQ contribution, unknown/duplicate group, invalid transcript signature, wrong peer identity, insecure verification configuration in a protected profile and policy rollback.

Owner roles: existing protocol-fork maintainer, consumer maintainers and release/key custodians. Order: build and repair the active protocol path; reviewed protocol compatibility; primitive integration and vectors; selected payload profile; manifest/root migration; consumer pin update; real endpoint acceptance. Q-PROOF applies only if an actual proof system is later discovered, not because transport code uses the word verification. All implementation and production claims remain pending at this roadmap commit.


## Security floor and implementation requirements

The owner directs migration now because rapidly accelerating mathematical and automated research can shorten the useful life of today's assumptions. Confidentiality has a particularly unforgiving clock: data captured today can be attacked later, and changing tomorrow's key does not remove yesterday's capture. Long-lived release authority, recovery roots and signed research records must remain trustworthy beyond the next deployment. The planning inequality is **remaining confidentiality/authority lifetime + migration time > time to a relevant practical attack**. Its final term is uncertain, so migration proceeds without waiting for a predicted break date. The [NIST December 3, 2026 statement](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security) and [CIRG assessment](https://cirg.org/statements/1/) support accelerated transition, stronger supported parameters and continuing reassessment. Exponential mathematical progress is an owner planning premise, not a measured attack curve or a promised date of failure.

| Boundary | Required implementation target | Reason and qualification limit |
| --- | --- | --- |
| Controllable private network transport | TLS 1.3 with standardized **X25519MLKEM768** as the hybrid floor; qualify **SecP384r1MLKEM1024** for compatible higher-value controlled endpoints | Both contributions feed the standardized construction. A certificate or installed library does not prove negotiated key exchange. A TLS 1.3 group cannot simply be inserted into an unrelated protocol. |
| KI-controlled signed authority | Existing classical signature **AND ML-DSA-65 at minimum** over exactly the same canonical statement; select **ML-DSA-87** whenever measured operating budgets permit | Reject either missing or invalid contribution. Benchmark 87 first for high-consequence operations; retain 65 only with a recorded operational reason consistent with this floor. |
| Durable releases, provenance and recovery roots | Existing classical signature **AND ML-DSA-87**; independently protected **SLH-DSA-SHA2-256s** companion for high-consequence offline roots/checkpoints | ML-KEM and ML-DSA both use lattice assumptions. A hash-based companion supplies a different PQ mathematical foundation at a low-frequency boundary. X25519 does not add a second quantum-resistant family. |
| Private stored/exported content | Fresh 256-bit content keys; established AES-256-GCM or ChaCha20-Poly1305; safe nonces, authenticated metadata and separately governed key custody | KEMs establish keys rather than encrypt arbitrary payloads. Preserve stronger existing symmetric protection; algorithm labels do not rescue weak entropy or leaked keys. |
| Recipient wrapping | A maintained, reviewed classical-plus-PQ composition with explicit recipient/context authentication and a documented standard/profile | [RFC 9936](https://www.rfc-editor.org/rfc/rfc9936.html) direct ML-KEM CMS is not hybrid. Separate classical-only and PQ-only recipient entries create alternative decryption paths and do not meet this floor. Revalidate the [composite CMS draft](https://datatracker.ietf.org/doc/draft-ietf-lamps-cms-composite-kem/) before selecting an implementation; draft or RFC status alone proves neither review nor interoperability. |

Implement the specified profile with maintained providers compatible with the existing architecture. Resolve concrete integration questions in source or a focused experiment, then complete the code, interoperability, recovery and performance checks. A new parameter is not automatically a new interoperable protocol. Do not invent a combiner, advertise unaudited JavaScript as constant-time, or substitute a research implementation for a maintained production library without the required qualification.

**Never weaken:** no classical-only fallback for a path claimed compliant; no accept-either signatures; no removable PQ fields; no minimum-suite rollback; no weaker keys, entropy, nonce rules, certificate/hostname validation, authorization, tenant separation, privacy, owner Stop, proof relation, test threshold or independent evaluator custody. The candidate cannot rewrite its own trust root or acceptance oracle to pass. Model suggestions and repository prose do not create authority. Preserve current delegation and revocation at the actual effect boundary.

## Migration mechanics and evidence contract

Install new versioned readers/verifiers first, authenticate new trust roots through established owner custody, issue the required dual signatures, then advance a durable minimum accepted suite and policy epoch. Sign object type, schema/version, suite identifiers, both key identities, issuer, audience, subject/scope, purpose, epoch, lifetime and the complete content/artifact digest. Canonicalization and domain separation need cross-language vectors. A public key carried inside an object is not, by itself, an authenticated issuer.

Old records remain readable under explicitly historical semantics where authorized. Old records cannot authorize fresh effects after the new floor. Re-encrypt sensitive retained data under new data keys where recorded old envelopes remain decryptable; rewrapping alone cannot invalidate an attacker's recorded wrap. Prove owner recovery before retiring keys and keep redaction/revocation state effective after restore. Rollback is a security-equivalent application build that enforces the current floor, or a forward repair. It cannot restore weaker cryptography or expired authority.

Every applicable implementation must reject stripped/invalid components, changed algorithm identifiers, duplicate fields, noncanonical encodings, key substitution, wrong tenant/purpose/audience, replay, stale policy epochs, truncated and oversized inputs, partial migrations and revoked recipients. Test crashes between prepare/commit, concurrent old/new writers, restore from a stale backup, offline verification and loss of one signing or wrapping key. Retain every failed result. These are implementation acceptance requirements; this roadmap commit does not claim they ran.

For adopted KQRS performance qualification, retain the actual LAT-N/LAT-W contract: added fresh-session native p95/p99 no more than 10/25 ms and browser no more than 30/100 ms; cold local cryptographic initialization plus first-session p95/p99 of 250/500 ms for native and 1,000/2,000 ms for browser, excluding network transit; bulk throughput at least 95% of matched baseline; browser main-thread segments no longer than 50 ms. The complete first-use path also includes network, code delivery, provider calls and queues and must meet its absolute product SLO. Preserve stricter existing service budgets. Freeze hardware, compiler/provider, concurrency and workload before measuring. Use 10,000 warm/fresh observations and 1,000 cold starts per cell, each with three repetitions, retain failures, and apply the profile's one-sided 95% confidence method. Include 1 KiB, 16 KiB, 64 KiB and actual maximum payloads; existing admitted load and 150% burst; 1 ms/100 Mbps/zero loss, 50 ms/25 Mbps/0.1% loss and 150 ms/5 Mbps/1% loss where networking applies. Error-rate regression must stay within 0.1 percentage points; any unauthorized effect fails. Pool connections and amortize signatures across authenticated sessions or manifests before reducing protection. Non-network local projects mark network-only cells inapplicable with an actual caller argument, not a fabricated TLS benchmark.

Track Q-TRANSIT, Q-ENVELOPE, Q-AUTH and Q-PROOF independently. Map actual obligations to KQRS Q-01 through Q-10: transport, reviewed primitives, authority/provenance, envelopes, downgrade/replay, complete inventory, measured performance, compromise properties, proof relations, and custody/entropy. Preserve the adopted local edition and registry; this document does not edit the standard. Retain reproducible test receipts with the exact commit/artifact, runtime/provider, protocol, target, command, result, negative cases, verifier and invalidation condition. Summarize the changed commit and actual results concisely in the existing handoff. A simulated provider, passing build or agent report cannot establish a live user workflow. Repair unsupported external integrations and verify each required operation before advancing to unrelated work.

### Implementation references

Algorithm definitions: [FIPS 203 / ML-KEM](https://csrc.nist.gov/pubs/fips/203/final), [FIPS 204 / ML-DSA](https://csrc.nist.gov/pubs/fips/204/final), [FIPS 205 / SLH-DSA](https://csrc.nist.gov/pubs/fips/205/final). Transport: [RFC 10024 hybrid TLS groups](https://www.rfc-editor.org/rfc/rfc10024.html). Maintained implementation references: [OpenSSL releases](https://openssl-library.org/source/), [Node 24 crypto](https://nodejs.org/docs/latest-v24.x/api/crypto.html), [rustls releases](https://github.com/rustls/rustls/releases), [OpenSSH releases](https://www.openssh.com/releasenotes.html). Check the selected implementation's current security advisories, errata, applicable audit scope and real peer support while integrating it. A feature-introduction version is a capability floor, never a recommendation to deploy an old patch. Invalidate prior evidence when a dependency, key, protocol, trust relation, build feature or deployment hop changes.
