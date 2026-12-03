# Kaber Grocery Market — Presentation Content
**Created by:** Kabeerul Ali | **Suggested deck:** 16 slides

1. **Title:** Kaber Grocery Market — Hyperlocal Multi-Vendor Grocery Marketplace SaaS. Live: https://kabeer-grocery-market.netlify.app/
2. **Problem:** Local shops have fragmented digital discovery; customers need nearby shop discovery; multi-shop purchases need one experience.
3. **Solution:** Location-aware discovery, independent catalogues/inventory, unified checkout, separate shop fulfilment, admin and delivery.
4. **Positioning:** Not a single-vendor store or central warehouse; independent shops own stock and fulfil ShopOrders.
5. **Stakeholders:** Customer, shop owner, delivery partner, administrator.
6. **Technology:** React 19, Vite, Node.js 20+, Express 5, MongoDB, Mongoose, JWT, bcrypt, Razorpay, Cloudinary, Nodemailer.
7. **Architecture:** React static frontend → Express modular monolith → MongoDB; Razorpay, Cloudinary, SMTP integrations.
8. **Location marketplace:** Browser geolocation/manual selection, configurable initial 5 km radius, 2dsphere indexes.
9. **Onboarding/business:** Email OTP → fee payment → server verification → pending approval. Baseline registration ₹2,000, quota ₹10,000, reset 2% after 40% use.
10. **Multi-vendor checkout:** One parent Order and separate ShopOrders; server validates price, stock, shop status, address and quota; COD.
11. **Inventory/finance:** Atomic stock, integer paise, inventory movement history, quota ledger, cancellation reversals and idempotency.
12. **Delivery/OTP:** Fresh-location offers, atomic first acceptance, multiple orders per partner, unique OTP per ShopOrder, separate COD.
13. **Security/privacy:** Role/resource isolation, bcrypt/JWT, rate limits, HMAC, secret manager, GPS freshness and limited disclosure.
14. **Testing/operations:** Backend node:test, frontend lint/build, integration cases, replica-set transactions, backups and smoke tests.
15. **Deployment:** Netlify static frontend, separate managed Node API, MongoDB replica set, backend-only integration secrets. Confirm actual provider state in dashboards.
16. **Closing:** Digital marketplace for independent neighborhood retailers. Created by Kabeerul Ali.
