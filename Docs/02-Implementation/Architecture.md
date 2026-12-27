# Reference architecture and evidence contract

**Draft for adaptation.** No application stack exists in this repository. Use the receiving project’s existing service, key manager, artifact verifier, backup reader, approved harness and monitoring. A controlled folder of CSV, JSON and Markdown is sufficient for one pilot. Move to an access-controlled asset database and automated evidence pipeline if concurrent writers, retention controls or repeated fleet imports require it. [S014] [S021] [S037]

## Boundaries

```text
Synthetic client ── A ──> gateway ── B ──> origin ──> encrypted object
      │                     │                │              │
   trust store         terminates TLS     identity      DEK wrapper
                                            │              │
                                      policy gate ──> KMS or HSM
                                                           │
Isolated recovery reader <── approved read + audit ────────┘

Test build ──> release approval ──> test signing service ──> package
                                                                │
                                       current, oldest and rescue verifiers
```

A and B have separate session secrets, policies and peer validation. The gateway sees plaintext inside its trust boundary. Protect the origin-to-key-service path independently, including its caller identity. The drawing abstracts storage and key transport. Include those paths in the inventory even when the active transport experiment covers only A and B.

Only the lab operator changes fixture settings. The signer role cannot approve its own release. The recovery role has read access to authorized samples without key export. Reviewers receive redacted observations. Control access to the full inventory independently. No central service should collect keys, payloads, personal identifiers or session tickets.

## Data and interface

The inventory join key is `use_id` in [inventory-template.csv](../01-Research/data/inventory-template.csv). `flow_id` groups related uses. Keep a dated read-only copy of the scope and dataset behind each decision. See the [field guide](Templates/Inventory-guide.md). The proposed interface is a local file handoff.

- Producer exports one [trial JSON](Templates/Trial.example.json) per review run, following [schema version 1](Templates/Trial.schema.json). The file holds authorized counters. It contains no key material and makes no external calls.
- Consumer validates schema, checks unique case IDs and valid inventory references, then reconciles counts and verifies reviewer access to the cited sanitized receipts. Reject unknown versions or extra properties. Never merge results across different builds or retry policies.
- Each row describes one use, cohort, build, session mode and expectation. `approved`, `legacy` and `unknown` are mutually exclusive **completed** connection counts. `failed` counts incomplete connections. Their sum must equal `attempted`. `identity_errors_accepted` is a subset of completed connections. Count any incorrect acceptance as a hold.
- A required full-session case needs an explicit approved group, no legacy or unknown successes, at least one valid success and a passing availability budget. For an expected rejection all attempts must be rejected for the documented reason. A timeout alone does not prove policy enforcement. Evaluate resumption under its own profile and retain separate receipts. The example intentionally fails the origin coverage gate.
- File schema validation does not enforce arithmetic or cross-file references. For a version change retain the original, map fields to a new versioned copy, reconcile counts, and reject records that cannot be mapped losslessly. Rerunning an import with an identical run and case ID must not double-count. Conflicting duplicates require review.

## State and recovery

`unknown → declared → configured → observed → verified` records evidence strength. A newer build, expired evidence or new policy can return an item to review. Decision states are **open**, **hold** and **ready for rollout planning**. Only a named reviewer can move from open to ready. A superseding decision references the prior one.

Keep independent controls for exchange, identity, signer and storage writer versions. Enable readers before new writes. On a trust or policy failure stop the affected path and report an actionable error without exposing key details. Alert on unexpected legacy successes, failed verification, unknown identity, unsigned artifacts, restore errors and budget overruns. Roll back only to an approved release that still reads the new format. Otherwise isolate the workload and invoke the continuity plan. [S016] [S019] [S037]

[S014]: <https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final>
[S016]: <https://csrc.nist.gov/projects/cryptographic-module-validation-program/validated-modules>
[S019]: <https://csrc.nist.gov/pubs/sp/800/193/final>
[S021]: <https://www.nccoe.nist.gov/applied-cryptography/migration-to-pqc>
[S037]: <https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final>
