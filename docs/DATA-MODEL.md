# Data Model and Consistency Overview

Domain-level map only; exact schemas/indexes remain in the source repository.

| Entity | Purpose |
|---|---|
| User | Identity, role, account status and partner presence |
| ShopRegistration | Owner onboarding, verification/payment state |
| Shop | Vendor profile, location, approval, availability and quota |
| ProductCategory | Admin-managed classification |
| Product | Shop-owned catalogue, price, stock and image |
| Cart | Authenticated customer cart |
| Address | Customer saved delivery address |
| Order | Parent customer checkout and aggregate state |
| ShopOrder | One vendor's fulfilment, item snapshots, COD and delivery |
| InventoryMovement | Auditable stock adjustment/reservation/reversal |
| Payment | Verified registration or quota-reset payment |
| QuotaTransaction | Append-only quota consumption/reversal/reset |
| Review | Purchase-verified shop/product rating |
| Notification | Recipient event and read state |
| AuditLog | Administrative/security-sensitive activity |

## Relationship sketch
```mermaid
erDiagram
 USER ||--o{ SHOP : owns
 SHOP ||--o{ PRODUCT : lists
 PRODUCT_CATEGORY ||--o{ PRODUCT : classifies
 USER ||--o{ ADDRESS : saves
 USER ||--o{ ORDER : places
 ORDER ||--|{ SHOP_ORDER : contains
 SHOP ||--o{ SHOP_ORDER : fulfils
 PRODUCT ||--o{ INVENTORY_MOVEMENT : tracks
 SHOP ||--o{ QUOTA_TRANSACTION : records
 USER ||--o{ REVIEW : writes
 SHOP_ORDER ||--o{ REVIEW : qualifies
 USER ||--o{ NOTIFICATION : receives
```

## Modelling choices
Parent/child orders provide one checkout with independent vendor fulfilment. Product price/name and address snapshots preserve historical context. Money uses integer paise; stock may be decimal. Append-only inventory/quota ledgers support traceability. Soft deactivation preserves history. Fulfilment and COD collection statuses are independent. Every ShopOrder has its own delivery assignment and OTP lifecycle.

## Indexes
2dsphere indexes for shop/partner locations; unique payment provider references; scoped order indexes; review uniqueness constraints; notification recipient/unread/dedupe indexes.

## Transaction boundaries
MongoDB replica set or sharded cluster required for checkout; cancellation; payment-gated quota reset; delivery assignment/competing-offer closure; OTP completion/audit/parent recalculation; review moderation/audit. This overview does not replace actual Mongoose schema definitions.
