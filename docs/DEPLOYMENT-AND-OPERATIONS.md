# Deployment and Operations

## Intended topology
Frontend: static React/Vite build on Netlify. Backend: separate Node.js/Express service; source deployment plan targets Render or equivalent. Database: MongoDB Atlas or other replica-set/sharded deployment. Integrations: Razorpay, Cloudinary and SMTP/Nodemailer.

Public frontend: https://kabeer-grocery-market.netlify.app/

Exact current API hostname, provider dashboard state, secret values, webhook state and runtime health must be verified in hosting dashboards. This repository does not claim those states are verified.

## Frontend
Run npm ci, npm run lint and npm run build. Publish frontend/dist. Configure VITE_API_BASE_URL to HTTPS API origin ending /api. Enable SPA fallback and HTTPS. Never put backend secrets in Vite variables.

## Backend
Node.js 20+; npm ci; npm start; NODE_ENV=production; HTTPS; MongoDB transactions; exact frontend origin and integrations configured in host settings.

## Environment variable inventory
| Variable | Purpose | Secret? |
|---|---|---|
| PORT, NODE_ENV | Runtime | No |
| MONGODB_URI | Database connection | Yes |
| JWT_SECRET | Token signing | Yes |
| JWT_EXPIRES_IN | Token lifetime | No |
| FRONTEND_URL | Trusted origins | No |
| TRUST_PROXY | Trusted proxy hops | No |
| SHOP_REGISTRATION_FEE | Registration fee | No |
| SHOP_ORDER_QUOTA | Initial quota | No |
| SHOP_QUOTA_RESET_PERCENT | Reset percentage | No |
| SHOP_SEARCH_RADIUS_KM | Discovery radius | No |
| DELIVERY_MATCH_RADIUS_KM | Delivery radius | No |
| DELIVERY_OFFER_TTL_SECONDS | Offer expiry | No |
| DELIVERY_LOCATION_MAX_AGE_SECONDS | GPS freshness | No |
| RAZORPAY_KEY_ID | Provider key ID | Config |
| RAZORPAY_KEY_SECRET | Payment secret | Yes |
| RAZORPAY_WEBHOOK_SECRET | Webhook secret | Yes |
| CLOUDINARY_CLOUD_NAME | Account name | No |
| CLOUDINARY_API_KEY | API key | Sensitive |
| CLOUDINARY_API_SECRET | API secret | Yes |
| EMAIL_HOST/PORT/SECURE | SMTP connection | No |
| EMAIL_USER | SMTP username | Sensitive |
| EMAIL_PASS | SMTP password | Yes |
| EMAIL_FROM | Sender identity | No |
| RATE_LIMIT_WINDOW_MS | Rate-limit window | No |
| RATE_LIMIT_MAX_REQUESTS | Request threshold | No |

The source repository backend/.env.example is authoritative for current variable list. No real values belong here.

## Razorpay webhook
Source deployment guide documents the captured-payment webhook under shop registration payment webhook route. Confirm exact current path from source, preserve raw request bytes and configure matching webhook secret. Test duplicates/failures in provider test mode before live mode.

## Database operations
Use least-privilege credentials and restricted network access. Enable encrypted backups and point-in-time recovery where available. Define RPO/RTO and retention. Rehearse restore into isolated DB. Monitor storage, connections, slow queries, indexes and transaction failures.

## Release smoke test
1. API health returns expected response.
2. Approved frontend origin succeeds; untrusted CORS origin rejected.
3. Customer/staff login audiences remain isolated.
4. Multi-shop COD checkout creates correct parent/child orders.
5. Cancellation restores stock and reverses quota.
6. Registration/quota reset work with Razorpay test mode.
7. Duplicate webhook does not duplicate financial effects.
8. Email, Cloudinary and notification isolation work.
9. Delivery offer race and per-order OTP work.
10. Responsive UI and browser console/network checks pass.

## Rollback
Keep previous frontend artifact and backend release. Roll code back independently of DB state. Never manually rewrite payment/order/inventory/quota/audit records as ad hoc rollback. Preserve logs and follow approved recovery procedure.
