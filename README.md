# ShopSphere

ShopSphere is a full-stack e-commerce web application built with vanilla HTML, CSS, JavaScript, Node.js, Express, JWT authentication, role-based access control, and MySQL.

## Features

- User registration, login, logout, JWT auth, bcrypt password hashing
- USER and ADMIN role-based authorization
- Product browsing, details, search, filtering, categories, pagination
- Admin product, user, and order management
- Shopping cart with add, remove, update quantity, and total calculation
- Checkout with shipping information and order creation
- Responsive storefront and admin dashboard
- Parameterized MySQL queries and request validation

## Project Structure

```text
frontend/             Static storefront and admin UI
backend/src/          Express API source
database/             MySQL schema and seed data
api-docs/             REST API reference
```

## Setup

1. Install dependencies:

```bash
npm install
```

2. Create environment file:

```bash
cp .env.example .env
```

3. Update `.env` with your MySQL credentials and a strong `JWT_SECRET`.

4. Create and seed the database:

```bash
npm run db:init
npm run db:seed
```

5. Start the app:

```bash
npm run dev
```

6. Open:

```text
http://localhost:5000
```

## Demo Accounts

After running the seed file:

- Admin: `admin@shopsphere.com` / `Admin123!`
- User: `user@shopsphere.com` / `User123!`

## Notes

- The frontend is served by Express from `frontend/`.
- Admin routes require an `ADMIN` JWT.
- All SQL queries use prepared statements through `mysql2`.
