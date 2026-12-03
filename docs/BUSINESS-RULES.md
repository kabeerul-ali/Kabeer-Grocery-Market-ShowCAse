# Business Rules and Domain Policies

All monetary values are configurable baselines from the approved specification.

## Marketplace
- Multi-vendor hyperlocal marketplace; shops own stock and fulfilment.
- Initial discovery radius 5 km, configurable.
- Only approved/active shops are purchasable.
- Temporary closure, quota exhaustion and admin disablement are distinct states.

## Registration
- Baseline fee ₹2,000.
- Owner email verified by OTP.
- Razorpay payment verified server-side.
- Payment creates pending approval; admin approval activates shop.
- Duplicate registrations and payment events guarded.

## Quota
- Baseline ₹10,000 per shop.
- Full order crossing quota is accepted; subsequent new orders blocked.
- Cancelled orders reversed/excluded under ledger policy.
- Reset eligibility at 40% quota consumption.
- Baseline reset fee 2% of eligible delivered sales.
- Backend calculates in integer paise.
- Quota resets only after verified payment.
- Admin-disabled shop remains disabled after payment.

## Cart and checkout
- Guest browsing/cart supported; guest price/stock untrusted.
- Login synchronizes guest cart with server cart.
- Multi-shop cart has one checkout and one ShopOrder per vendor.
- Individual product checkout does not mutate/include unrelated cart items.
- Checkout requires server-side last-four phone confirmation, falling back to saved address phone when profile phone absent.
- Checkout is transactional/idempotent.
- Repeat checkout appends only when customer, shop and address match and parent plus all children remain pending. Ambiguous/progressed cases create a new parent.

## Orders and COD
- Grocery orders COD initially; Razorpay is not grocery checkout.
- Parent Order summarizes; ShopOrders independently fulfilled.
- Fulfilment status and COD collection status are separate.
- Each shop manages its ShopOrder delivery.
- Owner records COD collection separately after delivery.
- Owner cancellation limited to permitted pending/confirmed states.
- Customer cancellation limited to own pending ShopOrders; stock and eligible quota restored transactionally.

## Delivery
- Partner accounts admin-provisioned.
- Availability is online/offline presence, not workload.
- Fresh GPS and radius determine offer eligibility.
- Partner can accept multiple distinct ShopOrders.
- First acceptance atomically claims one ShopOrder.
- Each ShopOrder has own HMAC-hashed OTP, expiry and attempt limit.
- Only assigned partner verifies OTP.
- Successful OTP completes only that ShopOrder.
- COD collection remains separate and owner-controlled.
- Exact partner coordinates cleared on offline/logout/password change/deactivation.
