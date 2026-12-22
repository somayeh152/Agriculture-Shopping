# Agriculture Shopping — Project Rules

Short rules for anyone (human or AI) working on this project. Prefer this file over inventing new conventions.

## Stack (required)

- **Next.js** App Router
- **React** + **TypeScript** (strict; no `any` unless unavoidable and commented)
- **Tailwind CSS** for styling (no CSS-in-JS libraries)
- **Mock-only** data/auth/payments in MVP (no real DB, SMS, or payment APIs)

## Language & layout

- UI copy: **Persian only**
- Document: `lang="fa"` and `dir="rtl"`
- Font: **Vazirmatn**
- Brand mark: **Agriculture Shopping** (English); surrounding copy in Persian
- Currency: **ریال** — use shared formatters, never hardcode display strings ad hoc

## Product domain

- Categories only: ماشین‌آلات کشاورزی، کود، محصولات کشاورزی
- Machinery products: `requiresShippingQuote: true` → show هماهنگی ارسال, no flat shipping fee on those lines
- Other products: flat mock shipping fee in ریال

## Auth & demo

- Login: Iranian mobile `09xxxxxxxxx` + mock OTP **`12345`**
- Admin phone: **`09121234567`**
- Persist session / cart / orders in `localStorage` under `ag-shop:` prefix

## Code structure

- Routes under `app/` with groups `(shop)`, `(auth)`, `(account)`, `(admin)`
- Domain types in `types/`
- Mock layer in `lib/mock/` — UI must not invent parallel data stores
- Shared UI only from `components/ui/` (see [docs/UI_KIT.md](docs/UI_KIT.md))
- Feature components in `components/` by area (`layout`, `product`, `cart`, `admin`, …)

## TypeScript

- Prefer explicit types for public functions and component props
- Use union types for statuses/categories (no magic strings scattered in JSX)
- Client components: add `"use client"` only when needed (hooks, events, browser APIs)

## Tailwind

- Use design tokens / CSS variables from `globals.css` (colors, spacing rhythm)
- Avoid one-off arbitrary colors that ignore the palette
- Mobile-first; verify RTL (padding/margin logical props when helpful: `ps`/`pe`, `ms`/`me`)
- Do **not** default to purple gradients, cream+serif terracotta, or heavy glow/pill chrome

## UI / UX

- Follow [docs/UI_KIT.md](docs/UI_KIT.md) — do not add random new primitives without documenting them
- Home hero: one composition — brand, one headline, one short line, one CTA, full-bleed visual
- No cards in the hero; cards only when they help interaction (e.g. product grid)
- One job per section
- All user-facing strings in Persian

## Admin

- Gate `/admin/*` to `role === 'admin'`
- Product images: **URL only** (no file upload in MVP)

## Git & scope

- Do not add real secrets or gateway keys
- Do not expand into real SMS/DB/multi-vendor unless the plan is updated
- Keep PRs/phases small: finish the current phase’s “Done when” checks in [PHASES.md](PHASES.md)

## Docs map

| File | Purpose |
|------|---------|
| [README.md](README.md) | Run the app, demo credentials |
| [PHASES.md](PHASES.md) | Implementation phases |
| [RULES.md](RULES.md) | This file |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Structure & data flow |
| [docs/UI_KIT.md](docs/UI_KIT.md) | UI primitives & usage |
| [docs/DECISIONS.md](docs/DECISIONS.md) | Locked product decisions |
| [docs/DEMO.md](docs/DEMO.md) | Demo script |
