# Where the pilot runs

The research folder was empty at intake and had no application, dependency lockfile, test harness or deployment definitions. The checked-in repository is a reference package. No consumer’s provider versions, deployment topology or legal scope were assumed verified.

## Path mapping

1. Keep this package intact as a read-only reference. Inputs starting with `01-Research/` or `02-Implementation/` are relative to the package directory. Bare receipt filenames are under the receiving project’s private `work/pqc-pilot/` directory.
2. Open a separate, approved receiving project. Before making changes, read its instructions, build manifests, release process and actual test commands. Identify the deployed artifacts, including vendor and OS components. Resolve collisions or existing evidence paths with the owner. Do not overwrite earlier decisions.
3. The proposed target paths below are relative to that receiving project. Use its controlled evidence workspace, mapped to these names, outside public version control. Only sanitized records may leave the authorized environment. The cards create evidence records. Any application change beyond the approved fixture needs a separate target-specific implementation plan.

| Phase | Proposed private records | Responsible roles |
|---|---|---|
| 1 | `scope.md`, `inventory.csv` | Service and data owners |
| 2 | `policy.md`, `profiles.md` | Security authority and platform engineer |
| 3 | `transport.json`, `compatibility.md` | Service engineer and operations |
| 4 | `signing.md`, `recovery.md` | Release and storage custodians |
| 5 | `rehearsal.md`, `decision.md` | Operations lead and independent reviewer |

All rows use the same base directory. Raw receipts remain in the receiving project’s protected store. Reference them by opaque ID. Document retention and expiration with its owner. Reuse the [templates](Templates/) and [sample inventory](../01-Research/data/inventory-example.csv) for structure. Never count sample data as a completed test.
