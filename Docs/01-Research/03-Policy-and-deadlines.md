# 03 · Which migration date applies?

**Set the date per system, function and obligation.** For example, the same US federal service could face a TLS version milestone on 2 January 2030, a key-establishment milestone on 31 December 2030 and a signature milestone on 31 December 2031. Each needs different evidence. A generic 2035 target would conceal the first three. [S100] [S101] [S107]

[Download the policy matrix](data/policy.csv) · [Look up sources and section numbers](Source-Register.csv)

This crosswalk reflects evidence published through **26 December 2026**. It is designed for engineering and procurement. Obtain the governing sector rule, accreditation profile and contract for any formal determination. A national authority’s planning horizon can inform work outside its jurisdiction without creating an obligation there. A date in the past calls for checking submission or completion records. It establishes no fact about the reader’s compliance.

## How to schedule one system

1. Identify the operator, legal entity, service region, data classification, customer contract and governing authorization. Record each authority, version, section, action verb, due date and exception process. Put decisions about scope with the responsible security and legal officers.
2. Split the work by **purchase**, **support**, **use**, **enforcement** and **retirement**. A procurement clause can land years before a cutover. A verified upgrade path matters especially for an embedded trust anchor. [S102] [S103] [S119]
3. Separate key establishment, signature generation, verification, trust anchors and archival recovery. Record both the provider and customer side of a shared service and include downstream connections. [S101] [S104] [S120]
4. For the same applicable control, work back from the earliest controlling date using procurement lead time, supplier delivery, testing, client updates and a contingency window. Document any earlier internal risk target separately. For incompatible profiles, refer the conflict to the authorizing parties before selecting a configuration.
5. Attach acceptance evidence. Record the approved build, product profile, observed use on each covered path, verifier compatibility, remaining exceptions, owner and review date. Keep contracts, classified details and identifiable operational data in the appropriate private record system.

## United States

### Civilian federal systems and other covered non-NSS assets

The Quantum Computing Cybersecurity Preparedness Act §4 directs inventory, prioritization, migration plans and coordination. OMB M-23-02 established the prioritized non-national-security inventory cycle starting 4 May 2023, annually through 2035 subject to later direction, with a funding assessment after inventory submission. Treat this as the reporting baseline and check the current collection instructions. [S105] [S106]

The [22 June 2026 executive order](https://www.whitehouse.gov/wp-content/uploads/2026/06/eo-14412.pdf) directed migration-lead designation within 30 days. The [24 June OMB memorandum](https://www.whitehouse.gov/wp-content/uploads/2026/06/m-26-15-execution-of-the-migration-to-post-quantum-cryptography.pdf) required a plan for OMB and the Office of the National Cyber Director within 120 days of the memorandum. Both intervals elapsed before this evidence cutoff. The memorandum explicitly excludes national security systems (NSS). [S100] [S101]

| When | Scope and authority | Evidence to request |
|---|---|---|
| 2026–27, then 2027–28 | OMB planning sequence for discovery and strategy, overlapping with early migration and pilots. [S101] | Named owners, risk-ranked inventory, pilot results and resources |
| As soon as practicable and by 2 Jan 2030 | TLS 1.3 or successor support. EO 14306 directs NSA and OMB to issue requirements for their respective populations. M-26-15 states the non-NSS requirement. [S107] [S101] | Enabled versions by termination point, plus a separate record of actual key agreement |
| By 31 Dec 2030 | EO 14412 §4 targets post-quantum **key establishment** for high-value assets (HVAs) and high-impact systems. The OMB planning cohort also includes highly sensitive or especially exposed systems. [S100] [S101] | Verified exchange across each in-scope hop, with legacy use accounted for |
| By 31 Dec 2031 | EO 14412 targets post-quantum **digital signatures** for HVAs and high-impact systems. OMB phase 4 also addresses the wider priority cohort. [S100] [S101] | Verifier coverage, chain and credential validation, update acceptance and recovery |
| By 2035 | OMB phase 5 planning horizon for remaining systems, accounting for risk and commercial offerings. [S101] | Record of residual risk, retirement or migration per system |

**Which systems belong in the early wave?** NIST IR 8547 §4 explicitly gives other high-sensitivity or particularly exposed systems the same priority, including systems that protect data expected to remain mission-sensitive in 2030. Apply the earlier deadlines to that cohort. For the covered quantum-vulnerable public-key algorithms, the October report’s broader standards timetable calls for deprecation **after 2030** and disallowance **after 2035**. Review the precise operation and any applicable legacy rules. On 3 December, NIST urged acceleration for critical systems and announced plans for a more aggressive deprecation timetable. That statement supplies no replacement dates. Check for a successor before setting a procurement or release baseline. [S007] [S041]

**Two implementation cautions.** The memorandum’s main text specifies five phases, while Appendix B §2 refers to three. Preserve all five main-text milestones and confirm the required submission format with the agency. Include inventory methods, risk rationale, TLS testing, agility, vendor coordination, funding, staffing, transition risks and governance. Follow the applicable edition of NIST IR 8547 when aligning the plan. [S101] [S007]

EO 14412 §6(c) instructs the Federal Acquisition Regulatory Council to publish a **proposed** rule aimed at compliance by covered contractors by 31 December 2030. Check the rulemaking docket, award terms, modifications and flow-down clauses. The order alone does not establish that every contractor has an effective contract clause. Section 5(d) orders future public guidance on minimum cryptographic bill of materials elements. Confirm its status before presenting an internal inventory format as an official minimum. [S100]

### National security systems and commercial products

Use the applicable CNSS policy, approved profile and authorizing authority. NSA’s October 2026 CNSA 2.0 FAQ v2.2 describes CNSS Policy 15 as follows. The original policy index could not be retrieved in this review. [S102]

| Milestone | What to verify |
|---|---|
| **1 Jan 2027** | CNSA 2.0 requirements for new NSS acquisitions. If certified options are unavailable, the FAQ describes potential acceptance of a tracked contractual update commitment with a credible plan. Verify acceptance with the authority, especially when firmware cannot be upgraded. [S102] |
| **31 Dec 2030** | Phase out NSS equipment and services incapable of CNSA 2.0 absent an approved exception. [S102] |
| **31 Dec 2031** | Mandated use of CNSA 2.0 unless otherwise specified. Confirm negotiated and enforced profiles separately from capability. [S102] |

NSA’s **2 December 2026** release urges immediate work on dependencies, acquisitions and hardware trust. Its accompanying advisory covers visibility, TLS configuration, CA and root readiness, signing, product upgrades, isolation and follow-up monitoring. The advisory’s CNSA 2.0 general-purpose table names **ML-KEM-1024**, **ML-DSA-87**, **AES-256** and **SHA-384 or SHA-512**. LMS and XMSS have a specific software and firmware signing role. A mainstream browser group alone cannot demonstrate NSS conformity. The advisory accepts an interim approach where needed, subject to the applicable profile. [S103] [S104]

Commercial Solutions for Classified (CSfC) has separate **planned** milestones. NSA lists profile and capability-package changes in 2026, anticipated component listings in 2027, requirements in specified packages and the key management annex in 2028, and coverage of all layers in registered solutions by 2030 via CNSA 2.0 or other post-quantum mitigations. Verify the actual package, component list and registration terms. [S108]

## Europe

| Authority | Planning consequence |
|---|---|
| **United Kingdom** | The NCSC recommends full discovery and an initial plan by **2028**, highest-priority actions by **1 January 2031** for organisations with valuable data, critical systems or complex dependencies, and overall completion by **2035**. The 2 and 16 December 2026 publications clarify the earlier shorthand “by 2031”. Plan priority cutovers during 2030 or earlier. [S109] [S110] [S111] |
| **EU** | The Member State roadmap recommends national plans and transition start by end **2026**, high-risk migration as early as possible by end **2030**, medium-risk by end **2035**, and as much low-risk coverage as feasible by then. The Commission’s 22 December policy page and November proposal recital 31 support these distinctions. [S112] [S113] [S114] |
| **Germany** | Joint BMDS, BMI and BSI guidance calls for ownership, plans and an initial inventory by end **2026**, high-risk use cases by end **2030**, medium risk and feasible low risk by end **2035**. At the 2030 milestone include update capability in purchasing. The general timetable is a strong recommendation. Check separately for binding requirements on classified products. [S115] [S116] |
| **France** | ANSSI identifies **2027** as its aim for PQC entry requirements for qualification, and advises against purchases lacking PQC after **2030**. Check the applicable approval, classification and sector instrument. Its 18 December 2026 advice distinguishes interim classical certificate choices from PQ migration. [S117] [S118] |
| **Netherlands** | The Dutch NCSC and QvC-NL endorse the EU roadmap. Examples of high-risk uses include protecting long-lived medical information and preserving the continuity of essential processes. [S134] |
| **Ireland** | The national roadmap targets minimum readiness and early pilots by end **2026**, high-risk migration and other pilot assessments by end **2030**, and migration or mitigation of remaining cases by end **2035**, documenting exceptions and supplier dependencies. [S151] |

The Commission adopted its **proposal** for a Quantum Act on 25 November 2026. COM(2026) 965 final, recitals 28 and 31–32 and proposed Article 24, discuss procurement, preparedness, monitoring and possible binding milestones. The word *final* identifies the Commission document. Verify the legislative procedure and any adopted, in-force acts before assigning a legal requirement. [S112] [S114]

## Canada, Asia-Pacific, Brazil and financial coordination

| Authority | Scope, sequence and qualification |
|---|---|
| **Canada** | Treasury Board’s notice covers the specified government organisations. The migration plan covers through Protected B. Contact the Cyber Centre for Protected C and classified systems. By **1 Apr 2026** departments and Shared Services Canada were to plan and begin annual reporting. Contracts with a digital component entered after that date need clauses supporting compliant PQC, certified modules and agility. Update identification plans by **1 Apr 2027**, then records, prioritization and transition by **1 Apr 2028**. Complete high-priority systems by end **2031** and remaining systems by end **2035**. The Cyber Centre describes disabling, isolating or tunnelling legacy mechanisms as ways to mitigate risk. Verify the residual paths. [S119] [S120] |
| **Australia** | ASD recommends a refined plan by end **2026**, commencement by end **2028**, and completion by end **2030**. The **3 Dec 2026** advice urges starting immediately. For ISM adopters, check controls 2073, 1917 and 1996, including support in new purchases and development for ML-DSA-87, ML-KEM-1024, SHA-384, SHA-512 and AES-256 by 2030. [S121] [S122] [S123] |
| **New Zealand** | The December NZISM v4.0 change notice requires government agencies to remove quantum-vulnerable classical algorithms by **2035** and anticipates a separate roadmap for high-risk dates. Earlier general advice encouraged preparation without an emergency response. Scope and the newer manual explain the difference. [S131] [S132] [S133] |
| **Singapore** | CSA recommends a plan by **2027** for exposed organisations. Its 4 December update expressly requires Critical Information Infrastructure (CII) owners to finish CII systems by end **2031** and encourages other organisations to finish by **2035**. [S124] [S125] |
| **Japan** | The **25 Dec 2026** National Cybersecurity Office briefing retained the government goal of **2035** in principle, with earlier timing under consideration for high-priority systems. It describes roadmap preparation. Do not import a foreign deadline from its comparison tables. [S126] |
| **India** | The Department of Science and Technology task force recommends foundations, high-priority migration and full adoption respectively by end **2027 / 2028 / 2029** for CII and **2028 / 2030 / 2033** for enterprises. The December NITI Aayog framework uses 2029 as a financial planning year with a 2033 sensitivity check. It explicitly separates planning assumptions from compliance deadlines. [S128] [S129] [S130] |
| **Brazil** | An ITI interview in December described **2028** as a possible start for ICP-Brasil infrastructure migration. The market schedule was still in preparation. This is a planning signal for relying parties. [S135] |
| **G7 financial sector** | The Cyber Expert Group illustrates **2030–32** for critical systems and treats **2035** as a general planning reference. Local supervisory and contractual requirements govern. [S127] |

## Where profiles disagree

**Hybrid operation is a profile decision.** ANSSI stresses hybridization for short- and medium-term deployment, identifies a regulated perimeter where it is compulsory and distinguishes hash-based signatures. German guidance recommends hybrid methods. Australia’s ISM discourages hybrids while permitting them with an ASD-approved component under control 1996. OMB asks agencies to assess complexity and migration costs. These sources address different constituencies and weigh implementation diversity, transition cost and long-term operation differently. [S117] [S118] [S116] [S123] [S101]

**Proposed handling for a shared product.** Maintain a supported profile matrix per market, protocol and use. Record standards versions, parameter sets, module scope, verifier population, negotiated results and retirement criteria. Where profiles cannot coexist, separate deployments or withhold the affected claim pending review. A later binding instrument, revised agency profile, new accreditation evidence or observed interoperability failure should reopen the choice.

**Worked example.** A supplier provides a UK high-priority service and a Canadian federal Protected B service. If one shared release supports both, plan to finish priority work before 1 January 2031 to meet the UK advice. Track the Canadian contractual clauses, annual reporting dependencies and end-2031 high-priority completion separately. The shared date is an engineering choice. The customer determines the Canadian classification and reporting responsibility. [S110] [S119] [S120]

[S007]: <https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf>
[S041]: <https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security>
[S100]: <https://www.whitehouse.gov/wp-content/uploads/2026/06/eo-14412.pdf#page=2>
[S101]: <https://www.whitehouse.gov/wp-content/uploads/2026/06/m-26-15-execution-of-the-migration-to-post-quantum-cryptography.pdf>
[S102]: <https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0_FAQ_.PDF#page=20>
[S103]: <https://www.nsa.gov/Press-Room/News-Highlights/Article/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/>
[S104]: <https://www.aha.org/system/files/media/file/2026/12/national-security-agency-cybersecurity-advisory-immediate-actions-to-push-toward-post-quantum-december-2026.pdf#page=1>
[S105]: <https://www.govinfo.gov/content/pkg/PLAW-117publ260/pdf/PLAW-117publ260.pdf#page=1>
[S106]: <https://whitehouse.gov/wp-content/uploads/2022/11/M-23-02-M-Memo-on-Migrating-to-Post-Quantum-Cryptography.pdf>
[S107]: <https://www.whitehouse.gov/presidential-actions/2025/06/sustaining-select-efforts-to-strengthen-the-nations-cybersecurity-and-amending-executive-order-13694-and-executive-order-14144/>
[S108]: <https://www.nsa.gov/Resources/CNSA-Suite/>
[S109]: <https://www.ncsc.gov.uk/guidance/pqc-migration-timelines>
[S110]: <https://www.ncsc.gov.uk/news/ncsc-advises-urgent-action-on-migration-to-post-quantum-cryptography>
[S111]: <https://www.ncsc.gov.uk/blogs/supporting-the-uk-through-the-migration-to-post-quantum-cryptography>
[S112]: <https://digital-strategy.ec.europa.eu/en/policies/post-quantum-cryptography>
[S113]: <https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography>
[S114]: <https://publications.europa.eu/resource/cellar/a4c2f277-e8b5-11f1-b745-01aa75ed71a1.0001.02/DOC_1>
[S115]: <https://www.publikationen-bundesregierung.de/pp-de/publikationssuche/post-quanten-kryptografie-2456584>
[S116]: <https://docs.publicnow.com/viewDoc?filename=99417%5CEXT%5C4DF02805DAF9D09118ADAC0C96099C236B9147A7_914D01611A759FAAF0158D4105B4173FC4F9411D.PDF#page=5>
[S117]: <https://cyber.gouv.fr/enjeux-technologiques/cryptographie-post-quantique/faq-pqc/>
[S118]: <https://cyber.gouv.fr/actualites/courbes-elliptiques-et-transition-post-quantique/>
[S119]: <https://www.canada.ca/en/government/system/digital-government/policies-standards/spin/migrating-government-canada-post-quantum-cryptography.html>
[S120]: <https://www.cyber.gc.ca/en/guidance/roadmap-migration-post-quantum-cryptography-government-canada-itsm40001>
[S121]: <https://www.cyber.gov.au/publication/planning-for-post-quantum-cryptography>
[S122]: <https://www.cyber.gov.au/blog/acting-now-on-post-quantum-cryptography>
[S123]: <https://www.cyber.gov.au/ism/2026-12/guidelines-for-cryptography>
[S124]: <https://www.csa.gov.sg/news-events/press-releases/csa-sets-out-quantum-safe-migration-timeline-for-organisations-and-launches-new-grant/>
[S125]: <https://www.csa.gov.sg/alerts-and-advisories/advisories/ad-2026-020/>
[S126]: <https://www.cyber.go.jp/pdf/council/cs/n08/08document4.pdf#page=4>
[S127]: <https://www.gov.uk/government/publications/advancing-a-coordinated-roadmap-for-the-transition-to-post-quantum-cryptography-in-the-financial-sector/g7-cyber-expert-group-statement-on-advancing-a-coordinated-roadmap-for-the-transition-to-post-quantum-cryptography-in-the-financial-sector-january-20>
[S128]: <https://master-dst.digifootprint.gov.in/static/uploads/2026/07/dba5f97fa8f4c8db5ef668306548a470.pdf#page=108>
[S129]: <https://www.niti.gov.in/sites/default/files/2026-12/Quantum-Risk-Assessment-Framework.pdf#page=30>
[S130]: <https://www.pib.gov.in/PressReleaseIframePage.aspx?Lang=1&PRID=2351031&Reg=3>
[S131]: <https://nzism.gcsb.govt.nz/about-the-nzism/change-overview>
[S132]: <https://www.ncsc.govt.nz/news/new-zealand-information-security-manual-nzism-v4-0-released/>
[S133]: <https://www.ncsc.govt.nz/news/preparing-for-post-quantum-cryptography/>
[S134]: <https://www.ncsc.nl/nieuws/ga-aan-de-slag-met-de-migratie-naar-post-quantumcryptografie>
[S135]: <https://www.gov.br/iti/pt-br/assuntos/noticias/iti-na-midia/enylson-camolesi-detalha-a-preparacao-da-icp-brasil-para-o-pos-quantico>
[S151]: <https://www.ncsc.gov.ie/pdfs/Gov-NCSC-National-Roadmap-PQC-DIGITAL.pdf#page=3>
