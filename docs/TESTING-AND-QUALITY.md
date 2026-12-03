# Testing and Quality Strategy

## Available source commands
Backend (run inside backend/):
```bash
npm test
```
Uses Node.js built-in test runner (node --test).

Frontend (run inside frontend/):
```bash
npm run lint
npm run build
```
These scripts exist in source package manifests; their existence is not proof they passed.

## Test layers
- Unit: request validation, phone confirmation, OTP policy, quota fee in integer paise, order transitions, role/audience checks and price/quantity boundaries.
- Service/integration: registration OTP/payment, webhook idempotency, inventory movement, multi-shop checkout, cancellation restoration, review ownership, delivery radius/freshness, first-accept concurrency, multiple active orders, per-order OTP isolation and notification dedupe.
- Frontend: lint/build, responsive layouts, keyboard navigation, accessible labels, dialogs, loading/empty/error/success states, themes and browser console/network.
- Production smoke: health, CORS, authentication, checkout, cancellation, webhook, email, Cloudinary, delivery and audit.

## Evidence rules
Record date, source commit SHA, command, environment and result. Label Passed, Failed, Not run or Credential-dependent. Do not invent coverage, load-test, uptime or certification claims. Production integrations require provider credentials and dashboard verification.

This showcase does not execute application tests. Attach sanitized reports only after generated against an identified source commit.
