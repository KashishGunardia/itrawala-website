# Itrawala

Perfume & attar storefront — React + Vite + Tailwind, Supabase for auth/data, PayU for payments, deployed on Vercel.

## Local dev

```bash
npm install
npm run dev
```

## Environment variables

Copy `.env.example` → `.env` for local dev. In production, set the same keys under
**Vercel → Project → Settings → Environment Variables**. Everything activates the
moment a real value is present — nothing needs a code change.

| Variable | Where to get it | Required for |
|---|---|---|
| `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` | Supabase → Settings → API | Auth, orders history |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase → Settings → API (`service_role`, **secret**) | Auto-creating accounts + writing orders |
| `PAYU_MERCHANT_KEY`, `PAYU_SALT` | PayU Dashboard → Settings | Checkout payments |
| `PAYU_MODE` | `test` or `production` | Sandbox vs live PayU |
| `SITE_URL` | Your live domain, e.g. `https://itrawala.in` | PayU redirect URLs (optional — auto-detected otherwise) |

Run `supabase-tables.sql` once in your Supabase SQL editor — it creates the
`leads`, `subscribers`, and `orders` tables with the right row-level-security policies.

## Going live with PayU

1. Get your **Merchant Key** and **Salt** from the PayU dashboard (test credentials first).
2. Add `PAYU_MERCHANT_KEY` / `PAYU_SALT` to Vercel env vars, `PAYU_MODE=test`.
3. Redeploy, place a test order using [PayU's test cards/UPI](https://docs.payu.in/docs/test-cards), confirm it lands in the `orders` table as `paid` and you land on `/order/success`.
4. Swap in your **live** Merchant Key/Salt and set `PAYU_MODE=production`. Redeploy.

Checkout is **prepaid-only** — there is no Cash on Delivery option anywhere in the flow.

## How checkout works

1. Customer fills contact + shipping details (no login required) and clicks Pay.
2. `POST /api/checkout/initiate` — validates the order, silently creates (or finds) a
   Supabase auth account for that email via a magic-link generation call, saves an
   `orders` row as `pending`, computes the PayU hash server-side, and returns the
   PayU hosted-page fields.
3. The browser auto-submits a hidden form to PayU.
4. PayU redirects back to `POST /api/payu/callback`, which verifies PayU's response
   hash, flips the order to `paid`/`failed`, and redirects the customer to
   `/order/success` or `/order/failed`.
5. Because an account now exists, the customer can return anytime and sign in with a
   passwordless "magic link" (`/auth`) to see their orders at `/orders` — no password
   was ever required.

## Logo & homepage banners

Brand assets live in `src/assets/brand/` (`logo.png`, `banner-1.jpg` .. `banner-3.jpg`).
The homepage hero (`src/components/home/HeroCarousel.tsx`) auto-rotates the three
banners every 5s (pauses on hover, respects reduced-motion) — swap the images/copy
in the `slides` array there when creatives change.

## Deploy

This project is already linked to a Vercel project (`.vercel/project.json`). Push to
your git remote with Vercel's Git integration enabled, or run `vercel --prod` from
this folder.
