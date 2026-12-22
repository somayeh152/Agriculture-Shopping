# Agriculture Shopping — Detailed Implementation Phases

Persian RTL single-store shop for **ماشین‌آلات کشاورزی**، **کود**، and **محصولات کشاورزی**.  
Stack: Next.js (App Router) + React + **TypeScript** + **Tailwind CSS** (required).  
Mock data / mock Iran phone OTP / mock payments. Currency: **ریال**.  
Brand: **Agriculture Shopping**. Project folder: `agriculture-shopping`.  
Conventions: [RULES.md](RULES.md) · UI kit: [docs/UI_KIT.md](docs/UI_KIT.md).

**How to use:** Finish a phase only when its “Done when” checks pass. Do not skip ahead across stage boundaries unless a dependency is stubbed on purpose. Build **C1a–C1e (UI kit)** before storefront pages.

---

## Stage A — Foundation

### Phase A1 — Create Next.js project

**Goal:** App exists and runs locally.

**Tasks**
- Scaffold `agriculture-shopping` with `create-next-app` (App Router, TypeScript, Tailwind, ESLint)
- Confirm `package.json` name is `agriculture-shopping`
- Add a minimal home page so the app is not blank

**Files / focus**
- `package.json`, `app/page.tsx`, `app/layout.tsx`, `tailwind.config.*`, `tsconfig.json`

**Done when**
- [ ] `npm install` and `npm run dev` succeed
- [ ] Browser opens without build errors

---

### Phase A2 — RTL document shell & typography

**Goal:** Entire app reads right-to-left in Persian.

**Tasks**
- Set root `<html lang="fa" dir="rtl">`
- Install/load **Vazirmatn** via `next/font` (or Google font pipeline)
- Apply font on `body`
- Set default text alignment / direction-friendly base styles in global CSS

**Files / focus**
- `app/layout.tsx`, `app/globals.css`

**Done when**
- [ ] Page direction is RTL
- [ ] Persian sample text renders with Vazirmatn
- [ ] No LTR chrome (wrong margins) on a simple heading

---

### Phase A3 — Design tokens & brand chrome

**Goal:** Visual system ready before feature pages.

**Tasks**
- Define CSS variables: primary green, earth, steel/gray, background, surface, text, danger
- Avoid purple/cream “AI default” palettes
- Add site header shell with brand **Agriculture Shopping** (hero-level later; header can show brand mark)
- Add footer shell (short Persian line + mock contact)
- Placeholder nav links: فروشگاه، سبد، حساب

**Files / focus**
- `app/globals.css`, `components/layout/Header.tsx`, `components/layout/Footer.tsx`, `components/layout/SiteShell.tsx`

**Done when**
- [ ] Tokens used on header/footer
- [ ] Brand name visible in header
- [ ] Layout wraps children consistently

---

### Phase A4 — App providers skeleton

**Goal:** Context slots exist for auth and cart (empty implementations OK).

**Tasks**
- Create `Providers` client component wrapping children
- Stub `AuthProvider` and `CartProvider` (no real logic yet; export no-op hooks)
- Wire providers in root layout

**Files / focus**
- `components/providers/Providers.tsx`, `components/providers/AuthProvider.tsx`, `components/providers/CartProvider.tsx`

**Done when**
- [ ] App still runs with providers mounted
- [ ] Hooks can be imported without crashing

---

### Phase A5 — README stub

**Goal:** Document identity early.

**Tasks**
- Write short README: project name, stack, how to run, note “mock-only MVP”
- Leave a section reserved for demo phone / OTP (filled in Stage F)

**Done when**
- [ ] README explains `npm run dev`

---

## Stage B — Domain & mock backend

### Phase B1 — Core TypeScript types

**Goal:** Shared contracts for the whole app.

**Tasks**
- Define:
  - `CategoryId`: `'machinery' | 'fertilizer' | 'farm-products'`
  - `Product`: id, nameFa, slug, categoryId, descriptionFa, priceRial, unitFa, stock, imageUrl, requiresShippingQuote, isAvailable
  - `CartItem`: productId, quantity
  - `Address`: fullName, phone, province, city, postalCode, line1
  - `User`: phone, role (`customer` | `admin`), nameFa?
  - `OrderStatus`: `pending` | `paid` | `shipped` | `delivered` | `cancelled`
  - `Order`: id, userPhone, items, address, paymentMethod (`cod` | `mock-gateway`), subtotalRial, shippingRial, shippingNoteFa?, status, createdAt
- Export from `types/index.ts`

**Done when**
- [ ] Types compile; no `any` required for seed data

---

### Phase B2 — Category & product seed data

**Goal:** Realistic mock catalog.

**Tasks**
- Seed 3 categories with Persian labels:
  - ماشین‌آلات کشاورزی
  - کود
  - محصولات کشاورزی
- Seed **15–20 products** spread across categories
- All machinery: `requiresShippingQuote: true`
- کود / محصولات: `requiresShippingQuote: false`
- Use placeholder/Unsplash image URLs appropriate to equipment, fertilizer bags, crops
- Prices in **ریال** (integers)

**Files / focus**
- `lib/mock/categories.ts`, `lib/mock/products.ts`

**Done when**
- [ ] At least 5 products per category (or close)
- [ ] Machinery always requires shipping quote flag

---

### Phase B3 — localStorage utilities

**Goal:** Safe browser persistence helpers.

**Tasks**
- Generic `getJson` / `setJson` / `remove` with SSR guards (`typeof window`)
- Keys namespace prefix e.g. `ag-shop:`
- Keys for: session, cart, orders, productOverrides

**Files / focus**
- `lib/mock/storage.ts`

**Done when**
- [ ] Helpers no-op or return defaults on server
- [ ] Round-trip JSON works in client

---

### Phase B4 — Product repository (mock)

**Goal:** Read/write products as if from an API.

**Tasks**
- `getProducts(filters?)`, `getProductBySlug`, `getProductById`
- Merge seed + `localStorage` overrides (admin edits)
- `upsertProduct`, `deleteProduct` writing overrides
- Filters: category, search query, min/max price, availability

**Files / focus**
- `lib/mock/productRepository.ts`

**Done when**
- [ ] Filter by category + search works in a quick node/client test or temporary page
- [ ] Override survives refresh

---

### Phase B5 — Formatting helpers (ریال & Persian UI)

**Goal:** Consistent price/date/phone display.

**Tasks**
- `formatRial(amount)` → Persian digits + separators + «ریال»
- Optional: `toPersianDigits`
- `isValidIranMobile(phone)` → `09` + 9 digits
- Constant: `FLAT_SHIPPING_RIAL`, `DEMO_OTP = '12345'`, `ADMIN_PHONE = '09121234567'`

**Files / focus**
- `lib/format.ts`, `lib/constants.ts`, `lib/validation.ts`

**Done when**
- [ ] Sample price renders as expected Persian string
- [ ] Phone validator accepts/rejects correctly

---

## Stage C — UI kit & storefront

> Full primitive list and rules: [docs/UI_KIT.md](docs/UI_KIT.md). Complete **C1a–C1e** before feature pages so screens reuse the kit.

### Phase C1a — Design tokens in Tailwind

**Goal:** Tokenized theme wired into Tailwind.

**Tasks**
- Expand CSS variables in `globals.css` (bg, surface, text, muted, primary, earth, steel, danger, border)
- Map tokens in Tailwind theme (`colors`, font family Vazirmatn)
- Document token names in `docs/UI_KIT.md` if they differ from the doc table

**Files / focus**
- `app/globals.css`, `tailwind.config.ts`

**Done when**
- [ ] Utility classes like `bg-primary` / `text-muted` work
- [ ] No reliance on default sky/indigo for brand actions

---

### Phase C1b — Core controls (Button, inputs)

**Goal:** Forms and actions share one control set.

**Tasks**
- `Button` — variants `primary | secondary | ghost | danger`; sizes `sm | md | lg`; loading/disabled
- `Input`, `Textarea`, `Select` — label, hint, error (Persian), `aria-invalid`
- Barrel export `components/ui/index.ts`
- All props typed in TypeScript

**Files / focus**
- `components/ui/Button.tsx`, `Input.tsx`, `Textarea.tsx`, `Select.tsx`, `index.ts`

**Done when**
- [ ] A temporary sandbox section (or Story-less preview on a dev-only route) shows all variants
- [ ] Errors render below fields in Persian

---

### Phase C1c — Feedback primitives

**Goal:** Consistent empty/loading/error UI.

**Tasks**
- `Badge` (neutral, success, warning, danger)
- `Alert` (info, success, error)
- `Spinner`
- `EmptyState` (title, description, optional CTA slot)

**Files / focus**
- `components/ui/Badge.tsx`, `Alert.tsx`, `Spinner.tsx`, `EmptyState.tsx`

**Done when**
- [ ] Each primitive exported from `components/ui`
- [ ] `docs/UI_KIT.md` tables match what exists in code

---

### Phase C1d — Commerce kit pieces

**Goal:** Price and quantity without duplicating logic in pages.

**Tasks**
- `Price` — uses `formatRial`
- `QuantityInput` — min/max, Persian-friendly controls
- Optional `Fieldset` / `Form` wrapper if it reduces repetition

**Files / focus**
- `components/ui/Price.tsx`, `QuantityInput.tsx`

**Done when**
- [ ] Changing amount in `QuantityInput` is keyboard- and click-accessible
- [ ] `Price` always shows ریال via formatter

---

### Phase C1e — ProductCard composite

**Goal:** Catalog card built only from kit + product props.

**Tasks**
- `components/product/ProductCard.tsx` using Image/img, `Badge`, `Price`, `Button`
- Props: product fields needed for list; link to `/products/[slug]`
- No direct `localStorage` or fetch inside the card

**Files / focus**
- `components/product/ProductCard.tsx`

**Done when**
- [ ] Card renders one seed product with category badge and price
- [ ] CTA / whole card navigates to detail

---

### Phase C2 — Header navigation (real links)

**Goal:** Move around the shop.

**Tasks**
- Links: `/` (خانه), `/products` (فروشگاه), `/cart` (سبد), `/account` (حساب)
- Cart badge count placeholder (wire in Stage D)
- Responsive: simple mobile menu if needed

**Done when**
- [ ] All main links navigate without 404 (pages may be stubs)

---

### Phase C3 — Home page (brand-first hero)

**Goal:** First viewport = one composition.

**Tasks**
- Full-bleed farm/machinery visual
- Brand **Agriculture Shopping** as hero-level signal
- One Persian headline, one short supporting sentence, one CTA group (e.g. مشاهده فروشگاه)
- No stats strips, no cards in hero, no floating badges

**Files / focus**
- `app/(shop)/page.tsx` or `app/page.tsx`

**Done when**
- [ ] Hero passes “brand test” (brand still obvious without nav)
- [ ] CTA goes to `/products`

---

### Phase C4 — Catalog page (list + empty)

**Goal:** Browse all products.

**Tasks**
- Route `/products`
- Grid of ProductCards
- Empty state when no results
- Loading stub optional

**Done when**
- [ ] All seed products listed
- [ ] Click card → detail route ready (may 404 until C6)

---

### Phase C5 — Catalog filters & search

**Goal:** Find products quickly.

**Tasks**
- Search by Persian name/description
- Filter chips/select: دسته (all + 3 categories)
- Price min/max (ریال)
- Availability toggle (فقط موجود)
- Sync filters to URL query params when practical

**Done when**
- [ ] Filtering to «کود» shows only fertilizer
- [ ] Search narrows list
- [ ] Clearing filters restores full list

---

### Phase C6 — Product detail page

**Goal:** Single product view.

**Tasks**
- Route `/products/[slug]`
- Show name, description, price (ریال), unit, stock, category
- If `requiresShippingQuote`: Persian note «هزینه ارسال پس از هماهنگی»
- Quantity selector + «افزودن به سبد» button (handler can stub until D2)
- 404 UI for unknown slug

**Done when**
- [ ] One product per category opens correctly
- [ ] Machinery shows shipping coordination note

---

### Phase C7 — Home secondary section (optional single-purpose)

**Goal:** One extra section below hero only if useful.

**Tasks**
- Single section: e.g. «دسته‌بندی‌ها» with 3 text links (not a card grid festival)
- Or featured products row — pick one purpose only

**Done when**
- [ ] Section has one headline + one job
- [ ] Does not compete with hero

---

## Stage D — Cart & checkout

### Phase D1 — Cart state (provider + persistence)

**Goal:** Cart is real and durable.

**Tasks**
- Implement `CartProvider`: add, remove, setQuantity, clear, items, totals
- Persist cart in `localStorage`
- Resolve product details via product repository
- Header badge shows item count

**Done when**
- [ ] Add from detail updates badge
- [ ] Refresh keeps cart

---

### Phase D2 — Cart page

**Goal:** Review and edit cart.

**Tasks**
- Route `/cart`
- Line items: image, name, unit price, qty controls, line total
- Remove item
- Subtotal in ریال
- Per-line hint if machinery (هماهنگی ارسال)
- CTA «ادامه سفارش» → checkout
- Empty cart state

**Done when**
- [ ] Quantity changes update totals
- [ ] Empty cart message when cleared

---

### Phase D3 — Shipping cost rules (pure functions)

**Goal:** Correct mock shipping math.

**Tasks**
- Pure function `calcShipping(items, products)`:
  - Sum flat fee only for lines where `requiresShippingQuote === false`
  - If any quote-required items: attach Persian shipping note for coordination
  - Flat fee constant from `lib/constants`
- Unit-test mentally / small helper test: mixed cart

**Done when**
- [ ] Fertilizer-only cart → non-zero shipping
- [ ] Machinery-only cart → shipping 0 + note
- [ ] Mixed cart → flat fee for non-machinery only + note present

---

### Phase D4 — Auth gate for checkout

**Goal:** Checkout requires login.

**Tasks**
- `/checkout` checks session
- If logged out → redirect to `/login?next=/checkout`
- (Full login UI in Stage E; for now redirect target can be stub)

**Done when**
- [ ] Guest hitting checkout is redirected with return URL

---

### Phase D5 — Checkout address form

**Goal:** Collect delivery address in Persian.

**Tasks**
- Fields: نام، تلفن، استان، شهر، کد پستی، آدرس
- Client validation (required fields, phone format)
- Show order summary (items, subtotal, shipping, notes)

**Done when**
- [ ] Invalid form blocks submit
- [ ] Summary reflects D3 shipping rules

---

### Phase D6 — Payment method selection

**Goal:** Choose COD or mock gateway.

**Tasks**
- Radio: پرداخت در محل (COD) / پرداخت آنلاین (شبیه‌سازی)
- Continue to place order or gateway step

**Done when**
- [ ] Both methods selectable

---

### Phase D7 — Mock payment gateway screens

**Goal:** Fake bank UX.

**Tasks**
- Route e.g. `/checkout/mock-pay`
- Show amount + «پرداخت موفق» / «انصراف / ناموفق»
- Success → create order as `paid`
- Fail → return to checkout without creating order (or create `cancelled` — prefer no order)

**Done when**
- [ ] Success path creates order
- [ ] Fail path does not charge cart away silently without message

---

### Phase D8 — Place order & confirmation

**Goal:** Persist order and thank the user.

**Tasks**
- COD: create order `pending` (or `paid` if you treat COD as confirmed — prefer `pending`)
- Save to `localStorage` orders list keyed by user phone
- Clear cart on success
- Confirmation page `/checkout/success?orderId=…` with summary

**Done when**
- [ ] Order appears in storage
- [ ] Cart empty after success
- [ ] Confirmation shows order id

---

## Stage E — Auth & customer account

### Phase E1 — Session model & AuthProvider

**Goal:** Login state is global.

**Tasks**
- `login(phone)`, `logout()`, `user`, `isAdmin`
- Persist session in `localStorage`
- Map `ADMIN_PHONE` → role admin; others → customer

**Done when**
- [ ] Setting session survives refresh
- [ ] Logout clears session

---

### Phase E2 — Login phone step

**Goal:** Enter Iranian mobile.

**Tasks**
- Route `/login`
- Input + validate `09xxxxxxxxx`
- On submit → go to OTP step (query or local state)
- Honor `?next=` return path

**Done when**
- [ ] Invalid numbers show Persian error
- [ ] Valid number advances to OTP

---

### Phase E3 — OTP step (mock)

**Goal:** Complete mock verification.

**Tasks**
- Show demo hint: کد یکبار مصرف آزمایشی: `12345`
- Accept only that code in MVP
- On success: `login(phone)`, redirect to `next` or `/account`

**Done when**
- [ ] Wrong OTP fails with message
- [ ] Correct OTP logs in

---

### Phase E4 — Account home

**Goal:** Customer landing after login.

**Tasks**
- Route `/account`
- Show phone, role label, logout button
- Link to orders
- If guest → redirect login

**Done when**
- [ ] Logged-in user sees account
- [ ] Guest redirected

---

### Phase E5 — Order history list

**Goal:** See past orders.

**Tasks**
- Route `/account/orders`
- List orders for current phone: id, date, status badge, total
- Empty state

**Done when**
- [ ] Order from Stage D appears after refresh

---

### Phase E6 — Order detail

**Goal:** Full order view.

**Tasks**
- Route `/account/orders/[id]`
- Items, address, payment method, shipping, status
- 404 if not owned by current user

**Done when**
- [ ] Detail matches stored order
- [ ] Other phone cannot see it (filter by phone)

---

### Phase E7 — Wire checkout gate to real auth

**Goal:** End-to-end guest → login → checkout.

**Tasks**
- Ensure D4 redirect round-trips after E2–E3
- Header shows حساب / خروج appropriately

**Done when**
- [ ] Full path: add to cart → checkout → login → back to checkout works

---

## Stage F — Admin

### Phase F1 — Admin route guard

**Goal:** Only admin enters `/admin`.

**Tasks**
- Layout or middleware-style client guard for `/admin/*`
- Non-admin → `/` or `/account` with message
- Logged-out → `/login?next=/admin`

**Done when**
- [ ] Customer cannot open admin
- [ ] Admin phone can

---

### Phase F2 — Admin dashboard

**Goal:** At-a-glance counts.

**Tasks**
- Route `/admin`
- Cards/stats: تعداد محصولات، سفارش‌ها، در انتظار
- Keep simple (not a noisy dashboard)

**Done when**
- [ ] Counts match mock data

---

### Phase F3 — Admin product list

**Goal:** Manage catalog entry point.

**Tasks**
- `/admin/products` table/list: name, category, price, stock, actions
- Link create / edit
- Delete with confirm

**Done when**
- [ ] Delete removes from storefront after refresh

---

### Phase F4 — Admin product create / edit

**Goal:** Full product form.

**Tasks**
- Fields matching `Product` (image **URL** only)
- Toggle `requiresShippingQuote` (default on for machinery category)
- Save via product repository overrides
- Persian validation messages

**Done when**
- [ ] New product appears on `/products`
- [ ] Edit changes price on detail page

---

### Phase F5 — Admin orders list & status

**Goal:** Fulfillment mock.

**Tasks**
- `/admin/orders` list all orders
- Detail or inline control to set status:
  `pending` → `paid` → `shipped` → `delivered`, or `cancelled`
- Customer order detail reflects new status

**Done when**
- [ ] Status change visible under حساب کاربری

---

### Phase F6 — Admin nav visibility

**Goal:** Discoverability without leaking to customers.

**Tasks**
- Show «ادمین» in header only when `isAdmin`
- Highlight active admin section lightly

**Done when**
- [ ] Customer header has no admin link
- [ ] Admin sees the link

---

## Stage G — Polish & handoff

### Phase G1 — Empty, loading, error states

**Goal:** No dead blank screens.

**Tasks**
- Catalog empty, cart empty, orders empty
- Product 404, order 404
- Simple error boundary or error.tsx where useful

**Done when**
- [ ] Each major empty path has Persian copy + CTA

---

### Phase G2 — Mobile RTL pass

**Goal:** Usable on phones.

**Tasks**
- Check header/menu, product grid, forms, admin tables (horizontal scroll OK)
- Fix overflow / tap targets

**Done when**
- [ ] Home, catalog, cart, checkout, login usable at ~375px width

---

### Phase G3 — Demo reset

**Goal:** Easy clean slate for demos.

**Tasks**
- Button or README snippet to clear `ag-shop:*` keys
- Optional small `/admin` or account “بازنشانی داده آزمایشی” for admin only

**Done when**
- [ ] Reset restores seed catalog behavior and empty cart/orders

---

### Phase G4 — Final README & demo script

**Goal:** Another person can demo without asking you.

**Tasks**
- Document: install, run, what is mocked
- Credentials: OTP `12345`, admin `09121234567`
- Shipping rules summary
- Copy demo path below

**Done when**
- [ ] README alone is enough for a full walkthrough

---

### Phase G5 — End-to-end demo rehearsal

**Goal:** Prove MVP.

**Checklist**
- [ ] Browse all 3 categories
- [ ] Add کود + ماشین‌آلات to cart
- [ ] Login any `09…` + OTP `12345`
- [ ] Checkout shows flat shipping + هماهنگی ارسال
- [ ] Complete COD order
- [ ] See order in حساب
- [ ] Login admin → change status → confirm on customer view
- [ ] Create product in admin → appears in فروشگاه

---

## Out of scope (every phase)

- Real SMS OTP providers
- Real gateways (Zarinpal, IDPay, etc.)
- Database / Prisma / auth servers
- Multi-seller marketplace
- English UI locale
- Binary image uploads (URL only)

---

## Phase map (quick index)

| ID | Name |
|----|------|
| A1–A5 | Scaffold, RTL, layout chrome, providers, README stub |
| B1–B5 | Types, seeds, storage, product repo, formatters |
| C1a–C1e | **UI kit** — tokens, controls, feedback, Price/Qty, ProductCard |
| C2–C7 | Nav, home, catalog, filters, PDP, secondary section |
| D1–D8 | Cart, shipping math, checkout, mock pay, confirmation |
| E1–E7 | Session, phone OTP, account, orders, checkout wire-up |
| F1–F6 | Admin guard, dashboard, product CRUD, order status, nav |
| G1–G5 | Empty states, mobile, reset, README, E2E rehearsal |

**Total:** 5 + 5 + **11** + 8 + 7 + 6 + 5 = **47 micro-phases** across 7 stages.

## Related docs

- [RULES.md](RULES.md) — conventions
- [docs/UI_KIT.md](docs/UI_KIT.md) — primitives
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — structure
- [docs/DECISIONS.md](docs/DECISIONS.md) — locked choices
- [docs/DEMO.md](docs/DEMO.md) — walkthrough
- [AGENTS.md](AGENTS.md) — AI/agent notes
