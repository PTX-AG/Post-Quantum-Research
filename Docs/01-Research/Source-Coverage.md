# Scope and coverage

What should an engineering team adopt, pilot or defer by use case? Evidence cutoff 2026-12-26 inclusive. Compare purpose, authority, finality, interoperability, maintainability, assurance boundary, migration and recovery, size and operational cost. Prioritize data lifetime and replacement lead time. No forecast of a quantum computer, cryptanalysis, live testing or compliance certification.

| Area | Expected coverage |
|---|---|
| Risk and primitives | Confidentiality, authenticity, symmetric keys, FIPS 203/204/205, final and candidate alternatives, KEM and signature guidance, sizes and module validation |
| Policy | US civilian and NSS, UK, EU, Canada, Australia, continental European perspectives and international coordination |
| Protocols | TLS and QUIC, SSH, IPsec and VPN, X.509 and PKI, CMS, JOSE and COSE, messaging and signing, recovery |
| Platforms | Maintained OS and library APIs, cloud edges and KMS, clients and providers, hardware, performance and interoperability field evidence |
| Program | Inventory and prioritization, crypto agility, staged deployment, supply chain, storage and archives, controls, cost model, decisions and reusable pilot |

## Reconciled coverage

| Record family | Total | Cited | Background | Rejected | Inaccessible |
|---|---:|---:|---:|---:|---:|
| General, primitives, operations and applications | 47 | 43 | 1 | 1 | 2 |
| Policy and coordination | 53 | 37 | 8 | 1 | 7 |
| Protocols and trust | 65 | 57 | 4 | 1 | 3 |
| Platforms and field evidence | 53 | 42 | 5 | 3 | 3 |
| **Total** | **218** | **179** | **18** | **6** | **15** |

The units are register records, with 173 high, 26 medium and 19 low reliability ratings. They are not independent studies. URLs can refer to a report and its abstract, a mirror, a separate announcement of the same decision, a standards profile and an implementation of that profile. Evaluate the evidence behind a claim rather than counting links.

| Inventory | Result | Boundaries and next checks |
|---|---|---|
| [Parameter sets](data/parameters.csv) | 3 ML-KEM + 3 ML-DSA + 12 SLH-DSA = 18 of 18 in the three named final standards | No draft extensions in the byte table. Recheck errata, future FIPS and applicable suites |
| [Policy matrix](data/policy.csv) | 54 actions under 15 jurisdiction or coordination labels including the G7 and EU | Selected markets only. Confirm sector-specific instruments, current contracts and exceptions. Recover the original EU roadmap download and national-security documents where access was limited |
| [Protocol matrix](data/protocols.csv) | 32 entries, 7 production-ready, 18 emerging and 7 experimental | Includes alternate formats and policy contexts. Recheck IETF queues, SSH errata, root-program repository history and product interoperability |
| [Platform matrix](data/platforms.csv) | 33 capabilities, 22 production-ready, 8 emerging, 1 experimental and 2 unverified | Selected documented product operations. Verify exact regional SKUs, provider security policies, tenant defaults, release notes, quotas, costs and upgrade paths |
| Operational model | 5 example uses, 3 labor scenarios, 10 future tasks and 16 acceptance cases | Synthetic. Bind a receiving project and produce lab evidence before a deployment decision |

**Production-ready** here means an established standard or shipping capability for the specific stated role, conditional on local qualification. **Emerging** describes work with material interoperability, trust or availability dependencies. **Experimental** is for isolated evaluation. **Unverified** marks insufficient evidence to classify a claim at all. Maturity of a primitive does not propagate automatically to a product or workflow.

## Method and uncertainty

Reviewed official standards, legal and agency documents, standards registries, implementation and release notes, commercial documentation, operator accounts, practical pilots, historical records, academic work and contrary evidence. The [search log](Search-Log.md) records query groups, publication filters and follow-up questions. Issuer text controls normative status. A product maintainer is authoritative about its own stated support. Performance and adoption data remain bounded to the observed cohort. Drafts and proposals support only descriptions of work in progress.

The CSV distinguishes used records from background, rejected and inaccessible leads. **High** means close primary evidence for the statement, **medium** means a bounded claim such as a self-reported rollout, provisional text or indirect copy, and **low** means weak or unavailable evidence. A draft can be highly reliable evidence of its own text while imposing no obligation. Where a primary copy was blocked, a readable alternate has its own record or attributed URL. No substantive claim uses a failed retrieval.

Only dated material through 2026-12-26 and the described living references were considered. Checked dates use UTC. Dynamic references without a historical snapshot have weaker cutoff precision. Announced future changes are plans, not observations of future execution. No paid procurement, private integration, in-person interviews or live system checks were performed. No raw third-party documents are redistributed.

## Decisions that could change

- A revised NIST schedule or applicable new law changes dates and priority. Check the publication record, heading and supersession history before purchasing. [S007] [S041] [S042]
- A root-program change or successful reissuance can change the web emergency queue. Recheck all trust paths and client cohorts. [S240] [S241] [S242] [S243]
- A final RFC can settle an encoding but still leave software support unresolved. Recheck registries, vendors and mixed-version tests. [S201] [S217] [S239]
- A controlled pilot can contradict general performance reports. Retain success and failure denominators, exact topology and encryption and authentication choices. [S251] [S252] [S349]
- Missing vendor attestations, price sheets or field recovery can force a replacement decision. Check support windows, modules, region and rollback with the vendor and operational owner. [S016] [S046]

Coverage is bounded by accessible public sources and selected markets. Two consecutive no-new-result passes were not established across every country, derivative package, forum, archive and vendor. This is a curated engineering review. It makes no claim of systematic-review completeness or universal legal applicability. The next pass should search the actual receiving project's dependencies, authorities and contracted services by exact release and location.

[S007]: <https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf>
[S016]: <https://csrc.nist.gov/projects/cryptographic-module-validation-program/validated-modules>
[S041]: <https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security>
[S042]: <https://csrc.nist.gov/Projects/Post-Quantum-Cryptography>
[S046]: <https://www.bankofengland.co.uk/prudential-regulation/publication/2026/november/effective-practices-cyber-risk-and-resilience-management-relating-to-quantum-computing/>
[S201]: <https://www.iana.org/assignments/tls-parameters/>
[S217]: <https://datatracker.ietf.org/doc/draft-ietf-tls-mldsa/>
[S239]: <https://datatracker.ietf.org/doc/draft-ietf-tls-composite-mldsa/>
[S240]: <https://blog.google/security/keeping-https-connections-safe-in-chrome/>
[S241]: <https://github.com/apple/apple-root-program/blob/main/policy.md>
[S242]: <https://groups.google.com/a/mozilla.org/g/dev-security-policy/c/Hz2eddjL68c>
[S243]: <https://blogs.windows.com/msedgedev/2026/12/04/post-quantum-certificate-changes-coming-to-microsoft-edge/>
[S251]: <https://arxiv.org/abs/2612.10400>
[S252]: <https://arxiv.org/abs/2612.17780>
[S349]: <https://www.mdpi.com/2078-2489/17/11/1098>
