# 1 · What to protect first

**Decision.** Start two workstreams together. Move long-lived secrets onto supported quantum-resistant key establishment. Replace brittle trust dependencies while the existing update path still works. Assign one accountable owner for each protected flow and another for each signing hierarchy. For public web services, review near-term CA changes before choosing a lab pilot. [S007] [S014] [S103] [S240] [S241] [S242] [S243]

## Decide at the boundary where protection ends

A file upload may cross a browser connection, an edge proxy, a service mesh, an object store and an export process. Each creates a separate question. What does a future reader of a retained copy learn? What makes the receiving end trust the writer? Which key unlocks a backup? Document a control per boundary and a route back to a known-good state. The following is a proposed review model based on NIST’s migration and key-management guidance. [S007] [S021] [S037]

| Protection objective | First evidence to collect | Dangerous inference | First change to evaluate |
|---|---|---|---|
| Live session confidentiality | Selected group on every full handshake, per hop and client family | An enabled group or TLS 1.3 proves use | Maintained hybrid key exchange on a controlled path |
| Stored confidentiality | Data key, every wrapper, escrow, export, snapshots and backup retention | AES on disk covers all copies | Replace exposed transport and wrapping dependencies, test restore |
| Peer identity | Actual trust path, signature algorithms, certificate and root update channel | A hybrid session implies a PQ certificate | Replace affected issuers, test dual-capable verifiers |
| Long-term authenticity | Evidence chain, timestamp and retention policy | A new signature proves the original signing time | Renew validation evidence while it can be checked |
| Control over future code | Earliest immutable verifier and field recovery path | A new signing service upgrades every bootloader | Upgrade verifiers first or schedule hardware replacement |

**Harvest now, decrypt later** describes the confidentiality problem for material recorded today. A later protocol upgrade cannot retract a captured copy. Classical forward secrecy against later loss of a long-term key and post-quantum protection are separate properties. Authenticity has a different clock. A verifier may keep accepting old signatures for years, even where the signed object carries no secret. Update roots, account recovery and signing credentials deserve attention immediately. [S007] [S019] [S024] [S039] [S103]

## A priority rule that does not require predicting a date

1. Apply binding requirements, emergency advisories and platform trust deadlines first. Record the exact system, authority, action and exception owner. Use the [policy map](03-Policy-and-deadlines.md) and [PKI chapter](05-PKI-and-formats.md).
2. Estimate confidentiality lifetime **L** from creation, replacement lead time **M** including suppliers and retirement, and a chosen planning horizon **H** in years from today. If L + M ≥ H, even data created near migration completion could remain sensitive past the horizon. This is a scheduling screen proposed here. H is a scenario, never a probability or a prediction.
3. For signatures, track the last date the verifier must accept the artifact and the earliest date the verifier can change. Escalate when required acceptance outlives a trusted update route. Prioritize signing roots that authorize other upgrades.
4. Keep unknowns in an owned queue. A critical system with unknown coverage cannot pass review. Reassess on a standards, vendor, contract or trust-store change.

**Worked example, invented inputs.** Records stay confidential 10 years and partner upgrades take 3 years. L + M = 13. The screening rule triggers at H = 5 and H = 10, and does not trigger at H = 15. The decision still changes if a shorter mandatory deadline applies. A one-day access token issued by a root embedded for 12 years gets a separate signing review. Its one-day lifetime says little about the cost of replacing that root.

## Four choices under the same criteria

| Route | Interoperability and support | Cost and reversibility | Decision and reversal trigger |
|---|---|---|---|
| Integrate a maintained protocol stack | Published profile, peer and validation evidence still required | Engineering and compatibility tests, usually reversible by release ring | Preferred for owned paths. Reconsider if no supported build meets policy |
| Buy a managed service or device | Service, region, key type, firmware and export boundary can differ | Recurring usage, migration, exit and replacement costs | Prefer when custody or operations require it. Demand restore and exit evidence |
| Build application integration | Needed for inventories, policy enforcement and migration state | Local maintenance, keep formats versioned and narrow | Build these controls where absent. Delegate cryptography to supported implementations |
| Defer one dependency | Legacy peer, immutable verifier or missing profile | Carries exposure and may create a replacement cliff | Set an owner, compensating controls, expiry and a replacement date. Review earlier if support lands |

Do not treat quantum key distribution as a drop-in replacement for network authentication, artifact signatures or storage recovery. It has special physical-link requirements and still needs authenticated peers. NSA’s negative recommendation specifically concerns US national security systems. A separately funded physical-link evaluation would need a different scope and evidence. [S018]

## Scope of a defensible claim

Use a statement such as “The tested client and origin negotiated the named hybrid group on 500 of 500 full handshakes in the listed lab builds. Peer identity still uses the listed classical chain. Resumption, backups and other regions remain unmeasured.” These are example words and numbers. No system was tested for this publication.

[S007]: <https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf>
[S014]: <https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final>
[S018]: <https://www.nsa.gov/Cybersecurity/Post-Quantum-Cryptography-Resource-Hub/Article-Display/Article/4616320/quantum-cryptographic-solutions-are-limited-compared-to-post-quantum-algorithms/>
[S019]: <https://csrc.nist.gov/pubs/sp/800/193/final>
[S021]: <https://www.nccoe.nist.gov/applied-cryptography/migration-to-pqc>
[S024]: <https://engineering.fb.com/2026/12/21/security/accelerating-metas-migration-to-post-quantum-cryptography/>
[S037]: <https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final>
[S039]: <https://www.nist.gov/publications/security-considerations-code-signing>
[S103]: <https://www.nsa.gov/Press-Room/News-Highlights/Article/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/>
[S240]: <https://blog.google/security/keeping-https-connections-safe-in-chrome/>
[S241]: <https://github.com/apple/apple-root-program/blob/main/policy.md>
[S242]: <https://groups.google.com/a/mozilla.org/g/dev-security-policy/c/Hz2eddjL68c>
[S243]: <https://blogs.windows.com/msedgedev/2026/12/04/post-quantum-certificate-changes-coming-to-microsoft-edge/>
