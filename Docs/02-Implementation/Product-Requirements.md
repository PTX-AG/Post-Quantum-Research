# Pilot requirements and acceptance scenarios

These requirements are design proposals drawn from the evidence. They apply to a pilot adopted by another project. No target was inspected or certified.

## Users and decisions

- A service owner traces a sensitive upload across every termination point and distinguishes observed use from configuration.
- A security reviewer identifies the relevant trust programs, approved profiles and exceptions, then checks each against evidence.
- A release engineer demonstrates acceptance of a current authorized artifact and rejection of unacceptable inputs on the oldest supported verifier.
- An operator restores an older object after changing the writer and returns service to a compliant state after a simulated failure.
- An independent reviewer sees whether to proceed to rollout planning, defer a particular dependency or hold the whole proposed change.

## Traceability

### R001 · Bound the service and name its owners

A dated scope names each owner, data lifetime, permitted lab and exclusions. No live customer endpoints are included.

**Acceptance scenario** — Trace the upload, update and restore journeys on the diagram. An unowned boundary must be visibly unresolved.

[T001](Agent-Tasks/T001.yaml) · [S021] [S048]

### R002 · Reconcile cryptographic uses

Every asset has a record or named gap, no duplicate IDs exist and each observation points to evidence. No key bytes or personal details appear.

**Acceptance scenario** — Compare catalog count to mapped assets. Remove a copy of the origin row in a fixture and check that the review flags the gap.

[T002](Agent-Tasks/T002.yaml) · [S021] [S022] [S037]

### R003 · Resolve obligations and assign priorities

Every priority use has a source, due date or explicit unknown, owner and decision. Conflicts prevent selection of an affected profile.

**Acceptance scenario** — Compare a public CA dependency and a private root case. Recompute one lifetime scenario and confirm issuer and leaf keys are distinct in the review.

[T003](Agent-Tasks/T003.yaml) · [S007] [S041] [S241]

### R004 · Select supported profiles and test budgets

Named profiles and peers meet the policy or are explicitly blocked. The owner approves sample sizes and numeric budgets before observations.

**Acceptance scenario** — Compare the provider claim to the exact build. A capability listed only in a different product tier must remain unverified.

[T004](Agent-Tasks/T004.yaml) · [S006] [S015] [S016] [S200]

### R005 · Observe the baseline and hybrid path

All required cohorts have original lab receipts. Unknown required coverage is a hold. The attached interpretation separates transport from authentication.

**Acceptance scenario** — Reconcile attempt totals by hop, build and mode. Each mandatory successful full connection must show the approved group and valid identity. An exception on hop B must prevent end-to-end credit.

[T005](Agent-Tasks/T005.yaml) · [S200] [S202] [S250]

### R006 · Exercise policy failure and operational limits

No silent fallback or wrong-identity acceptance. Failures, unknowns, resumed sessions and latency distributions are separately reported, with each exceeded budget marked hold.

**Acceptance scenario** — The legacy-only test fails on a mandatory path. The mismatched identity is rejected. The preferred case follows only an explicit exception. Recheck bytes, sample sizes and latency against budgets.

[T006](Agent-Tasks/T006.yaml) · [S200] [S251] [S252]

### R007 · Qualify artifact verification and signer rotation

Every required verifier cohort has a result, the rescue route works and no rejected input installs. A missing cohort blocks progression.

**Acceptance scenario** — An approved package verifies. Wrong signer, modified artifact, obsolete version and missing required signature are rejected. An approved recovery image works after lab rotation.

[T007](Agent-Tasks/T007.yaml) · [S002] [S019] [S039]

### R008 · Restore both generations of stored records

The measured recovery time meets the declared objective, all counts reconcile and a retained approved reader can restore both formats. No historical key is destroyed.

**Acceptance scenario** — Authorized reads of both generations match fixture digests. Unauthorized access and an unknown format return no plaintext. Repeating a migration creates no duplicate business records.

[T008](Agent-Tasks/T008.yaml) · [S006] [S037] [S040]

### R009 · Rehearse change reversal and exceptions

A timed exercise documents the last compliant release, decision owner, remaining risks and independently reviewed pass or hold.

**Acceptance scenario** — Withdraw a candidate route in the fixture. Required traffic never proceeds on an unapproved route. Recheck ability to read both generations after reversal.

[T009](Agent-Tasks/T009.yaml) · [S014] [S016] [S048]

### R010 · Issue an independent readiness decision

A second reviewer signs a dated evidence-based decision with no hidden failures, a next action and explicit limits on the claim.

**Acceptance scenario** — Withhold a required receipt in a copy of the record. The decision must become hold. Check that an approved lab result grants no production authority.

[T010](Agent-Tasks/T010.yaml) · [S007] [S041] [S046]

## Outcome measures and exclusions

Measure the [coverage definitions](../01-Research/09-Inventory-and-operations.md) for the declared population. Require 100% of mandatory hops, verifier cohorts and restore cohorts to have qualifying evidence. Require zero incorrect acceptance and zero silent downgrade. Performance and availability must meet predeclared local budgets, including failure rate and recovery time. Missing or unrepresentative samples keep the result open.

Mandatory tests include negative cases. An expected rejection is a passing negative test and remains outside the ordinary success-rate population. Keep expected-rejection trials labeled separately. Exclude production operations, secret export, custom protocols and general claims about other clients or tenants.

[S002]: <https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf>
[S006]: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-227.pdf>
[S007]: <https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf>
[S014]: <https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final>
[S015]: <https://csrc.nist.gov/Projects/Cryptographic-Algorithm-Validation-Program>
[S016]: <https://csrc.nist.gov/projects/cryptographic-module-validation-program/validated-modules>
[S019]: <https://csrc.nist.gov/pubs/sp/800/193/final>
[S021]: <https://www.nccoe.nist.gov/applied-cryptography/migration-to-pqc>
[S022]: <https://cyclonedx.org/capabilities/cbom/>
[S037]: <https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final>
[S039]: <https://www.nist.gov/publications/security-considerations-code-signing>
[S040]: <https://www.rfc-editor.org/rfc/rfc4998.html>
[S041]: <https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security>
[S046]: <https://www.bankofengland.co.uk/prudential-regulation/publication/2026/november/effective-practices-cyber-risk-and-resilience-management-relating-to-quantum-computing/>
[S048]: <https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.39-upd1.pdf>
[S200]: <https://www.rfc-editor.org/rfc/rfc10024.html>
[S202]: <https://www.rfc-editor.org/rfc/rfc9846.html>
[S241]: <https://github.com/apple/apple-root-program/blob/main/policy.md>
[S250]: <https://blog.cloudflare.com/automatic-key-exchange-for-origins/>
[S251]: <https://arxiv.org/abs/2612.10400>
[S252]: <https://arxiv.org/abs/2612.17780>
