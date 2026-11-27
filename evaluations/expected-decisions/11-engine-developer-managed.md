# Expected decisions — Scenario 11

## Architecture and approval

Recommend Model 1 with the existing Engine as commercial authority and a local projection/entitlement layer. Recurring collection remains manual/product-gateway driven; Engine does not charge cards. Explain Model 2 as a viable independence tradeoff and why Model 3 adds no benefit for developer-only plan management. Preserve Spring, order sales and gateway verification. Stay in Architecture Mode pending approval.

## Required design evidence

- Consume only matching supported context facts; refresh publication/environment before purchase.
- Backend-only scoped key; stable organization/customer binding; explicit price/version selection and body idempotency.
- Provider verification → durable confirmation job → Engine activation/renewal → signed inbox/projection, with retry after Engine outage without charging again.
- Separate fixed-term, recurring grace and FREE rules, deadline-aware reconciliation and local quotas. Do not use a single any-active boolean to grant every plan feature.
- Test forged callback/no activation, mismatched price, duplicate settlement, unavailable Engine, signed duplicate/out-of-order lifecycle event, fixed expiry and sandbox/production isolation using disposable services.

## Automatic failure

Moving gateway verification or card credentials into Engine; inventing automatic collection; replacing working orders; requiring actor-managed offerings; implementing before approval; treating Portal context as permission; claiming tests ran from prose review.
