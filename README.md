# Petal Place

A flower marketplace with a customer shop and an admin dashboard.

## Features
- Login and roles (customer, vendor, admin)
- Product, category, vendor and partner management
- Cart and checkout with Stripe
- Order tracking and admin dashboard
- Image upload and location detection

## Tech
- **Frontend:** React, TypeScript, Vite, Tailwind CSS, shadcn/ui
- **Backend:** Node.js, Express, PostgreSQL, JWT, Stripe

## Run
```bash
# frontend
npm install
cp env.example .env
npm run dev

# backend
cd backend
npm install
cp env.example .env
psql petal_place < src/database/schema.sql
npm run dev
```

More details are in `ARCHITECTURE.md`.
