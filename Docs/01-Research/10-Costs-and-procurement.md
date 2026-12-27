# 10 · Price a migration and compare supplier evidence

**Budget engineering, compatibility and replacement before quoting an algorithm cost.** The planning unit here is one lab pilot for one application, one managed client class, two TLS hops, one signed test artifact and one backup family. Costs below are hypothetical US dollars. No contract, price guarantee, hardware availability or real staffing is assumed.

## Historical evidence and why it does not price a project

GAO’s 2026 report cites a federal estimate of approximately $7.1 billion to migrate priority systems or replace legacy systems. The report specifically flags contributions from systems unable to support PQC and weaknesses in agency funding assessments. This is a historical government estimate. Dividing by an agency count would give a misleading project budget. [S043] [S044]

The [platform chapter](06-Runtimes-and-providers.md) records public key-month and operation examples. A key version, a region, a replica and a request are different billing units. Re-quote the exact service, key type, region, operation and validation tier. Never transfer a generic software rate to an HSM or assume a supported signature implies KEM availability. [S329] [S330] [S331] [S332] [S333] [S334]

## Recomputable pilot model

[Scenario CSV](data/cost-scenarios.csv) · [Task cards](../02-Implementation/PLAN.md)

| Scenario | Pilot hours × loaded hourly rate | One-time labor | Quarterly hours | Annual recurring labor | First-year labor |
|---|---:|---:|---:|---:|---:|
| Low, existing harness | 36 × $100 | $3,600 | 3 | $1,200 | $4,800 |
| Working case | 54 × $150 | $8,100 | 6 | $3,600 | $11,700 |
| High, compatibility rework | 108 × $200 | $21,600 | 12 | $9,600 | $31,200 |

Working-case pilot hours equal the proposed cards. Recurring labor = four quarters × review hours × rate. First year assumes four complete reviews after the pilot. No double-counting of reviews in pilot hours. Assumes existing non-production infrastructure and a staffed release process. Wait time, all production work, third-party testing fees, formal validation, device replacement and ongoing incident operations are outside these totals. More client classes or trust domains require a new estimate. An extra 10 hours at the working rate adds $1,500 once.

**Add these lines with local evidence.** Keep unknown values blank and flag them as unpriced, never as free.

| Line | Calculation basis | Owner input |
|---|---|---|
| Hardware and client replacement | Incompatible units × installed replacement cost, plus spares and disposal | Fleet age, maintenance windows, spare policy |
| Service custody | Sum of key versions or replicas × months × applicable rate, plus requests by operation and pricing tier | Regional price sheet, quotas and backup rates |
| Traffic and capacity | Measured extra billed bytes by direction × price, plus added compute or device hours at peak | Full/resumed sessions, egress policy, CPU, queue and retry data |
| PKI and assurance | Issuance, renewal, validation, audit, integration and external lab charges | Issuer contract, deployment regions and certification scope |
| Retention and exit | Extra storage months, approved data transfer, recovery exercises, compatible reader support and exit labor | Archive inventory, holds, export rules and transition period |
| Supplier and user impact | Testing windows, retraining, service desk and partner coordination | Partner count, failure rate and loss-of-service assumptions |

Use identical workloads, retention, service levels and validation scope for each bid. For acquisition decisions compare lifetime cost over a named horizon. Separate one-time costs from annual run rate, include the disposal and migration overlap, and state taxes, discount rate and currency conversion explicitly if applicable.

## Supplier decision gates

1. Require a supported **now** version or a separately labeled roadmap. Ask for exact profiles, editions, region, licensing, lifecycle dates, trust assumptions and limitations on redistribution or export. Public documentation grants no new redistribution rights.
2. Request a diagram of where each operation occurs. Require evidence for client-to-service, service-to-origin, backup, update and remote administration paths. Treat any missing path as unknown.
3. Ask who controls generation, rotation, disablement, recovery and deletion. Require documented procedures for a failed transition, loss of a region, vendor exit and end of support. Non-exportable keys may require a service-mediated migration.
4. Require a useful compatibility and support response for a product unable to handle new key or signature sizes. Identify minimum firmware, price of uplift, field recovery and whether independent assurance covers the operation.
5. Assign a human reviewer per requirement. Use **verified**, **conditional**, **unknown** or **fails** with dated evidence. A failing mandatory requirement cannot be averaged away by a lower cost.

Use the [supplier questionnaire](../02-Implementation/Templates/Supplier-review.md). Public evidence supports a shortlist. Only a project-specific test and contract can settle suitability. [S016] [S046] [S048]

## When to reverse the recommendation

Switch from in-place integration to replacement when an immutable verifier, assurance boundary, unsupported peer, unmaintained provider or capacity limit prevents an acceptable rollout. Defer an experimental option if a maintained standard profile achieves the same required outcome. Reopen a decision on a new trust deadline, changed module certificate, supplier end-of-life notice, failed recovery exercise or successor to IR 8547. [S007] [S041] [S042]

[S007]: <https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf>
[S016]: <https://csrc.nist.gov/projects/cryptographic-module-validation-program/validated-modules>
[S041]: <https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security>
[S042]: <https://csrc.nist.gov/Projects/Post-Quantum-Cryptography>
[S043]: <https://www.gao.gov/products/gao-27-108740>
[S044]: <https://www.gao.gov/assets/900/891133.pdf>
[S046]: <https://www.bankofengland.co.uk/prudential-regulation/publication/2026/november/effective-practices-cyber-risk-and-resilience-management-relating-to-quantum-computing/>
[S048]: <https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.39-upd1.pdf>
[S329]: <https://docs.aws.amazon.com/kms/latest/developerguide/pqkeys.html>
[S330]: <https://aws.amazon.com/about-aws/whats-new/2026/10/kms-ml-kem-post-quantum/>
[S331]: <https://aws.amazon.com/kms/pricing/?loc=ft>
[S332]: <https://docs.cloud.google.com/kms/docs/release-notes>
[S333]: <https://docs.cloud.google.com/kms/docs/algorithms>
[S334]: <https://cloud.google.com/kms/pricing>
