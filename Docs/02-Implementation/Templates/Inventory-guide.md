# Inventory field guide

Copy the [empty header](../../01-Research/data/inventory-template.csv) into a private workspace. The [five invented rows](../../01-Research/data/inventory-example.csv) describe two TLS hops, one trust decision, a wrapper and a verifier. They illustrate missing evidence. Never interpret them as records of an actual environment.

| Fields | How to fill them |
|---|---|
| `use_id`, `flow_id` | Stable opaque identifier per operation and common identifier for related work. Split distinct hops, trust roles and key operations. Never reuse a retired ID |
| `environment`, `owner_role` | Distinguish lab, production, build, recovery and offline systems. Name an accountable team using an internal directory |
| `component`, `peer_or_consumer`, `purpose` | One producer or endpoint, one counterparty or client class and one action. Include updates and historical reads |
| `data_class`, `confidential_years`, `replacement_years`, `trust_until` | Use approved classification and conservative durations in years. Trust dates are ISO dates for the decision horizon. A blank means unknown or inapplicable, explain which in the review |
| `profile_or_format`, `provider_version` | Exact protocol, group, signature, envelope or key variant as applicable. Identify actual provider and build. Record unknowns literally |
| `policy` | Required, preferred or review. Reference the governing rule, allowed alternatives and dates in the private policy record |
| `evidence_state`, `evidence_ref` | Unknown, declared, configured, observed or verified. Record an opaque reference to the private receipt. Verification requires an independent review against the policy |
| `review_date`, `next_action`, `exception_expiry` | ISO date of last review, concrete next check or action, hard expiry for approved temporary exceptions. An empty expiry grants no exception |

Use lowercase states and policies. Durations must be nonnegative. Deduplicate on use ID and reject conflicting duplicates. Reconcile against a frozen asset list including inactive and disaster recovery routes. Maintain owner mapping and expiry notices outside the public package. Treat spreadsheet imports as untrusted text, especially any data beginning with formula characters.

In the example, F01 cannot pass. U01 is only observed, U02 is only configured and U03 requires a trust decision. The [synthetic trial](Trial.example.json) illustrates what a future tester could report for the first two uses. Its two unknown results on B keep the flow on hold.
