# 05 · Trust chains, certificates and signed data

**First, find every public chain that depends on an ECDSA P-256 CA key.** Chrome, Apple, Mozilla and Microsoft published program-specific transition plans in December 2026. Obtain an alternate chain from the issuer, validate it in the affected client populations and deploy it before the applicable cutoff. This work can proceed alongside post-quantum exchange and private signing pilots. [S240] [S241] [S242] [S243] [S259]

**Evidence cutoff** — 26 December 2026. Future dates below represent published policy or rollout plans as of that date. Recheck the applicable trust program, issuer and relying party before release. [Source register](Source-Register.csv) · [Protocol matrix](data/protocols.csv) · [Transport](04-Transport-and-VPN.md)

## 1. Public trust actions in date order

| Date | Scope and strength | Action |
|---|---|---|
| 3 December 2026 | Chrome Root Program announcement to CA owners [S259] | Chrome asked affected issuers to move issuance immediately to alternative chains. Its suggested intermediate choices include P-384 and RSA with at least 3,072 bits. These are transitional traditional algorithms |
| 10 December 2026 | Apple Root Program v2.1 §1.7.1, all trust purposes [S241] | CA owners must cease signing subordinate CA certificates containing P-256 keys, including cross-certificates |
| 1 January 2027 | Mozilla reporting for affected CAs [S242] | Affected issuers must publish progress in Bugzilla every two weeks. Subscribers should request a concrete replacement schedule |
| 15 January 2027 | Apple Root Program §1.7.1 [S241] | A CA owner must no longer use an ECDSA P-256 key to sign a subscriber certificate or precertificate |
| 15 March 2027 | Chrome default TLS trust [S240] [S259] | Planned block from 00:00 UTC for chains to a Chrome Root Store root relying on a P-256 CA key, including root, subordinate and cross-certificate cases. Existing unexpired certificates are in scope |
| 15 March 2027 | Apple Root Program [S241] | Apple announced a block on CA certificates with P-256 keys currently in its program across every trust purpose |
| 15 March 2027 | Firefox publicly trusted TLS [S242] | Mozilla announced intent to distrust P-256 intermediates and roots. This particular change excludes the leaf's own key |
| By 15 March 2027 | Microsoft Edge and WebView2 [S243] | Microsoft plans to reject sites whose chains contain a P-256 CA key. Confirm treatment of other operating-system consumers separately |

The issuing CA's public key, the leaf's public key, the signature on each certificate and the TLS key-exchange group are four different facts. A P-384 leaf issued through a P-256 intermediate still needs an alternate chain under the announced policies. Chrome explicitly separates the case of a P-256 leaf with an unaffected chain, while encouraging operators to move the leaf as well. Private trust anchors require their own policy review. None of these observations makes an alternate traditional chain post-quantum. [S240] [S241] [S242] [S243] [S259]

### Replacement checklist for a service owner

1. **Map.** Export the deployed issuer paths from authorized inventory and issuer records. Include apex, wildcard, API, alternate region, CDN, fallback origin and embedded web clients. Examine intermediates, cross-signs and each actual trust anchor, including a root omitted from what the server sends.
2. **Request.** Obtain a replacement from a compatible CA or managed hosting provider. Check issuance rules, account authority, domain validation method, renewal schedule and how the next renewal selects its chain. Schedule affected P-256 leaf rollover separately where needed.
3. **Verify.** Exercise representative client versions, path construction, trust stores, names, expected key usage, validity, revocation behavior and legitimate pin sets in staging. Check the actual path each verifier builds. An alternate path on one client does not guarantee coverage on another.
4. **Deploy and recover.** Stage the new chain, reload, verify the business transaction and repeat in the secondary region. Keep a valid alternative that satisfies the future trust rules. Never rely on the soon-to-be-blocked chain as the sole recovery option.
5. **Prove renewal.** Exercise the next automated issuance and deployment, then verify the selected chain again. Save only issuer references, non-secret metadata, results, timestamps, owners and remaining exceptions. Acceptance requires no affected CA in any required path and a tested renewal and recovery procedure.

## 2. Issuance automation has an independent deadline

The CA/Browser Forum TLS Baseline Requirements v2.3.2 §7.1.3.1 describe RSA and ECDSA subject public keys. Root programs may impose tighter controls than these baseline requirements. A PKIX RFC alone cannot confer public trust. The same Baseline Requirements specify this timetable for public TLS subscribers. [S244]

| Issued on or after | Maximum certificate validity until next change | Maximum reuse of domain or IP validation |
|---|---:|---:|
| 15 March 2026 | 200 days | 200 days |
| 15 March 2027 | 100 days | 100 days |
| 15 March 2029 | 47 days | 10 days |

Treat these as upper bounds. Avoid scheduling renewal on the last permissible day. Budget time for revalidation, rate limits, weekends, approvals, outages and propagation. Where the issuer and client support ACME Renewal Information (ARI), consume suggested renewal windows, respect refresh instructions and alert on stalled renewal. Test an issuer-requested accelerated renewal. Keep an independent expiry monitor that verifies the certificate actually served. [S244] [S263] [S242]

### Merkle Tree Certificates

Chrome's Quantum-resistant Root Program policy v1.0.0, updated 4 December 2026, establishes a separate program for Merkle Tree Certificates (MTCs). Chrome says it will not add traditional X.509 certificates containing post-quantum algorithms to its ordinary Chrome Root Store. MTCs let endpoints carry a compact proof that a certificate is included in a signed tree. The IETF technical work reviewed was `draft-ietf-plants-merkle-tree-certs-09`. [S246] [S245] [S260]

**Maturity — emerging program, experimental integration.** Chrome's testing instructions describe a dedicated non-production store. Its FAQ describes an initial public phase targeted for Q1 2027 and a broader launch targeted for Q3. Chrome's December announcement and Cloudflare's earlier launch target describe early availability. These represent different milestones. Use actual client trust, issuer acceptance and service availability as the release gates. Do not import Chrome cosigner files into other clients as a trust list. The program specifically restricts that use. [S261] [S260] [S240] [S254] [S246]

A lab can compare ordinary and MTC-backed chains, response size, QUIC handshake completion, proof refresh and fallback behavior. Continue the March chain replacement independently. Postponing it until MTCs are generally available creates an avoidable service risk.

## 3. Private X.509 and certificate management

Start with one isolated issuer and two independent validators. Inspect both the key identified by `SubjectPublicKeyInfo` and the issuer's signature. The subject can have a different algorithm from the one that signs its certificate. Record all chain links in order. Include certificate revocation lists, status responders, enrollment clients, private-key providers and restore tools. An ML-DSA leaf under a traditional issuer preserves a traditional issuer dependency.

| Binding | Published profile | Compatibility check |
|---|---|---|
| ML-DSA signatures and keys | RFC 9881 [S220] | Pure ML-DSA-44, -65 or -87. AlgorithmIdentifier parameters must be absent. Test absence distinctly from ASN.1 NULL and verify CRL processing |
| SLH-DSA signatures and keys | RFC 9909 [S221] | Distinct identifiers for pure and pre-hash variants. Check the complete profile including hash family, parameter set and signature size |
| ML-KEM recipient keys | RFC 9935 [S222] | If keyUsage is present, only keyEncipherment is permitted. A recipient KEM certificate cannot sign an enrollment request, a CRL or a TLS transcript |
| Composite ML-DSA | RFC 10073 [S223] | Dedicated fresh component keys and a specified composite identifier. Both component checks must succeed. Preserve this policy through import, storage and validation |
| Composite ML-KEM | `draft-ietf-lamps-pq-composite-kem-24` [S232] | In the RFC Editor queue at capture. Isolate fixtures by exact revision and defer durable issuance |

**Maturity — emerging** for the published private PKI integrations above, **experimental** for draft-dependent certificate formats. Publication determines encoding. Pilot results determine which of your CAs, hardware providers, agents and verifiers can use the encoding throughout the lifecycle.

**Enrollment.** Select a proof-of-possession method appropriate to the key's use. RFC 9810 §4.3.4 describes direct and indirect CMP methods for KEM keys, including indirect confirmation after recovering an encrypted certificate. Confirm the selected enrollment service supports the method before ordering a KEM key. Retain non-exportable custody where required. A signing-key-only workflow may need a different enrollment path. [S262] [S222]

**Portability.** RFC 9881 allows seed, expanded key or both in its private key representation. RFC 9964 specifies the seed representation for ML-DSA private information in the AKP format. Confirm format and provider support before restore. Test only with dedicated fixtures in an approved environment. Prefer provider-native backup and restore over exporting long-lived production material. [S220] [S229]

**Promotion.** Distribute trust to readers first. Prove issuance, renewal, rejection of wrong identity and wrong key purpose, revocation, trust-anchor rotation, backup, restoration and emergency replacement. For composites require the authorized test suite to reject an object unless both checks pass. Keep a separate trust plan for device recovery, air-gapped readers and offline verifiers. Retire each older path only after its remaining verification obligations have an owner.

## 4. Signed objects and encrypted envelopes

| Context | What the published profile provides | Recommended migration |
|---|---|---|
| Cryptographic Message Syntax (CMS) SignedData | RFC 9882 specifies pure ML-DSA. RFC 9814 specifies pure SLH-DSA with empty context. CMS signed attributes may already carry a content digest [S224] [S225] | Keep the container and algorithm rules intact. Test detached and embedded data, canonical signed attributes, timestamps, chain validation and independent offline verification |
| Composite CMS signatures | RFC 10082 binds RFC 10073 composite ML-DSA into CMS [S228] [S223] | Require explicit support for that single composite algorithm. Two independent signers accepted under an “either succeeds” rule offer different assurance |
| CMS recipients | RFC 9629 defines KEMRecipientInfo. RFC 9936 applies it to ML-KEM [S226] [S227] | Test every recipient and recovery path. A traditional alternative wrap of the same content key preserves a traditional access path. Check recipient protection independently of sender authentication |
| Composite CMS recipients | `draft-ietf-lamps-cms-composite-kem-04` remained in the editor queue [S233] | Keep draft-dependent newly encrypted material short-lived and isolated |
| OpenPGP | RFC 9980 requires conforming implementations to support ML-DSA-65+Ed25519 and ML-KEM-768+X25519. PQ algorithms normally require v6 or later keys. The latter KEM combination also permits a v4 encryption-capable subkey [S230] | Test import, export of public data, recipient selection, decrypt, verify, expiry and revocation with every client. The v4 exception does not imply support in legacy clients |

Treat the published integrations as emerging for cross-product use and draft-dependent combinations as experimental. Before issuing long-lived archives, require a successful independent readback after backup restore. Keep dated validation evidence, issuer history, revocation evidence and timestamps where the retention policy requires them. Review previous copies and recipient wraps when changing access, since reissuing a certificate alone does not change existing envelopes.

### JOSE, COSE and application tokens

RFC 9964 defines the Algorithm Key Pair (AKP) key type for ML-DSA in JOSE and COSE. The `alg` and `pub` fields are required. Public keys must omit `priv`. JWK parameters use base64url, whereas COSE uses binary values. Enforce the accepted algorithm, issuer, audience, intended token type and key binding in the application. A token's own algorithm label cannot authorize a new algorithm. [S229] [S231]

| JWS algorithm | COSE algorithm | Raw signature bytes | Unpadded base64url characters in a compact JWS signature |
|---|---:|---:|---:|
| ML-DSA-44 | -48 | 2,420 | 3,227 |
| ML-DSA-65 | -49 | 3,309 | 4,412 |
| ML-DSA-87 | -50 | 4,627 | 6,170 |

Calculated as `ceil(4 × bytes / 3)` from RFC 9964 signature sizes. Header, claims, separators and HTTP framing are additional. For example, a system budget of 4,096 characters for the entire token cannot fit an ML-DSA-65 compact signature by itself. Measure real gateway, proxy, cookie, message queue and database limits before changing issuers. Where practical, use a server-side session reference or a supported compact binary protocol if the application contract permits it. [S229]

For a controlled pilot, deploy compatible verifiers first, publish a dedicated public verification key, refresh caches, then switch a narrow issuer cohort. Verify that both the expected token and a validly signed token for the wrong audience get the appropriate result. Log a categorized outcome without retaining a token or its contents. Retain old verification capacity for the approved overlap, account for clock skew and caches, and close the overlap with a dated policy change.

**Encryption remains a separate workstream.** The older `draft-ietf-jose-pqc-kem` was replaced by `draft-ietf-cose-pqc-kem-01`. JOSE HPKE registrations, the JWE binding and PQ HPKE algorithms have separate draft records. Do not infer a production JWE or COSE encryption profile from the final ML-DSA signature RFC. Recheck all three layers before durable storage or partner exchange. [S234] [S236] [S237] [S238] [S229]

## 5. DNSSEC and related trust infrastructure

IANA lists DNSSEC algorithm 18 (ML-DSA-44) and 19 (MTL-ML-DSA-44) with MAY statuses and draft references. The reviewed individual Internet-Drafts were revisions 05 and 07 respectively. Implementations must agree on the actual profile. **Experimental** for an ordinary public delegation without end-to-end evidence. [S247] [S248] [S249]

In a private test zone, confirm authoritative signing, parent-side delegation support, key rollover, resolver validation, response sizes, truncated UDP responses and TCP fallback. Test representative caches and failure recovery before any public transition. Treat DNS transport encryption, DNSSEC record signatures and the certificate issuer's domain validation as different controls. Include DNS dependencies when testing renewal. The CA/Browser Forum has separate DNSSEC validation requirements for public TLS issuers. [S244]

[S220]: <https://www.rfc-editor.org/rfc/rfc9881.html>
[S221]: <https://www.rfc-editor.org/rfc/rfc9909.html>
[S222]: <https://www.rfc-editor.org/rfc/rfc9935.html>
[S223]: <https://www.rfc-editor.org/rfc/rfc10073.html>
[S224]: <https://www.rfc-editor.org/rfc/rfc9882.html>
[S225]: <https://www.rfc-editor.org/rfc/rfc9814.html>
[S226]: <https://www.rfc-editor.org/rfc/rfc9629.html>
[S227]: <https://www.rfc-editor.org/rfc/rfc9936.html>
[S228]: <https://www.rfc-editor.org/rfc/rfc10082.html>
[S229]: <https://www.rfc-editor.org/rfc/rfc9964.html>
[S230]: <https://www.rfc-editor.org/rfc/rfc9980.html>
[S231]: <https://www.rfc-editor.org/rfc/rfc8725.html>
[S232]: <https://datatracker.ietf.org/doc/draft-ietf-lamps-pq-composite-kem/>
[S233]: <https://datatracker.ietf.org/doc/draft-ietf-lamps-cms-composite-kem/>
[S234]: <https://datatracker.ietf.org/doc/draft-ietf-cose-pqc-kem/>
[S236]: <https://datatracker.ietf.org/doc/draft-ietf-jose-hpke-pq-pqt/>
[S237]: <https://datatracker.ietf.org/doc/draft-ietf-jose-hpke-encrypt/>
[S238]: <https://datatracker.ietf.org/doc/draft-ietf-hpke-pq/>
[S240]: <https://blog.google/security/keeping-https-connections-safe-in-chrome/>
[S241]: <https://github.com/apple/apple-root-program/blob/main/policy.md>
[S242]: <https://groups.google.com/a/mozilla.org/g/dev-security-policy/c/Hz2eddjL68c>
[S243]: <https://blogs.windows.com/msedgedev/2026/12/04/post-quantum-certificate-changes-coming-to-microsoft-edge/>
[S244]: <https://cabforum.org/working-groups/server/baseline-requirements/requirements/>
[S245]: <https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/>
[S246]: <https://googlechrome.github.io/chromerootprogram/cqrp/policy/>
[S247]: <https://www.iana.org/assignments/dns-sec-alg-numbers/>
[S248]: <https://datatracker.ietf.org/doc/draft-westerbaan-dnssec-mldsa/>
[S249]: <https://datatracker.ietf.org/doc/draft-kaizer-dnsop-ml-dsa-mtl-dnssec/>
[S254]: <https://blog.cloudflare.com/pq-ca-with-mtcs/>
[S259]: <https://groups.google.com/a/ccadb.org/g/public/c/E4M_IG6VT_o>
[S260]: <https://googlechrome.github.io/chromerootprogram/cqrp/faq/>
[S261]: <https://googlechrome.github.io/chromerootprogram/cqrp/testing/>
[S262]: <https://www.rfc-editor.org/rfc/rfc9810.html>
[S263]: <https://www.rfc-editor.org/rfc/rfc9773.html>
