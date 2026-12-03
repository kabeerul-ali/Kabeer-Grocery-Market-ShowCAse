# Kaber Grocery Market
## Project Showcase & Technical Documentation

**Created by:** Kabeerul Ali  
**Live application:** https://kabeer-grocery-market.netlify.app/  
**Application source repository:** https://github.com/kabeerul-ali/SAAS-kabeer-Grocery-Market  
**Documentation repository:** https://github.com/kabeerul-ali/Kabeer-Grocery-Market-ShowCAse

> Documentation-only repository. No application source code, database dumps, credentials or production customer data are stored here. The implementation remains in the separate source repository.

Kaber Grocery Market is a hyperlocal multi-vendor grocery marketplace connecting customers with independent nearby retailers. Shops own their catalogue, stock and fulfilment. The platform supplies shared discovery, customer checkout, onboarding, administration, notifications and delivery coordination. It is not a single-vendor store or central warehouse.

| Area | Details |
|---|---|
| Architecture | MERN modular monolith |
| Frontend | React 19 + Vite |
| Backend | Node.js 20+ + Express 5 |
| Database | MongoDB + Mongoose 8 |
| Authentication | JWT, bcrypt, role-based authorization |
| Payments | Razorpay for shop fees; COD for grocery orders |
| Media / Email | Cloudinary / Nodemailer |
| Currency | INR |
| Roles | Customer, shop owner, delivery partner, administrator |

## Documentation
- [Full project report](docs/PROJECT-REPORT.md)
- [System architecture](docs/ARCHITECTURE.md)
- [Business rules](docs/BUSINESS-RULES.md)
- [Roles and workflows](docs/USER-ROLES-AND-WORKFLOWS.md)
- [Data model](docs/DATA-MODEL.md)
- [API and integrations](docs/API-AND-INTEGRATIONS.md)
- [Security and privacy](docs/SECURITY-AND-PRIVACY.md)
- [Deployment and operations](docs/DEPLOYMENT-AND-OPERATIONS.md)
- [Testing and quality](docs/TESTING-AND-QUALITY.md)
- [Roadmap and evidence boundaries](docs/ROADMAP-AND-STATUS.md)
- [Presentation slide outline](presentation/SLIDE-CONTENT.md)
- [Glossary](docs/GLOSSARY.md)

## Business model
Approved configurable baselines: shop registration fee ₹2,000; independent shop order quota ₹10,000; quota reset fee 2% of eligible delivered sales; reset eligibility after at least 40% quota consumption. These are specification defaults, not proof of live payment volume.

## Customer journey
1. Select/share location and discover eligible nearby shops.
2. Browse products and build guest/authenticated cart.
3. Sign in and confirm delivery details.
4. Backend revalidates stock, prices, shop eligibility and quota.
5. One parent order is created with separate shop orders.
6. Shops fulfil their own orders; eligible delivery partners accept offers.
7. Assigned partner verifies that ShopOrder's customer email OTP.
8. COD collection is recorded separately by the shop owner.

Keep all application code in the source repository. Never commit .env files, real credentials, OTPs, private customer data or database exports here.

**Kaber Grocery Market — Created by Kabeerul Ali.**
