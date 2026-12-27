# Post-quantum review for a service

Copy this page into the service’s design review. Fill in the decisions in a private workspace. A checked box needs a dated receipt. This is a template, not evidence about a system.

**Service** · **Owner** · **Build** · **Review date** · **Next review** · **Scope and exclusions**

## What are we protecting?

- [ ] Name the information that needs to stay private and how long it stays sensitive. Include exports and historical copies.
- [ ] Sketch the client, gateway, origin, storage, backup and recovery path. Mark every place a connection terminates.
- [ ] List the keys that authorize logins, software releases, firmware, partner messages and recovery. Identify the oldest verifier we support.
- [ ] Record the actual customer, jurisdiction, platform and issuer requirements. State which dates concern purchasing, deployment or retirement.

| Path or signing role | Observed profile and version | Required behavior | Evidence and gaps | Owner and due date |
|---|---|---|---|---|
| Client to gateway | | | | |
| Gateway to origin | | | | |
| Server and client identity | | | | |
| Stored object, wrapper and backup | | | | |
| Release signer and update verifier | | | | |
| Recovery reader or rescue image | | | | |

## What did we verify?

- [ ] For each live hop, record the selected key exchange separately from peer authentication. Distinguish full, resumed and unknown outcomes.
- [ ] Check the entire certificate chain on supported clients. Verify renewal, alternate issuers and emergency reissuance.
- [ ] Confirm the exact shipping library, device or managed service, its operating mode and any required validation scope.
- [ ] If a property is mandatory, confirm a peer without it cannot complete the operation. Check that failure reported the expected reason.
- [ ] Check the signed artifact on the current, oldest and recovery verifiers. Reject the wrong signer and disallowed versions.
- [ ] Restore a current and an old object using an independent approved reader. Verify contents, authorization and recovery time.
- [ ] Count attempted and completed operations. Report failures, unknowns, retries, approved exceptions, CPU, memory, wire size and tail latency against the agreed budgets.
- [ ] Rehearse a return to a compliant state. If no compliant route exists, record how to pause the flow and whom to notify.

## What can we claim?

**Verified for these builds and cohorts** ·
**Still open, with owner and due date** ·
**Approved exceptions and expiry** ·
**Hold or ready to plan rollout** ·
**Reviewer and date** ·

State each verified property in a sentence a customer could understand. For example, “Our lab clients negotiated hybrid key exchange with the gateway. We have yet to verify the origin connection or the backup reader.” Keep private keys, identifiers, tokens, payloads and detailed logs out of this review.

Check current guidance before signing off. Start with [NIST’s transition report](https://csrc.nist.gov/pubs/ir/8547/final), [the December 2026 update](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security), [hybrid TLS in RFC 10024](https://www.rfc-editor.org/rfc/rfc10024.html) and the trust policies for the clients you support.
