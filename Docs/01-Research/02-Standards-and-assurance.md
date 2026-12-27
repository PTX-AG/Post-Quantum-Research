# 2 · Standards, parameter sizes and assurance

## The decision tree

- **Need a shared secret?** Use the key establishment built into a supported protocol. FIPS 203 specifies ML-KEM. NIST recommends ML-KEM-768 as a general default. An applicable profile may select another set or require a particular combination. A KEM supplies a shared secret. The protocol must provide identity, key derivation and protected data transfer. [S001] [S006] [S007]
- **Need to verify who authorized an object?** Start interoperability testing with the ML-DSA variant your profile supports. FIPS 204 defines the signature scheme. The relying party still needs trusted public keys, a signed representation and an authorization policy. [S002] [S039]
- **Need a stateless hash-based signature option?** FIPS 205 defines SLH-DSA. Consider the larger signature budget for infrequent signing where the ecosystem supports it. For stateful LMS/HSS and XMSS variants, SP 800-208 imposes specialist hardware and state-management requirements. [S003] [S012]
- **Already using symmetric encryption?** Inspect key establishment, recovery and authentication first. IR 8547 keeps AES-128, AES-192 and AES-256 in its symmetric table. It distinguishes hash collision and preimage requirements. Preserve adequate existing symmetric protection and follow the applicable suite, including any requirement for AES-256. Replacing AES alone leaves asymmetric dependencies in place. [S007]

## Exact byte budgets

The numbers are for the raw standard representations. A private-key seed, a hardware key handle and a serialized key container can have different lengths. Categories are NIST benchmark categories. They are neither key lengths nor promises about application security. ML-DSA-44’s category 2 assumes sufficient randomness strength, as detailed in the note to IR 8547 Table 3. [S001] [S002] [S003] [S007]

| Parameter | Category | Public key B | Private key B | Ciphertext B | Signature B |
|---|---:|---:|---:|---:|---:|
| ML-KEM-512 | 1 | 800 | 1632 | 768 | — |
| ML-KEM-768 | 3 | 1184 | 2400 | 1088 | — |
| ML-KEM-1024 | 5 | 1568 | 3168 | 1568 | — |
| ML-DSA-44 | 2 | 1312 | 2560 | — | 2420 |
| ML-DSA-65 | 3 | 1952 | 4032 | — | 3309 |
| ML-DSA-87 | 5 | 2592 | 4896 | — | 4627 |
| SLH-DSA 128s / 128f | 1 | 32 | 64 | — | 7856 / 17088 |
| SLH-DSA 192s / 192f | 3 | 48 | 96 | — | 16224 / 35664 |
| SLH-DSA 256s / 256f | 5 | 64 | 128 | — | 29792 / 49856 |

For each SLH-DSA row both SHA2 and SHAKE variants have those lengths. Public keys are 2n bytes and private keys 4n bytes for n = 16, 24 or 32. All three ML-KEM shared secrets are 32 bytes. [Download all 18 parameter sets](data/parameters.csv). [S001] [S003]

**Example sizing.** ML-KEM-768 contributes 1184 + 1088 = 2272 bytes for one encapsulation key and ciphertext. The shared secret stays local. For a hypothetical object carrying one ML-DSA-65 public key and one signature, budget 1952 + 3309 = 5261 bytes before metadata. Neither sum is a TLS packet or certificate-chain estimate. Add framing, other key shares, certificate fields, encoding and any retransmissions separately. Measure the serialized representation at every boundary. [S001] [S002]

## Status at the cutoff

| Family | Maturity in this guide | Evidence and limit |
|---|---|---|
| ML-KEM, ML-DSA, SLH-DSA | Production-ready primitives | Final 2024 standards. Specific products, encodings and endpoints require separate proof. Check the 2025 FIPS 203 and July 2026 FIPS 204 planning notes when qualifying a build. [S001] [S002] [S003] [S004] [S005] |
| LMS/HSS, XMSS and multi-tree XMSS | Production-ready for constrained approved uses | Hardware generation and signing, physical security, non-export and persistent state requirements narrow the fit. Do not clone a signing device or roll state back from a snapshot. [S012] |
| FALCON-derived FIPS 206 and HQC | Emerging | NIST lists FIPS 206 in development and HQC selected. IR 8547 describes the HQC standard as under development. Wait for a final profile and maintained implementation. [S007] [S010] |
| Limited-use SLH-DSA extensions | Experimental | SP 800-230 initial draft proposes six additional sets subject to usage limits. Excluded from the 18 final sets. [S013] |
| Further signature candidates | Experimental | Round three includes FAEST, HAWK, MAYO, MQOM, QR-UOV, SDitH, SNOVA, SQIsign and UOV. Advancement is an evaluation milestone. [S011] |

Preserve exact identifiers including revision, context string, pure or pre-hash mode and serialization. Old Kyber, Dilithium or SPHINCS+ labels alone are insufficient proof of final FIPS interoperability. For pre-hash use, follow the actual profile and its digest requirements. Keep roles separate. Never adapt an incompatible API by signing an ad hoc digest. [S002] [S003] [S007] [S010]

## Reading transition dates

**December update.** On 3 December NIST urged accelerated action for critical and high-risk applications and announced a more aggressive schedule to come. Its December 14 project page still referenced IR 8547. No replacement date table was verified by the cutoff. Use the October dates as the published baseline and recheck before making commitments. [S041] [S042]

The **October 2026 final** IR 8547 supersedes the draft for this decision. Tables 2 and 4 set deprecation **after 2030** and disallowance **after 2035** for the listed quantum-vulnerable signature and key-establishment schemes under NIST guidance. Deprecation requires a risk decision. Disallowed means the specified use is no longer allowed. Where specifically allowed, legacy processing covers existing protected material. It is not blanket permission to keep verifying or decrypting indefinitely. Application rules, contracts and agencies can move sooner. [S007] [S008]

Hybrid operation means a defined protocol uses both components together. Offering two independent alternatives enables negotiation, which can still choose only a classical option. IR 8547 describes conditions under which an approved combination can be validated. CMVP’s November 20 update specifically addresses TLS 1.3 KDF validation in the RFC 10024 context. Neither fact approves arbitrary combinations. Ask for evidence covering the actual suite and implementation. [S006] [S007] [S017] [S200]

## Evidence ladder for a release review

1. **Standard.** Match purpose, final revision, errata, profile and policy. Record whether the protocol is final, draft or vendor-specific.
2. **Implementation.** Identify provider, binary version, operating environment, service, parameters and enabled configuration. Require supported updates and known-answer and interoperability results for that release.
3. **Algorithm validation.** Where required, match the implementation to its CAVP record. Passing local test vectors is useful evidence of correctness. CAVP is a prerequisite for relevant module validation. [S015]
4. **Module validation.** Look up the CMVP certificate, security policy, approved service, dependencies, module version, operating mode and status. Revoked certificates cannot demonstrate compliance. Historical modules have distinct procurement restrictions. Embedded modules do not confer product-wide validation. [S016]
5. **Runtime.** Demonstrate that the actual workload used that provider and profile. Record successful and failed sessions, signing and verification results, peer versions and recovery evidence.
6. **System.** Review identity, downgrade behavior, authorization, backups, key custody, operations, supplier provenance and monitoring. CMVP explicitly limits what it assesses. [S016] [S037]

Reject claims missing a required layer. A tested, unvalidated library may be relevant to an unconstrained lab. A regulated deployment needs the decision of its responsible authority and evidence for the exact boundary.

[S001]: <https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf>
[S002]: <https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf>
[S003]: <https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf>
[S004]: <https://csrc.nist.gov/pubs/fips/203/final>
[S005]: <https://csrc.nist.gov/pubs/fips/204/final>
[S006]: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-227.pdf>
[S007]: <https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf>
[S008]: <https://csrc.nist.gov/pubs/ir/8547/final>
[S010]: <https://csrc.nist.gov/Projects/post-quantum-cryptography/post-quantum-cryptography-standardization>
[S011]: <https://www.nist.gov/news-events/news/2026/05/nine-candidates-advance-third-round-additional-digital-signatures-pqc>
[S012]: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-208.pdf>
[S013]: <https://csrc.nist.gov/pubs/sp/800/230/ipd>
[S015]: <https://csrc.nist.gov/Projects/Cryptographic-Algorithm-Validation-Program>
[S016]: <https://csrc.nist.gov/projects/cryptographic-module-validation-program/validated-modules>
[S017]: <https://csrc.nist.gov/projects/cryptographic-module-validation-program/fips-140-3-ig-announcements>
[S037]: <https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final>
[S039]: <https://www.nist.gov/publications/security-considerations-code-signing>
[S041]: <https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security>
[S042]: <https://csrc.nist.gov/Projects/Post-Quantum-Cryptography>
[S200]: <https://www.rfc-editor.org/rfc/rfc10024.html>
