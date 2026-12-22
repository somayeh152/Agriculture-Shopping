# Locked decisions

Do not reopen these without updating this file and [RULES.md](../RULES.md).

| Topic | Decision |
|-------|----------|
| Store model | Single store (not marketplace) |
| Project name | `agriculture-shopping` |
| Brand | Agriculture Shopping (English mark) |
| UI language | Persian only, RTL |
| Stack | Next.js App Router + React + TypeScript + Tailwind |
| Data | Mock seed + `localStorage` |
| Auth | Iran phone + mock OTP `12345` |
| Admin phone | `09121234567` |
| Currency | ریال |
| Categories | Machinery, fertilizer, farm products |
| Shipping | Flat fee for non-machinery; هماهنگی ارسال for machinery |
| Payments | COD + mock gateway |
| Images in admin | URL only |
| UI kit | Required — see [UI_KIT.md](UI_KIT.md) |

## Explicit non-goals (MVP)

- Real SMS / OTP providers
- Zarinpal, IDPay, or other real gateways
- Database / Prisma / NextAuth production setup
- Multi-seller
- English locale toggle
- File uploads
