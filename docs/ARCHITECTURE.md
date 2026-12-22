# Architecture

## Overview

Single-store commerce UI on **Next.js App Router**. No backend server for MVP: a **mock layer** + **localStorage** act as the data store.

```text
Browser
  └── App Router pages
        ├── UI (components/ui + feature components)
        ├── AuthProvider / CartProvider
        └── lib/mock/*  →  seed JSON + localStorage
```

## Target folder layout

```text
agriculture-shopping/
├── app/
│   ├── layout.tsx              # rtl, font, Providers
│   ├── globals.css             # tokens
│   ├── (shop)/
│   │   ├── page.tsx            # home
│   │   ├── products/page.tsx
│   │   ├── products/[slug]/page.tsx
│   │   ├── cart/page.tsx
│   │   └── checkout/...
│   ├── (auth)/login/...
│   ├── (account)/account/...
│   └── (admin)/admin/...
├── components/
│   ├── ui/                     # UI kit only
│   ├── layout/
│   ├── product/
│   ├── cart/
│   └── admin/
├── lib/
│   ├── constants.ts
│   ├── format.ts
│   ├── validation.ts
│   └── mock/
│       ├── storage.ts
│       ├── categories.ts
│       ├── products.ts
│       ├── productRepository.ts
│       ├── orderRepository.ts
│       └── auth.ts
├── types/
└── public/
```

## Data flow

| Concern | Source of truth |
|---------|-----------------|
| Catalog seed | `lib/mock/products.ts` |
| Admin edits | `localStorage` overrides merged in `productRepository` |
| Cart | `CartProvider` → `localStorage` |
| Session | `AuthProvider` → `localStorage` |
| Orders | `orderRepository` → `localStorage` |

## Shipping logic

Pure helper (e.g. `calcShipping`):

1. For each cart line, resolve product.
2. If `requiresShippingQuote` → contribute `0` fee; set coordination note.
3. Else → add `FLAT_SHIPPING_RIAL` once (or per rules defined in constants — document the chosen rule in code comments).
4. Return `{ shippingRial, noteFa }`.

## Auth

1. Validate phone with `isValidIranMobile`.
2. OTP must equal `DEMO_OTP` (`12345`).
3. If phone === `ADMIN_PHONE` → `role: 'admin'`, else `customer`.
4. Guard admin routes in admin layout (client check is enough for mock MVP).

## Boundaries

- Pages compose; repositories own persistence.
- UI kit has no knowledge of products/orders.
- Feature components may use kit + hooks; they should not write raw `localStorage` keys.
