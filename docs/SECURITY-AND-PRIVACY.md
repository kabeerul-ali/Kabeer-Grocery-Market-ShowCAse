# Security, Privacy and Trust Controls

## Identity and sessions
Passwords are bcrypt-hashed. JWTs are validated on protected requests. Account active status and token version are rechecked, supporting logout/password-change/deactivation invalidation. Customer login is separated from staff/admin login. Privileged accounts are provisioned; no public staff signup. Sensitive auth endpoints use rate limits and generic invalid-credential responses across wrong login audiences.

## Authorization
Backend role checks protect APIs. Every customer/owner/delivery operation validates resource ownership. Owner APIs resolve shop from authenticated owner, not client-supplied IDs. Customers access only their own profile, addresses, cart, orders and reviews. Delivery completion is restricted to assigned partner and ShopOrder.

## Payment and financial integrity
Amount, currency, owner/shop and payment purpose checked server-side. Razorpay checkout signature and webhook HMAC verified. Duplicate provider events idempotent. Quota changes only after verified payment and transactional ledger writes. COD is separate from platform revenue.

## Inventory and order integrity
Stock rechecked and conditionally updated at checkout. Checkout uses server totals/idempotency. Cancellation restores stock and reverses eligible quota transactionally. Parent/child status aggregation backend-controlled. Currency uses integer paise.

## OTP and delivery
Per-ShopOrder OTP stored as HMAC hash, with expiry and bounded attempts. Only assigned partner verifies. OTP is not returned by API or stored in browser before customer supplies it. Successful verification completes only one ShopOrder. COD collection remains separate.

## Location privacy
GPS freshness/radius validated server-side. Exact partner coordinates cleared on offline/logout/password change/deactivation. Before assignment, offers must not expose customer phone/contact or exact GPS coordinates. Restrict access and retention of location data.

## Secret management
Never commit MongoDB URI, JWT secret, Razorpay secret/webhook secret, Cloudinary API secret, SMTP password, admin passwords, .env files, OTPs, bearer tokens, private customer data or production logs. Vite VITE_* variables are bundled into public assets; only public configuration belongs there. Store secrets in backend host settings and rotate suspected exposures.

## Production controls
HTTPS, exact CORS allowlist, security headers, rate limits, bounded trusted proxy config, least-privilege DB credentials, backups/restore rehearsal, dependency review and logs excluding passwords, OTPs, bearer tokens, payment signatures and secret-bearing bodies.
