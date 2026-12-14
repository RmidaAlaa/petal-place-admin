# Petal Place – Flower Marketplace

> A full-stack flower shop: a React storefront with a drag-and-drop bouquet builder, cart and checkout, an admin dashboard, and a backend split between Supabase (auth, Postgres, edge functions) and a Node/Express REST API.

The front end was scaffolded and largely iterated with [Lovable](https://lovable.dev) (commits from `gpt-engineer-app[bot]`); the Express API, schema and integration work were added on top. Earlier documents call the project "Roses Garden".

## Features

**Storefront**
- Marketplace, categories, occasions and gift boxes pages; product detail pages
- Search with filters, recently viewed items, favorites and wishlist
- Bouquet builder on a canvas, with saved designs
- Cart and checkout; orders are created by the `process-order` edge function
- Order tracking and product reviews
- English and Arabic UI; prices in USD, EUR, SAR or TND
- Optional geolocation for delivery (asks for consent)

**Accounts**
- Sign-up, login, OAuth sign-in, password reset (Supabase Auth)
- Customer, vendor and admin roles

**Admin**
- Dashboard with analytics from the `admin-analytics` edge function
- Order management and status updates (`update-order-status` edge function)
- Product management (`manage-products`), CSV product import, inventory
- Discounts, announcements, invoices and partner pages

## Architecture

```mermaid
flowchart LR
    subgraph FE["React SPA (Vite + TypeScript)"]
        PAGES["Pages<br/>Marketplace · Bouquet builder · Checkout · Admin"]
        CTX["Contexts<br/>Auth · Cart · Wishlist · Currency · Language"]
        SB["Supabase client<br/>src/integrations/supabase"]
        API["apiService<br/>src/services/api.ts"]
        PAGES --> CTX
        PAGES --> SB
        PAGES --> API
        CTX --> SB
        CTX --> API
    end

    subgraph SUPA["Supabase"]
        AUTH["Auth"]
        PG[("Postgres<br/>supabase/migrations")]
        EF["Edge functions<br/>process-order · update-order-status<br/>manage-products · admin-analytics"]
        EF --> PG
    end

    subgraph EXP["Express API (backend/)"]
        ROUTES["/api/auth · products · orders · order-tracking<br/>search · reviews · inventory · locations<br/>partners · upload · import · payments"]
        MW["Helmet · CORS · rate limit<br/>JWT auth · validation"]
        PGX[("PostgreSQL<br/>backend/src/database/schema.sql")]
        MW --> ROUTES --> PGX
    end

    SB -- "auth, queries,<br/>functions.invoke" --> AUTH & PG & EF
    API -- "REST + JWT<br/>VITE_API_URL" --> MW
    ROUTES -- "checkout session, webhook" --> STRIPE["Stripe"]
    ROUTES -- "SMTP" --> MAIL["Email"]
```

Which side serves what, from the code:

| Feature | Served by |
|---|---|
| Sign-up, login, OAuth, password reset | Supabase Auth (`authService.ts`) |
| Product and review data | Supabase (`productService.ts`, `reviewService.ts`) |
| Checkout → order creation | Supabase edge function `process-order` |
| Admin analytics, order status, product management | Supabase edge functions |
| Search, cart sync, order tracking, profile, geolocation | Express API (`apiService`) |
| Stripe checkout session and webhook | Express API `/api/payments` (not yet called by the checkout page) |

### Checkout sequence

```mermaid
sequenceDiagram
    actor C as Customer
    participant UI as CheckoutPage
    participant A as Supabase Auth
    participant F as process-order (edge function)
    participant DB as Supabase Postgres
    C->>UI: delivery details, payment method
    UI->>A: getSession()
    A-->>UI: session / access token
    UI->>F: functions.invoke("process-order", items, address, payment_method)
    F->>DB: insert order and order items
    F-->>UI: order id
    UI-->>C: success page
```

## Tech stack

| Layer | Tools |
|-------|-------|
| Front end | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, React Router, TanStack Query |
| BaaS | Supabase: Auth, Postgres, Deno edge functions, migrations |
| API | Node.js, Express, TypeScript, PostgreSQL (`pg`) |
| Security | JWT, bcrypt, Helmet, express-rate-limit, request validation |
| Payments | Stripe (Express API) |
| Email | Nodemailer (SMTP) |

## Build and run

Requirements: Node.js 18+, a Supabase project (or the Supabase CLI), and PostgreSQL 12+ for the Express API.

```bash
git clone https://github.com/RmidaAlaa/petal-place-admin.git
cd petal-place-admin
npm install
cd backend && npm install && cd ..
```

**Supabase** – apply `supabase/migrations/` to your project and deploy the functions in `supabase/functions/`. Put the project URL and publishable key in the root `.env` (`VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY`, `VITE_SUPABASE_PROJECT_ID`).

**Express API** – create the database and fill `backend/.env` from `backend/env.example`:

```bash
createdb petal_place
psql petal_place < backend/src/database/schema.sql
```

| Variable | Description |
|----------|-------------|
| `DATABASE_URL` | PostgreSQL connection string |
| `JWT_SECRET` | Token signing secret |
| `PORT` | API port (default `3001`) |
| `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET` | Stripe keys |
| `SMTP_HOST`, `SMTP_USER`, `SMTP_PASS` | Email settings |
| `FRONTEND_URL` | Front-end URL for CORS and redirects |

`schema.sql` ends with default admin and test accounts: change their passwords before any real use. Set `VITE_API_URL` in the root `.env` if the API is not on `http://localhost:3001/api`.

**Run**

```bash
cd backend && npm run dev     # API on http://localhost:3001
npm run dev                   # front end on http://localhost:8080 (second terminal)
```

| Location | Command | Description |
|----------|---------|-------------|
| root | `npm run dev` / `npm run build` / `npm run lint` | Front end |
| backend | `npm run dev` | API with hot reload |
| backend | `npm run build`, `npm start` | Compile and run the API |

The backend has a Jest `test` script but no test files yet.

## Project structure

```
├── src/                     # React front end
│   ├── pages/               # Marketplace, checkout, admin and manager pages
│   ├── components/          # Bouquet builder, cart, search, delivery, ui/
│   ├── contexts/            # Auth, cart, wishlist, favorites, currency, language
│   ├── services/            # api.ts (Express) and Supabase-backed services
│   └── integrations/supabase/
├── supabase/
│   ├── functions/           # process-order, update-order-status, manage-products, admin-analytics
│   └── migrations/
├── backend/src/
│   ├── routes/              # 12 REST route modules
│   ├── models/              # User, Product, Order
│   ├── middleware/          # JWT auth, validation
│   └── database/            # Connection and schema.sql
├── ARCHITECTURE.md          # Design notes and improvement plan
└── IMPROVEMENTS.md
```

## Author

**Ala Rmida** – [GitHub](https://github.com/RmidaAlaa)
