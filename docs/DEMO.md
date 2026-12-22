# Demo script

Use after Stage G (or earlier with incomplete UI).

## Setup

```bash
cd agriculture-shopping
npm install
npm run dev
```

## Credentials

- OTP for everyone: **`12345`**
- Admin: **`09121234567`**
- Customer: any other valid `09xxxxxxxxx`

## Walkthrough

1. Open home — confirm brand **Agriculture Shopping** and RTL Persian UI.
2. Go to فروشگاه — filter by کود، then ماشین‌آلات.
3. Open one کود product — note price in ریال — add to cart.
4. Open one ماشین‌آلات product — confirm «هزینه ارسال پس از هماهنگی» — add to cart.
5. Open سبد — confirm both lines; machinery shows coordination hint.
6. Continue to checkout → login with customer phone + OTP `12345`.
7. Fill address — confirm shipping: flat fee for کود only + coordination note for machinery.
8. Pay with COD (or mock gateway success).
9. Open حساب → سفارش‌ها → confirm order.
10. Logout → login as `09121234567` → ادمین.
11. Change order status to `shipped`.
12. Optional: create a product with image URL → confirm it on فروشگاه.
13. Logout → customer login → confirm new status on order detail.

## Reset

Clear site data for localhost, or use in-app «بازنشانی داده آزمایشی» when Phase G3 exists (`localStorage` keys prefixed `ag-shop:`).
