# Acceptance worksheet

**Run ID** · **Date** · **Reviewer** · **Scope and build** · **Baseline** · **Candidate** · **Permitted lab** · **Harness and reproducible invocation**

Before running, write the required cohorts, policy, numeric success and latency budgets, minimum sample size, restore time, approved exceptions and stop conditions. Keep synthetic negative test cases separate from ordinary traffic. Record actual outcome, sample size and evidence reference per case. All rows below are unexecuted.

| Case | Task | Fixture and observation | Pass condition | Result / evidence |
|---|---|---|---|---|
| C01 | T001 | Trace upload, update and restore boundaries | Each boundary has an operator, owner and scope decision | |
| C02 | T002 | Remove one origin reference in a copy, then restore it | Reconciliation detects the omission and duplicate IDs | |
| C03 | T003 | Compare a private root with a public CA under a trust program | Applicability and action differ where policy differs | |
| C04 | T004 | Compare exact service with a roadmap or different provider tier | Unsupported claim stays unverified | |
| C05 | T005 | Full baseline and candidate on A and B | Client and endpoint agree on required group and identity per hop | |
| C06 | T005 | Resumption, renewal, rollover and any early-data path | Separate evidence, explicit policy for each mode and no invented group | |
| C07 | T006 | Approved legacy-only lab peer under required and preferred modes | Required rejects for the expected reason. Preferred requires an authorized exception | |
| C08 | T006 | Unsupported test identity, wrong name or expired lab chain | No successful unauthorized identity | |
| C09 | T006 | Cold start, constrained MTU and impaired link under agreed load | Success, bytes, memory, CPU, p95 and p99 within budgets or hold | |
| C10 | T007 | Current and oldest verifiers, valid sample, rotated signer and rescue image | All required positive cases verify under documented policy | |
| C11 | T007 | Wrong signer, obsolete version, changed fixture or absent required signature | Every negative case rejected before install | |
| C12 | T008 | Restore oldest and newest records with an authorized second reader | Digests, counts, audit and recovery time pass, repeat is idempotent | |
| C13 | T008 | Ineligible reader and unsupported envelope version | No plaintext returned, actionable error and protected audit event | |
| C14 | T009 | Loss of candidate endpoint during a lab change | Approved route or safe pause, alerts and tested restoration | |
| C15 | T009 | Expired exception in a copy of the decision | Hold recorded, no silent continuation | |
| C16 | T010 | Recalculate scores with one required receipt missing | Hold recorded and affected claim removed | |

**Final reconciliation.** Counts of attempted, passed, failed, blocked and unrun cases must agree. A missing result is unrun. Record any excluded case with scope rationale, reviewer and date. Reference [trial contract semantics](../Architecture.md) for the transport file.
