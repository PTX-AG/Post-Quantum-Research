# Proposed post-quantum migration pilot

**Status — awaiting approval.** The research repository contains guidance only. This plan is for a receiving project with an approved non-production environment. It creates a decision packet, with no production cutover. Start with the [scope card](Agent-Tasks/T001.yaml) after approval.

## Boundaries and architecture decision

One synthetic upload crosses a gateway and an origin service. One signed artifact exercises a verifier upgrade. One retained backup family exercises recovery. Use maintained libraries and supported provider APIs, with versioned policy and per-hop evidence. No new cryptographic algorithm, unapproved network testing, production key access, vendor purchase or deployment is in scope. Review the [architecture](Architecture.md), [requirements](Product-Requirements.md), [workspace mapping](Repository-Plan.md) and [working rules](AGENTS.md).

A service engineer, trust or data owner, security reviewer and operations lead share **54 person-hours** in the working estimate. Assumes existing harnesses, test identities and fixtures. At six productive hours per day for a single contributor this is nine working days before waiting for reviews, approvals or suppliers. With independent specialists, T007 and T008 can run together during phase 4. The longer serial path through phase gates is 48 hours under that assumption. See [cost sensitivity](../01-Research/10-Costs-and-procurement.md).

The [cards](Agent-Tasks/) control task scope. [Dependencies](Dependency-Graph.json) are technical prerequisites. Phase approval controls start order as well. All ten tasks belong to the [first lab release](Release-Scope.json). Stop after each phase for approval. A file check below establishes presence or parseability only. Run the behavioral cases in the [test matrix](Templates/Test-matrix.md) using the target's supported tooling and record exact commands and results privately.

### Phase 1: Scope and inventory

**Goal:** Reconcile the protected workflow, owners and data lifetime.

- [ ] T001: Bound the service and name its owners
- [ ] T002: Reconcile cryptographic uses

**Acceptance:** Each asset maps to a distinct cryptographic use or an explicit gap. Unowned mandatory work stays blocked.

**Tests:** `test -s work/pqc-pilot/scope.md && test -s work/pqc-pilot/inventory.csv`

Check the fixture with the origin row removed. The reviewer must detect the missing hop. Review [T001](Agent-Tasks/T001.yaml) and [T002](Agent-Tasks/T002.yaml) for the exact cases. Estimated 10 hours.

### Phase 2: Policy and profile selection

**Goal:** Approve the exact profile, build, peers, fallback rules and numeric budgets.

- [ ] T003: Resolve obligations and assign priorities
- [ ] T004: Select supported profiles and test budgets

**Acceptance:** No unexplained obligation, dependency or validation gap remains on a path selected for trial.

**Tests:** `test -s work/pqc-pilot/policy.md && test -s work/pqc-pilot/profiles.md`

Re-evaluate a configuration with a different provider version. It must lose verified status until checked. Review [T003](Agent-Tasks/T003.yaml) and [T004](Agent-Tasks/T004.yaml) for the exact cases. Estimated 10 hours.

### Phase 3: Transport trial

**Goal:** Observe negotiated properties per hop, client impact and required-mode failure handling.

- [ ] T005: Observe the baseline and hybrid path
- [ ] T006: Exercise policy failure and operational limits

**Acceptance:** Two hops have receipts. Mandatory success requires approved negotiation and identity. Failures and unknowns remain visible. All preset performance and availability limits pass.

**Tests:** `python3 -m json.tool work/pqc-pilot/transport.json >/dev/null && test -s work/pqc-pilot/compatibility.md`

Validate the file against the trial schema, reconcile counts and run the transport cases in the test matrix using the approved receiving-project harness. Review [T005](Agent-Tasks/T005.yaml) and [T006](Agent-Tasks/T006.yaml) for the exact cases. Estimated 13 hours.

### Phase 4: Signing and recovery

**Goal:** Demonstrate verifier-first rollout, rotation and authorized restoration.

- [ ] T007: Qualify artifact verification and signer rotation
- [ ] T008: Restore both generations of stored records

**Acceptance:** Every supported verifier and required archive cohort passes. Wrong identities, disallowed versions and unsupported formats fail safely.

**Tests:** `test -s work/pqc-pilot/signing.md && test -s work/pqc-pilot/recovery.md`

Run the artifact and recovery cases, independently compare restored content to the test fixtures and verify recovery time. Review [T007](Agent-Tasks/T007.yaml) and [T008](Agent-Tasks/T008.yaml) for the exact cases. Estimated 12 hours.

### Phase 5: Rehearsal and decision

**Goal:** Rehearse reversibility, reconcile evidence and decide whether to plan a limited rollout.

- [ ] T009: Rehearse change reversal and exceptions
- [ ] T010: Issue an independent readiness decision

**Acceptance:** A reviewer can reproduce the outcome. Any missing mandatory evidence, unresolved deadline, expired exception or incorrect acceptance yields hold.

**Tests:** `test -s work/pqc-pilot/rehearsal.md && test -s work/pqc-pilot/decision.md`

Run continuity and review cases, then recalculate metrics with one required receipt removed. A hold is a valid decision and blocks advancement. Review [T009](Agent-Tasks/T009.yaml) and [T010](Agent-Tasks/T010.yaml) for the exact cases. Estimated 9 hours.

## Definition of done and reversal

All ten cards must have dated receipts, actual results and a reviewer. A hold identifies a failed gate, accountable owner and retest plan. Missing tests stay open. A positive decision allows the team to propose a separate rollout with scope, support windows, budget and explicit authorization. No receipt here grants release authority.

Risks include immutable clients, incomplete inventories, remote signing capacity, chain replacement, different regional features and loss of historical readability. Keep known-good approved configurations and tested readers. Stop expansion on policy or availability failure. Pause a required flow when no compliant route exists. Never roll signing state backward or reactivate a revoked key. Later work includes additional client cohorts, production monitoring and retirement. Draft-only profiles stay in a separately approved lab.
