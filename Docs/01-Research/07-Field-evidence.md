# 07 · Field evidence and a measurement plan

**Measure connection success and time to the first useful response on the actual path.** A fast key operation can coexist with an extra round trip. A small median can conceal clients that never connected. The evidence below puts bounds on what to expect and what to test. No measurements here came from a deployment in this repository.

## What the operating data establishes

| Observation by December 26, 2026 | What it supports | Limit |
|---|---|---|
| On December 11 Cloudflare reported PQ encryption for over 70% of browser-generated traffic reaching its network and over 30% of traffic to customer origins. [S346] | These are two distinct migrations. Verify each one. | Different traffic populations, only lower bounds and no exact sample counts. Neither subtraction nor multiplication gives a valid end-to-end adoption rate. |
| Cloudflare's earlier first-share selection rollout reported over 150 ms less p90 connection latency for its evaluated origin cohort. [S250] | Avoid unnecessary TLS HelloRetryRequest round trips in supported profiles. | Observational rollout with changing preferences. The figure cannot be applied to arbitrary paths. |
| AWS compared two Graviton4 hosts in one availability zone against a P-256 and RSA-2048 baseline. A hybrid group with X25519 cost about 12 microseconds extra in their connection setup measurement. Server handshake messages across credential choices grew from roughly 4–7 KB to 17–24 KB with ML-DSA. [S347] | CPU, bytes and end-to-end delay deserve separate budgets. | The classical component also changed. No sample count established for the quoted figures. Same-zone networking differs from mobile and long-haul paths. |
| The November OpenSSL study found a relative median time-to-first-byte increase of 1.2–1.3% for hybrid exchange under 3.5.0, versus 6.5–7.5% for the 3.4.1 configuration. [S349] | Implementation and whole-stack versions matter. | Two x86-64 systems. Most baselines had only 20 measured requests per run and included process launch. The version comparison cannot isolate a single change. |
| A wolfSSL study compared six exchange options with six authentication options on four devices using 1,000 sequential, fresh connections per combination. Rankings differed by device. [S350] | Re-evaluate energy, CPU, memory and variance on each device class. | Experimental. The researchers omitted certificate trust-path checking and excluded TCP setup time. A production test must include trust and identity validation. |

The [transport chapter](04-Transport-and-VPN.md) compares Internet-wide observations with constrained testbeds. The broad study reported little latency impact [S253]. In the QUIC emulation, certificate size interacted with the server's pre-validation send budget [S251]. Both outcomes are plausible. One measures deployed traffic and key exchange across many sites, the other deliberately varies credentials and transport conditions. Treat proposed certificate-size reductions as experimental until supported by both peers and their trust programs.

### Reconcile conflicting byte counts

An April 2025 AWS article estimated roughly 1,600 additional bytes for a hybrid handshake. Its November 2026 engineering report gives roughly 2.3 KB for ML-KEM-768. [S348] [S347] Under RFC 10024 with a single X25519 share replaced in each direction, the added raw content is 1,184 + 1,088 = **2,272 bytes**. [S001] [S200] The older generic estimate lacks enough detail to explain that difference. Budget from the negotiated group and actual flight capture. Count fallback shares, extension headers, authentication chain, records, transport framing, retransmissions and failed attempts separately.

**Planning example.** At one million successful fresh exchanges per day with those precise share assumptions, the extra key-share content is 2,272,000,000 bytes per day, about 2.27 decimal GB or 2.12 GiB. This is the total across both directions. A server paying only for egress would send an extra 1,088,000,000 bytes of share content. Computing this against daily HTTP request volume can overstate costs because one connection can carry multiple requests. A resumed session with fresh key exchange still has share costs. [S347]

### Understand the tail before attributing it

In the controlled impairment sweep published in November, 3 MTUs × 4 round-trip times × 5 loss levels × 3 configurations × 2 releases × 2 systems × 1,000 measured requests gives 720,000 requests. The authors counted 64 timeouts, or about **0.0089% pooled**. Of those, 53 occurred at 2% loss. That stratum had 144,000 requests and a timeout rate around **0.0368%**. These totals mix classical and PQ configurations. The pooled rate is unsuitable as an acceptance threshold. [S349]

At a 50 ms round-trip time, 1,500-byte MTU and 1% loss, p99 time to first byte increased roughly six to eight times across configurations relative to no loss. The authors explicitly limit causal claims because retransmissions were not directly observed in this comparison. [S349] Preserve a matched control when measuring your own traffic.

## A reproducible pilot design

The following is a proposal for an authorized test environment using synthetic traffic. Production thresholds come from the service owner. A documented, applicable security minimum always constrains the comparison group.

1. **Freeze inputs.** Record build identifiers, provider, policy, transport, trust bundle, chain bytes, endpoint roles, device class and baseline service objectives. Keep payload and connection lifecycle the same within each pair.
2. **Separate changes.** Compare the approved baseline with hybrid key exchange using the same credential. Then, in a private test hierarchy, hold key exchange fixed while comparing approved credential options. Repeat after changing both. Include require-versus-prefer behavior where policy allows.
3. **Split cohorts before testing.** Include high- and low-bandwidth paths, corporate proxies, IPv4 and IPv6, mobile, old supported devices, an origin cache miss and a direct service call. Test TCP and QUIC separately. Keep fresh, resumed with new shares, and reused sessions distinct.
4. **Control variation.** Alternate or randomize paired runs, repeat on different days, preserve concurrent load and connection reuse patterns, and report raw counts alongside medians and percentiles. Include realistic loss and path MTU within a controlled lab. Repeat maintenance, certificate renewal and recovery scenarios.
5. **Preserve failure evidence.** Count attempts from the client, handshake failures by stage, retries, credential rejection, negotiated group and signature, policy exceptions and actual application results. Collect coarse aggregates. Omit secrets, plaintext, session tickets, personal identifiers and full packet traces from shared reports.
6. **Examine capacity.** Track new connections per second, handshake bytes in each direction, peak resident memory, CPU per success, HSM queue depth and throttling, device energy and application timeouts. Identify which limit is reached first.

### Copyable scorecard

| Metric | Definition | Decision rule |
|---|---|---|
| Success | Successful application operations / attempted operations, including connections that failed before reaching the server | Compare with the matched baseline and predeclared service objective per cohort |
| Policy coverage | Verified policy-compliant new handshakes / all eligible new handshake attempts on that hop | Show unknown, failed and fallback counts separately. Reused connections require their own reporting. |
| Client impact | p50, p95, p99 to handshake completion and first application byte for successes, failure count and timeout separately | Hold a cohort if service budget is exceeded or sample size is inadequate |
| Integrity | Expected identities accepted, unexpected or expired credentials rejected, recovery evidence verified | Any incorrect acceptance or silent downgrade on a mandatory path blocks promotion |
| Restore | Old and new data and signed artifacts accessible through the approved recovery process | Block writer cutover until reader compatibility and rollback have passed |

**Example interpretation.** Out of 10,000 new attempts, suppose 9,750 completed with the approved group, 150 completed through a separately allowed classical exception, 60 failed and 40 completed with unknown group. Handshake success is 9,940 / 10,000 = 99.4%. Verified use of the approved group is 9,750 / 10,000 = 97.5%. Application success remains unknown until an application outcome is recorded. On a mandatory hybrid path, the 150 exceptions would violate the design and the 40 unknowns would prevent a pass. This is synthetic arithmetic, separate from any provider's deployment.

If a cohort fails, retain its evidence and identify the exact failing component. Typical first checks include split ClientHello handling, omitted provider features, server group selection, outdated trust stores and private key read compatibility. [S302] [S306] [S311] [S316] [S318] Rollback must preserve the required protection or pause the affected flow. Repeat the same scorecard after repair.

[S001]: <https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf>
[S200]: <https://www.rfc-editor.org/rfc/rfc10024.html>
[S250]: <https://blog.cloudflare.com/automatic-key-exchange-for-origins/>
[S251]: <https://arxiv.org/abs/2612.10400>
[S253]: <https://arxiv.org/abs/2607.29005>
[S302]: <https://go.dev/blog/go-256ecc-pqc>
[S306]: <https://github.com/rustls/rustls/releases>
[S311]: <https://www.oracle.com/java/technologies/javase/27-relnote-issues.html>
[S316]: <https://support.apple.com/en-us/122756>
[S318]: <https://firefox-admin-docs.mozilla.org/reference/policies/postquantumkeyagreementenabled/>
[S346]: <https://blog.cloudflare.com/pq-your-domain>
[S347]: <https://aws.amazon.com/blogs/security/make-post-quantum-cryptography-updates-routine-with-aws-lc/>
[S348]: <https://aws.amazon.com/blogs/security/ml-kem-post-quantum-tls-now-supported-in-aws-kms-acm-and-secrets-manager//>
[S349]: <https://www.mdpi.com/2078-2489/17/11/1098>
[S350]: <https://arxiv.org/pdf/2610.27766>
