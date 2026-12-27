# Executive summary

**Start with trust dependencies that have a deadline and data that will remain confidential for years.** Give each an owner now. In parallel, pilot supported hybrid key establishment and make sure deployed devices can accept new signers and restore retained data. A successful connection proves little about an offline updater, a backup or the next hop. [S007] [S014] [S041] [S103] [S200]

**Evidence through 26 December 2026.** Reviewed on 27 December UTC. This international engineering guide assumes no particular jurisdiction or technology stack. Recommendations and estimates are proposals. No production integration, legal determination or cryptographic certification was performed.

## Decisions for the first review

| Owner | Decision | Evidence to bring |
|---|---|---|
| Web service | Does any served or alternate public chain rely on a P-256 CA? | Issuer replacement plan, chain as built by each affected client, automatic renewal test [S240] [S241] [S242] [S243] |
| Security and procurement | Which dated rule or client policy applies to each asset? | Authority, function, due date, funding, contract and exception owner [S100] [S101] [S102] [S046] |
| Network and application | Which long-lived secrets cross classical-only or unknown paths? | Full and resumed results per hop, peer identity and explicit fallback behavior [S006] [S200] [S202] |
| Release and device | Can every fielded verifier and rescue image accept a new signing profile? | Oldest supported device, signing boundary, upgrade and recovery receipts [S019] [S039] [S050] |
| Data and continuity | Can a second authorized reader restore every retained generation? | Wrapper versions, replicas, export format, restore time and evidence renewal [S037] [S040] |

## Why the timing changed

- **December 3.** NIST urged organizations to accelerate high-risk and critical migrations. Its December 14 project page still cited the October 2026 final IR 8547. That report sets the general NIST deprecation window after 2030 and disallowance after 2035 for the listed public-key schemes. An earlier replacement schedule was announced as forthcoming. No revised table was verified by the cutoff. [S007] [S008] [S041] [S042]
- **January and March 2027.** US NSS acquisition requirements and public CA program changes create earlier decisions for different populations. Apple’s January 15 rule concerns CA signing. March 15 is a trust transition across multiple client programs. A leaf’s key alone is insufficient to determine impact. [S102] [S240] [S241] [S242] [S243]
- **Different functions move at different speeds.** Final NIST primitives and the TLS 1.3 hybrid standard make controlled exchange adoption practical. Certificate acceptance, identity protocols, storage and device signing still depend on the precise profile and deployed peers. [S001] [S002] [S003] [S200] [S217] [S244]

## What to fund

A reversible pilot covering two transport hops, one signed artifact and one restore family is estimated at **54 person-hours**. At an illustrative $150 per hour the initial labor is **$8,100**. The [sensitivity model](10-Costs-and-procurement.md) gives $3,600–$21,600 initial labor, excluding infrastructure, hardware, validation and rollout. Local rates and asset counts must replace these assumptions.

**Release gate.** Require observed evidence on every mandatory hop, successful verification and restore on all required cohorts, no unapproved fallback, no incorrect acceptance, and compliance with predeclared service and recovery budgets. Keep a time-limited exception process and block unsupported mandatory cases. The [proposed plan](../02-Implementation/PLAN.md) ends at a readiness decision.

## How strong is the evidence?

The [register](Source-Register.csv) has **218 records**. Of these, 179 are cited, 18 provide background, 6 were rejected and 15 could not be retrieved. Several are distinct views of the same publication. Deployment metrics include vendor reports and preprints, each scoped in the [field evidence](07-Field-evidence.md). Dynamic pages and market or regulatory coverage remain partial. See [coverage and gaps](Source-Coverage.md) for unresolved questions.

**First action.** Walk one sensitive request through the [inventory worksheet](data/inventory-template.csv). Include the issuer, origin, archive and recovery reader. Use the [five-row example](data/inventory-example.csv) to see why configured or missing evidence cannot establish end-to-end coverage.

[S001]: <https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf>
[S002]: <https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf>
[S003]: <https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf>
[S006]: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-227.pdf>
[S007]: <https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf>
[S008]: <https://csrc.nist.gov/pubs/ir/8547/final>
[S014]: <https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final>
[S019]: <https://csrc.nist.gov/pubs/sp/800/193/final>
[S037]: <https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final>
[S039]: <https://www.nist.gov/publications/security-considerations-code-signing>
[S040]: <https://www.rfc-editor.org/rfc/rfc4998.html>
[S041]: <https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security>
[S042]: <https://csrc.nist.gov/Projects/Post-Quantum-Cryptography>
[S046]: <https://www.bankofengland.co.uk/prudential-regulation/publication/2026/november/effective-practices-cyber-risk-and-resilience-management-relating-to-quantum-computing/>
[S050]: <https://blog.google/security/post-quantum-security-on-android/>
[S100]: <https://www.whitehouse.gov/wp-content/uploads/2026/06/eo-14412.pdf#page=2>
[S101]: <https://www.whitehouse.gov/wp-content/uploads/2026/06/m-26-15-execution-of-the-migration-to-post-quantum-cryptography.pdf>
[S102]: <https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0_FAQ_.PDF#page=20>
[S103]: <https://www.nsa.gov/Press-Room/News-Highlights/Article/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/>
[S200]: <https://www.rfc-editor.org/rfc/rfc10024.html>
[S202]: <https://www.rfc-editor.org/rfc/rfc9846.html>
[S217]: <https://datatracker.ietf.org/doc/draft-ietf-tls-mldsa/>
[S240]: <https://blog.google/security/keeping-https-connections-safe-in-chrome/>
[S241]: <https://github.com/apple/apple-root-program/blob/main/policy.md>
[S242]: <https://groups.google.com/a/mozilla.org/g/dev-security-policy/c/Hz2eddjL68c>
[S243]: <https://blogs.windows.com/msedgedev/2026/12/04/post-quantum-certificate-changes-coming-to-microsoft-edge/>
[S244]: <https://cabforum.org/working-groups/server/baseline-requirements/requirements/>
