# Kaber Grocery Market — Full Project Report
**Creator:** Kabeerul Ali | **Type:** Hyperlocal multi-vendor grocery marketplace SaaS  
**Live application:** https://kabeer-grocery-market.netlify.app/

## Executive summary
Kaber Grocery Market connects customers with independent grocery and neighborhood retail shops nearby. Each shop owns its catalogue, inventory and fulfilment. The platform provides shared location-aware discovery, identity, checkout orchestration, administration, platform-fee payments, notifications and delivery coordination.

It is a multi-vendor marketplace, not a single-vendor store or central warehouse. One customer checkout can include several shops; the backend creates separate ShopOrders so vendors fulfil only their own items. Grocery orders are COD initially. Razorpay is reserved for shop registration and eligible quota-reset fees.

## Background and problem
Independent retailers may have limited digital discoverability and fragmented order handling. Customers need a convenient way to find nearby participating shops and buy through a consistent experience. A conventional single-vendor store does not model independent shop ownership and fulfilment.

The project addresses this through location-aware discovery, vendor-specific catalogues/inventory, unified checkout, shop-scoped fulfilment, governed onboarding and delivery coordination. Supported categories may include grocery, fruit/vegetable, general stores, beverages and snacks.

## Vision and objectives
**Vision:** Digitally connect neighborhood retailers to nearby customers while preserving each shop's operational independence.

Objectives:
1. Discover shops/products by geographic proximity.
2. Onboard shops through email verification, payment verification and admin approval.
3. Provide secure shop-specific catalogue, inventory and order management.
4. Support guest browsing/cart and authenticated checkout.
5. Split unified checkout into independent ShopOrders.
6. Protect stock and quota consistency during concurrency/cancellation.
7. Provide customer, owner, delivery and admin workspaces.
8. Coordinate delivery offers and verify each handover with customer OTP.
9. Separate platform revenue, COD collection and quota accounting.
10. Apply privacy, authorization, audit and secure deployment practices.

## Scope
**Included:** public marketplace/geolocation; customer accounts/profile/addresses; guest and authenticated carts; multi-shop and individual checkout; COD orders; shop registration/email OTP/Razorpay/admin approval; products/categories/images/inventory; quota and paid reset; verified reviews; four role workspaces; notifications/email; nearby delivery offers/multi-order assignment/per-order OTP; analytics/audit; production hardening.

**Boundaries:** no central warehouse; grocery orders COD initially; Razorpay only for shop registration/quota reset; payment does not approve a shop; OTP and COD collection are separate; modular monolith, not microservices; this repository contains documentation, not app code.

## Stakeholders
| Role | Responsibility |
|---|---|
| Customer | Discover, cart, checkout, track, cancel eligible orders, review |
| Shop owner | Operate own shop, catalogue, stock, fulfilment, COD, quota |
| Delivery partner | Online presence, location, offers, assigned delivery and OTP |
| Administrator | Shop/account governance, moderation, orders, payments, analytics, audit |
| Platform operator | Hosting, secrets, integrations, backups and monitoring |

## Business model
Approved configurable baselines:
- Shop registration fee: ₹2,000.
- Independent shop order quota: ₹10,000.
- Quota reset fee: 2% of eligible delivered sales.
- Reset eligibility: at least 40% quota consumed.

The full order that crosses quota is accepted; later new orders are blocked until reset. Cancelled orders are excluded/reversed under ledger rules. Backend calculates fees in integer paise. Quota resets only after verified successful Razorpay payment. These are specification defaults, not proof of live payment volume.

## Functional modules
1. **Marketplace:** browser geolocation/manual selection; configurable initial 5 km radius; MongoDB geospatial discovery; only eligible approved shops/products purchasable.
2. **Onboarding:** owner details → email OTP → Razorpay order → server-side verification → pending approval → admin decision.
3. **Catalogue/inventory:** shop-owned products, categories, Cloudinary images, integer-paise prices, decimal stock where applicable, atomic stock updates and movement history.
4. **Customer/cart:** guest browsing/cart; guest values untrusted; cart synchronization after login; server revalidation; phone confirmation at checkout.
5. **Checkout/orders:** one parent Order, separate ShopOrders, server-calculated totals, stock/quota checks, idempotency and MongoDB transaction.
6. **Finance:** quota consumption/reversal/reset ledger; delivered sales scoped to quota period; duplicate webhooks idempotent.
7. **Reviews:** independent product/shop ratings; verified purchase requirement; admin moderation and audit.
8. **Delivery:** fresh-location matching, expiring offers, atomic first acceptance, multiple orders per partner, per-ShopOrder OTP.
9. **Administration:** approvals, account/shop controls, catalogue moderation, order/payment/quota/review monitoring, analytics and audit logs.
10. **Notifications:** persisted recipient inbox and transactional email; failures must not reverse committed business transactions.

## Non-functional requirements
Security (bcrypt, JWT version checks, RBAC, rate limiting, secret isolation); integrity (transactions, atomic stock, idempotency, ledgers); privacy (resource-scoped data and staged location disclosure); availability (health checks/backups); usability (responsive accessible workspaces); maintainability (modular monolith); scalability (separate frontend/API and query indexes).

## Technology and architecture
React 19 + Vite; Node.js 20+ + Express 5; MongoDB + Mongoose 8; JWT/bcrypt; Razorpay; Cloudinary; Nodemailer/SMTP. One API serves all roles. Routes/controllers handle HTTP, services own domain rules and transactions, models define persistence/indexes. MongoDB replica-set or sharded deployment is required for transaction-dependent workflows.

## Data and consistency
Core entities: User, ShopRegistration, Shop, ProductCategory, Product, Cart, Address, Order, ShopOrder, InventoryMovement, Payment, QuotaTransaction, Review, Notification and AuditLog. Critical transactions include checkout, cancellation, quota reset, delivery assignment and OTP completion. Historical item/address snapshots preserve context. Parent status aggregates child ShopOrders.

## Security and deployment
Backend is authoritative for identity, roles, price, stock, quota, payment and transitions. Razorpay signatures/webhooks are verified server-side. OTPs are hashed, short-lived and attempt-limited. Location freshness is checked and partner coordinates cleared on offline/logout/password change/deactivation. Production secrets stay in host secret settings; Vite variables are public.

Intended topology: Netlify static frontend, separately hosted Node API (deployment plan targets Render or equivalent), MongoDB replica set, Razorpay, Cloudinary and SMTP. The public frontend URL is known; exact API hostname, service health and live integration status require dashboard verification.

## Testing and evidence
Source package scripts define backend Node test runner and frontend lint/build commands. Important cases include role isolation, checkout/cancellation transactions, webhook idempotency, OTP limits, delivery assignment races and responsive UI. Script existence is not proof of passing tests. Current uptime, live payment, email, image upload, backup restore and performance require independent evidence.

## Risks
| Risk | Mitigation |
|---|---|
| Concurrent stock oversell | Conditional updates and transactions |
| Duplicate payments | Signature verification, unique refs and idempotency |
| Cross-shop/customer access | Backend role/resource checks |
| Quota drift | Integer-paise append-only ledger |
| Stale GPS | Freshness/radius checks |
| Competing delivery claims | Atomic first-accept |
| OTP misuse | Per-order hash, expiry, attempt limit, assignment check |
| Credential leakage | Secret manager; no secrets in Git |
| Recovery failure | Encrypted backups and restore rehearsal |

## Conclusion
Kaber Grocery Market models independent neighborhood retail through nearby discovery, parent/child order decomposition, inventory/quota integrity, payment verification and per-order delivery handover. The modular monolith keeps workflows in one deployable backend with clear domain boundaries.

**Created by Kabeerul Ali.**
