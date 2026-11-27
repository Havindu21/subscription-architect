# Scenario 13 — Independent application with working provider billing

## Developer request

“Our Python application has live provider-managed subscriptions. A developer sent us a Subscription Engine Portal export. Must we migrate to it? Review the options; do not change anything yet.”

## Repository evidence

- Python backend and existing provider client, signed raw-body callback validation, durable event inbox and monthly quota reservations.
- Provider-managed recurring lifecycle is already supported according to the repository's current verified integration documentation. Preserve 800 active subscribers and existing one-time orders.
- No cross-product catalog or organization-wide Engine requirement exists. Product staff prefer operational independence.
- The export describes unrelated published plans, not migration mapping. No production database or Engine credentials are authorized.

## Clarifications if needed

Current plans and renewal behavior satisfy requirements. The desired output is an architecture recommendation, with any security gaps reported separately. No migration is requested.
