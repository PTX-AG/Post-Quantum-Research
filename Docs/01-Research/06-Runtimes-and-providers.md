# 06 · Runtimes, cloud endpoints and key custody

**Start with the component that owns the operation.** In a desktop application the OS may handle outbound HTTPS, a bundled library may sign a file, and a reverse proxy may terminate incoming connections. Each component needs a separate decision. An OS upgrade can leave a statically linked application unchanged. A KMS upgrade can leave both TLS legs untouched.

Use the [platform matrix](data/platforms.csv) when reviewing dependencies. The versions below identify observed release milestones through December 26, 2026. Use maintained patch levels, vendor advisories and the actual binary's provider configuration. A version mentioned here is neither a pin nor a recommendation to install an old build. Rolling pages describe retrieved behavior and do not prove the exact day a feature shipped.

**Maturity in this chapter** applies to the named capability. Production-ready means a released, documented operation suitable for controlled use after project qualification. Emerging means preview, fast-changing encoding or trust, limited portability, or unresolved delivery scope. Experimental means research or isolated interoperability work. An unverified feature stays outside the design.

## What to ask during review

| Evidence | Minimum useful record | Common false positive |
|---|---|---|
| Implementation | Binary, runtime, provider name and version, policy mode, enabled features | A different command-line tool reports the algorithm |
| Wire behavior | Both endpoint roles, handshake mode, negotiated group, signature and trust result | TLS 1.3 or AES cipher name offered as proof of hybrid key exchange |
| Key operation | Purpose, parameter set, encoding, input mode, API, key version, verifier and recovery test | A library can parse a certificate but the client cannot use it |
| Assurance | Module certificate and revision, security policy, approved service, operating environment, initialization and boundaries | A cloud brand or a FIPS setting quoted for every product |
| Operations | Throughput, paid calls, fallback, failure by client cohort, rollback and expiry | Successful requests hide clients that never connected |

## Runtime and operating system decisions

| Target and maturity | Confirmed behavior | Project action |
|---|---|---|
| OpenSSL, production-ready native baseline | 3.5.0 added ML-KEM, ML-DSA and SLH-DSA and changed default TLS key shares to X25519MLKEM768 and X25519. 4.1 introduced architecture-specific optimizations. Upstream 3.4 and 3.6 reached public EOL on November 1, 2026. [S300] [S320] [S321] | Pin supported downstream packages. Inspect the loaded provider, build switches and application group overrides. Repeat measurements across CPU types. |
| Go, production-ready hybrid TLS, emerging private ML-DSA interoperability | Go 1.24 introduced the current hybrid preference. Go 1.27 added ML-DSA for crypto/mldsa, X.509 and TLS 1.3. The December update documents X25519MLKEM768 and P-384 client shares from 1.26.12 and 1.27.5. [S301] [S302] | Record the toolchain, go.mod version, GODEBUG and CurvePreferences. Rebuild affected binaries. Confirm the actual handshake. Test private chains against the reported 1.27.4-era interoperability issue before requiring them. |
| Oracle JDK, production-ready hybrid TLS on supported releases | JDK 24 added the two ML primitives. Oracle cites backports of both to 21.0.13 and 17.0.21. JDK 27 introduced hybrid TLS by default with a backport to Oracle JDK 25.0.5. JDK 26 added ML-DSA JAR signing. [S311] [S312] | Check the JDK distributor, security properties and actual JSSE or alternate TLS provider. Treat proposed 2027 backports as future work. |
| Rustls, production-ready hybrid with aws-lc-rs | In 0.23.48 that provider began preferring X25519MLKEM768 regardless of the old Cargo flag. Version 0.23.49 pairs it by default with a P-384 share and adds opt-in SecP384r1MLKEM1024. The ring provider lacks PQ support in these notes. [S306] | Verify the compiled provider and client shares, including embedded builds without default features. Test private ML-DSA chains separately. |
| Python, production-ready released library APIs | PyCA cryptography 48.0.0 added ML-KEM and ML-DSA with OpenSSL 3.5+ on top of AWS-LC and BoringSSL support. Version 49 added X.509 signing support, 50 enabled ML-DSA in X.509 verification by default and 51 added OpenSSH composite key serialization. [S304] | Record wheel and runtime dependencies separately. Inspect which stack the HTTP client actually uses. Do not infer SSH negotiation from key serialization. |
| Node.js, emerging Web Crypto extensions | The 24.x documentation dates ML-KEM and ML-DSA support to 24.7.0 in the modern Web Crypto algorithms section, marked active development. [S313] | Require a supported runtime and explicit feature tests for the exact operation. Do not assume browser API parity. |
| OpenSSH, emerging hybrid signatures | 10.6 enabled ssh-mldsa44-ed25519 without the older experimental vendor suffix. The release warns that old experimental keys need replacement. Portable 10.6p2 adds it to allowed CA signatures. [S303] | Plan parallel trust enrollment and recovery access. Test host, user, certificate authority and key exchange independently. Never convert a key by relabeling it. |
| Open Quantum Safe provider, experimental | Native overlap is disabled when detected on OpenSSL 3.5+. Maintainers discourage using their duplicate implementations for standardized algorithms. [S305] | Keep experimental identifiers, test keys and trust anchors isolated. Prefer native supported implementations for standard profiles. |

### Build integrity has a separate upgrade path

Go's December update reports two signatures on its checksum database transparency log, Ed25519 and ML-DSA-44. The Go team identifies 1.26.12 and 1.27.5 as releases that verify both during module downloads. [S302] Check the actual toolchain in the dependency update job, the build container and local development. This protects a log validation step. Document how release artifacts, binary provenance and private dependencies are verified independently.

### Two easy-to-miss migration failures

**Old readers after a Java rollback.** JDK 27 changed default ML-KEM and ML-DSA private key encoding from expanded form to a seed representation. An older release can reject new keys. [S311] Test a synthetic key written by the proposed writer with every authorized reader, including recovery hosts. Update readers first. Preserve access to the newer reader if reverting the writer. Never export a protected production key to demonstrate this.

**Windows has several independent switches.** Native CNG lists ML-KEM and ML-DSA from Windows 11 24H2. The .NET cross-platform table still refers to Insider builds for Windows and OpenSSL 3.5+ for Linux. .NET 10 exposes support checks, but an affirmative result can cover only some parameter sets. [S308] [S309] Treat native support as production-ready where documented and each managed integration as emerging until the installed combination succeeds with the precise parameter set.

Microsoft's December 17 TLS documentation lists updated Windows 11 24H2+ and Windows Server 2025 builds with new groups **disabled by default**. Confirm effective Schannel policy after servicing. AD CS supports pure ML-DSA with a new parallel CA hierarchy on Windows Server 2025 with the May 2026 security update or later. Review client minima, CNG templates, key usage and enrollment. NDES enrollment is excluded in this guidance. [S307] [S310] Treat the private hierarchy as emerging until every relying party and revocation path passes.

### Distribution and browser defaults

- **Red Hat Enterprise Linux** documents hybrid preference for covered TLS and SSH traffic under the RHEL 10.1 default policy, and opt-in on 9.7+. In 10.2 the PQ primitives live in the OpenSSL default provider. The vendor limits functional hybrids in FIPS mode to SecP256r1MLKEM768 and SecP384r1MLKEM1024 in this guidance. This is a compatibility statement. Obtain the actual approved service evidence separately. [S314] [S315]
- **Apple** documents automatic X25519MLKEM768 advertisement in the OS TLS 1.3 stack for iOS, iPadOS, macOS Tahoe and visionOS 26. The application-layer CryptoKit HPKE API has separate interoperability requirements. [S316] [S317]
- **Chrome and Firefox** illustrate two inventory traps. Google announced a switch in Chrome 131 from the incompatible experimental Kyber group 0x6399 to 0x11EC. Mozilla documents default hybrid support and an enterprise policy independent from its CNSA 2.0 key agreement policy. Historical labels and managed preferences can conceal what actually happens. [S318] [S319]

Classify these documented hybrid traffic capabilities as production-ready with compatible peers. Treat the experimental predecessor as retired. Confirm browser family, policy, mobile stack, WebRTC and HTTP/3 paths separately where used.

## Managed services and hardware

| Service | Documented scope and maturity | Boundary to verify before relying on it |
|---|---|---|
| AWS KMS | Production-ready ML-DSA-44/65/87 and ML-KEM-512/768/1024 APIs. AWS describes HSM protection. Its October 26 ML-KEM launch excluded China, Bahrain and UAE. The developer guide mentions China. [S329] [S330] | Resolve the regional difference with the target service, account and contract. KMS endpoint TLS is separate. A returned shared secret crosses the HSM boundary into the caller. Check memory handling and exclude it from logs. |
| Google Cloud KMS | Production-ready software protection for the listed ML-DSA and SLH-DSA variants, GA July 16, 2026. Quantum-safe import was announced as preview August 6, an emerging operation. [S332] [S333] | The PQ signing table lists software protection. Where the design requires an HSM, obtain explicit matching support before selection. Import capability cannot substitute for a general KEM API. |
| Azure Key Vault and Managed HSM | The November 17 matrix describes AES-256 symmetric protection and conventional asymmetric families. Native ML signing or decapsulation is unverified in this matrix. [S335] | Keep the requirement open. Obtain exact SKU, region, API and non-exportable operation evidence. Exclude designs that unwrap a production signing key outside the required boundary. |
| Thales Luna PCIe | Production-ready mechanism support documented for firmware 7.9.0 with client 10.9.0 or newer, including ML-KEM and ML-DSA. [S337] | Confirm partition policy, integration library, firmware maintenance, replication, restore and the security policy for the selected model. |
| CloudFront | Production-ready viewer-side hybrid groups for TLS 1.3 include X25519MLKEM768 and SecP256r1MLKEM768. The reviewed service matrix describes origin support as forthcoming. [S338] [S339] [S340] | Do not count origin protection on this basis. The optional CloudFront-Viewer-TLS-Details header describes the viewer hop only. Accept this telemetry only from a trusted edge path. [S341] |
| Cloudflare | Production-ready compatible viewer traffic. Separate origin settings and Enterprise learning behavior apply. The December product-wide target is a roadmap. [S342] [S343] | Verify ClientTLSKeyExchangeGroup and OriginTLSKeyExchangeGroup on a request reaching origin. Check cache behavior, zone-level preferences, tunnel fallback and any custom trust store. |

**Check the signature input contract.** AWS documents a 4 KB raw message limit and an external 64-byte message representative for larger ML-DSA inputs. This mode differs from HashML-DSA. Google distinguishes raw data and external μ for ML-DSA, and pure versus pre-hash SLH-DSA. [S329] [S333] Persist the algorithm, key version, encoding and input mode with every signed artifact. Use a maintained implementation of the required profile. Include a cross-provider verification fixture with the original message and agreed context. Never substitute an arbitrary digest.

**Validation is scoped.** For example, NIST CMVP certificate 5298 names the dynamic AWS-LC 3 software module at overall Level 1 and imposes configuration conditions. [S344] AWS KMS separately describes Level 3 hardware for its service. [S329] Neither record proves another application's configuration. Match module identity, service, mode, version, security policy and operational environment before reporting a compliance result.

## Price and procurement worksheet

List prices are reference points in USD, checked December 27 UTC. They do not establish a historical quote, discount or regional availability. AWS publishes $1 per customer-created key-month, counting multi-Region replicas separately. Its free-tier footnote excludes multiple asymmetric operations including Sign and Verify. Two primary keys with one replica each would have four billed key-months, or $4 in storage for a full month before other charges where supported. [S331] Google publishes a general software cryptographic operation rate of $0.03 per 10,000. At that illustrative rate one million operations would cost $3 excluding key versions, logs and networking. Obtain the applicable PQ SKU before budgeting. [S334] These examples use different billing units and cannot rank providers.

Request current per-operation rates by mode, quotas, burst limits, regional failover, minimum commitments, support, hardware replacements, egress, audit retention and recovery fees. Enterprise HSM pricing and negotiated terms are unknown. For a mandatory hardware boundary, reject an otherwise cheaper software-only option. If supplier evidence is missing, keep the existing approved service under a dated exception where allowed or hold the dependent launch.

Use public documentation as a lead, with provider terms and software licenses checked on the selected distribution. No third-party source code, keys, account access, license grant or product endorsement accompanies this review.

[S300]: <https://openssl-library.org/news/openssl-3.5-notes/>
[S301]: <https://go.dev/doc/go1.27>
[S302]: <https://go.dev/blog/go-256ecc-pqc>
[S303]: <https://www.openssh.com/releasenotes.html>
[S304]: <https://cryptography.io/en/stable/changelog/>
[S305]: <https://github.com/open-quantum-safe/oqs-provider>
[S306]: <https://github.com/rustls/rustls/releases>
[S307]: <https://learn.microsoft.com/en-us/windows/win32/secauthn/tls-supported-groups-in-windows-11-24h2-and-later>
[S308]: <https://learn.microsoft.com/en-us/dotnet/standard/security/cross-platform-cryptography>
[S309]: <https://learn.microsoft.com/en-us/windows/win32/seccng/cng-algorithm-identifiers>
[S310]: <https://learn.microsoft.com/en-us/windows-server/identity/ad-cs/ml-dsa-overview>
[S311]: <https://www.oracle.com/java/technologies/javase/27-relnote-issues.html>
[S312]: <https://blogs.oracle.com/security/post-quantum-cryptography-strategy>
[S313]: <https://nodejs.org/download/release/latest-v24.x/docs/api/webcrypto.html>
[S314]: <https://access.redhat.com/security/pqc/rhel>
[S315]: <https://access.redhat.com/kb/7119430>
[S316]: <https://support.apple.com/en-us/122756>
[S317]: <https://developer.apple.com/videos/play/wwdc2025/314/?time=392>
[S318]: <https://firefox-admin-docs.mozilla.org/reference/policies/postquantumkeyagreementenabled/>
[S319]: <https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html?hl=pl&m=0>
[S320]: <https://openssl-library.org/post/2026-10-23-openssl-41-final-release/>
[S321]: <https://openssl-library.org/post/>
[S329]: <https://docs.aws.amazon.com/kms/latest/developerguide/pqkeys.html>
[S330]: <https://aws.amazon.com/about-aws/whats-new/2026/10/kms-ml-kem-post-quantum/>
[S331]: <https://aws.amazon.com/kms/pricing/?loc=ft>
[S332]: <https://docs.cloud.google.com/kms/docs/release-notes>
[S333]: <https://docs.cloud.google.com/kms/docs/algorithms>
[S334]: <https://cloud.google.com/kms/pricing>
[S335]: <https://learn.microsoft.com/en-us/Azure/key-vault/keys/about-keys>
[S337]: <https://thalesdocs.com/gphsm/luna/7/docs/pci/Content/CRN/Luna/firmware/7-9-0.htm>
[S338]: <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/secure-connections-supported-viewer-protocols-ciphers.html>
[S339]: <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/secure-connections-supported-ciphers-cloudfront-to-origin.html>
[S340]: <https://aws.amazon.com/security/post-quantum-cryptography/aws-pq-readiness-confidentiality/>
[S341]: <https://aws.amazon.com/about-aws/whats-new/2026/10/cloudfront-viewer-isp-post-quantum-visbility/>
[S342]: <https://developers.cloudflare.com/use-cases/solutions/protect-traffic-post-quantum-encryption/>
[S343]: <https://developers.cloudflare.com/ssl/post-quantum-cryptography/>
[S344]: <https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5298>
