# Subscription Production Readiness Report: [Project Name]

> **Date**: [YYYY-MM-DD]  
> **Architecture Implemented**: [Approach A / B / C / D]  
> **Payment Provider**: [Provider Name]  
> **Verification Status**: [Ready for Staging / Ready for Production / Blocked — See Open Items]

---

## 1. Implementation Summary

*Briefly summarize the implemented subscription architecture, owning entity (`User` vs. `Organization`), plan structure, and files created or updated.*

- **Architecture Pattern**: [e.g., Approach B — Payment-Provider-Managed Subscriptions with local entitlement projection]
- **Database Tables Added/Updated**: [e.g., `subscriptions`, `payment_webhook_events`]
- **Key Backend Modules**: [List paths]
- **Key API Endpoints**: [List routes]

---

## 2. Security & Financial Reliability Audit

Mark each control based on actual code inspection and executed tests (`PASS`, `FAIL`, or `N/A`):

| Category | Control | Status | Evidence / File Location |
| :--- | :--- | :--- | :--- |
| **Checkout Security** | Client sends only `plan_id`; server resolves authoritative price & currency | `[PASS/FAIL]` | `[file:line]` |
| **Checkout Security** | Internal `owner_id` & `plan_id` bound in provider-signed session metadata | `[PASS/FAIL]` | `[file:line]` |
| **Activation Safety** | Frontend redirects never grant access without server-side payment verification | `[PASS/FAIL]` | `[file:line]` |
| **Webhook Security** | Cryptographic signature verified against raw request body using env secret | `[PASS/FAIL]` | `[file:line]` |
| **Webhook Security** | Timestamp / replay window validated | `[PASS/FAIL]` | `[file:line]` |
| **Idempotency & Crash Recovery** | Consistent webhook processing model implemented: either Durable Leased Inbox (`payload_json`, `lease_owner`, `lease_expires_at`, fenced atomic completion, and self-healing internal recovery without relying on provider retries) OR Single-Transaction Synchronous processing (atomic claim + state update with full rollback on error) | `[PASS/FAIL]` | `[file:line]` |
| **Ordering & Concurrency** | Simultaneous duplicate deliveries, out-of-order events, expired worker lease fencing, and quota reservation leases handled safely | `[PASS/FAIL]` | `[file:line]` |
| **Outbound Safety** | Outbound provider charge/mutation calls include deterministic idempotency keys | `[PASS/FAIL]` | `[file:line]` |
| **Access Control** | All subscription read/write endpoints enforce strict ownership / role checks (no IDOR) | `[PASS/FAIL]` | `[file:line]` |
| **Feature Registry & Permissions** | No Unenforced Free-Text Permissions (Typed Feature Registry Verified) | `[PASS/FAIL/N/A]` | `[registry definitions/catalog route; validation and UI evidence; no display text consumed as permission]` |
| **Feature Enforcement** | Every enforced key maps to an actual backend guard/endpoint with Dynamic Feature Toggle Enforcement evidence | `[PASS/FAIL/N/A]` | `[per-key matrix, disabled 403 / enabled 200 test results, quota/resource cases]` |
| **Lifecycle Accuracy** | Mid-cycle `cancel_at_period_end` preserves paid access until `current_period_end` | `[PASS/FAIL]` | `[file:line]` |
| **Data Safety** | Downgrades and expirations restrict over-quota actions without deleting user data | `[PASS/FAIL]` | `[file:line]` |
| **Secrets & PCI** | All API/webhook secrets in env vars; zero raw card details logged or stored | `[PASS/FAIL]` | `[file:line]` |

---

## 3. Test Execution Results

> **Truthfulness Note**: Only list tests that were actually executed during this session. Clearly separate automated local test results from manual staging verification steps.

### 3.1 Automated Tests Executed
- **Test Command Run**: `[e.g., npm test / pytest / go test ./...]`
- **Result Summary**: `[e.g., 28 passed, 0 failed]`
- **Scenarios Verified by Automated Tests**:
  - [ ] Entitlement evaluation across `trialing`, `active`, `past_due` (grace period), `canceled` (`cancel_at_period_end`), and `expired`.
  - [ ] Webhook signature verification (valid signature accepted, invalid/tampered signature rejected with `400`/`401`).
  - [ ] Webhook idempotency (duplicate `provider_event_id` replayed multiple times results in single state transition).
  - [ ] Out-of-order webhook delivery resilience.
  - [ ] Cross-user / cross-organization IDOR rejection (`403`/`404`) on checkout, upgrade, and cancel endpoints.
  - [ ] Checkout price tampering rejection.
  - [ ] Dynamic Feature Toggle Enforcement per gated key: disabled `403`, enabled `200` on the real read endpoint (documented success code for writes), unchanged code/domain authorization, no denied side effects.
  - [ ] Unknown keys/type/bounds/unauthorized resource or Unlimited values rejected server-side across plan mutation/publication paths; structured controls derive from the authorized registry.
  - [ ] Quota boundaries/concurrency, selected/all-owner resource grants, immutable version/cache behavior and marketing highlights leaving permissions unchanged.

### Per-Feature Enforcement Evidence

| Entitlement key / type | Plan or entitlement versions (off / on) | Actual endpoint / guard | Expected / observed responses and side effects | Executed command / result |
| :--- | :--- | :--- | :--- | :--- |
| [Each configured capability, limit or grant] | [IDs + applicable effective policy] | [Route + code location; include alternate paths] | [Read: 403 / 200; quota/grant boundary; no protected side effect on denial] | [Evidence or explicitly untested] |

A registry entry or UI toggle without the mapped guard and executed route tests is an open item, not a PASS. Use N/A only with a reason when the approved app has no applicable gated feature/dynamic builder.

### 3.2 Unverified / Live Environment Items (Requires Developer Action in Staging/Production)
*List any items that could not be verified inside the local test environment and must be checked against the live payment provider sandbox/production account:*
1. [e.g., Configure live/staging webhook endpoint URL `https://<domain>/api/webhooks/stripe` in the provider dashboard and set `STRIPE_WEBHOOK_SECRET`.]
2. [e.g., Verify live provider Price IDs in production environment variables match the configured plan tiers.]
3. [e.g., Run one end-to-end sandbox checkout using the provider's test card to confirm live webhook network reachability through your firewall/CDN.]

---

## 4. Operational Runbook & Environment Checklist

### Required Environment Variables
| Variable Name | Description | Example / Format |
| :--- | :--- | :--- |
| `[PAYMENT_SECRET_KEY]` | Server-side API secret key for payment provider | `sk_live_...` / `sk_test_...` |
| `[PAYMENT_WEBHOOK_SECRET]` | Cryptographic signing secret for incoming webhooks | `whsec_...` |
| `[APP_BASE_URL]` | Canonical application URL for checkout return redirects | `https://app.example.com` |

### Developer Setup Handoff

Include this actionable setup summary in the final AI response after implementation, not only in an output file. Fill it using inspected changes and actual execution evidence; never copy example claims as if already completed. In Architecture Mode describe these as proposed settings, not created files or endpoints.

| Item | Required detail |
| :--- | :--- |
| Backend API key | Exact variable/property name, file path or runtime secret binding, and whether added or reused. Identify the nonfunctional placeholder and tell the developer to replace it privately with the real credential for the selected application/environment. If only `.env.example` was created, state how to configure the real backend environment; do not imply a runtime `.env` already exists or is loaded. |
| Webhook receiver | Actual implemented HTTP method/path and source file. Give a paste-ready reachable external URL if the backend host is known; otherwise label the host/URL as pending and show a URL template explicitly. A localhost-only route is not a publicly reachable receiver; follow the Engine's sandbox/public HTTPS destination rules. |
| Portal registration (Model 1/3) | Select the actual application and SANDBOX/PRODUCTION environment. Go to **Projects → Webhook Settings**, add the receiver URL and supported event selectors from the approved integration. State whether registration is still required, already present or actually performed. Do not ask the developer to add a duplicate verified endpoint. |
| Credential source (Model 1/3) | **Projects → API Credentials** for that application/environment; configure the backend key with the required scopes. Do not ask the developer to paste the real key into chat. |
| Webhook signing secret | Exact backend variable/property and file/runtime binding. After registration, copy the endpoint signing secret into that backend setting privately; it is distinct from the API key. Preserve any already-configured secret. |
| Reload and verify | Actual project command/redeploy step to reload settings, then the available Portal test-ping action and receiver verification. Distinguish endpoint implemented, Portal registered, and signed delivery verified. List any blocked/unrun checks as pending. |

Example wording, **only when the named file/route was actually created** (replace paths/names with the application's real ones):

> I added `SUBSCRIPTION_ENGINE_API_KEY=REPLACE_WITH_YOUR_ENGINE_API_KEY` to `backend/.env.example` and wired the backend configuration to it. This is a dummy placeholder. Set `SUBSCRIPTION_ENGINE_API_KEY` privately in [actual runtime file/deployment secret binding] using the key from **Projects → API Credentials** for [application/environment]. The real key is not configured yet.
>
> I implemented `POST /api/webhooks/subscription` in [actual controller/route file]. In the Portal, select [application/environment], open **Projects → Webhook Settings**, and paste [actual reachable webhook URL]. Registration is still pending. Set the returned signing secret in `SUBSCRIPTION_ENGINE_WEBHOOK_SECRET` at [actual backend config location], then [actual reload command] and run a test ping. Signed delivery has not yet been verified.

If the host is unknown, say “The receiver path is implemented; the public URL is pending. Once deployed, use `https://<your-backend-host>/api/webhooks/subscription`.” Do not present that template as a tested or paste-ready URL. For Model 2 omit Engine-only settings and Portal steps; give the equivalent verified provider instructions.

Keep real values out of chat, generated documentation, committed examples and browser code. Placeholders must not pass as valid credentials or bypass webhook signature checks. Missing credentials mean relevant connectivity checks remain pending, not that the integration is verified.

### Common Operational Procedures
- **How to manually inspect a customer's subscription state**: [Query or admin command]
- **How to force-resync a subscription if a webhook was missed during downtime**: [Reconciliation command or endpoint]
- **How to handle a customer refund or dispute**: [Expected webhook behavior and admin steps]

## Conditional Shared Engine Readiness

Complete only for approved Model 1/3. For Model 2 mark not applicable and verify the local/provider design instead.

- [ ] Current API/Portal context version and application/environment validated; no secrets in exports.
- [ ] Gateway verification preserved in product backend; durable confirmation retries do not charge again.
- [ ] Required scopes and Model 3 trusted actor/owner/creator boundaries verified, including cross-actor attacks.
- [ ] Published snapshots, explicit FREE/trial/fixed/grace policy and terminal-state rejection tested.
- [ ] Signed raw-body inbox, duplicate/out-of-order/revision-gap handling, worker crash recovery and deadline-aware pull reconciliation exercised.
- [ ] Product quotas/access/payouts remain local; no unsupported central entitlement or gateway behavior claimed.
- [ ] Evidence distinguishes unit/static/manual review from real integration tests, and lists deployment/mail/provider/load scenarios not performed.
