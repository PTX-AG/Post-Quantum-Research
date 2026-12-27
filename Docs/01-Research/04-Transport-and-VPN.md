# 04 · Transport security and VPNs

**Prefer hybrid key exchange on supported TLS 1.3 and SSH paths.** Require it for a defined set of confidential flows once the peers, full route and recovery path pass. Track authentication and certificate replacement in parallel. A public browser route with an affected P-256 CA needs an immediate [chain review](05-PKI-and-formats.md), even when hybrid exchange already works. [S200] [S207] [S240] [S241] [S242] [S243]

This chapter evaluates deployment in managed environments against public specifications and deployment evidence through **26 December 2026**. “Production-ready” assumes supported releases, applicable assurance, tested peers and an approved policy. “Emerging” calls for a controlled pilot. “Experimental” stays in an isolated lab. The proposed tests below have not been run on a target network. [Protocol matrix](data/protocols.csv) · [Source details](Source-Register.csv)

## 1. Model every connection

A typical service may have three independently negotiated paths.

```text
Browser ── QUIC/TLS ── CDN ── TLS ── load balancer ── mTLS ── service
          path A              path B                   path C
```

The CDN and load balancer each terminate a connection and can see plaintext. Record each peer pair, endpoint owner, client population, trust store, key exchange, handshake signature, chain, policy and session mode. Repeat for outbound callbacks, internal discovery, administrative access, backups and the disaster recovery site. For mutual TLS, record both client and server credentials. A negotiated group on path A says nothing about B or C. Cloudflare's independent origin rollout illustrates why these paths need separate data. [S202] [S250]

A usable release record might read “Hybrid exchange verified for full TLS 1.3 handshakes on A and B. C lacks negotiated-group evidence. The service still uses traditional certificates.” Keep unsupported, unknown and exempt traffic visible in reports.

## 2. Select a TLS 1.3 exchange

RFC 9846 supersedes RFC 8446 for TLS 1.3. RFC 9954 is the informational construction for combining exchanges into a single method. RFC 10024 is the August 2026 Proposed Standard defining these three concrete groups. A cipher suite name such as `TLS_AES_256_GCM_SHA384` cannot establish which group the server selected. Use the negotiated group from the TLS implementation. [S202] [S203] [S200]

| Group | IANA decimal | Client bytes | Server bytes | IANA Recommended | Proposed use |
|---|---:|---:|---:|:---:|---|
| `X25519MLKEM768` | 4588 | 1,216 | 1,120 | Y | Production-ready first choice where supported and permitted |
| `SecP256r1MLKEM768` | 4587 | 1,249 | 1,153 | N | Emerging for specific interoperable profiles. Recheck applicable curve policy before selection |
| `SecP384r1MLKEM1024` | 4589 | 1,665 | 1,665 | N | Emerging for selected higher parameter profiles where required and supported |

Values describe the `key_exchange` contents for one share in each direction. TLS extension framing, other offered shares, certificates and transport headers are additional. The first row carries 1,216 + 1,120 = **2,336 bytes** across both directions, an increase of **2,272 bytes** over two 32-byte X25519 shares under the same framing assumption. Recommendation flags are the IANA snapshot, unconnected to the individual organization's procurement approval. RFC 10024 §5 explains why module requirements can differ by group. Check the actual module, documented service, version, operating environment and mode with the assurance owner. [S200] [S201] [S250]

* Track `X25519Kyber768Draft00` (25497) and `SecP256r1Kyber768Draft00` (25498) as obsolete. Retire their use and retest clients. Keep their metrics separate from standardized ML-KEM. [S201]
* Treat standalone ML-KEM in TLS as emerging. The reviewed `draft-ietf-tls-mlkem-11` was in the RFC Editor queue. Its intended status was Informational. Use the library's named profiles and prohibit application-specific combinations. [S206] [S203]
* Treat TLS ML-DSA authentication as emerging and composite TLS authentication as experimental. The reviewed records were `draft-ietf-tls-mldsa-06` in the editor queue and `draft-ietf-tls-composite-mldsa-01`. TLS SignatureScheme registrations for mldsa44, mldsa65 and mldsa87 are separate from group negotiation, X.509 encoding and root-program acceptance. [S201] [S217] [S239] [S246]

### Session and fallback contract

| Mode | Proposed control | Evidence for each path |
|---|---|---|
| Full handshake | Prefer the agreed hybrid share first on compatible paths. Preserve hostname, identity, trust and certificate checks | Selected group, signature, chain result, retry count, peer version pair |
| Resumption with a fresh share | Record both resumption and new key exchange | Which group was selected this time, ticket generation and whether policy changed |
| PSK-only resumption | Exclude from a fresh hybrid exchange claim. Disable if each session must have a fresh hybrid share | Separate counts and policy decision. Expire or invalidate older tickets according to rollout policy |
| Early data (0-RTT) | Disable in the initial pilot. Review replay safety separately before any use | No early application data sent or accepted for restricted routes |
| Required hybrid | Reject a connection that cannot meet the approved profile. Keep a tested, compliant alternate route | Synthetic legacy-peer test refuses connection and emits a classified error |
| Compatibility cohort | Permit only approved exceptions with owner, reason, expiry and data scope | Report actual selected group and fallback rate by peer cohort |

PSK-only TLS omits a fresh key share. Early data precedes the new handshake's contribution and carries replay risks. A HelloRetryRequest can be ordinary negotiation for a different share. Measure the resulting group, extra round trip and failure rate separately. Roll back a faulty build to a known-good configuration that still meets the data policy. If none exists, pause the affected transfer. [S202] [S250]

### QUIC and transport measurements

HTTP/3 uses TLS over QUIC. A 1,216-byte share alone exceeds a 1,200-byte datagram payload, before adding the rest of the ClientHello. QUIC allows the ClientHello to span Initial packets. Until address validation, the server has a sending budget of three times the bytes received as defined in RFC 9000 §8.1. For example, two attributable 1,200-byte UDP payloads give a 7,200-byte budget before validation, versus 3,600 for one. Budget arithmetic cannot predict delivery, retries or completion time. [S200] [S204] [S205]

Compare full and resumed sessions on TCP and QUIC. Include IPv4, IPv6, representative mobile links and any VPN encapsulation. Record Initial datagram count, QUIC Retry, TLS HelloRetryRequest, packet loss, chain size, bytes in each direction, CPU and p50/p95/p99 handshake time. Keep timeouts and transport switches in the denominator of connection attempts. Test authorized lab routes with the real proxy and load balancer versions. Confirm the application still succeeds when a ClientHello spans TCP segments. [S204] [S205] [S250]

| Evidence | Observed population | Implication and boundary |
|---|---|---|
| Wickramasinghe et al. [S253] | Authors report over 2 billion handshakes across 1 million domains from 11 vantage points, with little observable latency impact | Useful for broad Internet exchange deployment. Cannot establish cost for a particular chain or constrained device |
| Cloudflare [S250] | In its origin rollout, the provider reports HelloRetryRequests falling from about 52% to 3.7% and describes split-ClientHello failures | First-share choice can affect latency. The observed change of about 48 percentage points belongs to its rollout population |
| Rahul et al. [S251] | In 672 configurations across four emulated networks and 1.19 million verified handshakes, a three-certificate ML-DSA-44 chain took two round trips in the reported LTE comparison | Client flight size and server certificate size interact. Emulation results require local reproduction |
| Hasan et al. [S252] | Seven signature schemes, Wi-Fi and Bluetooth, 30 repetitions per configuration. A constrained Bluetooth link showed a large increase in handshake time | CPU benchmarks alone miss serialization cost on constrained links |

These reports measure different changes. Hybrid key exchange, certificate replacement and a new transport each change the size or order of a different part of the handshake. Run sequential comparisons with one changed variable, then a combined test. Reconsider enabling a profile where critical clients cannot complete the transaction or measured tail latency exceeds the project's budget.

## 3. SSH administration and automation

RFC 10042 is Informational. It documents `mlkem768x25519-sha256`, `mlkem768nistp256-sha256` and `mlkem1024nistp384-sha384`. The first is production-ready in compatible, maintained OpenSSH fleets. OpenSSH added it in 9.9 and made it the default in 10.0. Older installations may negotiate `sntrup761x25519-sha512`, a different hybrid method. A 10.1 warning about traditional key exchange is a signal for inventory. Do not suppress warnings fleet-wide to improve reports. [S207] [S208]

1. Pair the actual clients and servers in a lab, including bastions, repository hosts, CI runners, SFTP clients and embedded management tools. Record negotiated key exchange and independent host and user signature methods.
2. Exercise host trust, user authorization, automation and rekey on long-lived sessions. Keep host verification and access controls intact.
3. Separately evaluate composite signatures with client, server, agent, hardware key and SSH certificate authority support. The December WG revision was `draft-ietf-sshm-composite-sigs-04`. Pin the implementation's format during trials and test restore access before changing host keys. [S209]
4. Keep an approved recovery console and known-good host trust data during rollout. Removing a required hybrid policy for every host is outside this recovery plan.

## 4. Site-to-site tunnels

**IKEv2/IPsec.** RFC 9370 establishes the multiple-exchange framework. It uses IKE_INTERMEDIATE during establishment and IKE_FOLLOWUP_KE for applicable subsequent exchanges. The ML-KEM mapping itself was still `draft-ietf-ipsecme-ikev2-mlkem-09` in the reviewed editor queue. IANA assigns Type 4 values 35, 36 and 37 to ML-KEM-512, 768 and 1024 respectively. strongSwan 6.0 documents multiple exchanges and ML-KEM providers. This is an emerging multi-vendor profile with implementation evidence. [S210] [S211] [S212] [S216]

* For two managed gateways, verify the supported additional exchange, build options, provider, transform IDs and authentication profile at both ends. Agree whether the added exchange is mandatory. Save only sanitized negotiation results.
* Test initial establishment, a new Child SA, IKE SA rekey, Child SA rekey, restart, failover and failback. Exercise fragmentation, NAT traversal and maximum packet size on representative links. Verify traffic delivery and the agreed protection at each stage.
* If a managed preshared-key deployment is appropriate, distinguish the post-quantum preshared key (PPK) in RFC 8784 from the ordinary authentication credential. RFC 9867 provides additional mixing during intermediate and later exchanges. Verify support separately. An optional PPK can leave an SA without the expected protection. Audit use and require it on protected links. [S213] [S214]

**WireGuard.** The documented protocol supports an optional 32-byte preshared secret mixed into the handshake. That facility is a production-ready supplemental control when the two operators can safely manage the secret. Inventory it separately from negotiated ML-KEM. Classify systems claiming automated post-quantum exchange through an add-on by the exact add-on protocol, review and lifecycle evidence. [S215]

For either secret-based approach, provision independent high-entropy secrets per peer pair through an approved secure distribution method. Record owner and rotation metadata only. Exercise coordinated replacement, mismatch, failure alerting, peer loss and recovery from a clean device. Defer broad use when secret distribution or recovery is less reliable than the service's availability requirement. No key material belongs in reusable project documents, dashboards or diagnostic exports.

## 5. Evidence for promotion

For each protected path, compare observed results with its approved peer and transport matrix. Require a successful business transaction, complete identity validation, the required negotiated exchange, rekey or resumption evidence, a passing refusal test and a tested recovery path. Record unsupported clients, timeouts and missing telemetry as separate states. For public compatibility traffic publish the fraction of successful full handshakes with hybrid exchange **and** the fraction of all attempts that failed. A rising hybrid success ratio can conceal excluded clients.

[S200]: <https://www.rfc-editor.org/rfc/rfc10024.html>
[S201]: <https://www.iana.org/assignments/tls-parameters/>
[S202]: <https://www.rfc-editor.org/rfc/rfc9846.html>
[S203]: <https://www.rfc-editor.org/rfc/rfc9954.html>
[S204]: <https://www.rfc-editor.org/rfc/rfc9001.html>
[S205]: <https://www.rfc-editor.org/rfc/rfc9000.html>
[S206]: <https://datatracker.ietf.org/doc/draft-ietf-tls-mlkem/>
[S207]: <https://www.rfc-editor.org/rfc/rfc10042.html>
[S208]: <https://www.openssh.org/pq.html>
[S209]: <https://datatracker.ietf.org/doc/draft-ietf-sshm-composite-sigs/>
[S210]: <https://www.rfc-editor.org/rfc/rfc9370.html>
[S211]: <https://datatracker.ietf.org/doc/draft-ietf-ipsecme-ikev2-mlkem/>
[S212]: <https://www.iana.org/assignments/ikev2-parameters/>
[S213]: <https://www.rfc-editor.org/rfc/rfc8784.html>
[S214]: <https://www.rfc-editor.org/rfc/rfc9867.html>
[S215]: <https://www.wireguard.com/protocol/>
[S216]: <https://docs.strongswan.org/docs/6.0/news/whatsNew.html>
[S217]: <https://datatracker.ietf.org/doc/draft-ietf-tls-mldsa/>
[S239]: <https://datatracker.ietf.org/doc/draft-ietf-tls-composite-mldsa/>
[S240]: <https://blog.google/security/keeping-https-connections-safe-in-chrome/>
[S241]: <https://github.com/apple/apple-root-program/blob/main/policy.md>
[S242]: <https://groups.google.com/a/mozilla.org/g/dev-security-policy/c/Hz2eddjL68c>
[S243]: <https://blogs.windows.com/msedgedev/2026/12/04/post-quantum-certificate-changes-coming-to-microsoft-edge/>
[S246]: <https://googlechrome.github.io/chromerootprogram/cqrp/policy/>
[S250]: <https://blog.cloudflare.com/automatic-key-exchange-for-origins/>
[S251]: <https://arxiv.org/abs/2612.10400>
[S252]: <https://arxiv.org/abs/2612.17780>
[S253]: <https://arxiv.org/abs/2607.29005>
