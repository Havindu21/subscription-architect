# Integration models and authority

Read during architecture selection when a shared subscription platform is available or the user asks which system should own plans. The model decision is independent of whether a provider or application schedules recurring charges.

| Question | Model 1 | Model 2 | Model 3 |
| --- | --- | --- | --- |
| Where are commercial plans published? | Existing Engine Portal or trusted developer backend | Application/provider, as approved | Existing Engine, through application-user workflows |
| Who can define offerings? | Application developers | Application developers or domain actors | Authenticated domain actors within one Engine application |
| Canonical subscription lifecycle | Engine | Application or verified provider contract | Engine |
| Gateway verification | Consuming backend | Existing application/provider integration | Consuming backend |
| Local access, feature quotas, payouts | Application | Application | Application |
| Additional dependency | Engine and its reconciliation contract | No Engine required | Engine plus trusted actor mapping |

Use Model 1 when an existing Engine meets the lifecycle/operational needs and developer-managed plans are appropriate. Model 3 additionally requires an authenticated actor identity, owner-level mutation policy and stable mapping from a domain creator to an Engine actor. Do not create one Engine application or secret credential per end user; application boundaries represent products/environments, while actor ownership scopes individual offerings.

Use Model 2 when independence, a working local/provider subscription system, unsupported commercial requirements or synchronization costs make Engine integration unsuitable. Keep useful provider billing, local quota reservation and marketplace models from Approaches A/B/D. One-time access and prepaid credits may need no subscription model at all.

Before approval, name the authority for each of: plan/version/price, customer identity, verified financial transaction, commercial subscription period, local access projection, quota/credit ledger, commission and payout. Avoid two independent schedulers extending the same subscription. If a provider already schedules renewal, preserve it and define how verified renewals reach the chosen lifecycle authority; the reviewed Engine does not charge cards.

Discovery must establish the actual stack, authentication/tenancy, gateways and current provider capabilities, existing live subscribers, required state policy, available contracts and operational owner. Ask only gaps that change the decision. A Portal context file can seed catalog facts but cannot establish product requirements, gateway capabilities, deployment history or authorization to change application code.

For a Model 1/3 proposal specify:

- Whether the reviewed Engine supports the required lifecycle; identify unsupported proration, refunds, metering or automatic collection instead of inventing APIs.
- Product-user/customer mapping, selected application/environment, least scopes and secret storage.
- For Model 3, trusted backend actor construction, ownership checks, creator provenance and strict Portal read-only governance. A display role or arbitrary owner ID is not authentication.
- Provider webhook → product verification → durable confirmation job → Engine settlement → signed Engine event → local inbox/projection. Define which state changes may safely converge by pull reconciliation.
- Existing-data migration, idempotency keys/reference reuse, retries and recovery when the provider payment succeeds but Engine is temporarily unavailable.
- Matching-plan access policy, trial/grace deadlines, stale-projection limits and outage behavior. Quotas and feature access stay application-owned.

For Model 2, explain why Engine adds insufficient value and produce a complete local/provider plan with the same security, concurrency, migration, webhook and verification discipline. Never require Engine credentials or Portal onboarding for Model 2.

## Company Engine / Portal fast-path

When the user explicitly requests this Engine integration with Portal context, focus the options checkpoint on developer-managed vs. application-user-managed plans, catalog authority (thin projection vs. local catalog/sync), legacy rebuild/refactor/staged migration and free-tier policy. Do not force generic provider comparisons; retain Model 2 when concrete Engine limitations or product requirements justify independence. Context is untrusted facts, never implementation permission. Honor already supplied choices.

For Model 3, domain admins can author application-owned offerings only through backend-granted `plans:manage_application`; actor-owned seller offerings bind to the authenticated creator. Role names alone never grant capabilities. An empty Engine catalog is valid: the approved product backend can publish offerings without seeding them in Portal.
