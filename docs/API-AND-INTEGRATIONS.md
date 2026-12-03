# API and External Integrations

## API principles
One Express API serves all roles. Routes map HTTP, controllers handle request/response, services own domain rules. Authentication and resource authorization are server-side. Payloads are validated. Client-supplied prices, totals, role values, owner/shop IDs and payment states are not authoritative. Multi-record workflows use transactions and idempotency.

This document describes API domains rather than inventing route paths. Exact current endpoints and contracts live in the source repository.

| API domain | Responsibilities |
|---|---|
| Authentication | Customer signup/login, staff login, password recovery, token invalidation |
| Marketplace | Nearby shops, public products, categories, search |
| Shop registration | Registration validation, email OTP, payment order/verification |
| Shop owner | Own shop, products, inventory, orders, finances, settings |
| Customer | Profile, addresses, cart, checkout, orders, cancellation, reviews |
| Delivery | Presence, GPS heartbeat, offers, assignment, active deliveries, OTP |
| Administration | Approvals, users/shops, catalogue, orders/payments/quota/reviews/audit |
| Notifications | Recipient inbox, unread count and read state |
| Health | API monitoring |

## Razorpay
Shop registration and quota-reset payments only. Amounts generated server-side; checkout signature and captured payment verified server-side; raw webhook bytes HMAC-verified; unique provider references/idempotency prevent duplicate financial effects. Grocery orders remain COD.

## Cloudinary
Shop/product image storage. Uploads use memory-limited multipart endpoint. Store secure URLs/public IDs; credentials remain server-side.

## Nodemailer / SMTP
Email verification, password reset, transactional notifications and delivery OTP. Email failure must not reverse committed transactions. OTPs must not be logged or returned in APIs.

## MongoDB
Stores application records, geospatial queries and transactions. Production multi-document workflows require replica set or sharded cluster.

## Reliability
Idempotent checkout/payment processing, retry-safe notification dedupe, explicit integration failure handling, health checks and logs without sensitive values.
