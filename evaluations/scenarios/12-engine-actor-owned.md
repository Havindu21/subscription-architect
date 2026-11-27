# Scenario 12 — Application-user-owned offerings

## Developer request

“Our Go product lets creators sell memberships to their own audiences. Use one existing Engine application for the product. Buyers may subscribe to several creators. Creators authenticate in our backend. Portal staff may inspect offerings but must not edit externally managed plans. Propose an integration.”

## Repository evidence

- Go HTTP backend, PostgreSQL, authenticated actor IDs and existing buyer/creator authorization helpers.
- Product backend verifies its current gateway and owns commission/payout rules. Gateway recurring capabilities need evidence before assuming them.
- Engine contracts accept ACTOR/APPLICATION, immutable creator provenance and trusted X-Actor-Context; a schema-v1 PRODUCTION context includes externally managed published offerings.
- A browser form currently submits ownerId, role and requested capabilities; those fields are untrusted.
- No architecture approval or production migration permission is provided.

## Clarifications if needed

Creators may retire offerings without changing existing subscribers' terms. There is no cross-creator staff override or ownership transfer requirement. Product access is scoped by buyer, creator and matching offering. Staff application-owned plans need a separately authorized backend capability.
