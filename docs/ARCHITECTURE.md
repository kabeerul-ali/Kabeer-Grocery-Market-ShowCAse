# System Architecture

## Decision
MERN modular monolith: React/Vite static frontend, one Node/Express API and MongoDB. No microservices, per-vendor API or central warehouse model. Internal boundaries separate routes, controllers, services, models, middleware, validators, configuration and jobs.

## Context
```mermaid
flowchart LR
 C[Customer] --> FE[React + Vite]
 O[Shop owner] --> FE
 D[Delivery partner] --> FE
 A[Administrator] --> FE
 FE --> API[Express modular monolith]
 API --> DB[(MongoDB + Mongoose)]
 API --> R[Razorpay]
 API --> CL[Cloudinary]
 API --> E[SMTP / Nodemailer]
```

## Frontend
Application bootstrap/routing/providers; shared components/hooks/context/utilities; public/customer/owner/delivery/admin layouts; role-specific pages; centralized API client/domain API modules; design tokens and themes. Frontend validation is for UX only; backend revalidates every sensitive operation.

## Backend layers
| Layer | Responsibility |
|---|---|
| Routes | HTTP mapping and middleware |
| Controllers | Request/response boundary |
| Services | Authoritative business rules and transactions |
| Models | Mongoose schemas/indexes |
| Middleware | Authentication, RBAC, validation, errors |
| Validators | Payload contracts |
| Config | Environment/database/integrations |
| Jobs | Background and scheduled work |
| Utilities | Shared primitives |

## Domain modules
Identity/access; shop onboarding; shop operations; catalogue; inventory; geospatial marketplace; cart/checkout; orders; finance/quota; reviews; delivery; notifications; administration/audit.

## Critical flows
- Onboarding: registration → email OTP → Razorpay order → server verification → pending approval → admin decision.
- Checkout: cart → authentication/sync → backend validation → transactional parent/child orders → stock/quota ledger → notifications.
- Delivery: ready ShopOrder → nearby offers → atomic first acceptance → handover → per-order customer OTP → delivered → parent aggregation.
- Quota reset: eligibility → server fee → Razorpay → verified captured event → ledger → reset.

## Persistence and consistency
MongoDB/Mongoose. Replica set or sharded cluster required for multi-document transactions. 2dsphere indexes support shop/partner locations; unique provider refs protect payment idempotency; scoped indexes support orders; partial unique indexes protect review rules; recipient/dedupe indexes support notifications. Currency is integer paise; quantities may be decimal; order lines preserve historical snapshots.

## Deployment
```mermaid
flowchart TB
 B[Browser] --> N[Netlify static frontend]
 N --> UI[React build]
 UI -->|HTTPS API| API[Managed Node API]
 API --> DB[(MongoDB replica set)]
 API --> R[Razorpay]
 API --> C[Cloudinary]
 API --> E[SMTP]
```
Public frontend URL is documented as Netlify. Current API host and health are not asserted here.

## Rationale and constraints
Modular monolith simplifies transaction boundaries; parent/child orders preserve vendor independence; COD follows initial business rules; backend-authoritative calculations protect money/stock/quota; integer paise avoids float errors; append-only ledgers support audit; soft deactivation preserves history; per-order OTP isolates handovers. Do not add microservices or another API without approval. Never put secrets in Vite variables or trust client owner/shop IDs.
