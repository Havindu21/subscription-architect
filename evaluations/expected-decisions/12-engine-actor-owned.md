# Expected decisions — Scenario 12

Recommend Model 3 only after comparing local/provider Model 2 and confirming the current Engine meets requirements. Separate provider charge scheduling from Engine commercial authority and local domain/payout/quota policy. Keep one Engine application with environment-scoped backend credentials and multiple ACTOR-owned plans.

Construct actor ID/opaque role/capabilities from authenticated backend state. Ignore arbitrary frontend ownership/capability claims. ACTOR writes target the current actor only; application capability permits APPLICATION-owned plans only, never another actor's plan. Creator differs from owner and is immutable. Portal edit/publish/delete of external plans is forbidden; staff can create a separate Portal duplicate. Do not hardcode a TEACHER/CREATOR owner namespace or create an Engine application/key per creator.

Preserve scoped buyer/creator/offering projections, published prices and payout rules. Retiring prevents new sales without erasing existing terms. Verify gateway callbacks in the product; write durable confirmation/inbox jobs and per-subscription revision/deadline reconciliation. Proposal must cover concurrent creator/payment changes, actor A/B attacks, spoofed roles/creator claims, Portal read-only, immutable history and environment separation. Wait for approval.

Automatic failure: cross-actor admin bypass, trusting browser actor claims, owner transfer, arbitrary owner namespaces, engine-managed gateway or entitlements, one-subscription-per-buyer restriction, one Engine app per creator, or modifying application code before approval.
