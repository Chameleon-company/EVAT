# Mollie Payment Integration — Use Case and Technical Review

**Status:** Proposal for review only — no payment implementation is included in this change.  
**Repository:** EVAT (React + Express/Node.js + TypeScript + MongoDB)  
**Review audience:** Mollie integration stakeholders and Quality Manager

## 1. Purpose

This document proposes an approach for evaluating Mollie as a payment provider for EVAT. It is submitted to collect product, technical, security, and quality feedback before implementation is authorised.

The specific EVAT paid feature, pricing model, billing frequency, refund policy, and customer eligibility must be confirmed by the product owner. This proposal does not assume those business decisions have already been made.

## 2. Proposed use case

An authenticated EVAT user selects a product or service that the business has approved for payment. EVAT displays the amount and currency, creates a payment through the EVAT backend, and redirects the customer to Mollie's hosted checkout. After checkout, EVAT obtains the authoritative payment status from Mollie and updates its own payment record.

### Expected user journey

1. The user signs in to EVAT using the existing EVAT authentication flow.
2. The user selects an approved paid feature and reviews the price, currency, and payment conditions.
3. The React frontend sends a payment-start request to the EVAT API. The frontend never receives the Mollie private API key.
4. The backend authenticates the EVAT user, checks eligibility, and calculates the amount using trusted server-side product/pricing data.
5. The backend creates a pending payment record and calls Mollie's API using a backend-only credential.
6. The backend returns only the checkout redirect URL and a non-secret reference to the frontend.
7. The browser redirects the customer to Mollie's hosted checkout.
8. Mollie sends a webhook notification to the EVAT backend when payment state changes.
9. The backend retrieves the payment from Mollie using the payment ID and verifies its status, amount, currency, and association with the EVAT payment record.
10. EVAT updates the payment record and grants the paid feature only after verified successful payment.
11. The return page displays the latest EVAT payment state. A browser redirect alone is not proof of payment.

## 3. Proposed architecture and components

Keep EVAT user authentication and Mollie provider authentication separate.

| Component | Responsibility |
| --- | --- |
| React payment UI | Show approved payment options and redirect to hosted checkout |
| Express payment routes | Expose authenticated payment creation and payment-status endpoints |
| Payment controller | Validate input and coordinate the use case |
| Payment service | Apply business rules, call Mollie, and reconcile payment state |
| Mollie client/service | Encapsulate provider API calls and credential configuration |
| Payment model/repository | Persist EVAT order reference, amount, currency, Mollie payment ID, status, and timestamps |
| Webhook endpoint | Receive Mollie notifications and trigger server-side status verification |
| Tests and API documentation | Verify behaviour and describe request/response contracts |

These are proposed components, not existing EVAT files or confirmed implementation choices.

## 4. Authentication and request flow

### EVAT authentication

The existing EVAT user authentication remains responsible for identifying the customer. The existing authentication middleware validates the EVAT access JWT, checks its token type, loads the user, and enforces allowed roles.

### Mollie authentication

The EVAT backend authenticates to Mollie using a private API key stored in backend environment configuration or the approved secret manager. It must never be exposed through a Vite `VITE_*` variable, returned in an API response, written to logs, or committed to Git.

### Proposed sequence

```text
Customer / React
    |
    | POST payment request + EVAT session
    v
EVAT Express API
    |
    | Validate JWT, ownership, eligibility and server-side price
    v
EVAT Payment Service
    |
    | Create pending EVAT payment record
    | Call Mollie API using private key (server-to-server)
    v
Mollie API
    |
    | Return Mollie payment ID + checkout URL
    v
EVAT API -> React -> Mollie Hosted Checkout
                            |
                            | Customer completes/cancels payment
                            v
                    Mollie webhook notification
                            |
                            v
                    EVAT webhook handler
                            |
                            | Retrieve payment from Mollie
                            | Verify ID, amount, currency and status
                            v
                    Update EVAT payment record
                    Grant feature only on verified paid state
```

A webhook should be treated as a notification to check payment state, not as unquestioned proof by itself. The server should retrieve the payment from Mollie and validate that it belongs to the expected EVAT transaction.

## 5. Credentials, tokens, and sensitive data

| Item | Proposed handling |
| --- | --- |
| EVAT JWT access token | Continue using the existing EVAT HttpOnly cookie/session approach for customer authentication |
| EVAT JWT refresh token | Continue using the existing refresh flow; do not use it as Mollie API authentication |
| Mollie private API key | Backend-only secret; store in deployment secret manager or backend environment; rotate when required |
| Mollie payment ID | Store as a provider reference in the EVAT payment record; it is not a secret credential |
| Checkout URL | Return only as needed to redirect the customer; do not treat it as proof of payment |
| Webhook notification | Use it to trigger server-side retrieval and validation of the payment |
| Customer card data | Prefer Mollie's hosted checkout; EVAT should not collect or store raw card number, CVV, or expiry data |

The implementation should use separate test and live credentials. Live credentials must not be used in local development or automated tests. No real credentials belong in source code, pull request comments, screenshots, or committed `.env` files.

## 6. Proposed API contract (for discussion)

The final endpoint names and schema should follow EVAT conventions and be agreed by the maintainers.

| Method | Illustrative endpoint | Purpose | Access |
| --- | --- | --- | --- |
| POST | `/api/payments` | Create a payment for an approved EVAT item | Authenticated user |
| GET | `/api/payments/:id` | Retrieve the current state of the user's payment | Owner/admin |
| POST | `/api/payments/webhook` | Receive Mollie payment notifications and verify state server-side | Provider callback; protected according to Mollie's webhook design |

The backend must derive the customer identity from the authenticated request, not from a trusted-looking user ID supplied by the browser. It must calculate the amount from trusted EVAT data rather than accepting an arbitrary amount from the client.

## 7. Payment state and reliability

The proposal should define and persist a small, explicit payment lifecycle, for example:

- `pending`: payment created, outcome not yet confirmed
- `paid`: Mollie confirms successful payment
- `failed`: payment attempt failed
- `canceled`: payment was canceled
- `expired`: payment expired
- `refunded`: refund confirmed, if refunds are in scope

The exact states must be mapped to Mollie's current payment statuses during implementation.

Webhook handling must be idempotent. Repeated notifications must not grant access more than once, duplicate fulfilment, or corrupt the payment state. Consider delayed/out-of-order notifications, retry handling, API timeouts, and reconciliation of payments left pending.

## 8. Security, privacy, and quality acceptance criteria

- Mollie private credentials are held only by the backend and secret manager/environment.
- No raw card details or CVV are collected or stored by EVAT when hosted checkout is used.
- Payment creation requires valid EVAT authentication and server-side authorisation.
- Users can access only their own payment records unless an authorised admin role is used.
- Amount, currency, and product/feature are checked against trusted server-side data.
- A payment is marked paid and the feature is activated only after server-side verification with Mollie.
- Webhook processing is idempotent and safe under retries and duplicate notifications.
- Invalid IDs, mismatched amounts/currencies, unknown payment records, and provider errors are handled safely.
- Logs and error responses do not disclose API keys, access tokens, personal payment data, or sensitive provider payloads.
- Tests cover successful, failed, canceled, expired, duplicate webhook, mismatched amount, unauthorized access, timeout, and retry scenarios.
- API documentation describes the request/response contract and webhook behaviour.
- Test mode is used for development and acceptance testing before any production release.

## 9. Testing proposal

Use Mollie's test environment and test credentials. Add unit tests for the payment service and controller, integration tests for the routes, and webhook tests for repeated and out-of-order notifications. Mock provider responses in automated tests so the test suite does not depend on a live Mollie service.

Before release, run an end-to-end test covering payment creation, hosted checkout, webhook notification, server-side verification, and the resulting EVAT user experience. Confirm monitoring and reconciliation ownership.

## 10. Decisions requested from reviewers

### Mollie / payment integration stakeholders

1. Is Mollie an approved provider for the intended EVAT payment use case?
2. Which payment methods, currencies, and customer countries are required?
3. Is hosted checkout the preferred approach?
4. Which refund, cancellation, expiry, and dispute scenarios must be supported?
5. Are there account, onboarding, compliance, or operational requirements we must meet?

### Quality Manager

1. Is the proposed separation between EVAT JWT authentication and Mollie API authentication appropriate?
2. Are the payment state lifecycle and webhook idempotency requirements sufficient?
3. Are the security, privacy, test coverage, and acceptance criteria complete?
4. What additional evidence or test cases are required before implementation approval?
5. What monitoring, reconciliation, and support controls should be mandatory?

### Product / engineering maintainers

1. Which EVAT feature or service is paid, and who owns its pricing?
2. What is the source of truth for amount, currency, eligibility, and fulfilment?
3. Where should payment records and payment-related audit events live?
4. Which team owns webhook deployment, secrets, alerts, refunds, and customer support?

## 11. Scope of this pull request

This pull request adds a proposal document only. It does not add Mollie SDK dependencies, payment routes, database models, credentials, checkout UI, webhook handlers, or changes to EVAT authentication.

Implementation should begin only after the business use case, provider setup, architecture, security controls, and quality acceptance criteria are reviewed and approved.

## 12. Repository references reviewed

- `server/node-api/src/routes/user-route.ts` — existing authentication routes and Swagger contracts.
- `server/node-api/src/controllers/user-controller.ts` — login, logout, and refresh-token handling.
- `server/node-api/src/services/user-service.ts` — password verification and refresh-token validation/rotation.
- `server/node-api/src/middlewares/auth-middleware.ts` — JWT validation and role enforcement.
- `server/node-api/src/utils/generate-token.ts` — access and refresh JWT creation.
- `server/node-api/src/config/cookie.ts` — HttpOnly, Secure, and SameSite cookie options.
- `server/node-api/.env.example` and root `README.md` — backend secret configuration and environment-file handling.
