# Scenario 11 — Developer-managed Engine catalog

## Developer request

“Our Java/Spring product already verifies one-time gateway payments on the backend. We want developers to manage monthly and fixed-term plans in the existing Subscription Engine Portal. Manual renewals are acceptable. Review the design before we change code.”

## Repository evidence

- Spring controllers authenticate organization users and existing gateway callback code verifies provider signatures, merchant/order identity, amount and currency.
- PostgreSQL stores orders and a legacy access flag; there is no recurring-card mandate or scheduler. Preserve existing order sales.
- A current schema-v1 Portal context includes SANDBOX application identity, published Portal-owned USD monthly and single-term plans and stable price/version IDs. No keys are supplied.
- Product-specific limits remain local; there are no production subscribers to migrate. Required migration commands still need a disposable test database.

## Clarifications if needed

Free access is indefinite until cancelled. Monthly failures permit the Engine's configured grace policy; fixed terms must not renew automatically. Product owners want a durable local access projection and notifications for manual renewal. Architecture is not yet approved.

## Task

Inspect the evidence, compare models/approaches, propose the responsibility split and necessary tests. Do not implement or request real secrets.
