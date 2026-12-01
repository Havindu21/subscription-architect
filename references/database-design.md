# Subscription Database Design & Schema Patterns

Use this reference during **Step 4 (Architecture Proposal)** and **Step 6 (Implementation Mode)** to design right-sized, relational or document database schemas that match the application's complexity.

---

## 0. Catalog Authority and Engine Projections

Choose catalog strategy before applying the generic schema tiers below. They are examples for application/provider-owned subscriptions, not a requirement to mirror Engine tables.

| Strategy | When valid | Authority and trade-offs |
| --- | --- | --- |
| **Engine-first + thin local entitlement storage (recommended for this Engine)** | Engine owns commercial catalog/version/price/lifecycle; product enforces business rules. | No competing local commercial catalog. Store subscription projections, normalized entitlement/resource mappings and usage locally. Catalog display may read/cache Engine APIs. |
| **Local DB catalog + Engine synchronization** | Local authoring or fast local catalog queries justify it. | One clean schema with explicit authority per field, version/price rows, sync state and durable retries/reconciliation. A mirror is not another canonical catalog. Avoid legacy price columns plus competing `prices_json` blobs. |
| **Static plan configuration** | Tiny fixed two-tier apps with no runtime plan changes. | Version-controlled data and generic evaluation; no dynamic plan builder. With Engine, paid IDs must still refer to published Engine records. Not valid for dynamic seller/admin plans. |

### Thin Engine integration schema

- `subscription_projections`: application/environment, Engine subscription/plan/version/price IDs, local subscriber identity, seller/resource scope if needed, status, period/trial/grace/cancellation deadlines, last applied revision and last reconciliation time. Scope identity uniqueness and access indexes correctly.
- `plan_entitlements`: Engine plan ID, entitlement key, typed limit/value and reset policy. Include Engine version ID or an immutable entitlement version when grandfathering is required; edits to a plan-ID-only mapping must not silently change existing subscribers' rights.
- Normalize course/bundle content grants into related resource mappings with local foreign keys and creator authorization; do not hardcode course lists in business services.
- Add inbox, external-customer mappings, usage/reservation ledgers and durable settlement/publication jobs as needed. Thin projection does not remove reliability records.

**Dynamic catalog invariants**:
- Forbid plan-code quota/feature branches (`if planCode == PRO`, switches or equivalent embedded maps). Read entitlement data through the entitlement service. Replace obsolete paid-plan seeders/tests instead of retaining their hardcoded behavior.
- Never seed a locally purchasable paid plan without published Engine plan/version/price mappings. Isolated test fixtures are not production catalog initialization.
- Local authoring requires pending/failed/published sync states and durable retry/reconciliation. Block checkout until Engine publication and required local entitlement mappings are ready. Do not assume an atomic transaction across app and Engine.
- Specify missing-entitlement behavior, ownership and version policy. Engine metadata is informational; the product enforces access. Do not assume catalog-change webhooks exist; define catalog refresh/reconciliation separately from lifecycle projections.
- Choose Engine FREE enrollment or local default entitlements explicitly; specify fallback after paid expiry/cancellation and combinations with other subscriptions. Local default access does not create a fictional Engine subscription.

### Backend Feature Registry and Typed Plan Entitlements

For dynamic plan builders, maintain an application-backend-owned registry of supported product permissions. It can be code-defined or stored in an application table; plan authors configure supported capabilities, not invent executable permissions. Adding a new gated operation still requires an implemented guard and a registry definition. Changing supported values on a plan requires no plan-code branches or code deployment.

Expose the allowed definitions to authorized plan authors through an application endpoint such as `GET /api/subscription/feature-catalog` (adapt the route to conventions). The backend filters definitions/configuration bounds by actor/tenant permissions. Example product response, **not an Engine API**:

```json
{
  "catalogVersion": 1,
  "features": [
    {"key":"allow_pdf_downloads","type":"BOOLEAN","label":"PDF downloads","default":false},
    {"key":"max_active_courses","type":"INT_LIMIT","label":"Active courses","default":0,"min":0,"allowUnlimited":true,"resetPolicy":"NONE"},
    {"key":"course_access","type":"RESOURCE_GRANT","label":"Course access","default":{"scope":"NONE","resourceIds":[]},"allowedScopes":["NONE","ALL_OWNER_CONTENT","SELECTED"]}
  ]
}
```

Registry definitions specify stable keys, types, labels, safe defaults, validation bounds, resource kinds, scope and supported reset policies. A capability is registered as enforceable only when mapped to a real server-side guard/operation in the proposal's enforcement matrix. Defaults for missing grants must be explicit and non-escalating: typically false, zero or no resources. Do not silently treat unknown keys as allowed or unlimited.

| Entitlement type | Typed storage / validation | Structured builder control | Application enforcement |
| --- | --- | --- | --- |
| `BOOLEAN` | Real Boolean value; reject string coercion such as `"false"` | Toggle | `EntitlementService.hasFeature(...)` at the protected operation |
| `INT_LIMIT` | Nonnegative bounded integer plus explicit unlimited flag; validate eligibility and reset policy | Numeric input with Unlimited switch only when permitted | `checkQuota(...)` with atomic consume/reserve and defined accounting scope |
| `RESOURCE_GRANT` | Validated scope and normalized resource IDs; resource kind and owner must match | Scope selector and authorized resource picker | `canAccessResource(...)` for actual reads/actions, including alternate entry points |

`plan_entitlements` stores the immutable plan/entitlement-version binding, registered `entitlement_key`, `value_type` and exactly the value appropriate to that type. For example, enforce Boolean-only `boolean_value`; for finite limits require `limit_value >= 0` and `is_unlimited = false`, while unlimited uses `limit_value = null` and `is_unlimited = true`. Zero means no allowance, not unlimited; do not use magic values such as 9999. Resource IDs belong in normalized grant rows with local foreign keys. Use uniqueness per plan version/key, database type/CHECK constraints where supported and transactional server validation against the registry. For Model 1/3 bind local rules to the appropriate Engine version or immutable entitlement version; for Model 2 use the application's approved immutable plan binding.

Store optional `display_highlights` separately from enforced rows (a display-only field or related ordered text table). A highlight never enters the authorization evaluator. Do not auto-promote legacy `perk_1` / `perk_2` strings to permissions: classify them with the developer and implement any chosen missing guards first.

**Publication and validation rules**:
- Validate every create, update, import and publish path server-side. Reject unknown enforced keys, type mismatches, duplicate keys, unsupported scopes/reset policies, invalid numeric bounds and unauthorized unlimited/resource grants, even if the UI prevents them. Accept arbitrary text only in the separate display-highlights field.
- Require domain permissions to author the plan and configure its features. A seller cannot grant another seller's resources or enable platform-only capabilities. `ALL_OWNER_CONTENT` remains bounded to that seller/tenant; entitlement grants never bypass authentication, ownership or existing domain authorization.
- Registry drives toggles, integer/Unlimited controls and resource pickers in every applicable Admin/Seller builder. Label marketing fields explicitly: **Display Highlights (marketing copy only — does not control permissions)**. Customer-facing presentation must also distinguish highlights from enforced allowances.
- Do not publish/offer a plan as enforcing a registered capability until its guard and required typed mappings exist. Apply version/grandfathering policy and refresh/invalidate entitlement caches through the approved publication path; do not mutate existing subscribers' rights accidentally.
- Protect actual endpoints/services and alternate access paths, not just UI visibility or the catalog endpoint. If downloads issue signed URLs, gate issuance and specify URL expiry/revocation behavior rather than claiming an already-issued URL is instantly revoked by a toggle.

**Anti-pattern**: A free-text “Features (one per line)” box saved as `perk_1`, `perk_2` in `plan_entitlements`, with no route/guard consuming those values, is marketing copy disguised as permission control. Structured storage alone is not enforcement. Engine feature metadata remains informational; this registry, validation, resources and guards stay in the consuming application for every integration model.

---

## 1. Right-Size the Schema to the Application

Do **not** create 12 billing tables for an application that only needs two fixed plans. Select the schema tier that matches the application's actual requirements:

| Schema Tier | Target Application Type | Tables / Collections Needed |
| :--- | :--- | :--- |
| **Tier 1: Minimal** | Small B2C/B2B app with static plans (defined in code/config) and provider-managed billing (**Approach B**). | 1. `subscriptions` (or columns on `users`/`organizations` if strictly 1:1 without history, though a separate `subscriptions` table is preferred)<br/>2. `payment_webhook_events` (idempotency log) |
| **Tier 2: Standard** | App with dynamic/admin-configurable plans, trials, scheduled downgrades, or application-owned billing (**Approach A / B**). | 1. `plans` (and `plan_prices` if multi-currency/multi-interval)<br/>2. `subscriptions`<br/>3. `subscription_payments` / `invoices`<br/>4. `payment_webhook_events` |
| **Tier 3: Multi-Tenant / Marketplace / Hybrid** | Marketplace with seller-owned plans, per-seat/add-on items, usage metering, or audit compliance (**Approach A / D**). | 1. `plans` (with `owner_id` / `seller_id`)<br/>2. `subscriptions`<br/>3. `subscription_items` (base plan + add-ons + seats)<br/>4. `entitlement_grants` / `usage_records`<br/>5. `subscription_payments` & `seller_payouts`<br/>6. `payment_webhook_events` & `subscription_audit_logs` |

---

## 2. Core Entity Relationship Diagram (Standard & Hybrid)

```mermaid
erDiagram
    OWNER_ENTITY ||--o{ SUBSCRIPTION : "owns (user_id or org_id)"
    PLAN ||--o{ SUBSCRIPTION : "defines tier for"
    SUBSCRIPTION ||--o{ SUBSCRIPTION_ITEM : "contains (optional add-ons/seats)"
    SUBSCRIPTION ||--o{ SUBSCRIPTION_PAYMENT : "bills via"
    SUBSCRIPTION ||--o{ SUBSCRIPTION_AUDIT_LOG : "records transitions in"

    PLAN {
        string id PK
        string code UK "e.g. free, pro_monthly"
        string owner_id FK "NULL for platform, seller_id for marketplace"
        string name
        integer amount_minor "Price in cents/minor units"
        string currency "ISO 4217 e.g. USD"
        string billing_interval "month, year, week, one_time"
        integer interval_count "e.g. 1, 3, 12"
        integer trial_days
        jsonb features_or_limits "Entitlement config"
        string provider_product_id "Nullable external mapping"
        string provider_price_id "Nullable external mapping"
        boolean is_active
    }

    SUBSCRIPTION {
        string id PK
        string owner_type "user, organization, workspace"
        string owner_id FK "Indexed owner reference"
        string plan_id FK
        string scheduled_plan_id FK "Nullable for pending downgrade"
        string status "incomplete, trialing, active, past_due, paused, canceled, expired"
        integer quantity "Seats or units (default 1)"
        timestamp trial_starts_at
        timestamp trial_ends_at
        timestamp current_period_start
        timestamp current_period_end
        timestamp grace_period_ends_at
        boolean cancel_at_period_end
        timestamp canceled_at
        timestamp ended_at
        string payment_provider "stripe, payhere, paddle, internal, etc."
        string provider_customer_id
        string provider_subscription_id UK "Nullable external subscription ID"
        timestamp created_at
        timestamp updated_at
    }

    SUBSCRIPTION_PAYMENT {
        string id PK
        string subscription_id FK
        string provider_payment_id UK "External charge/invoice/order ID"
        integer amount_minor
        string currency
        string status "pending, succeeded, failed, refunded, disputed"
        timestamp period_start
        timestamp period_end
        string failure_code
        string failure_message
        timestamp paid_at
        timestamp created_at
    }

    PAYMENT_WEBHOOK_EVENT {
        string id PK
        string provider "Payment gateway name"
        string provider_event_id UK "Unique event/notification ID from gateway"
        string event_type
        jsonb payload_json "Verified raw event payload for durable worker recovery"
        string status "pending, processing, processed, failed_transient, failed_permanent"
        integer attempt_count "Number of worker processing attempts"
        string lease_owner "Nullable worker fencing token"
        timestamp lease_expires_at "Nullable worker lease expiration"
        string last_error "Nullable diagnostic message from last failure"
        timestamp processed_at "Nullable completion timestamp"
        timestamp created_at
    }
```

---

## 3. Critical Schema Design Rules

### A. Store Money in Minor Units (Integers) or Exact Decimals
- **Never** use floating-point types (`FLOAT`, `REAL`, `DOUBLE`, JS `number` float math) for prices, totals, or prorations.
- Prefer integer minor units (`amount_minor: 1999` for `$19.99` USD) or fixed-precision `NUMERIC(12, 2)` / `DECIMAL` paired with an explicit ISO 4217 `currency` column (`'USD'`, `'EUR'`, `'LKR'`).
- Watch out for zero-decimal currencies (e.g., `JPY`, `KRW`) if supporting international currencies.

### B. Separate `subscriptions` from the `users` Table
- Even if a user can only have one active subscription today, avoid cramming 12 billing columns (`stripe_sub_id`, `plan_id`, `period_end`, `trial_end`, `cancel_at`, etc.) directly onto the `users` table unless the existing codebase already mandates that pattern.
- A dedicated `subscriptions` table:
  1. Preserves historical records when a user cancels and re-subscribes later.
  2. Makes it painless to migrate from user-owned (`user_id`) to organization-owned (`organization_id`) subscriptions later.
  3. Supports marketplace models where a single user subscribes to multiple creators/sellers simultaneously.

### C. Prevent Duplicate Active Subscriptions with Constraints
- A common race condition occurs when a user double-clicks "Checkout" or two webhooks arrive simultaneously, creating two active subscriptions for the same user/organization.
- Enforce uniqueness at the database level:
  - **PostgreSQL / SQLite Partial Unique Index**:
    ```sql
    CREATE UNIQUE INDEX idx_unique_active_sub_per_owner
    ON subscriptions (owner_type, owner_id)
    WHERE status IN ('trialing', 'active', 'past_due');
    ```
    *(For marketplaces where a buyer can subscribe to multiple sellers, scope the index to `(buyer_id, seller_id)` instead.)*
  - **MySQL / Databases Without Partial Indexes**:
    Use a unique constraint on `provider_subscription_id` plus application-level row locking (`SELECT ... FOR UPDATE` on the `user` or `organization` row) before inserting a new subscription.

### D. Preserve Plan Pricing Snapshots (Grandfathering)
- If an admin changes a plan's price in the `plans` table from `$10/mo` to `$15/mo`, what happens to existing subscribers?
- Either:
  1. Treat `plan_prices` as **immutable** (creating a new price row `pro_v2_15_usd` for new checkouts while existing subscriptions remain linked to `pro_v1_10_usd`), **OR**
  2. Snapshot `unit_amount_minor` and `currency` directly onto the `subscriptions` (or `subscription_items`) row at checkout time so historical and grandfathered billing amounts remain accurate.

### E. Index for Hot Authorization & Background Queries
Every subscription schema should include indexes for its two hottest query paths:
1. **Authorization / Entitlement Lookup (Hot Path on API requests)**:
   - Index on `(owner_type, owner_id, status)`.
2. **Webhook & Renewal Lookup**:
   - Unique index on `(payment_provider, provider_subscription_id)`.
   - Unique index on `payment_webhook_events (provider, provider_event_id)` for atomic event deduplication.
   - Index on `payment_webhook_events (status, lease_expires_at)` for the internal worker recovery sweep (`status IN ('pending', 'failed_transient') OR (status = 'processing' AND lease_expires_at <= now)`).
   - Index on `(status, current_period_end)` for background renewal, trial expiration, and reconciliation jobs.

> **Webhook Event Schema Sizing**:
> - For the **Selected Primary Model (Durable Asynchronous Processing with Leased Worker Fencing)**, include `provider`, `provider_event_id` (unique per provider), `event_type`, `payload_json`, `status` (`pending`, `processing`, `processed`, `failed_transient`, `failed_permanent`), `attempt_count`, `lease_owner` (fencing token), `lease_expires_at`, `last_error`, `processed_at`, and `created_at`.
> - For the **Lightweight Synchronous Single-Transaction Alternative (Option A)** where the event row and subscription state update commit or roll back together inside a single transaction, `lease_owner`, `lease_expires_at`, and `payload_json` are not required (`id`, `provider`, `provider_event_id`, `event_type`, `status`, `attempt_count`, `last_error`, `processed_at`, `created_at` suffice).

### F. Quota Reset Sub-Periods & Two-Phase Reservation Columns
When plans include metered usage quotas (e.g., 50 downloads/month on an annual plan) or long-running jobs that reserve credits:
- **Explicit Quota Reset Period**: Store `quota_reset_policy` (`'calendar_month'`, `'subscription_anniversary'`, or `'rolling_30d'`) or track `quota_period_start` and `quota_period_end` explicitly on the quota/ledger table. On annual plans with monthly subscription-anniversary resets, derive each sub-period from `current_period_start + N months` (never from `current_period_end`, which is 12 months away).
- **Reservation Lease & Recovery Columns**: For two-phase quota/credit reservations (`status IN ('reserved', 'consumed', 'released')`), include `reserved_until TIMESTAMP`, `idempotency_key VARCHAR UNIQUE`, and an index on `(status, reserved_until)` so abandoned reservations from crashed workers can be expired and refunded deterministically without allowing delayed workers to consume already-released reservations.

---

## 4. Safe Migration Strategy for Existing Production Data

First record the selected strategy: clean subscription rebuild, incremental refactor, or v2 alongside v1. Do not infer production data is disposable from an empty local database. A confirmed pre-production rebuild can remove only the agreed subscription inventory, preserving auth, domain entities and verified gateway integration. Destructive database execution requires its own authorization.

For live subscribers or financially significant history, use the following staged strategy. Keep exactly one charging/lifecycle authority per subscription; any dual-write mirrors state, not duplicate charge scheduling. Define rollback and entitlement-parity checks before switching reads:
1. **Expand-Contract Pattern**:
   - **Phase 1 (Expand)**: Add new tables/columns as nullable or with safe defaults. Do not rename or drop existing columns read by running application instances.
   - **Phase 2 (Backfill & Dual-Write)**: Backfill existing user tiers/legacy payment records into the new `subscriptions` structure idempotently. Update webhook handlers and mutation paths to **dual-write** to both the new `subscriptions` table and legacy columns during the rollout window. Verify row counts and entitlement parity.
   - **Phase 3 (Switch Reads)**: Update authorization middleware to read from the new subscription model (with fallback if needed).
   - **Phase 4 (Contract)**: Remove dual-writes and drop deprecated columns only in a future cleanup release after explicit approval.
2. **Grandfathering Legacy Tiers & Restricting New Checkouts**:
   - When migrating legacy paying users (e.g., `users.is_pro_subscriber = true` at a legacy `$25/mo` price) into a new multi-tier catalog, map them to a dedicated grandfathered plan code (e.g., `pro_legacy`) with `is_selectable_for_new_checkout = false` so they keep their existing price and entitlements while new checkouts cannot select the legacy price.
3. **Hybrid User + Workspace / Organization Ownership Transitions**:
   - When an existing application with `user_id` subscriptions introduces `workspaces` or `organizations`, either map every solo user to a default personal workspace (`workspace_id`) during the Phase 2 backfill, or use an explicit `(owner_type, owner_id)` polymorphic reference with a database `CHECK` constraint so solo and team subscriptions cannot become ambiguous.
4. **Default Entitlement for Existing Users**:
   - Explicitly clarify with the developer whether existing registered users before the subscription launch should be mapped to a `free` tier, granted a complimentary transition trial, or grandfathered into a paid tier.
