# User Roles and Workflows

## Customer
Can browse nearby shops/products, search/filter, use guest/authenticated cart, register/login, manage own profile/addresses, place COD orders, view own orders, track ShopOrders, cancel eligible pending orders and submit purchase-verified reviews. Cannot access other customers' data or vendor/admin operations.

Journey: choose location → discover → browse/cart → authenticate → sync/revalidate cart → select address and confirm phone digits → place COD order → track ShopOrders → receive delivery/provide relevant OTP → review eligible purchase.

## Shop owner
Can register through controlled onboarding; manage own approved shop, products, stock, availability, ShopOrders, COD collection and quota history. Cannot access another shop, approve own shop, alter quota calculations, reset quota without verified payment or bypass delivery OTP.

Journey: submit registration → email OTP → registration fee → admin approval → manage catalogue/stock → process ShopOrders → mark confirmed order ready → coordinate delivery → record COD collection → monitor quota/request eligible reset.

## Delivery partner
Can sign in to provisioned account, go online/offline, send fresh GPS, view nearby offers, accept multiple distinct orders and complete assigned ShopOrders with their own customer OTP. Cannot self-register, claim same order twice, complete another partner's assignment, reuse OTP across orders or alter COD collection.

Journey: admin provisions account → partner signs in and shares fresh GPS → eligible offers arrive → atomically accept one/more orders → collect parcels → reach customer → request relevant OTP → verify only that ShopOrder → other assignments remain active.

## Administrator
Can approve/reject shops, govern accounts/shops, moderate products/categories/reviews, monitor orders/payments/quotas, provision/deactivate delivery partners and review analytics/audit. Cannot bypass payment verification or complete delivery through normal admin status where OTP is required.

## Resource isolation
Every protected operation validates role and resource ownership on backend. Owner queries are scoped to authenticated owner's shop; customer operations to authenticated customer; delivery completion to assigned partner and one ShopOrder. Frontend guards are supplementary only.
