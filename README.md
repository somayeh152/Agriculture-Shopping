# Agriculture Shopping

Persian RTL storefront for **ماشین‌آلات کشاورزی**, **کود**, and **محصولات کشاورزی**.

**App:** [`agriculture-shopping/`](agriculture-shopping/)  
**Stack:** Next.js (App Router) · React · TypeScript · Tailwind CSS  
**Data:** Mock only (local seed + `localStorage`)  
**Currency:** ریال

## Quick start

```bash
cd agriculture-shopping
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Demo credentials (mock)

| Role | Phone | OTP |
|------|-------|-----|
| Customer | any valid `09xxxxxxxxx` | `12345` |
| Admin | `09121234567` | `12345` |

## Docs

| File | Purpose |
|------|---------|
| [PHASES.md](PHASES.md) | Implementation phases |
| [RULES.md](RULES.md) | Project conventions |
| [AGENTS.md](AGENTS.md) | AI agent notes |
| [docs/](docs/) | Architecture, UI kit, decisions, demo |

## Shipping (mock)

- کود / محصولات کشاورزی → flat shipping fee (ریال)
- ماشین‌آلات → هماهنگی ارسال (no online shipping price)
