# Petal Place – Flower Marketplace

A full-stack flower marketplace with a customer storefront, a custom bouquet builder and an admin dashboard. Customers browse and order flowers, vendors manage their products, and admins run the whole platform.

## Features

**Storefront**
- Product catalog with categories, occasions and gift boxes
- Advanced search and filters
- Interactive bouquet builder with saved designs
- Cart, wishlist and Stripe checkout
- Order tracking and product reviews
- Location detection for delivery (with user consent)
- Multiple languages and currencies

**Accounts**
- Sign up, login and password reset
- Role-based access: customer, vendor and admin
- User profile management

**Admin dashboard**
- Product, category, vendor and partner management
- Order management and status updates
- Inventory, discounts, announcements and invoices
- Bulk product import from CSV
- Sales analytics

## Tech Stack

| Layer | Tools |
|-------|-------|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui |
| Backend API | Node.js, Express, TypeScript |
| Database | PostgreSQL, Supabase (auth, storage, edge functions) |
| Payments | Stripe (with webhooks) |
| Security | JWT, bcrypt, Helmet, rate limiting, input validation |
| Email | Nodemailer (SMTP) |

## Project Structure

```
├── src/                    # React frontend
│   ├── pages/              # Marketplace, checkout, admin pages
│   ├── components/         # UI, bouquet builder, delivery, cart
│   ├── contexts/           # Auth, cart and wishlist state
│   ├── services/           # API clients
│   └── integrations/       # Supabase client
├── backend/
│   └── src/
│       ├── routes/         # REST API routes
│       ├── models/         # User, Product, Order
│       ├── middleware/     # Auth and validation
│       └── database/       # Connection and schema.sql
├── supabase/
│   ├── functions/          # Edge functions (orders, products, analytics)
│   └── migrations/         # Database migrations
├── ARCHITECTURE.md
└── IMPROVEMENTS.md
```

## API Overview

All routes are prefixed with `/api`.

| Route | Description |
|-------|-------------|
| `/auth` | Register, login, password reset |
| `/products` | Product CRUD |
| `/orders` | Order creation and management |
| `/order-tracking` | Order status tracking |
| `/payments` | Stripe checkout and webhooks |
| `/partners` | Partner management |
| `/inventory` | Stock management |
| `/reviews` | Product reviews |
| `/search` | Product search |
| `/locations` | Delivery locations |
| `/upload` | Image uploads |
| `/import` | CSV product import |

## Getting Started

### Requirements
- Node.js 18+
- PostgreSQL 12+
- A Stripe account (test keys are enough)

### 1. Clone and install

```bash
git clone https://github.com/RmidaAlaa/petal-place-admin.git
cd petal-place-admin
npm install
cd backend && npm install && cd ..
```

### 2. Set up the database

```bash
createdb petal_place
psql petal_place < backend/src/database/schema.sql
```

The schema also creates default admin and test accounts (see the end of `schema.sql`).

### 3. Configure environment variables

```bash
cp env.example .env
cp backend/env.example backend/.env
```

Main variables in `backend/.env`:

| Variable | Description |
|----------|-------------|
| `DATABASE_URL` | PostgreSQL connection string |
| `JWT_SECRET` | Secret used to sign tokens |
| `PORT` | API port (default `3001`) |
| `STRIPE_SECRET_KEY` / `STRIPE_WEBHOOK_SECRET` | Stripe keys |
| `SMTP_HOST` / `SMTP_USER` / `SMTP_PASS` | Email settings |
| `FRONTEND_URL` | URL of the frontend |

In the root `.env`, set `VITE_API_URL` to the backend URL (default `http://localhost:3001/api`).

### 4. Run

```bash
# Backend (http://localhost:3001)
cd backend
npm run dev

# Frontend (http://localhost:8080), in a second terminal
npm run dev
```

## Scripts

| Location | Command | Description |
|----------|---------|-------------|
| root | `npm run dev` | Start the frontend |
| root | `npm run build` | Build the frontend |
| root | `npm run lint` | Run ESLint |
| backend | `npm run dev` | Start the API with hot reload |
| backend | `npm run build` / `npm start` | Build and run the API |
| backend | `npm test` | Run the backend tests |

More details on the design are in [ARCHITECTURE.md](ARCHITECTURE.md).

## Author

**Ala Rmida** – [GitHub](https://github.com/RmidaAlaa)
