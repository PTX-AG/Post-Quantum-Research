# 08 · Applications, storage and recovery

**Trace one object from creation through the last authorized restore.** An organization usually has more ways to copy an object than to create it. This review follows the user-visible actions that must still work after key and credential changes. The proposed checks are independent of language or vendor. [S014] [S037] [S049]

## Backups, key management and stored records

Draw the key hierarchy before choosing a new format. A data encryption key (DEK) protects the object. One or more key encryption keys (KEKs) protect the DEK. A recovery service, portable export, partner copy or old snapshot can introduce a separate public-key dependency. Map access policy, key versions, retention, transport to each key service and all authorized readers. Redact operational identifiers in shareable evidence. [S006] [S037]

| Evidence | Recommended decision | Acceptance case |
|---|---|---|
| Approved symmetric authenticated encryption with symmetric wrapping inside a managed boundary | Keep it if permitted. Review issuance, caller identity, backup, key rotation and transport | A fresh client restores the oldest retained sample after rotation, with audited authorization |
| Existing data key distributed by an old public-key wrapper | Prefer the provider’s supported rewrap facility when sufficient and permitted. Update every recipient and disaster recovery path | A second reader can recover the object using the new version, and an unauthorized principal cannot |
| Prior exposure of a data key is plausible | Escalate to the incident owner. Review fresh data keys and re-encryption, old replicas, logs and offline retention | Reconcile object counts, integrity and residual risk, including any copies outside control |
| Immutable backup or legal hold | Preserve the original. Govern a compatible recovery environment and separately protected successor copy | Retention owner approves, restore succeeds in isolation, and the original evidence remains verifiable |
| Format or service cannot express a new profile | Isolate the dependency and schedule replacement or data export | Alternate restore tested before the vendor or reader is retired |

**Rewrapping changes how the same key is protected.** Someone holding an earlier wrapper and the corresponding encrypted object retains those copies. Re-encrypting the current copy cannot recall them. Do not promise retrospective confidentiality. Treat key versions, algorithm identifiers, recipient identity and schema as authenticated parts of an established envelope format. Use a maintained construction. ML-KEM by itself is not a bulk-encryption format. [S001] [S006] [S037]

**Migration order, proposed.** Add reader support first. Preserve the old reader in a controlled recovery tier while allowed. Enable new-format writes for a cohort. Track counts by format, reconcile failures without losing original objects and exercise recovery on a second environment. Retire stale writers before considering old key deactivation. Destruction requires a separate retention and recovery decision. A failed migration must never leave the only readable copy dependent on an untested key.

## Signatures, release pipelines and embedded devices

Code signing establishes integrity and origin. The verifier must still enforce who may sign which product, minimum version and update channel. NIST’s firmware objectives include protection, detection and recovery. In December NSA specifically prioritized firmware signatures and hardware roots. Google’s Android announcement illustrates the difference between a hardware root, verified boot, device key services and application signing on supported devices. [S019] [S039] [S050] [S103] [S104]

1. **Enumerate verifiers first.** Include immutable ROM, bootloaders, recovery images, offline installers, package managers, container admission, CI provenance and emergency update tools. For each, record the oldest supported build, maximum field size, available memory, trusted update path and signer custody.
2. **Prove compatibility.** Use signed synthetic artifacts. Check canonical bytes, signer authorization, declared algorithms, key usage, supported context, validity and product binding. Measure verification time and memory on the weakest supported device. If immutable hardware has no viable update route, this is a replacement project.
3. **Upgrade trust before enforcement.** For formats that support multiple signatures, define what each client must accept. If two approvals are mandatory, a missing or invalid required signature must fail. Two independent signatures and a standardized composite signature have different semantics. Preserve release provenance when re-signing. [S223] [S228]
4. **Test recovery and retirement.** Confirm the approved rescue image works after an interrupted upgrade. A valid signature on an obsolete release must not override the minimum accepted version. Retire the old signing right only after verifying all required consumers, including offline systems.
5. **Keep signing isolated.** Separate build, release approval, key use and audit roles. Record key version and service policy, prevent key material from entering CI logs, rehearse loss of signer access and preserve revocation and reissuance channels. For stateful signing, enforce hardware-backed state continuity even during failover. [S012] [S016] [S037]

## Documents, timestamping and business transactions

For a historical record, preserve original bytes, signature, chain, time evidence, revocation information where applicable, verification policy and the outcome of contemporaneous validation. Renew evidence before trust in the existing protection expires. RFC 4998 distinguishes renewing a timestamp from rebuilding hash-tree evidence. The latter may require access to all protected data. A replacement signature today cannot establish a missing historical signing time. Determine applicable retention, trust-service and evidentiary rules with the records owner. [S040]

For payment or settlement messages, qualify canonical representations at both organizations. Re-run response signatures, rejection messages, idempotent retry and reconciliation across mixed versions. A gateway may accept a new message while the archive silently loses the proof. BIS Project Leap phase 2 reported that testing signatures during liquidity transfers required changes across components. It does not establish universal readiness of a rail or institution. [S034] [S045]

## Accounts, tokens and device-bound identity

- **Passkeys and WebAuthn.** FIDO continued to recommend passkeys in December 2026. Keep phishing-resistant sign-in, inventory credential algorithms, authenticator models, attestation policy, relying-party libraries and recovery paths. Plan safe additional enrollment, proof of control and revocation before retiring old credentials. A relying party upgrading its TLS stack cannot change an existing credential’s key type. W3C reported ongoing inventory and coordination work. [S031] [S032]
- **Federation.** Treat SAML, signed JWT, device attestation, signed webhooks and mTLS as separate consumers. Test metadata and key set refresh, issuer and audience checks, replay controls, clock bounds, revocation and audit. Bind trusted keys to intended algorithms and roles. Check token lengths at cookies, proxies, queues, log filters and database columns. Use the [formats chapter](05-PKI-and-formats.md) for JOSE/COSE. [S229] [S231]
- **ACME.** Google Trust Services announced ML-DSA account keys, with staging and a planned production start during the week of December 7. That key authenticates the ACME account. The issued certificate and its CA can use different algorithms. Before any migration test client support, account continuity, automatic renewal and recovery in the issuer’s staging service. [S033]
- **DNS and mail.** Track DNSSEC signing, resolver validation, domain ownership proofs, SMTP transport, message encryption, DKIM and archival validation individually. A December DNSSEC transition proposal highlights existing validator compatibility. Keep draft-only deployment in a lab. For OpenPGP and CMS use the exact recipient and signature profiles. Test multi-recipient mail, older clients, mailing-list transformations, and recovery years later. [S030] [S224] [S227] [S230] [S248]

## End-to-end messaging

| Published evidence | What it establishes | What still needs proof |
|---|---|---|
| Signal PQXDH revision 3 and SPQR announcement [S026] [S027] | Initial key establishment and ongoing ratcheting are separate upgrades. The referenced PQXDH revision retains classical authentication | Actual negotiated version, device verification, old peers, group changes, linked devices and backup behavior |
| Apple PQ3 design [S025] | Hybrid establishment plus periodic post-quantum rekeying balances message size and renewal | Eligible OS population, cross-platform routes, recovery, exports and retention |
| Meta December 21 report [S024] | WhatsApp app-to-server transport was described as hybrid. Deployment inside end-to-end encryption had begun | Coverage of any particular conversation or backup. No completion percentage follows from the announcement |

Treat these as product-specific evidence. For a project using a messaging service, record the tested client versions and which endpoints can read content. For a project implementing messaging, integrate a maintained protocol and obtain specialist review of identity, recovery and state transitions. Copying one ratchet or KEM into an application does not inherit the protocol’s guarantees.

## Sector-specific pressure points

| Environment | Dependency likely to dominate | Decision evidence |
|---|---|---|
| Industrial control, connected vehicles, medical devices | Long replacement cycles, maintenance windows, offline safety and startup constraints | Manufacturer-supported verifier transition, safety review and recovery exercise |
| Mobile and desktop | Bundled vs OS-provided libraries, device keys, app store and self-update | Device/OS matrix, supported signing path and offline update check |
| Data platforms and regulated records | Retained exports, encrypted snapshots, evidence renewal | Restore and validation of representative historical cohorts |
| Multi-tenant cloud and service mesh | Multiple terminating hops, tenant keys and independent release schedules | Per-hop negotiation, tenancy isolation, observed custody and failover |
| Financial infrastructure | Partner mandates, message profiles, clearing and archival cutoffs | Bilateral compatibility results, reconciliation and change windows |

The table is a planning aid. Sector and procurement rules need their own assessment. See the [policy map](03-Policy-and-deadlines.md).

[S001]: <https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf>
[S006]: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-227.pdf>
[S012]: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-208.pdf>
[S014]: <https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final>
[S016]: <https://csrc.nist.gov/projects/cryptographic-module-validation-program/validated-modules>
[S019]: <https://csrc.nist.gov/pubs/sp/800/193/final>
[S024]: <https://engineering.fb.com/2026/12/21/security/accelerating-metas-migration-to-post-quantum-cryptography/>
[S025]: <https://security.apple.com/blog/imessage-pq3>
[S026]: <https://signal.org/docs/specifications/pqxdh/>
[S027]: <https://signal.org/blog/spqr/>
[S030]: <https://datatracker.ietf.org/doc/draft-jabley-dnsop-pq-dnssec-transition/>
[S031]: <https://fidoalliance.org/why-passkeys-remain-essential-as-cryptography-evolves/>
[S032]: <https://www.w3.org/news/2026/what-w3c-is-doing-on-cryptographic-agility-and-pqc-transition/>
[S033]: <https://developers.google.com/public-key-infrastructure/updates/december2026-mldsa-account-keys>
[S034]: <https://www.bis.org/publications/project-leap-phase-2-quantum-proofing-payment-systems>
[S037]: <https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final>
[S039]: <https://www.nist.gov/publications/security-considerations-code-signing>
[S040]: <https://www.rfc-editor.org/rfc/rfc4998.html>
[S045]: <https://www.bis.org/publications/paper-158-quantum-readiness-financial-system-roadmap>
[S049]: <https://www.rfc-editor.org/rfc/rfc9958.html>
[S050]: <https://blog.google/security/post-quantum-security-on-android/>
[S103]: <https://www.nsa.gov/Press-Room/News-Highlights/Article/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/>
[S104]: <https://www.aha.org/system/files/media/file/2026/12/national-security-agency-cybersecurity-advisory-immediate-actions-to-push-toward-post-quantum-december-2026.pdf#page=1>
[S223]: <https://www.rfc-editor.org/rfc/rfc10073.html>
[S224]: <https://www.rfc-editor.org/rfc/rfc9882.html>
[S227]: <https://www.rfc-editor.org/rfc/rfc9936.html>
[S228]: <https://www.rfc-editor.org/rfc/rfc10082.html>
[S229]: <https://www.rfc-editor.org/rfc/rfc9964.html>
[S230]: <https://www.rfc-editor.org/rfc/rfc9980.html>
[S231]: <https://www.rfc-editor.org/rfc/rfc8725.html>
[S248]: <https://datatracker.ietf.org/doc/draft-westerbaan-dnssec-mldsa/>
