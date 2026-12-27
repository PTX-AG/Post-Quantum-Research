# 09 · Build a migration program that can prove coverage

**Make the unit of work a cryptographic use, not a product name.** A load balancer can terminate a browser session, initiate a second one, read an admin credential and validate a software update. These have different owners and success conditions. The following process adapts ETSI’s inventory-first approach and NIST’s visibility and agility guidance. It is a proposed operational design. [S014] [S021] [S047] [S048]

## Establish a denominator

Freeze a dated list of in-scope applications, datasets, sites, clients, partner interfaces and recovery systems from records the owner already maintains. Identify missing owners and systems before estimating completion. Use the [inventory template](data/inventory-template.csv) for each distinct use and the [worked example](data/inventory-example.csv) to interpret it.

| Evidence stream | What it can establish | What it can miss | Reconciliation |
|---|---|---|---|
| Service catalog, diagrams and contracts | Intended scope and owners | Shadow exports, offline hardware | Owner walkthrough of one request and one restore |
| Build manifests, SBOM and cryptography bill of materials (CBOM) | Declared components and known crypto assets | Statically bundled code, dead dependencies, platform providers | Compare shipping artifact versions to provider and deployment records |
| Approved configuration and certificate records | Enabled policies, expiry, chains, key roles | Runtime negotiation, alternate trust paths | Match observed full sessions and actual chain per client class |
| Authorized aggregate endpoint telemetry | Negotiated groups, failure reasons, use by cohort | Dormant jobs, redaction, resumption, low traffic | Label sampling window and missing coverage, repeat on synthetic full sessions |
| KMS/HSM policy and service audit | Key versions and operations inside custody boundary | Copies outside it, unsupported restores | Restore a synthetic object and reconcile all wrapper versions |
| Supplier attestation and release documentation | Intended support by product/version/region | Enabled tenant behavior, custom builds, roadmap drift | Request a dated test and confirm jointly on non-production systems |

CycloneDX CBOM can relate cryptographic assets to software components. Preserve native references if available. The CSV in this package is a decision worksheet, not a CycloneDX implementation. Treat the full inventory as sensitive architecture information. Keep access controlled, minimize identifiers, set retention, and publish only sanitized aggregates. [S022]

## A minimal workflow

1. **Classify** each use as key establishment, authentication, signing, verification, key protection or recovery. Give a common flow ID to related edges. Separate provider capability, active configuration, observed use and independent assurance.
2. **Prioritize** using the [risk model](01-What-to-protect.md). Tag current trust or procurement deadlines and unchangeable hardware. Attach evidence and a date to each assertion. Ask the owner to resolve contradictory records.
3. **Design** versioned policy profiles. A profile lists permitted purposes, protocols, providers, trust roots, configurations and failure behavior. Unknown identifiers fail review. Deploy signed or access-controlled policy with change history. Do not expose unrestricted runtime algorithm choice.
4. **Pilot** on a reversible non-production path with a baseline, a preferred cohort and a required cohort. A preferred cohort may use a documented, explicitly permitted legacy route. A required cohort must reject a missing required property and must never silently retry with an inferior profile.
5. **Promote** only after approval of security, interoperability, performance and recovery results. Canary by endpoint and client version, observe error budgets through at least one renewal or rotation, then retire the affected legacy path and check dormant use.
6. **Reassess** on new vendor releases, provider changes, alternate regional routes, authentication changes, restore exercises and standards revisions. Prepare a dated exception if any path remains outside policy.

## Operational measures

Count the population once. Keep the period, source, sample size and missingness with every chart. Distinguish event counts from unique assets. A million sessions on one machine are still one machine.

| Measure | Numerator / denominator | Decision |
|---|---|---|
| Inventory reconciliation | Unique in-scope assets with owner-reviewed use records / all in-scope assets in the frozen catalog | Missing owners and unreviewed assets stay visible |
| Required-flow coverage | Flows with evidence for every required hop and both applicable roles / all required flows | One unobserved required hop prevents a pass |
| Hybrid full-session success | Full attempts completing with the approved group / all eligible full attempts, including failures and unknown result | Report by route, version and policy. Show resumption separately |
| Unapproved fallback | Successful sessions using a forbidden group / successful required sessions | Any occurrence stops expansion. Report count even when rate undefined |
| Signing coverage | Supported verifier cohorts passing all positive and rejection cases / all required verifier cohorts | Include oldest, offline and rescue images |
| Recovery coverage | Restored and integrity-checked required cohorts / all required backup cohorts | A successful current restore says little about historical formats |
| Exceptions | Count by owner, expiry, risk and control, including overdue items | Treat missing or elapsed expiry as a blocker for the affected scope |

**Illustration.** Of 1000 full attempts, 970 used the approved group, 10 succeeded on an authorized legacy path, 15 failed and 5 had no group result. Full-attempt coverage is 970/1000 = 97%. The known successful subset is 970/980 ≈ 98.98% hybrid. A separate 800 resumed sessions cannot inflate either rate. A zero denominator means “no evidence”. A single forbidden success fails a required route even if the aggregate rounds to 100%.

## Performance, observability and incident handling

Compare the same build, path, client mix, network conditions and load with only the target profile varied. Separate full, resumed, retry and early-data cases, and record CPU, memory high-water marks, handshake bytes, p50/p95/p99 latency, timeout and error counts. Observe transport and application completion. Use sample sizes sufficient for the percentile and decision. Record raw counts with confidence limits for rare failures. A small clean test cannot prove zero production failures.

- A QUIC preprint describes 1.19 million emulated handshakes across 672 configurations on four network models. Its example three-certificate ML-DSA-44 chain needed another round trip under a tested LTE model. A second preprint used 30 repetitions per configuration and found material serialization delays on Bluetooth. These are author reports. They motivate separate network and CPU tests. They do not predict a project’s latency. [S251] [S252]
- Alert on missing required groups, sudden increases in retries or unknown outcomes, trust failures, signer latency, key version drift, failed restores, old-writer reappearance and expired exceptions. Use opaque cohort labels and coarse time buckets. Never log secrets, payloads, private keys, seed material, session tickets or identifying client traces.
- **On an unexpected downgrade or chain failure**, stop cohort expansion, preserve redacted counters and release identifiers, assess exposure with the security owner and compare to last approved state. Route required traffic only to a compliant healthy endpoint or keep it unavailable. Restore a prior build only if it still satisfies current policy. Exercise continuity plans for dependent users.
- **On potential key compromise**, use the established incident process for containment, revocation, replacement, notification and recovery. Reconcile affected copies and update trust stores. An implementation rollback cannot undo a disclosure or justify reinstating a revoked key.

## Governance evidence

GAO reported that none of 24 selected agencies fully met all three assessed preparation practices. The data table reports 23 of 24 in the unaddressed category for testing. These findings concern the assessed agencies and audit window. They motivate assigning a budget and test owner before a roadmap is called ready. [S043] [S044]

The UK financial regulators’ November 2026 effective practices describe board information on inventory, priorities and third parties. They explicitly distinguish these practices from formal expectations. The NCCoE CSWP 48 mapping reviewed here was a draft. Use these to structure evidence and discussion, never as a substitute for a governing control assessment. [S020] [S045] [S046]

Proposed monthly review packet: denominator changes, priority flows, critical trust dates, actual migrations, regression and restore trends, funding deltas, supplier decisions, exception expirations and a named decision-maker. Escalate urgent advisories through the existing change process between reviews.

[S014]: <https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final>
[S020]: <https://csrc.nist.gov/pubs/cswp/48/mapping-migration-to-pqc-project-capabilities-to-r/ipd>
[S021]: <https://www.nccoe.nist.gov/applied-cryptography/migration-to-pqc>
[S022]: <https://cyclonedx.org/capabilities/cbom/>
[S043]: <https://www.gao.gov/products/gao-27-108740>
[S044]: <https://www.gao.gov/assets/900/891133.pdf>
[S045]: <https://www.bis.org/publications/paper-158-quantum-readiness-financial-system-roadmap>
[S046]: <https://www.bankofengland.co.uk/prudential-regulation/publication/2026/november/effective-practices-cyber-risk-and-resilience-management-relating-to-quantum-computing/>
[S047]: <https://www.etsi.org/deliver/etsi_tr/103600_103699/103619/01.01.01_60/tr_103619v010101p.pdf>
[S048]: <https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.39-upd1.pdf>
[S251]: <https://arxiv.org/abs/2612.10400>
[S252]: <https://arxiv.org/abs/2612.17780>
