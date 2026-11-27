# Investment Portfolio and Risk Management System

A full-stack web application that helps investors track their portfolios, record
transactions, monitor market prices, and understand portfolio risk, all backed by a
normalized PostgreSQL database.

---

## Demo

https://github.com/user-attachments/assets/4cf3fdbc-3361-4284-9db9-18f984a702b7

---

## Features

- **Authentication and roles**: sign up and log in with JWT-based authentication and
  bcrypt password hashing, with role-based middleware (`user` / `admin`).
- **Investor management**: add, view, filter (by risk profile) and delete investors.
- **Portfolio management**: create portfolios linked to an investor and track their value.
- **Asset catalogue**: assets grouped by asset class (Equity, Debt, Gold, Real Estate,
  Crypto, Mutual Fund) with default risk levels.
- **Investments and transactions**: record holdings and a full BUY / SELL / DEPOSIT /
  WITHDRAW history, with CSV export.
- **Live market feed (simulated)**: a Socket.io WebSocket pushes market updates to the
  dashboard every 5 seconds. The values are randomly generated for demonstration; they are
  not real market data.
- **Risk assessment**: a volatility-weighted risk score per portfolio, categorized as
  Low, Medium or High.
- **Analytics queries**: multi-table SQL for portfolio valuation, profit/loss percentage
  and top-performing assets.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, Vite, Tailwind CSS, Axios |
| Backend | Node.js, Express.js, Socket.io |
| Database | PostgreSQL (accessed with `pg` connection pool) |
| Security | JWT, bcrypt, dotenv, CORS, parameterized queries |
| Tools | Postman, pgAdmin 4, VS Code |

---

## Architecture

The app follows a three-tier design:

```
React (frontend)  ->  Express REST API (MVC)  ->  PostgreSQL
                          |
                     Socket.io (market updates)
```

The backend separates **routes** (HTTP endpoints), **controllers** (business logic) and
**models** (SQL queries). Every query is parameterized (`$1, $2, ...`) to prevent SQL
injection.

---

## Database Design

The schema is normalized to **BCNF**, with primary keys, foreign keys, a `CHECK`
constraint on transaction types, and indexes on frequently joined columns.

Main tables: `risk_profile`, `users`, `investor`, `asset_class`, `asset`, `portfolio`,
`investment`, `transactions`, `market_data` and `risk_assessment`.

```
RISK_PROFILE <- INVESTOR <- PORTFOLIO
ASSET_CLASS  <- ASSET    <- INVESTMENT -> PORTFOLIO
ASSET        <- TRANSACTION -> PORTFOLIO
ASSET        <- MARKET_DATA
PORTFOLIO    <- RISK_ASSESSMENT
```

`INVESTMENT` is the junction table that resolves the many-to-many relationship between
portfolios and assets. `transactions.asset_id` is nullable because DEPOSIT and WITHDRAW
transactions do not involve an asset.

The full ER diagram, table definitions and normalization steps are in
[`Investment_Portfolio_Risk_Management_FINAL_REPORT.pdf`](./Investment_Portfolio_Risk_Management_FINAL_REPORT.pdf).

### Risk score

Each portfolio's score is a volatility-weighted average: every asset's volatility is
weighted by its share of the portfolio's current market value, then scaled. The score is
mapped to a category:

| Category | Score range |
|---|---|
| Low | up to 3.5 |
| Medium | above 3.5, up to 6.5 |
| High | above 6.5 |

---

## Project Structure

```
.
├── portfolio-backend/
│   ├── config/          # PostgreSQL connection pool (db.js)
│   ├── controllers/     # Request handling and business logic
│   ├── models/          # SQL queries, one file per entity
│   ├── routes/          # Express route definitions
│   ├── middleware/      # authMiddleware.js, roleMiddleware.js
│   ├── reports/         # reportController.js
│   └── index.js         # Server entry point (Express + Socket.io)
├── portfolio-frontend/  # React + Vite single-page app
├── Investment_Portfolio_Risk_Management_FINAL_REPORT.pdf
└── README.md
```

---

## Getting Started

### Prerequisites

- Node.js v18 or later
- PostgreSQL 15 or later
- npm

### 1. Clone the repository

```bash
git clone https://github.com/akankshakulkarni-hub/investment-portfolio-risk-management-system.git
cd investment-portfolio-risk-management-system
```

### 2. Set up the database

1. Create a new PostgreSQL database (for example `portfolio_db`).
2. Run the `CREATE TABLE` statements and indexes to build the schema.
3. Optionally insert some sample data (risk profiles, asset classes, assets) so the app
   has something to show.

Tables must be created in this order because of foreign keys:
`risk_profile` -> `users` -> `investor` -> `asset_class` -> `asset` -> `portfolio` ->
`investment`, `transactions`, `market_data` -> `risk_assessment`.

### 3. Configure the backend

Create a file named `.env` inside `portfolio-backend/`:

```env
DB_HOST=localhost
DB_USER=your_postgres_user
DB_PASSWORD=your_postgres_password
DB_NAME=portfolio_db
DB_PORT=5432
PORT=5000
FRONTEND_URL=http://localhost:5173
JWT_SECRET=choose_a_long_random_string
```

> Never commit your `.env` file. Make sure it is listed in `.gitignore`.

### 4. Run the backend

```bash
cd portfolio-backend
npm install
npm run dev
```

The API runs at `http://localhost:5000`. 

### 5. Run the frontend

In a second terminal:

```bash
cd portfolio-frontend
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

---

## API Overview

| Base path | Purpose |
|---|---|
| `/auth` | Sign up and log in |
| `/investors` | Investor CRUD and filtering by risk profile |
| `/portfolios` | Portfolio CRUD |
| `/assets` | Asset catalogue, including assets grouped by class |
| `/investments` | Investment positions |
| `/transactions` | Transaction history |
| `/market-data` | Prices and volatility |
| `/reports` | Reports |

Example (investors):

| Method | Endpoint | Description |
|---|---|---|
| GET | `/investors` | List all investors with their risk profile |
| GET | `/investors/:id` | Get one investor |
| POST | `/investors` | Create an investor |
| PUT | `/investors/:id` | Update an investor |
| DELETE | `/investors/:id` | Delete an investor |

Status codes used: `200`, `201`, `400` (bad input), `404` (not found), `409` (duplicate
email) and `500` (server error). Endpoints were tested with Postman.

---

## Limitations

- Market prices in the live feed are **simulated**; there is no connection to a real
  market data provider.
- There is no payment processing.
- This is a learning project and has not been hardened for production use.

---

## Future Enhancements

- Connect to a real market data API (for example Alpha Vantage or Yahoo Finance)
- Rate limiting and JWT refresh tokens
- PDF portfolio reports with charts
- Multi-currency support
- Deployment to a cloud host
