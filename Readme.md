# Post-quantum security and practices

## Start a post-quantum security audit

Copy [PQC-AGENT-GUIDE.md](PQC-AGENT-GUIDE.md) into the root of your project. Open that project in Claude Code, Codex, Gemini, Kimi Code, or another AI agent and paste this prompt.

```text
Read PQC-AGENT-GUIDE.md in the project root and follow it to audit this
project's post-quantum readiness. Keep the review read-only. Leave files
and live systems unchanged, and keep secrets out of the report.

Start with the data that needs to stay private the longest and the keys
that authorize software updates. Trace how the project protects data in
transit, in storage and in backups, and how it verifies identities and
signatures.

Report your findings here, in priority order. Cite the relevant files and
line numbers for each finding. Separate what you verified from what still
needs evidence. Recommend the first change to make, explain why it matters
and describe how to test it.
```

## Implement and verify the approved changes

Once you’ve decided which findings to address, paste this prompt into the same conversation. If you’re starting a new one, include the audit report and list the findings you’ve approved.

```text
Read PQC-AGENT-GUIDE.md and the audit report. Implement only the changes
I approved. If the scope is unclear, ask which findings to address before
editing. Preserve unrelated work and leave live systems unchanged.

For each approved finding, check the current behavior and define what a
successful fix should do. Make the change and add regression tests that
cover both expected behavior and failure cases.

Run the project's build and relevant unit and integration tests. Verify
each fix against the expected behavior. Check compatibility and recovery
where applicable. Fix any regressions you introduced and rerun the tests.

Report each finding as verified, failed or unverified. Include the files
changed, commands run, results and any checks you couldn't complete.
Explain how to roll back the changes safely.
```

The guide draws on [the research in this repository](Docs/INDEX.md) and works on its own.

> Some security tasks may require active access through [Anthropic’s Cyber Verification Program (CVP)](https://support.claude.com/en/articles/14604842-cyber-verification-program) or [OpenAI’s Daybreak](https://openai.com/daybreak/access/).

## About this research

Evidence through **December 26, 2026** · [Executive summary](Docs/01-Research/Executive-Summary.md) · [Project checklist](Docs/02-Implementation/Templates/Project-checklist.md) · [Research workbook](Docs/01-Research/Research-Data.xlsx)

A customer sends you a file today and expects it to stay private for ten years. Someone who saves the encrypted traffic can keep it for just as long. That’s one reason to start moving to post-quantum cryptography while you still have time to change both ends of the connection. [S007]

If you run a public website, there’s a more immediate job. Check **the certificate authority (CA) keys in the chain your users actually see**. Chrome, Apple, Firefox and Edge have announced changes affecting ECDSA P-256 certificate authorities in March 2027. A site can have a perfectly valid P-384 certificate and still be affected because its issuer uses P-256. Check the intermediates, the root and any alternate chain your hosting provider serves. [S240] [S241] [S242] [S243]

## A file upload is a good first test

Take that customer’s file. Say it reaches you through a content delivery network (CDN). The browser reports `X25519MLKEM768`. That tells you how the browser and the CDN agreed on a secret for that connection. The CDN opens a separate connection to your server, usually called the origin. The document might then be encrypted with AES and copied to an archive where a separate key protects the data key. [S001] [S006] [S200] [S250]

Here’s what I’d put in the service review.

| Question | Evidence worth keeping |
|---|---|
| How did the browser connect to the CDN? | The group selected on a fresh connection and the chain the client accepted |
| How did the CDN reach the origin? | The origin’s own handshake record, including the peer identity |
| Who can recover the stored copy? | The key versions and wrapping method used for the live object, exports and backups |
| What happens after a key change? | A successful restore of an older file by a second authorized reader |
| How do we update the software that reads it? | A signed update accepted by the oldest supported verifier and the recovery image |

If the only thing you’ve checked is the browser, write “browser to CDN verified” and leave the other four rows open. The [example inventory](Docs/01-Research/data/inventory-example.csv) shows how to keep those gaps visible.

## What’s ready to use

**Key establishment.** ML-KEM is the NIST standard for establishing a shared secret. ML-KEM-768 is its general default. For compatible TLS 1.3 peers, a practical first trial is the hybrid group `X25519MLKEM768` from RFC 10024. Check the governing profile first. For example, the US national security suite specifies ML-KEM-1024. [S001] [S007] [S104] [S200]

**Signatures.** ML-DSA and SLH-DSA are final standards. Before changing a signer, find out which clients can verify its output. Include old devices, offline installers and the recovery tools you only run when something has gone wrong. [S002] [S003] [S019] [S039]

**Stored data.** If a system already uses approved symmetric encryption, check how it distributes and recovers its keys. For example, changing the key that protects today’s backup won’t change a copy you exported last year. [S007] [S037]

## Dates worth putting on the calendar

| Date | Who needs to act |
|---|---|
| January 1, 2027 | Buyers of new US national security systems should check CNSA 2.0 acquisition requirements and any authorized exceptions. [S102] |
| January 15, 2027 | Apple’s root program bars CA owners from signing subscriber certificates or precertificates with an ECDSA P-256 key. [S241] |
| March 15, 2027 | Site owners should have replacement chains in place before affected clients stop trusting P-256 CAs. Public TLS certificate lifetimes also drop to a maximum of 100 days for new issuance from this date. [S240] [S241] [S242] [S243] [S244] |
| December 31, 2030 and December 31, 2031 | For covered US federal high-value assets and high-impact systems, the first date concerns key establishment and the second concerns signatures. [S100] [S101] |

NIST’s October 2026 report gives a broader timetable for the public-key schemes it covers. Deprecation starts after 2030 and disallowance follows after 2035. On December 3, NIST called for faster migration of critical systems and said it would revise the timetable. I found no replacement schedule published by December 26. Check the [current NIST record](https://csrc.nist.gov/pubs/ir/8547/final) before making a long-term commitment. [S007] [S041] [S042]

## Find the relevant chapter

| If you’re working on… | Start here |
|---|---|
| Priorities, data retention or hardware refresh | [What to protect first](Docs/01-Research/01-What-to-protect.md) |
| Algorithm choice, key sizes or FIPS validation | [Standards and assurance](Docs/01-Research/02-Standards-and-assurance.md) |
| A deadline, contract or national security requirement | [Policy and deadlines](Docs/01-Research/03-Policy-and-deadlines.md) |
| TLS, QUIC, SSH, IPsec or WireGuard | [Transport and VPNs](Docs/01-Research/04-Transport-and-VPN.md) |
| Certificates, signed tokens, email or DNSSEC | [PKI and formats](Docs/01-Research/05-PKI-and-formats.md) |
| Library versions, cloud endpoints, KMS or HSM support | [Runtimes and providers](Docs/01-Research/06-Runtimes-and-providers.md) |
| Latency, traffic volume or capacity planning | [Field evidence and measurement](Docs/01-Research/07-Field-evidence.md) |
| Backups, software updates, passkeys or messaging | [Applications, storage and recovery](Docs/01-Research/08-Applications-storage-and-recovery.md) |
| Service ownership, rollout, monitoring or rollback | [Inventory and operations](Docs/01-Research/09-Inventory-and-operations.md) |
| A supplier review or budget | [Costs and procurement](Docs/01-Research/10-Costs-and-procurement.md) |

## Using this in another project

Copy the [checklist](Docs/02-Implementation/Templates/Project-checklist.md) and [blank inventory](Docs/01-Research/data/inventory-template.csv) into a private workspace. Keep customer details, internal addresses, key material and raw logs out of this repository.

The [pilot plan](Docs/02-Implementation/PLAN.md) covers two TLS connections, one signed update and one backup family. The working estimate is 54 person-hours with an existing lab and test tools. The [cost model](Docs/01-Research/data/cost-scenarios.csv) shows how to adjust that estimate. No pilot was run here.

- [Supplier questions](Docs/02-Implementation/Templates/Supplier-review.md) · [Acceptance tests](Docs/02-Implementation/Templates/Test-matrix.md) · [Exception request](Docs/02-Implementation/Templates/Exception.md) · [Decision record](Docs/02-Implementation/Templates/Decision-record.md)
- [Requirements](Docs/02-Implementation/Product-Requirements.md) · [Architecture](Docs/02-Implementation/Architecture.md) · [Example observations](Docs/02-Implementation/Templates/Trial.example.json) · [JSON schema](Docs/02-Implementation/Templates/Trial.schema.json)
- [Full package index](Docs/INDEX.md) · [Task cards](Docs/02-Implementation/Agent-Tasks/) · [Handoff guide](Docs/Agent-Launch-Guide.md) · [File checksums](Docs/manifest.json)

## Data and references

The tables below are also available as [one workbook](Docs/01-Research/Research-Data.xlsx). The [source register](Docs/01-Research/Source-Register.csv) gives the date, exact section, confidence and limitations for each entry. The review ran on December 27 UTC using a December 26 cutoff. Some vendors update their documentation in place, so a current page may differ from what was visible during the review.

Of 218 records, 179 support the text, 18 provide background, 6 were rejected and 15 were inaccessible. Different pages can describe the same study. See [coverage and gaps](Docs/01-Research/Source-Coverage.md) and the [search log](Docs/01-Research/Search-Log.md) for how I handled those cases.

[Parameters](Docs/01-Research/data/parameters.csv) · [Policy dates](Docs/01-Research/data/policy.csv) · [Protocol status](Docs/01-Research/data/protocols.csv) · [Platform support](Docs/01-Research/data/platforms.csv) · [Example inventory](Docs/01-Research/data/inventory-example.csv) · [Costs](Docs/01-Research/data/cost-scenarios.csv)

<!-- Reference tables -->

<details>
<summary>Parameter sizes in bytes (18)</summary>

| Parameter | Category | Public | Private | Ciphertext | Shared secret | Signature | Source |
|---|---|---|---|---|---|---|---|
| ML-KEM-512 | 1 | 800 | 1632 | 768 | 32 | — | [S001] |
| ML-KEM-768 | 3 | 1184 | 2400 | 1088 | 32 | — | [S001] |
| ML-KEM-1024 | 5 | 1568 | 3168 | 1568 | 32 | — | [S001] |
| ML-DSA-44 | 2 | 1312 | 2560 | — | — | 2420 | [S002] |
| ML-DSA-65 | 3 | 1952 | 4032 | — | — | 3309 | [S002] |
| ML-DSA-87 | 5 | 2592 | 4896 | — | — | 4627 | [S002] |
| SLH-DSA-SHA2-128s | 1 | 32 | 64 | — | — | 7856 | [S003] |
| SLH-DSA-SHA2-128f | 1 | 32 | 64 | — | — | 17088 | [S003] |
| SLH-DSA-SHA2-192s | 3 | 48 | 96 | — | — | 16224 | [S003] |
| SLH-DSA-SHA2-192f | 3 | 48 | 96 | — | — | 35664 | [S003] |
| SLH-DSA-SHA2-256s | 5 | 64 | 128 | — | — | 29792 | [S003] |
| SLH-DSA-SHA2-256f | 5 | 64 | 128 | — | — | 49856 | [S003] |
| SLH-DSA-SHAKE-128s | 1 | 32 | 64 | — | — | 7856 | [S003] |
| SLH-DSA-SHAKE-128f | 1 | 32 | 64 | — | — | 17088 | [S003] |
| SLH-DSA-SHAKE-192s | 3 | 48 | 96 | — | — | 16224 | [S003] |
| SLH-DSA-SHAKE-192f | 3 | 48 | 96 | — | — | 35664 | [S003] |
| SLH-DSA-SHAKE-256s | 5 | 64 | 128 | — | — | 29792 | [S003] |
| SLH-DSA-SHAKE-256f | 5 | 64 | 128 | — | — | 49856 | [S003] |

</details>

<details>
<summary>Policy dates and scope (54)</summary>

| Area | Who | Authority | When | Action | Limits | Sources |
|---|---|---|---|---|---|---|
| US | Federal non-NSS | OMB direction | 2023-05-04 onward | Submit prioritized inventory annually | M-23-02 baseline through 2035 subject to superseding guidance | [S106] |
| US | Covered federal agencies | Executive direction | Within 30 days of 2026-06-22 | Name migration lead to OMB and National Cyber Director | Verify prior submission | [S100] |
| US | Federal non-NSS | OMB direction | Within 120 days of 2026-06-24 | Submit PQC plan to OMB and ONCD | Verify prior submission and latest implementation instructions | [S101] |
| US | Federal non-NSS | OMB planning guidance | 2026–2027 | Strategy discovery and planning | Five phases in body, three referenced in Appendix B | [S101] |
| US | Federal non-NSS | OMB planning guidance | 2027–2028 | Pilot and begin migration | Overlap with discovery | [S101] |
| US | Federal agencies | Executive direction | 2030-01-02 | Support TLS 1.3 or successor as soon as practicable | Use applicable OMB or NSA direction. Separate negotiated key exchange | [S107] [S101] |
| US | Non-NSS high value assets, high impact and other OMB-prioritized systems | Executive direction | 2030-12-31 | Use PQC for key establishment | EO specifies HVAs and high impact systems. NIST applies earlier deadlines to the wider OMB priority cohort | [S100] [S101] [S007] |
| US | Non-NSS high value assets, high impact and other OMB-prioritized systems | Executive direction | 2031-12-31 | Use PQC for digital signatures | EO specifies HVAs and high impact systems. NIST applies earlier deadlines to the wider OMB priority cohort | [S100] [S101] [S007] |
| US | Other federal non-NSS systems | OMB planning guidance | 2035 | Complete remaining migration | Risk and commercial availability considered | [S101] |
| US | Public-key algorithms covered in IR 8547 | NIST standards transition | After 2030 | Deprecation under October baseline | Check successor timetable and earlier agency or application rules | [S007] [S041] |
| US | Public-key algorithms covered in IR 8547 | NIST standards transition | After 2035 | Disallowance under October baseline | Check operation-specific and legacy provisions. December statement announced revision plans | [S007] [S041] |
| US | Covered contractors | Rulemaking instruction | 2030-12-31 proposed target | Check applicable FAR clauses and final rulemaking | EO orders a proposed rule. No general contractor deadline inferred | [S100] |
| US | National security systems | CNSSP 15 per NSA | 2027-01-01 | Apply CNSA 2.0 to new acquisitions | Review applicable profile and approved exceptions or contractual transition arrangements | [S102] [S103] |
| US | National security systems | CNSSP 15 per NSA | 2030-12-31 | Phase out equipment and services unable to support CNSA 2.0 | Unless an exception is granted | [S102] |
| US | National security systems | CNSSP 15 per NSA | 2031-12-31 | Use CNSA 2.0 algorithms | Unless otherwise noted. Check profile | [S102] [S104] |
| US | Commercial Solutions for Classified | Program plan | 2028 | Update named capability packages and annex for encryption and signing requirements | Subject to change | [S108] |
| US | Commercial Solutions for Classified | Program plan | 2030 | All registered solutions to have CNSA 2.0 or other PQ mitigations on every CSfC layer | Subject to change | [S108] |
| UK | Organisations | NCSC guidance | 2028 | Complete discovery and draft plan | Large estates and critical infrastructure are priority audiences | [S109] |
| UK | Organisations with high-value data, critical systems or complex dependencies | NCSC guidance | 2031-01-01 | Complete highest priority actions | December 2026 clarification | [S110] [S111] |
| UK | Organisations | NCSC guidance | 2035 | Complete migration | Niche deployments may require further planning | [S109] |
| EU | Member States | Roadmap recommendation | 2026-12-31 | Establish national plans and start transition | Check national implementation separately | [S112] [S113] [S114] |
| EU | High-risk use cases | Roadmap recommendation | 2030-12-31 | Complete as soon as possible | Risk tier by use case | [S112] [S114] |
| EU | Medium and low risk use cases | Roadmap recommendation | 2035-12-31 | Complete medium risk and as much low risk as feasible | COM(2026) 965 is proposed legislation | [S114] |
| DE | Organisations | Joint guideline | 2026-12-31 | Assign owners, create action plans and initial inventory | Check separate binding profiles | [S115] [S116] |
| DE | High risk | Joint guideline | 2030-12-31 | Migrate and prioritize PQ-ready procurement including updates | Separate classified product rules | [S116] |
| DE | Medium and low risk | Joint guideline | 2035-12-31 | Complete medium risk and low risk where feasible | Confirm sector requirements | [S116] |
| FR | Security products entering qualification | ANSSI stated aim | From 2027 | Check new PQC entry requirements | Verify applicable criteria and effective date | [S117] |
| FR | General buyers | ANSSI advice | After 2030 | Avoid purchases without PQC | Regulated scope requires separate checks | [S117] [S118] |
| NL | Organisations | NCSC guidance | 2026-12-03 advice | Begin preparation using EU roadmap | Priority examples include medical data and continuity of essential processes | [S134] |
| IE | Public bodies and essential or important entities | National roadmap | 2026-12-31 | Reach initial readiness and initiate priority pilots | Read alongside national obligations | [S151] |
| IE | High risk | National roadmap | 2030-12-31 | Migrate high risk and assess other pilots | Identify supplier dependencies | [S151] |
| IE | Remaining in-scope use cases | National roadmap | 2035-12-31 | Migrate or mitigate | Document risk acceptance for exceptions | [S151] |
| CA | Covered federal departments and agencies including SSC | Security policy implementation notice | 2026-04-01 | Plan, start annual reporting, include required clauses in subsequent contracts with a digital component | Plan scope through Protected B. Contact Cyber Centre for Protected C or classified | [S119] |
| CA | Covered federal departments and agencies including SSC | Security policy implementation notice | 2027-04-01 | Revise plans for identification | Confirm shared ownership | [S119] |
| CA | Covered federal departments and agencies including SSC | Security policy implementation notice | 2028-04-01 | Update inventory, prioritize and begin transition | Coordinate dependencies | [S119] |
| CA | Federal high-priority systems | Security policy implementation notice | 2031-12-31 | Complete migration | Document effective mitigation | [S119] [S120] |
| CA | Remaining covered federal systems | Security policy implementation notice | 2035-12-31 | Complete migration | Document effective mitigation | [S119] [S120] |
| AU | Organisations | ASD advice | 2026-12-31 | Refine plan and start transition now | Prioritize critical and long-lived data and hard-to-update systems | [S121] [S122] |
| AU | Organisations | ASD advice | 2028-12-31 | Have commenced transition | December 2026 recommends starting now | [S121] [S122] |
| AU | Organisations | ASD advice | 2030-12-31 | Complete transition | Separate ISM controls for procurement and hybrid eligibility | [S121] [S123] |
| NZ | Government agencies | NZISM v4.0 | 2035 | Remove non-quantum-safe classical algorithms | Watch for high-risk roadmap | [S131] [S132] |
| SG | Organisations exposed to quantum risk | CSA advice | 2027 | Create migration plan | Start sooner where feasible | [S124] [S125] |
| SG | Critical Information Infrastructure owners | CSA requirement | 2031-12-31 | Complete CII migration | December advisory specifies required scope | [S125] |
| SG | Other exposed organisations | CSA advice | 2035 | Complete transition | Encouraged | [S124] [S125] |
| JP | Government bodies | Strategy goal | 2035 | Aim to transition, consider earlier dates for priority systems | Roadmap still in preparation in December brief | [S126] |
| IN | Critical Information Infrastructure | Task force roadmap | 2027-12-31 | Establish foundations | Check sector requirements | [S128] |
| IN | Critical Information Infrastructure | Task force roadmap | 2028-12-31 | Migrate high-priority systems | Check sector requirements | [S128] |
| IN | Critical Information Infrastructure | Task force roadmap | 2029-12-31 | Complete transition | QRA-S planning assumption distinct from mandate | [S128] [S129] [S130] |
| IN | Enterprises | Task force roadmap | 2028-12-31 | Establish foundations | Check sector requirements | [S128] |
| IN | Enterprises | Task force roadmap | 2030-12-31 | Migrate high-priority systems | Check sector requirements | [S128] |
| IN | Enterprises | Task force roadmap | 2033-12-31 | Complete transition | Planning assumption | [S128] [S129] [S130] |
| BR | ICP-Brasil | Interview planning horizon | 2028 | Potential start of infrastructure migration | Detailed market calendar still being prepared | [S135] |
| G7 | Financial sector critical systems | Illustrative range | 2030–2032 | Prioritize critical systems | No binding effect from this roadmap | [S127] |
| G7 | Financial sector | Planning reference | 2035 | Overall transition benchmark | Local regulatory expectations prevail | [S127] |

</details>

<details>
<summary>Protocol and format status (32)</summary>

| Area | Use | Profile | Status at cutoff | Maturity | What to check | Sources |
|---|---|---|---|---|---|---|
| TLS 1.3 | exchange | X25519MLKEM768 (4588) | RFC 10024 Proposed Standard | production-ready | Full and resumed connections observed separately on every hop | [S200] [S201] [S202] [S250] |
| TLS 1.3 | exchange | SecP256r1MLKEM768 (4587) | RFC 10024 Proposed Standard | emerging | Check curve and module policy plus peer support | [S200] [S201] |
| TLS 1.3 | exchange | SecP384r1MLKEM1024 (4589) | RFC 10024 Proposed Standard | emerging | Check both peers and 1665-byte shares in both directions | [S200] [S201] |
| TLS 1.3 | exchange | Standalone ML-KEM | draft-ietf-tls-mlkem-11 in editor queue | emerging | Recheck RFC publication and selection policy | [S206] |
| TLS 1.3 | authentication | ML-DSA | draft-ietf-tls-mldsa-06 in editor queue | emerging | Verify signature method, certificate chain and trust separately | [S217] [S201] |
| TLS 1.3 | authentication | Composite ML-DSA | draft-ietf-tls-composite-mldsa-01 | experimental | Match implementation revision and both verifiers | [S239] |
| QUIC | transport | TLS 1.3 hybrid exchange | RFC 9000 plus RFC 9001 and RFC 10024 | production-ready | Test path validation, split ClientHello, retries and transfer success | [S200] [S204] [S205] [S251] |
| SSH | exchange | mlkem768x25519-sha256 | RFC 10042 Informational | production-ready | Check negotiated method, user and host identity, rekey and bastions | [S207] [S208] |
| SSH | exchange | mlkem768nistp256-sha256 and mlkem1024nistp384-sha384 | RFC 10042 Informational | emerging | Check actual tool support and curve policy | [S207] |
| SSH | authentication | Composite signatures | draft-ietf-sshm-composite-sigs-04 | emerging | Prove client, agent, host, CA and recovery compatibility | [S209] |
| IKEv2 | exchange | ML-KEM additional exchanges 35/36/37 | RFC 9370 plus draft-ietf-ipsecme-ikev2-mlkem-09 | emerging | Verify IKE SA and Child SA establishment, rekey and HA failover | [S210] [S211] [S212] [S216] |
| IKEv2 | supplemental secret | PPK | RFC 8784 | production-ready | Require fresh per-peer custody and audit protection actually used | [S213] |
| IKEv2 | supplemental secret | PPK on intermediate and subsequent exchanges | RFC 9867 | emerging | Prove support during rekey and coordinated secret change | [S214] |
| WireGuard | supplemental secret | Optional 32-byte PSK | Documented protocol | production-ready | Exercise rotation and peer recovery. Record separately from ML-KEM | [S215] |
| Web PKI | authentication | Traditional alternate chain | December 2026 root-program changes | production-ready | Remove affected P-256 CA dependencies ahead of applicable block. Interim only | [S240] [S241] [S242] [S243] [S259] |
| Web PKI | authentication | Merkle Tree Certificates | draft-ietf-plants-merkle-tree-certs-09 and Chrome policy v1.0.0 | experimental | Confirm production issuer and actual trust for each client | [S245] [S246] [S260] [S261] |
| ACME | renewal | ARI | RFC 9773 | production-ready | Require accelerated renewal and deployed chain verification where supported | [S244] [S263] |
| X.509 | signatures | Pure ML-DSA | RFC 9881 | emerging | Reject incompatible parameters and test key restore in both providers | [S220] |
| X.509 | signatures | Pure and pre-hash SLH-DSA | RFC 9909 | emerging | Check exact algorithm identifier, signatures and CRLs | [S221] |
| X.509 | recipient key | ML-KEM | RFC 9935 | emerging | Validate key usage and KEM proof of possession | [S222] [S262] |
| X.509 | signatures | Composite ML-DSA | RFC 10073 | emerging | Require dedicated components and both signatures valid | [S223] |
| X.509 | recipient key | Composite ML-KEM | draft-ietf-lamps-pq-composite-kem-24 in editor queue | experimental | Pin fixtures and avoid long-lived issuance | [S232] |
| CMS | signatures | Pure ML-DSA | RFC 9882 | emerging | Verify signed attributes and independent offline reader | [S224] |
| CMS | signatures | Pure SLH-DSA | RFC 9814 | emerging | Require empty context and correct mode | [S225] |
| CMS | signatures | Composite ML-DSA | RFC 10082 | emerging | Validate the composite object and both components | [S223] [S228] |
| CMS | recipient key | ML-KEM | RFC 9629 plus RFC 9936 | emerging | Prove readback for all recipients and recovery wraps | [S226] [S227] |
| CMS | recipient key | Composite ML-KEM | draft-ietf-lamps-cms-composite-kem-04 in editor queue | experimental | Avoid durable dependent objects | [S233] |
| OpenPGP | signature and encryption | ML-DSA-65+Ed25519 and ML-KEM-768+X25519 | RFC 9980 | emerging | Verify v6 support and narrow v4 subkey exception | [S230] |
| JOSE and COSE | signatures | ML-DSA AKP | RFC 9964 | emerging | Test issuer policy, token sizes, trust metadata and cache rollover | [S229] [S231] |
| COSE | recipient key | PQ KEMs | draft-ietf-cose-pqc-kem-01 | experimental | Match profile revisions in isolated lab | [S234] |
| JOSE and HPKE | encryption | PQ and hybrid registrations | draft-ietf-jose-hpke-pq-pqt-02 plus separate bindings | experimental | Check JWE and HPKE algorithms independently | [S236] [S237] [S238] |
| DNSSEC | signatures | ML-DSA-44 (18) and MTL-ML-DSA-44 (19) | IANA and individual drafts | experimental | Verify private zone, registrars, validators and response transport | [S247] [S248] [S249] |

</details>

<details>
<summary>Product and runtime support (33)</summary>

| Platform | Operation | Scope | Maturity | Evidence | What to check | Sources |
|---|---|---|---|---|---|---|
| OpenSSL | PQC primitives and hybrid TLS | 3.5.0 feature baseline | production-ready | ML-KEM, ML-DSA and SLH-DSA plus hybrid defaults | Patch level, provider and group overrides | [S300] [S320] [S321] |
| oqs-provider | Research and non-native trials | With OpenSSL 3.5+ | experimental | Native overlap suppressed | Keep test identifiers and keys isolated | [S305] |
| Go | Hybrid TLS 1.3 | 1.24+, Dec changes from 1.26.12 and 1.27.5 | production-ready | X25519MLKEM768 with P-384 second share on updated clients | go.mod, GODEBUG, CurvePreferences and negotiated group | [S302] |
| Go | Private ML-DSA chains | 1.27 | emerging | crypto/mldsa, x509 and TLS support | Test peer compatibility and reported issue on exact patch | [S301] [S302] |
| Go | Module checksum log signatures | December 2026 update | production-ready | ML-DSA-44 and legacy Ed25519 log signatures | Verify CI toolchain actually checks expected signature | [S302] |
| Oracle JDK | ML-KEM and ML-DSA primitives | 24, Oracle 21.0.13 and 17.0.21 backports | production-ready | Provider APIs | Check distributor and rollback encoding | [S311] [S312] |
| Oracle JDK | JSSE hybrid TLS | 27 and Oracle 25.0.5 | production-ready | Default hybrid key exchange | Confirm alternate TLS providers and effective policy | [S311] [S312] |
| Oracle JDK | JAR signing | 26 | production-ready | ML-DSA support | Verify every downstream JAR reader and update path | [S312] |
| Rustls | Hybrid TLS | 0.23.49 aws-lc-rs | production-ready | Hybrid and P-384 client shares | Check actual provider, group settings and older cargo features | [S306] |
| PyCA cryptography | ML-KEM and ML-DSA | 48.0.0 with OpenSSL 3.5+ | production-ready | Library APIs | Inspect wheel backend separately from HTTPS client | [S304] |
| PyCA cryptography | ML-DSA X.509 verification | 50.0.0 | production-ready | Verifier accepts ML-DSA by default | Validate trust policy and certificate chain on relying parties | [S304] |
| Node.js | Web Crypto ML algorithms | 24.7.0+ in 24.x | emerging | Modern API section in active development | Verify operation support and browser differences | [S313] |
| OpenSSH | Hybrid signatures | 10.6, portable 10.6p2 for CA signatures | emerging | ssh-mldsa44-ed25519 | Regenerate experimental keys under controlled enrollment, test host and user trust | [S303] |
| Windows CNG | ML-DSA and ML-KEM APIs | Windows 11 24H2+ | production-ready | Native identifiers | Confirm servicing level and provider support | [S309] |
| .NET | PQC primitives | 10+ | emerging | OS-dependent APIs | Check IsSupported and exact parameter set, confirm Windows scope | [S308] [S309] |
| Windows Schannel | TLS 1.3 PQ groups | Updated Windows 11 24H2+ and Server 2025 | emerging | Disabled by default per Dec 17 documentation | Verify effective policy on target build | [S307] |
| AD CS | Private ML-DSA issuer | Server 2025 May 2026 update or later | emerging | Parallel CA and CNG templates | Verify client minimum, revocation and enrollment path | [S310] |
| RHEL | Default policy TLS and SSH | 10.1 default or 9.7+ opt-in | production-ready | Hybrid preference for covered traffic | Check actual stack and FIPS-mode restrictions | [S314] [S315] |
| Apple TLS | Hybrid key exchange | iOS, iPadOS, macOS and visionOS 26 | production-ready | X25519MLKEM768 automatic offer | Check split ClientHello support and selected group | [S316] |
| Apple CryptoKit | Application HPKE | iOS 26 | emerging | Vendor hybrid API | Verify recipient profile and restore independently | [S317] |
| Firefox | Hybrid key agreement | Current administrator guide | production-ready | Enabled by default | Check managed settings including independent CNSA policy | [S318] |
| Chrome | Transition to ML-KEM | Chrome 131 transition announcement | production-ready | 0x11EC succeeds experimental 0x6399 | Verify current managed browser and effective group | [S319] |
| AWS KMS | ML-DSA | All three parameter sets | production-ready | Raw and external mu message modes | Validate inputs, region, HSM evidence and asymmetric call cost | [S329] [S331] |
| AWS KMS | ML-KEM | 2026-10-26 launch | production-ready | ML-KEM-512, 768 and 1024 | Confirm region, shared-secret handling and API TLS | [S329] [S330] |
| Google Cloud KMS | PQC signing | 2026-07-16 GA | production-ready | Listed ML-DSA and SLH-DSA variants, software protection | Check selected purpose, protection level and price | [S332] [S333] [S334] |
| Google Cloud KMS | Quantum-safe key import | 2026-08-06 preview | emerging | HPKE import options | Check availability and terms separately from signing | [S332] |
| Azure Key Vault and Managed HSM | ML asymmetric key operations | 2026-11-17 matrix | unverified | Matrix lists conventional asymmetric keys and AES | Require documented native service and target SKU before adoption | [S335] |
| Thales Luna PCIe | ML-KEM and ML-DSA | Firmware 7.9.0 with client 10.9.0+ | production-ready | Native mechanisms | Check active partition mode, backups and firmware certificate | [S337] |
| CloudFront | Viewer TLS 1.3 | Service readiness matrix | production-ready | Two hybrid groups and optional telemetry | Check exact viewer group and trusted evidence source | [S338] [S340] [S341] |
| CloudFront | Origin hybrid TLS | Service readiness matrix | unverified | Origin support described as forthcoming | Recheck current availability and origin negotiation | [S339] [S340] |
| Cloudflare | Proxied visitor TLS 1.3 | 2026-12 | production-ready | Automatic for compatible clients | Check negotiated client field | [S342] [S343] |
| Cloudflare | Origin encryption | 2026-12 | production-ready | Separate origin settings, learning and log fields | Confirm actual cache miss and origin handshake | [S342] [S346] |
| Cloudflare Tunnel | Post-quantum requirement | 2026-12 | production-ready | Default preference can fall back | Confirm strict policy when required | [S342] |

</details>

<details>
<summary>Illustrative labor costs in US dollars (3)</summary>

| Case | Pilot hours | Rate per hour | Pilot cost | Hours per quarter | Annual upkeep | First year |
|---|---|---|---|---|---|---|
| low | 36 | 100 | 3600 | 3 | 1200 | 4800 |
| working | 54 | 150 | 8100 | 6 | 3600 | 11700 |
| high | 108 | 200 | 21600 | 12 | 9600 | 31200 |

</details>

### Sources by subject

Each title links to the publisher. “Used” means the document supports a claim in the guide. The other entries explain what was checked and left out. The register includes the reason for each exclusion.

<details>
<summary>Standards, applications and operating practices (47)</summary>

| ID | Document | Publisher | Published or updated | Use | Confidence |
|---|---|---|---|---|---|
| S001 | [FIPS 203 — Module-Lattice-Based Key-Encapsulation Mechanism Standard](<https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf>) | NIST | 2024-08-13 | used | high |
| S002 | [FIPS 204 — Module-Lattice-Based Digital Signature Standard](<https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf>) | NIST | 2024-08-13 | used | high |
| S003 | [FIPS 205 — Stateless Hash-Based Digital Signature Standard](<https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf>) | NIST | 2024-08-13 | used | high |
| S004 | [FIPS 203 publication record](<https://csrc.nist.gov/pubs/fips/203/final>) | NIST | 2024-08-13 | used | high |
| S005 | [FIPS 204 publication record](<https://csrc.nist.gov/pubs/fips/204/final>) | NIST | 2024-08-13 | used | high |
| S006 | [SP 800-227 — Recommendations for Key-Encapsulation Mechanisms](<https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-227.pdf>) | NIST | 2025-09 | used | high |
| S007 | [IR 8547 — Transition to Post-Quantum Cryptography Standards](<https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf>) | NIST | 2026-10 | used | high |
| S008 | [IR 8547 final publication record](<https://csrc.nist.gov/pubs/ir/8547/final>) | NIST | 2026-10 | used | high |
| S009 | [IR 8547 initial public draft](<https://csrc.nist.gov/pubs/ir/8547/ipd>) | NIST | 2024-11-12 | rejected | high |
| S010 | [PQC standardization project](<https://csrc.nist.gov/Projects/post-quantum-cryptography/post-quantum-cryptography-standardization>) | NIST | 2026-12-14 | used | high |
| S011 | [Nine candidates advance to round three of additional digital signatures](<https://www.nist.gov/news-events/news/2026/05/nine-candidates-advance-third-round-additional-digital-signatures-pqc>) | NIST | 2026-05-14 | used | high |
| S012 | [SP 800-208 — Recommendation for Stateful Hash-Based Signature Schemes](<https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-208.pdf>) | NIST | 2020-10 | used | high |
| S013 | [SP 800-230 — Additional SLH-DSA Parameter Sets for Limited Signature Use Cases](<https://csrc.nist.gov/pubs/sp/800/230/ipd>) | NIST | 2026-04-13 | used | high |
| S014 | [CSWP 39 update 1 — Considerations for Achieving Crypto Agility](<https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final>) | NIST | 2026-06-29 | used | high |
| S015 | [Cryptographic Algorithm Validation Program](<https://csrc.nist.gov/Projects/Cryptographic-Algorithm-Validation-Program>) | NIST | living | used | high |
| S016 | [CMVP validated modules](<https://csrc.nist.gov/projects/cryptographic-module-validation-program/validated-modules>) | NIST | living | used | high |
| S017 | [FIPS 140-3 implementation guidance announcements](<https://csrc.nist.gov/projects/cryptographic-module-validation-program/fips-140-3-ig-announcements>) | NIST | 2026-11-20 | used | high |
| S018 | [Quantum cryptographic solutions are limited compared to post-quantum algorithms](<https://www.nsa.gov/Cybersecurity/Post-Quantum-Cryptography-Resource-Hub/Article-Display/Article/4616320/quantum-cryptographic-solutions-are-limited-compared-to-post-quantum-algorithms/>) | NSA | 2026-10-01 | used | high |
| S019 | [SP 800-193 — Platform Firmware Resiliency Guidelines](<https://csrc.nist.gov/pubs/sp/800/193/final>) | NIST | 2018-05 | used | high |
| S020 | [CSWP 48 — Migration to PQC project mappings to CSF and controls](<https://csrc.nist.gov/pubs/cswp/48/mapping-migration-to-pqc-project-capabilities-to-r/ipd>) | NIST | 2025-09-18 | used | high |
| S021 | [Migration to Post-Quantum Cryptography](<https://www.nccoe.nist.gov/applied-cryptography/migration-to-pqc>) | NIST NCCoE | living | used | high |
| S022 | [Cryptography Bill of Materials](<https://cyclonedx.org/capabilities/cbom/>) | OWASP CycloneDX | living | used | high |
| S023 | [Quantum-readiness migration factsheet](<https://www.cisa.gov/sites/default/files/2023-08/Quantum-Readiness%20-%20Migration%20to%20Post-Quantum%20Cryptography_508c.pdf>) | CISA, NSA and NIST | 2023-08 | inaccessible | low |
| S024 | [Accelerating Meta’s Migration to Post-Quantum Cryptography](<https://engineering.fb.com/2026/12/21/security/accelerating-metas-migration-to-post-quantum-cryptography/>) | Meta Engineering | 2026-12-21 | used | medium |
| S025 | [iMessage with PQ3](<https://security.apple.com/blog/imessage-pq3>) | Apple Security Research | 2024-02-21 | used | medium |
| S026 | [The PQXDH Key Agreement Protocol](<https://signal.org/docs/specifications/pqxdh/>) | Signal | 2024-01-23 | used | high |
| S027 | [Signal Protocol and Post-Quantum Ratchets](<https://signal.org/blog/spqr/>) | Signal | 2025-10-02 | used | medium |
| S030 | [A Transition Plan for Post-Quantum DNSSEC](<https://datatracker.ietf.org/doc/draft-jabley-dnsop-pq-dnssec-transition/>) | IETF Datatracker | 2026-12-17 | used | medium |
| S031 | [Why Passkeys Remain Essential as Cryptography Evolves](<https://fidoalliance.org/why-passkeys-remain-essential-as-cryptography-evolves/>) | FIDO Alliance | 2026-12-14 | used | medium |
| S032 | [What W3C is doing on cryptographic agility and PQC transition](<https://www.w3.org/news/2026/what-w3c-is-doing-on-cryptographic-agility-and-pqc-transition/>) | W3C | 2026-12-17 | used | high |
| S033 | [Post-Quantum ML-DSA ACME Account Keys](<https://developers.google.com/public-key-infrastructure/updates/december2026-mldsa-account-keys>) | Google Trust Services | 2026-12-04 | used | medium |
| S034 | [Project Leap phase 2 — Quantum-proofing payment systems](<https://www.bis.org/publications/project-leap-phase-2-quantum-proofing-payment-systems>) | BIS Innovation Hub | 2025-12-11 | used | high |
| S037 | [SP 800-57 Part 1 Rev. 5 — Recommendation for Key Management](<https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final>) | NIST | 2020-05 | used | high |
| S038 | [SP 800-57 Part 1 Rev. 6](<https://csrc.nist.gov/pubs/sp/800/57/pt1/r6/ipd>) | NIST | 2025-12-05 | background | high |
| S039 | [Security Considerations for Code Signing](<https://www.nist.gov/publications/security-considerations-code-signing>) | NIST | 2018-01-26 | used | high |
| S040 | [RFC 4998 — Evidence Record Syntax](<https://www.rfc-editor.org/rfc/rfc4998.html>) | IETF | 2007-08 | used | high |
| S041 | [Statement on Implications of Recent Research on Cryptographic Security](<https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security>) | NIST | 2026-12-03 | used | high |
| S042 | [Post-Quantum Cryptography project overview](<https://csrc.nist.gov/Projects/Post-Quantum-Cryptography>) | NIST | 2026-12-14 | used | high |
| S043 | [GAO-27-108740 — Federal Actions Needed to Prepare for Emerging Cyber Threat](<https://www.gao.gov/products/gao-27-108740>) | US GAO | 2026-10-06 | used | high |
| S044 | [GAO-27-108740 — Accessible report](<https://www.gao.gov/assets/900/891133.pdf>) | US GAO | 2026-10 | used | high |
| S045 | [Quantum-readiness for the financial system — A roadmap](<https://www.bis.org/publications/paper-158-quantum-readiness-financial-system-roadmap>) | BIS | 2025-07-07 | used | high |
| S046 | [Effective practices on cyber risk and resilience relating to quantum computing](<https://www.bankofengland.co.uk/prudential-regulation/publication/2026/november/effective-practices-cyber-risk-and-resilience-management-relating-to-quantum-computing/>) | Bank of England, PRA and FCA | 2026-11-19 | used | high |
| S047 | [ETSI TR 103 619 V1.1.1 — Migration strategies and recommendations to quantum safe schemes](<https://www.etsi.org/deliver/etsi_tr/103600_103699/103619/01.01.01_60/tr_103619v010101p.pdf>) | ETSI | 2020-07 | used | high |
| S048 | [CSWP 39 update 1 — Full text](<https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.39-upd1.pdf>) | NIST | 2026-06-29 | used | high |
| S049 | [RFC 9958 — Post-Quantum Cryptography for Engineers](<https://www.rfc-editor.org/rfc/rfc9958.html>) | RFC Editor | 2026-06 | used | high |
| S050 | [Post-quantum security on Android — From hardware to applications](<https://blog.google/security/post-quantum-security-on-android/>) | Google | 2026-12-10 | used | medium |
| S051 | [NCCoE PQC FAQ entry point](<https://pages.nist.gov/nccoe-migration-post-quantum-cryptography/>) | NIST NCCoE | living | inaccessible | low |

</details>

<details>
<summary>Government and industry guidance (53)</summary>

| ID | Document | Publisher | Published or updated | Use | Confidence |
|---|---|---|---|---|---|
| S100 | [EO 14412 — Securing the Nation Against Advanced Cryptographic Attacks](<https://www.whitehouse.gov/wp-content/uploads/2026/06/eo-14412.pdf#page=2>) | US President | 2026-06-22 | used | high |
| S101 | [M-26-15 — Execution of the Migration to Post-Quantum Cryptography](<https://www.whitehouse.gov/wp-content/uploads/2026/06/m-26-15-execution-of-the-migration-to-post-quantum-cryptography.pdf>) | US OMB | 2026-06-24 | used | high |
| S102 | [CNSA Suite 2.0 and Quantum Computing FAQ v2.2](<https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0_FAQ_.PDF#page=20>) | NSA | 2026-10 | used | high |
| S103 | [NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems](<https://www.nsa.gov/Press-Room/News-Highlights/Article/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/>) | NSA | 2026-12-02 | used | high |
| S104 | [Immediate Actions to Push Toward Post-Quantum v1.0](<https://www.aha.org/system/files/media/file/2026/12/national-security-agency-cybersecurity-advisory-immediate-actions-to-push-toward-post-quantum-december-2026.pdf#page=1>) | NSA via American Hospital Association | 2026-12 | used | medium |
| S105 | [Quantum Computing Cybersecurity Preparedness Act, Public Law 117-260](<https://www.govinfo.gov/content/pkg/PLAW-117publ260/pdf/PLAW-117publ260.pdf#page=1>) | US Congress via GovInfo | 2022-12-21 | used | high |
| S106 | [M-23-02 — Migrating to Post-Quantum Cryptography](<https://whitehouse.gov/wp-content/uploads/2022/11/M-23-02-M-Memo-on-Migrating-to-Post-Quantum-Cryptography.pdf>) | US OMB | 2022-11 | used | high |
| S107 | [EO 14306 — Sustaining Select Efforts to Strengthen the Nation’s Cybersecurity](<https://www.whitehouse.gov/presidential-actions/2025/06/sustaining-select-efforts-to-strengthen-the-nations-cybersecurity-and-amending-executive-order-13694-and-executive-order-14144/>) | US President | 2025-06-06 | used | high |
| S108 | [CNSA Suite](<https://www.nsa.gov/Resources/CNSA-Suite/>) | NSA | undated | used | high |
| S109 | [Timelines for migration to post-quantum cryptography](<https://www.ncsc.gov.uk/guidance/pqc-migration-timelines>) | UK NCSC | 2025-03-20 | used | high |
| S110 | [NCSC advises urgent action on migration to post-quantum cryptography](<https://www.ncsc.gov.uk/news/ncsc-advises-urgent-action-on-migration-to-post-quantum-cryptography>) | UK NCSC | 2026-12-02 | used | high |
| S111 | [Supporting the UK through the migration to post-quantum cryptography](<https://www.ncsc.gov.uk/blogs/supporting-the-uk-through-the-migration-to-post-quantum-cryptography>) | UK NCSC | 2026-12-16 | used | high |
| S112 | [Post-Quantum Cryptography](<https://digital-strategy.ec.europa.eu/en/policies/post-quantum-cryptography>) | European Commission | 2026-12-22 | used | high |
| S113 | [A Coordinated Implementation Roadmap for the Transition to Post-Quantum Cryptography](<https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography>) | European Commission | 2025-06-23 | used | high |
| S114 | [Quantum Act proposal COM(2026) 965 final, 2026/0365(COD)](<https://publications.europa.eu/resource/cellar/a4c2f277-e8b5-11f1-b745-01aa75ed71a1.0001.02/DOC_1>) | European Commission | 2026-11-25 | used | high |
| S115 | [Nationale Umsetzung der EU-Roadmap zur Umstellung auf Post-Quanten-Kryptografie](<https://www.publikationen-bundesregierung.de/pp-de/publikationssuche/post-quanten-kryptografie-2456584>) | German Federal Government | 2026-09-11 | used | high |
| S116 | [Nationale Umsetzung der EU-Roadmap zur Umstellung auf Post-Quanten-Kryptografie](<https://docs.publicnow.com/viewDoc?filename=99417%5CEXT%5C4DF02805DAF9D09118ADAC0C96099C236B9147A7_914D01611A759FAAF0158D4105B4173FC4F9411D.PDF#page=5>) | BMDS, BMI and BSI via Publicnow | 2026-09-11 | used | medium |
| S117 | [FAQ sur la Cryptographie post-quantique (PQC)](<https://cyber.gouv.fr/enjeux-technologiques/cryptographie-post-quantique/faq-pqc/>) | ANSSI | undated | used | high |
| S118 | [Avis de l’ANSSI sur les courbes elliptiques et la transition post-quantique](<https://cyber.gouv.fr/actualites/courbes-elliptiques-et-transition-post-quantique/>) | ANSSI | 2026-12-18 | used | high |
| S119 | [Migrating the Government of Canada to Post-Quantum Cryptography — Security Policy Implementation Notice](<https://www.canada.ca/en/government/system/digital-government/policies-standards/spin/migrating-government-canada-post-quantum-cryptography.html>) | Treasury Board of Canada Secretariat | 2025-10-09 | used | high |
| S120 | [Roadmap for the migration to post-quantum cryptography for the Government of Canada, ITSM.40.001](<https://www.cyber.gc.ca/en/guidance/roadmap-migration-post-quantum-cryptography-government-canada-itsm40001>) | Canadian Centre for Cyber Security | 2025-06-24 | used | high |
| S121 | [Planning for post-quantum cryptography](<https://www.cyber.gov.au/publication/planning-for-post-quantum-cryptography>) | Australian Signals Directorate | 2025-09 | used | high |
| S122 | [Acting now on post-quantum cryptography](<https://www.cyber.gov.au/blog/acting-now-on-post-quantum-cryptography>) | Australian Signals Directorate | 2026-12-03 | used | high |
| S123 | [Information Security Manual — Guidelines for cryptography](<https://www.cyber.gov.au/ism/2026-12/guidelines-for-cryptography>) | Australian Signals Directorate | 2026-12 | used | high |
| S124 | [CSA sets out quantum-safe migration timeline for organisations and launches new grant](<https://www.csa.gov.sg/news-events/press-releases/csa-sets-out-quantum-safe-migration-timeline-for-organisations-and-launches-new-grant/>) | Cyber Security Agency of Singapore | 2026-10-14 | used | high |
| S125 | [Recent Post-Quantum Cryptography Research Findings Emphasise Need to Accelerate Quantum-Safe Migration](<https://www.csa.gov.sg/alerts-and-advisories/advisories/ad-2026-020/>) | Cyber Security Agency of Singapore | 2026-12-04 | used | high |
| S126 | [耐量子計算機暗号（PQC）移行の加速について — Accelerating the PQC transition](<https://www.cyber.go.jp/pdf/council/cs/n08/08document4.pdf#page=4>) | National Cybersecurity Office of Japan | 2026-12-25 | used | high |
| S127 | [Advancing a Coordinated Roadmap for the Transition to Post-Quantum Cryptography in the Financial Sector](<https://www.gov.uk/government/publications/advancing-a-coordinated-roadmap-for-the-transition-to-post-quantum-cryptography-in-the-financial-sector/g7-cyber-expert-group-statement-on-advancing-a-coordinated-roadmap-for-the-transition-to-post-quantum-cryptography-in-the-financial-sector-january-20>) | G7 Cyber Expert Group via UK Government | 2026-01 | used | high |
| S128 | [Quantum Safe Ecosystem in India](<https://master-dst.digifootprint.gov.in/static/uploads/2026/07/dba5f97fa8f4c8db5ef668306548a470.pdf#page=108>) | India Department of Science and Technology | 2026-05 | used | high |
| S129 | [Quantum Risk Assessment Framework](<https://www.niti.gov.in/sites/default/files/2026-12/Quantum-Risk-Assessment-Framework.pdf#page=30>) | NITI Aayog | 2026-12 | used | high |
| S130 | [NITI Aayog releases Quantum Risk Assessment Framework](<https://www.pib.gov.in/PressReleaseIframePage.aspx?Lang=1&PRID=2351031&Reg=3>) | Press Information Bureau of India | 2026-12-17 | used | high |
| S131 | [Change overview — NZISM v4.0](<https://nzism.gcsb.govt.nz/about-the-nzism/change-overview>) | GCSB New Zealand | 2026-12 | used | high |
| S132 | [New Zealand Information Security Manual v4.0 released](<https://www.ncsc.govt.nz/news/new-zealand-information-security-manual-nzism-v4-0-released/>) | NCSC New Zealand | 2026-12-17 | used | high |
| S133 | [Preparing for Post-Quantum Cryptography](<https://www.ncsc.govt.nz/news/preparing-for-post-quantum-cryptography/>) | NCSC New Zealand | 2026-12-04 | used | high |
| S134 | [Ga aan de slag met de migratie naar post-quantumcryptografie](<https://www.ncsc.nl/nieuws/ga-aan-de-slag-met-de-migratie-naar-post-quantumcryptografie>) | NCSC Netherlands | 2026-12-03 | used | high |
| S135 | [Enylson Camolesi detalha a preparação da ICP-Brasil para o pós-quântico](<https://www.gov.br/iti/pt-br/assuntos/noticias/iti-na-midia/enylson-camolesi-detalha-a-preparacao-da-icp-brasil-para-o-pos-quantico>) | Instituto Nacional de Tecnologia da Informação, Brazil | 2026-12-03 | used | medium |
| S136 | [Preparation for Post-Quantum Cryptography](<https://nzism.gcsb.govt.nz/ism-document/pdf/Section/12224#page=1>) | GCSB New Zealand | undated | rejected | low |
| S137 | [Immediate Actions to Push Toward Post-Quantum — direct download](<https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF>) | NSA | 2026-12 | inaccessible | low |
| S138 | [Policies index](<https://www.cnss.gov/CNSS/issuances/Policies.cfm>) | CNSS | undated | inaccessible | low |
| S139 | [Coordinated Implementation Roadmap download](<https://ec.europa.eu/newsroom/dae/redirection/document/117507>) | NIS Cooperation Group | 2025-06 | inaccessible | low |
| S140 | [Frequently asked questions on the EU roadmap](<https://ec.europa.eu/newsroom/dae/redirection/document/132120>) | NIS Cooperation Group | 2026 | inaccessible | low |
| S141 | [Nationale Umsetzung der EU-Roadmap — original download](<https://www.bmi.bund.de/SharedDocs/downloads/DE/publikationen/themen/sicherheit/BMI26024-pqc.pdf?__blob=publicationFile&v=3>) | BMI | 2026-09-11 | inaccessible | low |
| S142 | [Leitlinie Umstellung PQC](<https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/Krypto/Leitlinie-Umstellung-PQC.html>) | BSI | 2026 | inaccessible | low |
| S143 | [BSI zu kryptografischen Verfahren](<https://www.bundesdruckerei.de/de/innovation-hub/cybersicherheit-bsi-empfehlungen-kryptografische-verfahren-bundesdruckerei-loesungen>) | Bundesdruckerei | undated | background | medium |
| S144 | [Quantum computing in financial markets](<https://www.esma.europa.eu/sites/default/files/2026-06/Webinar_Quantum_Computing_In_Financial_Markets.pdf#page=14>) | ESMA | 2026-06 | background | medium |
| S145 | [Preparing for post-quantum cryptography](<https://www.cyber.gov.au/publication/annual-cyber-threat-report-2025-26/resilience/preparing-for-post-quantum-cryptography>) | Australian Signals Directorate | 2026 | background | high |
| S146 | [Cryptographie post-quantique](<https://cyber.gouv.fr/enjeux-technologiques/cryptographie-post-quantique/>) | ANSSI | undated | background | high |
| S147 | [A moment of choice](<https://www.ncsc.gov.uk/collection/annual-review-2026/securing-backbone-society/moment-of-choice>) | UK NCSC | 2026-11-03 | background | high |
| S148 | [Measures to safeguard national security systems](<https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4615285/nsa-announces-post-quantum-cryptography-measures-to-safeguard-national-security/>) | NSA | 2026-10-01 | background | high |
| S149 | [Government agencies’ PQC transition — interim summary](<https://www.cyber.go.jp/pdf/press/20251120_PQC_chukantorimatome.pdf#page=1>) | National Cybersecurity Office of Japan | 2025-11-20 | background | high |
| S150 | [CNSA Suite 2.0 and Quantum Computing FAQ — versioned URL](<https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0__FAQ_v2.2.PDF>) | NSA | 2026-10 | inaccessible | low |
| S151 | [Transitioning to Post Quantum Cryptography — National Roadmap](<https://www.ncsc.gov.ie/pdfs/Gov-NCSC-National-Roadmap-PQC-DIGITAL.pdf#page=3>) | NCSC Ireland | 2026 | used | high |
| S152 | [Memoranda](<https://www.whitehouse.gov/omb/information-resources/guidance/memoranda/>) | US OMB | undated | background | high |

</details>

<details>
<summary>Protocols, certificates and trust programs (65)</summary>

| ID | Document | Publisher | Published or updated | Use | Confidence |
|---|---|---|---|---|---|
| S200 | [RFC 10024 — PQ/T hybrid key agreement mechanisms for TLS 1.3](<https://www.rfc-editor.org/rfc/rfc10024.html>) | IETF | 2026-08 | used | high |
| S201 | [TLS parameters](<https://www.iana.org/assignments/tls-parameters/>) | IANA | 2026-12-23 | used | high |
| S202 | [RFC 9846 — The Transport Layer Security protocol version 1.3](<https://www.rfc-editor.org/rfc/rfc9846.html>) | IETF | 2026-07 | used | high |
| S203 | [RFC 9954 — Hybrid key exchange in TLS 1.3](<https://www.rfc-editor.org/rfc/rfc9954.html>) | IETF | 2026-07 | used | high |
| S204 | [RFC 9001 — Using TLS to secure QUIC](<https://www.rfc-editor.org/rfc/rfc9001.html>) | IETF | 2021-05 | used | high |
| S205 | [RFC 9000 — QUIC transport](<https://www.rfc-editor.org/rfc/rfc9000.html>) | IETF | 2021-05 | used | high |
| S206 | [ML-KEM post-quantum key agreement for TLS 1.3, revision 11](<https://datatracker.ietf.org/doc/draft-ietf-tls-mlkem/>) | IETF | 2026-09-16 | used | high |
| S207 | [RFC 10042 — PQ/T hybrid key exchange with ML-KEM for SSH](<https://www.rfc-editor.org/rfc/rfc10042.html>) | IETF | 2026-08 | used | high |
| S208 | [OpenSSH post-quantum cryptography](<https://www.openssh.org/pq.html>) | OpenSSH | undated | used | high |
| S209 | [Post-quantum composite signatures in SSH, revision 04](<https://datatracker.ietf.org/doc/draft-ietf-sshm-composite-sigs/>) | IETF | 2026-12-23 | used | high |
| S210 | [RFC 9370 — Multiple key exchanges in IKEv2](<https://www.rfc-editor.org/rfc/rfc9370.html>) | IETF | 2023-05 | used | high |
| S211 | [Post-quantum key exchange with ML-KEM in IKEv2, revision 09](<https://datatracker.ietf.org/doc/draft-ietf-ipsecme-ikev2-mlkem/>) | IETF | 2026-07-05 | used | high |
| S212 | [Internet Key Exchange Version 2 parameters](<https://www.iana.org/assignments/ikev2-parameters/>) | IANA | 2026-11-13 | used | high |
| S213 | [RFC 8784 — Mixing preshared keys in IKEv2](<https://www.rfc-editor.org/rfc/rfc8784.html>) | IETF | 2020-06 | used | high |
| S214 | [RFC 9867 — Mixing preshared keys in IKE_INTERMEDIATE and CREATE_CHILD_SA](<https://www.rfc-editor.org/rfc/rfc9867.html>) | IETF | 2025-11 | used | high |
| S215 | [WireGuard protocol and cryptography](<https://www.wireguard.com/protocol/>) | WireGuard | undated | used | high |
| S216 | [What’s new in strongSwan 6.0](<https://docs.strongswan.org/docs/6.0/news/whatsNew.html>) | strongSwan | version 6.0 | used | high |
| S217 | [Use of ML-DSA in TLS 1.3, revision 06](<https://datatracker.ietf.org/doc/draft-ietf-tls-mldsa/>) | IETF | 2026-09-11 | used | high |
| S218 | [SSH RFC 10042 errata pointer](<https://www.rfc-editor.org/rfc/inline-errata/rfc10042.html>) | RFC Editor | undated | background | medium |
| S219 | [RFC 10042 errata database](<https://www.rfc-editor.org/errata/rfc10042>) | RFC Editor | undated | inaccessible | low |
| S220 | [RFC 9881 — ML-DSA in X.509](<https://www.rfc-editor.org/rfc/rfc9881.html>) | IETF | 2025-10 | used | high |
| S221 | [RFC 9909 — SLH-DSA in X.509](<https://www.rfc-editor.org/rfc/rfc9909.html>) | IETF | 2025-12 | used | high |
| S222 | [RFC 9935 — ML-KEM in X.509](<https://www.rfc-editor.org/rfc/rfc9935.html>) | IETF | 2026-03 | used | high |
| S223 | [RFC 10073 — Composite ML-DSA in X.509](<https://www.rfc-editor.org/rfc/rfc10073.html>) | IETF | 2026-11 | used | high |
| S224 | [RFC 9882 — ML-DSA signatures in CMS](<https://www.rfc-editor.org/rfc/rfc9882.html>) | IETF | 2025-10 | used | high |
| S225 | [RFC 9814 — SLH-DSA signatures in CMS](<https://www.rfc-editor.org/rfc/rfc9814.html>) | IETF | 2025-07 | used | high |
| S226 | [RFC 9629 — KEM algorithms in CMS](<https://www.rfc-editor.org/rfc/rfc9629.html>) | IETF | 2024-08 | used | high |
| S227 | [RFC 9936 — ML-KEM in CMS](<https://www.rfc-editor.org/rfc/rfc9936.html>) | IETF | 2026-03 | used | high |
| S228 | [RFC 10082 — Composite ML-DSA in CMS](<https://www.rfc-editor.org/rfc/rfc10082.html>) | IETF | 2026-11 | used | high |
| S229 | [RFC 9964 — ML-DSA for JOSE and COSE](<https://www.rfc-editor.org/rfc/rfc9964.html>) | IETF | 2026-05 | used | high |
| S230 | [RFC 9980 — Post-quantum cryptography in OpenPGP](<https://www.rfc-editor.org/rfc/rfc9980.html>) | IETF | 2026-06 | used | high |
| S231 | [RFC 8725 — JSON Web Token best current practices](<https://www.rfc-editor.org/rfc/rfc8725.html>) | IETF | 2020-02 | used | high |
| S232 | [Composite ML-KEM for X.509, revision 24](<https://datatracker.ietf.org/doc/draft-ietf-lamps-pq-composite-kem/>) | IETF | 2026-12-04 | used | high |
| S233 | [Composite ML-KEM in CMS, revision 04](<https://datatracker.ietf.org/doc/draft-ietf-lamps-cms-composite-kem/>) | IETF | 2026-10-15 | used | high |
| S234 | [Post-quantum KEMs for COSE, revision 01](<https://datatracker.ietf.org/doc/draft-ietf-cose-pqc-kem/>) | IETF | 2026-11-23 | used | high |
| S235 | [Post-quantum KEMs for COSE, old JOSE name, revision 06](<https://datatracker.ietf.org/doc/draft-ietf-jose-pqc-kem/>) | IETF | 2026-07-06 | rejected | high |
| S236 | [JOSE HPKE PQ and PQ/T algorithm registrations, revision 02](<https://datatracker.ietf.org/doc/draft-ietf-jose-hpke-pq-pqt/>) | IETF | 2026-10-25 | used | high |
| S237 | [Use of HPKE with JWE, revision 22](<https://datatracker.ietf.org/doc/draft-ietf-jose-hpke-encrypt/>) | IETF | 2026-07-06 | used | high |
| S238 | [Post-quantum and PQ/T hybrid algorithms for HPKE, revision 05](<https://datatracker.ietf.org/doc/draft-ietf-hpke-pq/>) | IETF | 2026-07-06 | used | high |
| S239 | [Use of composite ML-DSA in TLS 1.3, revision 01](<https://datatracker.ietf.org/doc/draft-ietf-tls-composite-mldsa/>) | IETF | 2026-12-21 | used | high |
| S240 | [Keeping HTTPS connections safe in Chrome](<https://blog.google/security/keeping-https-connections-safe-in-chrome/>) | Google Chrome | 2026-12-03 | used | high |
| S241 | [Apple Root Program policy v2.1](<https://github.com/apple/apple-root-program/blob/main/policy.md>) | Apple | 2026-12-10 | used | high |
| S242 | [Mozilla PQ transition and intent to distrust P-256 CA certificates in Firefox](<https://groups.google.com/a/mozilla.org/g/dev-security-policy/c/Hz2eddjL68c>) | Mozilla | 2026-12-10 | used | high |
| S243 | [Post-quantum certificate changes coming to Microsoft Edge](<https://blogs.windows.com/msedgedev/2026/12/04/post-quantum-certificate-changes-coming-to-microsoft-edge/>) | Microsoft | 2026-12-04 | used | high |
| S244 | [TLS Server Baseline Requirements v2.3.2](<https://cabforum.org/working-groups/server/baseline-requirements/requirements/>) | CA/Browser Forum | 2026-12-03 | used | high |
| S245 | [Merkle Tree Certificates, revision 09](<https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/>) | IETF | 2026-12-02 | used | high |
| S246 | [Chrome Quantum-resistant Root Program policy v1.0.0](<https://googlechrome.github.io/chromerootprogram/cqrp/policy/>) | Google Chrome | 2026-12-04 | used | high |
| S247 | [DNSSEC algorithm numbers](<https://www.iana.org/assignments/dns-sec-alg-numbers/>) | IANA | 2026-12-03 | used | high |
| S248 | [ML-DSA for DNSSEC, revision 05](<https://datatracker.ietf.org/doc/draft-westerbaan-dnssec-mldsa/>) | IETF | 2026-12-21 | used | high |
| S249 | [MTL-ML-DSA for DNSSEC, revision 07](<https://datatracker.ietf.org/doc/draft-kaizer-dnsop-ml-dsa-mtl-dnssec/>) | IETF | 2026-12-16 | used | high |
| S250 | [Automatic Key Exchange for origins](<https://blog.cloudflare.com/automatic-key-exchange-for-origins/>) | Cloudflare | 2026-09-08 | used | medium |
| S251 | [PQC migration and end-to-end performance profiling in QUIC](<https://arxiv.org/abs/2612.10400>) | Rahul et al. | 2026-12-07 | used | medium |
| S252 | [Localizing post-quantum TLS authentication overhead in TLS 1.3](<https://arxiv.org/abs/2612.17780>) | Hasan et al. | 2026-12-10 | used | medium |
| S253 | [Mind the gap, policy versus reality in post-quantum TLS deployment](<https://arxiv.org/abs/2607.29005>) | Wickramasinghe et al. | 2026-07-31 | used | medium |
| S254 | [Building a post-quantum CA with Merkle Tree Certificates](<https://blog.cloudflare.com/pq-ca-with-mtcs/>) | Cloudflare | 2026-09-29 | used | medium |
| S255 | [Preventing quantum downgrade attacks against IPsec](<https://blog.cloudflare.com/ipsec-downgrade-protection/>) | Cloudflare | 2026-09-29 | background | medium |
| S256 | [RFC 10042 erratum 9159](<https://www.rfc-editor.org/errata/eid9159>) | RFC Editor | undated | inaccessible | low |
| S257 | [RFC 10042 erratum 9160](<https://www.rfc-editor.org/errata/eid9160>) | RFC Editor | undated | inaccessible | low |
| S258 | [Google Chrome Root Programs](<https://googlechrome.github.io/chromerootprogram/index.html>) | Google Chrome | undated | background | high |
| S259 | [Chrome will soon block certificate chains that include P-256 CA keys](<https://groups.google.com/a/ccadb.org/g/public/c/E4M_IG6VT_o>) | Chrome Root Program | 2026-12-03 | used | high |
| S260 | [Chrome Quantum-resistant Root Program FAQ](<https://googlechrome.github.io/chromerootprogram/cqrp/faq/>) | Google Chrome | undated | used | high |
| S261 | [Chrome Quantum-resistant Root Program testing instructions](<https://googlechrome.github.io/chromerootprogram/cqrp/testing/>) | Google Chrome | 2026-12-07 | used | high |
| S262 | [RFC 9810 — Certificate Management Protocol](<https://www.rfc-editor.org/rfc/rfc9810.html>) | IETF | 2025-07 | used | high |
| S263 | [RFC 9773 — ACME Renewal Information extension](<https://www.rfc-editor.org/rfc/rfc9773.html>) | IETF | 2025-06 | used | high |
| S264 | [Preparing and applying for inclusion in the Chrome Quantum-resistant Root Program](<https://googlechrome.github.io/chromerootprogram/cqrp/apply/>) | Google Chrome | 2026-12-04 | background | high |

</details>

<details>
<summary>Product documentation and field studies (53)</summary>

| ID | Document | Publisher | Published or updated | Use | Confidence |
|---|---|---|---|---|---|
| S300 | [OpenSSL 3.5 series release notes](<https://openssl-library.org/news/openssl-3.5-notes/>) | OpenSSL | 2025-04-08 to 2026-12-01 | used | high |
| S301 | [Go 1.27 release notes](<https://go.dev/doc/go1.27>) | Go project | 2026-08 | used | high |
| S302 | [Go, 256-bit ECC, and Post-Quantum Cryptography](<https://go.dev/blog/go-256ecc-pqc>) | Go project | 2026-12-17 | used | high |
| S303 | [OpenSSH release notes](<https://www.openssh.com/releasenotes.html>) | OpenSSH | 2026-10-06 and 2026-11-05 | used | high |
| S304 | [Changelog through 51.0.1](<https://cryptography.io/en/stable/changelog/>) | PyCA cryptography | 2026-05-04 to 2026-12-03 | used | high |
| S305 | [oqs-provider README](<https://github.com/open-quantum-safe/oqs-provider>) | Open Quantum Safe | rolling | used | high |
| S306 | [rustls release history](<https://github.com/rustls/rustls/releases>) | rustls | 2026-12 | used | high |
| S307 | [TLS Supported Groups in Windows 11 versions 24H2, Windows Server 2025, and later](<https://learn.microsoft.com/en-us/windows/win32/secauthn/tls-supported-groups-in-windows-11-24h2-and-later>) | Microsoft | 2026-12-17 | used | high |
| S308 | [Cross-platform cryptography in .NET](<https://learn.microsoft.com/en-us/dotnet/standard/security/cross-platform-cryptography>) | Microsoft | rolling | used | medium |
| S309 | [CNG algorithm identifiers](<https://learn.microsoft.com/en-us/windows/win32/seccng/cng-algorithm-identifiers>) | Microsoft | 2026-05-30 | used | high |
| S310 | [What is ML-DSA support in AD CS?](<https://learn.microsoft.com/en-us/windows-server/identity/ad-cs/ml-dsa-overview>) | Microsoft | 2026-05-20 | used | high |
| S311 | [JDK 27 release notes](<https://www.oracle.com/java/technologies/javase/27-relnote-issues.html>) | Oracle | 2026-09 | used | high |
| S312 | [Accelerating Transition to Post Quantum Cryptography](<https://blogs.oracle.com/security/post-quantum-cryptography-strategy>) | Oracle | 2026-12-11 | used | high |
| S313 | [Web Crypto API, Node.js 24.24.0](<https://nodejs.org/download/release/latest-v24.x/docs/api/webcrypto.html>) | Node.js | rolling 24.x | used | high |
| S314 | [Red Hat Enterprise Linux post-quantum cryptography](<https://access.redhat.com/security/pqc/rhel>) | Red Hat | rolling | used | high |
| S315 | [Interoperability of RHEL 10 post-quantum cryptography](<https://access.redhat.com/kb/7119430>) | Red Hat | 2026-11-06 | used | high |
| S316 | [Prepare your network for quantum-secure encryption in TLS](<https://support.apple.com/en-us/122756>) | Apple | 2026-06-18 | used | high |
| S317 | [Get ahead with quantum-secure cryptography](<https://developer.apple.com/videos/play/wwdc2025/314/?time=392>) | Apple | 2025-06 | used | high |
| S318 | [PostQuantumKeyAgreementEnabled](<https://firefox-admin-docs.mozilla.org/reference/policies/postquantumkeyagreementenabled/>) | Mozilla | rolling | used | high |
| S319 | [A new path for Kyber on the web](<https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html?hl=pl&m=0>) | Google | 2024-09-13 | used | high |
| S320 | [OpenSSL 4.1 Final Release](<https://openssl-library.org/post/2026-10-23-openssl-41-final-release/>) | OpenSSL | 2026-10-23 | used | high |
| S321 | [OpenSSL blog](<https://openssl-library.org/post/>) | OpenSSL | 2026-11-01 | used | high |
| S322 | [OpenSSL 4.0 series release notes](<https://openssl-library.org/news/openssl-4.0-notes/>) | OpenSSL | unknown | inaccessible | low |
| S323 | [OpenSSL 4.1 series release notes](<https://openssl-library.org/news/openssl-4.1-notes/>) | OpenSSL | unknown | inaccessible | low |
| S324 | [JEP 527](<https://openjdk.org/jeps/527>) | OpenJDK | unknown | inaccessible | low |
| S325 | [OpenSSL 4.0 Final Release](<https://openssl-library.org/post/2026-04-14-openssl-40-final-release/>) | OpenSSL | 2026-04-14 | background | high |
| S326 | [JDK Providers Documentation](<https://docs.oracle.com/en/java/javase/27/security/oracle-providers.html>) | Oracle | JDK 27 | background | high |
| S327 | [Rustls defaults](<https://docs.rs/rustls/latest/rustls/manual/_05_defaults/index.html>) | rustls | rolling | background | high |
| S328 | [What's new in .NET libraries for .NET 11](<https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-11/libraries>) | Microsoft | 2026 | rejected | medium |
| S329 | [Post-quantum keys in AWS KMS](<https://docs.aws.amazon.com/kms/latest/developerguide/pqkeys.html>) | AWS | rolling | used | high |
| S330 | [AWS KMS now supports ML-KEM for post-quantum key encapsulation](<https://aws.amazon.com/about-aws/whats-new/2026/10/kms-ml-kem-post-quantum/>) | AWS | 2026-10-26 | used | high |
| S331 | [AWS Key Management Service pricing](<https://aws.amazon.com/kms/pricing/?loc=ft>) | AWS | rolling | used | high |
| S332 | [Cloud KMS release notes](<https://docs.cloud.google.com/kms/docs/release-notes>) | Google Cloud | 2026-07-16 and 2026-08-06 | used | high |
| S333 | [Key purposes and algorithms](<https://docs.cloud.google.com/kms/docs/algorithms>) | Google Cloud | rolling | used | high |
| S334 | [Cloud Key Management Service pricing](<https://cloud.google.com/kms/pricing>) | Google Cloud | rolling | used | high |
| S335 | [About keys in Azure Key Vault](<https://learn.microsoft.com/en-us/Azure/key-vault/keys/about-keys>) | Microsoft | 2026-11-17 | used | high |
| S336 | [Post-quantum options and backup recovery in Azure Key Vault Premium and Managed HSM](<https://learn.microsoft.com/en-us/answers/questions/6090171/post-quantum-options-and-backup-recovery-in-azure>) | Microsoft community | 2026-12-03 to 2026-12-15 | rejected | low |
| S337 | [Luna HSM firmware 7.9.0](<https://thalesdocs.com/gphsm/luna/7/docs/pci/Content/CRN/Luna/firmware/7-9-0.htm>) | Thales | 2025-07 | used | high |
| S338 | [Supported protocols and ciphers between viewers and CloudFront](<https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/secure-connections-supported-viewer-protocols-ciphers.html>) | AWS | rolling | used | high |
| S339 | [Supported protocols and ciphers between CloudFront and the origin](<https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/secure-connections-supported-ciphers-cloudfront-to-origin.html>) | AWS | rolling | used | high |
| S340 | [Support for post-quantum confidentiality](<https://aws.amazon.com/security/post-quantum-cryptography/aws-pq-readiness-confidentiality/>) | AWS | rolling | used | high |
| S341 | [CloudFront now provides viewer ISP and post-quantum TLS details](<https://aws.amazon.com/about-aws/whats-new/2026/10/cloudfront-viewer-isp-post-quantum-visbility/>) | AWS | 2026-10-30 | used | high |
| S342 | [Protect traffic with post-quantum encryption on Cloudflare](<https://developers.cloudflare.com/use-cases/solutions/protect-traffic-post-quantum-encryption/>) | Cloudflare | 2026-12-15 | used | high |
| S343 | [Post-quantum cryptography](<https://developers.cloudflare.com/ssl/post-quantum-cryptography/>) | Cloudflare | 2026-12-18 | used | high |
| S344 | [CMVP certificate 5298](<https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5298>) | NIST | 2026-06-03 | used | high |
| S345 | [CMVP certificate 5242](<https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5242>) | NIST | rolling | background | high |
| S346 | [Ahead of the deadline, how Cloudflare is upgrading your domain’s cryptography](<https://blog.cloudflare.com/pq-your-domain>) | Cloudflare | 2026-12-11 | used | medium |
| S347 | [Make post-quantum cryptography updates routine with AWS-LC](<https://aws.amazon.com/blogs/security/make-post-quantum-cryptography-updates-routine-with-aws-lc/>) | AWS | 2026-11-25 | used | medium |
| S348 | [ML-KEM post-quantum TLS now supported in AWS KMS, ACM, and Secrets Manager](<https://aws.amazon.com/blogs/security/ml-kem-post-quantum-tls-now-supported-in-aws-kms-acm-and-secrets-manager//>) | AWS | 2025-04-07 | used | medium |
| S349 | [A Systems-Level Performance Study of Post-Quantum TLS with ML-KEM and ML-DSA in Modern OpenSSL](<https://www.mdpi.com/2078-2489/17/11/1098>) | Information 17(11), 1098 | 2026-11-04 | used | medium |
| S350 | [Testing TLS 1.3 PQC on constrained devices and microcontrollers](<https://arxiv.org/pdf/2610.27766>) | Gillot, Buchanan and Turino | 2026-10-20 | used | medium |
| S351 | [The cost of a quantum-safe web](<https://www.elcasecurity.ch/news/cost-quantum-safe-web>) | ELCASecurity | undated | background | low |
| S352 | [The latency cost of post-quantum TLS, measured over 1.2 million handshakes](<https://dartbrowser.com/research-2.html>) | Dart Browser Research | 2026-06-26 | rejected | low |

</details>

[S001]: <https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf>
[S002]: <https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf>
[S003]: <https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf>
[S006]: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-227.pdf>
[S007]: <https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf>
[S019]: <https://csrc.nist.gov/pubs/sp/800/193/final>
[S037]: <https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final>
[S039]: <https://www.nist.gov/publications/security-considerations-code-signing>
[S041]: <https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security>
[S042]: <https://csrc.nist.gov/Projects/Post-Quantum-Cryptography>
[S100]: <https://www.whitehouse.gov/wp-content/uploads/2026/06/eo-14412.pdf#page=2>
[S101]: <https://www.whitehouse.gov/wp-content/uploads/2026/06/m-26-15-execution-of-the-migration-to-post-quantum-cryptography.pdf>
[S102]: <https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0_FAQ_.PDF#page=20>
[S103]: <https://www.nsa.gov/Press-Room/News-Highlights/Article/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/>
[S104]: <https://www.aha.org/system/files/media/file/2026/12/national-security-agency-cybersecurity-advisory-immediate-actions-to-push-toward-post-quantum-december-2026.pdf#page=1>
[S106]: <https://whitehouse.gov/wp-content/uploads/2022/11/M-23-02-M-Memo-on-Migrating-to-Post-Quantum-Cryptography.pdf>
[S107]: <https://www.whitehouse.gov/presidential-actions/2025/06/sustaining-select-efforts-to-strengthen-the-nations-cybersecurity-and-amending-executive-order-13694-and-executive-order-14144/>
[S108]: <https://www.nsa.gov/Resources/CNSA-Suite/>
[S109]: <https://www.ncsc.gov.uk/guidance/pqc-migration-timelines>
[S110]: <https://www.ncsc.gov.uk/news/ncsc-advises-urgent-action-on-migration-to-post-quantum-cryptography>
[S111]: <https://www.ncsc.gov.uk/blogs/supporting-the-uk-through-the-migration-to-post-quantum-cryptography>
[S112]: <https://digital-strategy.ec.europa.eu/en/policies/post-quantum-cryptography>
[S113]: <https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography>
[S114]: <https://publications.europa.eu/resource/cellar/a4c2f277-e8b5-11f1-b745-01aa75ed71a1.0001.02/DOC_1>
[S115]: <https://www.publikationen-bundesregierung.de/pp-de/publikationssuche/post-quanten-kryptografie-2456584>
[S116]: <https://docs.publicnow.com/viewDoc?filename=99417%5CEXT%5C4DF02805DAF9D09118ADAC0C96099C236B9147A7_914D01611A759FAAF0158D4105B4173FC4F9411D.PDF#page=5>
[S117]: <https://cyber.gouv.fr/enjeux-technologiques/cryptographie-post-quantique/faq-pqc/>
[S118]: <https://cyber.gouv.fr/actualites/courbes-elliptiques-et-transition-post-quantique/>
[S119]: <https://www.canada.ca/en/government/system/digital-government/policies-standards/spin/migrating-government-canada-post-quantum-cryptography.html>
[S120]: <https://www.cyber.gc.ca/en/guidance/roadmap-migration-post-quantum-cryptography-government-canada-itsm40001>
[S121]: <https://www.cyber.gov.au/publication/planning-for-post-quantum-cryptography>
[S122]: <https://www.cyber.gov.au/blog/acting-now-on-post-quantum-cryptography>
[S123]: <https://www.cyber.gov.au/ism/2026-12/guidelines-for-cryptography>
[S124]: <https://www.csa.gov.sg/news-events/press-releases/csa-sets-out-quantum-safe-migration-timeline-for-organisations-and-launches-new-grant/>
[S125]: <https://www.csa.gov.sg/alerts-and-advisories/advisories/ad-2026-020/>
[S126]: <https://www.cyber.go.jp/pdf/council/cs/n08/08document4.pdf#page=4>
[S127]: <https://www.gov.uk/government/publications/advancing-a-coordinated-roadmap-for-the-transition-to-post-quantum-cryptography-in-the-financial-sector/g7-cyber-expert-group-statement-on-advancing-a-coordinated-roadmap-for-the-transition-to-post-quantum-cryptography-in-the-financial-sector-january-20>
[S128]: <https://master-dst.digifootprint.gov.in/static/uploads/2026/07/dba5f97fa8f4c8db5ef668306548a470.pdf#page=108>
[S129]: <https://www.niti.gov.in/sites/default/files/2026-12/Quantum-Risk-Assessment-Framework.pdf#page=30>
[S130]: <https://www.pib.gov.in/PressReleaseIframePage.aspx?Lang=1&PRID=2351031&Reg=3>
[S131]: <https://nzism.gcsb.govt.nz/about-the-nzism/change-overview>
[S132]: <https://www.ncsc.govt.nz/news/new-zealand-information-security-manual-nzism-v4-0-released/>
[S134]: <https://www.ncsc.nl/nieuws/ga-aan-de-slag-met-de-migratie-naar-post-quantumcryptografie>
[S135]: <https://www.gov.br/iti/pt-br/assuntos/noticias/iti-na-midia/enylson-camolesi-detalha-a-preparacao-da-icp-brasil-para-o-pos-quantico>
[S151]: <https://www.ncsc.gov.ie/pdfs/Gov-NCSC-National-Roadmap-PQC-DIGITAL.pdf#page=3>
[S200]: <https://www.rfc-editor.org/rfc/rfc10024.html>
[S201]: <https://www.iana.org/assignments/tls-parameters/>
[S202]: <https://www.rfc-editor.org/rfc/rfc9846.html>
[S204]: <https://www.rfc-editor.org/rfc/rfc9001.html>
[S205]: <https://www.rfc-editor.org/rfc/rfc9000.html>
[S206]: <https://datatracker.ietf.org/doc/draft-ietf-tls-mlkem/>
[S207]: <https://www.rfc-editor.org/rfc/rfc10042.html>
[S208]: <https://www.openssh.org/pq.html>
[S209]: <https://datatracker.ietf.org/doc/draft-ietf-sshm-composite-sigs/>
[S210]: <https://www.rfc-editor.org/rfc/rfc9370.html>
[S211]: <https://datatracker.ietf.org/doc/draft-ietf-ipsecme-ikev2-mlkem/>
[S212]: <https://www.iana.org/assignments/ikev2-parameters/>
[S213]: <https://www.rfc-editor.org/rfc/rfc8784.html>
[S214]: <https://www.rfc-editor.org/rfc/rfc9867.html>
[S215]: <https://www.wireguard.com/protocol/>
[S216]: <https://docs.strongswan.org/docs/6.0/news/whatsNew.html>
[S217]: <https://datatracker.ietf.org/doc/draft-ietf-tls-mldsa/>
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
[S239]: <https://datatracker.ietf.org/doc/draft-ietf-tls-composite-mldsa/>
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
[S250]: <https://blog.cloudflare.com/automatic-key-exchange-for-origins/>
[S251]: <https://arxiv.org/abs/2612.10400>
[S259]: <https://groups.google.com/a/ccadb.org/g/public/c/E4M_IG6VT_o>
[S260]: <https://googlechrome.github.io/chromerootprogram/cqrp/faq/>
[S261]: <https://googlechrome.github.io/chromerootprogram/cqrp/testing/>
[S262]: <https://www.rfc-editor.org/rfc/rfc9810.html>
[S263]: <https://www.rfc-editor.org/rfc/rfc9773.html>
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
[S346]: <https://blog.cloudflare.com/pq-your-domain>
