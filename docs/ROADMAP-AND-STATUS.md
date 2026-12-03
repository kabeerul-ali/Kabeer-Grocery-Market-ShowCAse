# Roadmap, Status and Evidence Boundaries

## Product phases represented by approved specification
Foundation; authentication/authorization; shop registration/payment; admin approval; product/inventory; geospatial marketplace; guest/customer cart; multi-shop checkout; COD/order management; quota/finance; reviews; customer/owner/admin dashboards; notifications/analytics; hardening/deployment; delivery-partner fulfilment; owner workspace refinement; dispatch reliability; offer address visibility; multi-order delivery and per-order OTP; customer/staff login separation; customer checkout/order/profile refinement.

Full approved requirements remain in cmd.txt in the application source repository.

## Documented here
Product/business concept, architecture, roles/workflows, data relationships, checkout/inventory/quota/delivery rules, security/privacy, deployment and testing strategy.

## Requires independent evidence
Current API hostname/uptime; Netlify/Render configuration and deployed commit; MongoDB replica-set/backups/restore; Razorpay live/webhook/reconciliation; SMTP and Cloudinary production behavior; test/lint/build results for named commit; accessibility/performance; search indexing and analytics.

## Portfolio improvements
Add privacy-reviewed dashboard screenshots, synthetic-data demo video, dated test report linked to source commit, deployment diagram with confirmed API host, anonymized order lifecycle examples, changelog linked to PRs and delivery OTP/quota-ledger walkthrough.

Application source repository is authoritative for code. Showcase repository is explanatory portfolio content only. Keep documentation synchronized with approved changes; do not copy application source here.
