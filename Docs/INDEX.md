# Post-quantum security and practices

**Edition 1.0** · Evidence through 2026-12-26 · Review run 2026-12-27 UTC

Read the [executive summary](01-Research/Executive-Summary.md) first. To review a service, copy the [one-page checklist](02-Implementation/Templates/Project-checklist.md) and [blank inventory](01-Research/data/inventory-template.csv) to a private workspace.

For a review with an AI agent, copy the [standalone guide](../PQC-AGENT-GUIDE.md) into the project you want to review. The [repository README](../Readme.md) includes the full reference tables.

## Volume 1 · Research

| If you’re working on… | Start here |
|---|---|
| Priorities, data retention or hardware refresh | [What to protect first](01-Research/01-What-to-protect.md) |
| Algorithm choice, key sizes or FIPS validation | [Standards and assurance](01-Research/02-Standards-and-assurance.md) |
| A deadline, contract or national security requirement | [Policy and deadlines](01-Research/03-Policy-and-deadlines.md) |
| TLS, QUIC, SSH, IPsec or WireGuard | [Transport and VPNs](01-Research/04-Transport-and-VPN.md) |
| Certificates, signed tokens, email or DNSSEC | [PKI and formats](01-Research/05-PKI-and-formats.md) |
| Library versions, cloud endpoints, KMS or HSM support | [Runtimes and providers](01-Research/06-Runtimes-and-providers.md) |
| Latency, traffic volume or capacity planning | [Field evidence and measurement](01-Research/07-Field-evidence.md) |
| Backups, software updates, passkeys or messaging | [Applications, storage and recovery](01-Research/08-Applications-storage-and-recovery.md) |
| Service ownership, rollout, monitoring or rollback | [Inventory and operations](01-Research/09-Inventory-and-operations.md) |
| A supplier review or budget | [Costs and procurement](01-Research/10-Costs-and-procurement.md) |

### Data, sources and limitations

- [Workbook](01-Research/Research-Data.xlsx) · [Source register](01-Research/Source-Register.csv) · [Scope, counts and limits](01-Research/Source-Coverage.md) · [Search log](01-Research/Search-Log.md)
- [18 parameter sets](01-Research/data/parameters.csv) · [54 policy entries](01-Research/data/policy.csv) · [32 protocol entries](01-Research/data/protocols.csv) · [33 platform capabilities](01-Research/data/platforms.csv)
- [Example inventory](01-Research/data/inventory-example.csv) · [Labor scenarios](01-Research/data/cost-scenarios.csv)

## Volume 2 · Proposed non-production pilot

[Plan](02-Implementation/PLAN.md) · [Requirements](02-Implementation/Product-Requirements.md) · [Architecture](02-Implementation/Architecture.md) · [Repository mapping](02-Implementation/Repository-Plan.md) · [Working rules](02-Implementation/AGENTS.md)

[Launch guide](Agent-Launch-Guide.md) · [Dependency graph](02-Implementation/Dependency-Graph.json) · [Release scope](02-Implementation/Release-Scope.json)

| Phase | Card | Estimate |
|---|---|---:|
| 1 | [T001 · Bound the service and name its owners](02-Implementation/Agent-Tasks/T001.yaml) | 3 h |
| 1 | [T002 · Reconcile cryptographic uses](02-Implementation/Agent-Tasks/T002.yaml) | 7 h |
| 2 | [T003 · Resolve obligations and assign priorities](02-Implementation/Agent-Tasks/T003.yaml) | 4 h |
| 2 | [T004 · Select supported profiles and test budgets](02-Implementation/Agent-Tasks/T004.yaml) | 6 h |
| 3 | [T005 · Observe the baseline and hybrid path](02-Implementation/Agent-Tasks/T005.yaml) | 8 h |
| 3 | [T006 · Exercise policy failure and operational limits](02-Implementation/Agent-Tasks/T006.yaml) | 5 h |
| 4 | [T007 · Qualify artifact verification and signer rotation](02-Implementation/Agent-Tasks/T007.yaml) | 6 h |
| 4 | [T008 · Restore both generations of stored records](02-Implementation/Agent-Tasks/T008.yaml) | 6 h |
| 5 | [T009 · Rehearse change reversal and exceptions](02-Implementation/Agent-Tasks/T009.yaml) | 5 h |
| 5 | [T010 · Issue an independent readiness decision](02-Implementation/Agent-Tasks/T010.yaml) | 4 h |

### Templates

[Field guide](02-Implementation/Templates/Inventory-guide.md) · [Supplier review](02-Implementation/Templates/Supplier-review.md) · [Test matrix](02-Implementation/Templates/Test-matrix.md) · [Trial schema](02-Implementation/Templates/Trial.schema.json) · [Synthetic example](02-Implementation/Templates/Trial.example.json) · [Exception request](02-Implementation/Templates/Exception.md) · [Decision record](02-Implementation/Templates/Decision-record.md)

The plan requires a receiving project and separate approval. No pilot, deployment or purchase was performed. The [manifest](manifest.json) lists byte counts and SHA-256 checksums. The [edition record](package-info.json) records the cutoff. No PDFs are included.
