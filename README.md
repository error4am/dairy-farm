# Dairy Farm Management System

Full-stack operations manager built for a working dairy farm — tracking animals, daily milk yield, breeding cycles, veterinary health records, staff & salary payments, and farm finances on a local-first SQLite backend.

[![TypeScript](https://img.shields.io/badge/client-React%20%2B%20TypeScript-3178c6.svg?style=flat)](client/package.json)
[![Node.js](https://img.shields.io/badge/server-Express%20%2B%20SQLite-339933.svg?style=flat)](server/package.json)
[![License: MIT](https://img.shields.io/badge/license-MIT-34d399.svg?style=flat)](LICENSE)

---

## Features

- **Herd & Animal Profiles:** Track individual animals, statuses, lineage/metadata, and full activity history.
- **Milk Yield Logging:** Record daily milking output with summary aggregations and trend views.
- **Breeding & Health:** Log breeding events, expected calving schedules, treatments, vaccinations, and veterinary expenses.
- **Employees & Payments:** Manage farm staff profiles and salary/advance disbursements linked directly to farm finances.
- **Finances & Dashboard:** Categorized income/expense ledger, linked transactions, and real-time operational stats.
- **Local-First Reliability:** Versioned SQLite migrations (`better-sqlite3`), input validation, automated backup/restore utilities, and 10 backend test suites using Node's native test runner.

---

## Tech Stack

- **Frontend (`client/`):** React 18, TypeScript, React Router 6, Vite 6
- **Backend (`server/`):** Node.js, Express 4, `better-sqlite3`
- **Database:** SQLite with ordered SQL migrations (`server/db/migrations/`) and backup/restore scripts

---

## Quick Start

```bash
git clone https://github.com/error4am/dairy-farm.git
cd dairy-farm
npm install

# Run migrations and seed sample data
npm run setup

# Start backend and frontend concurrently
npm run dev
```

### Useful Scripts

| Command | Description |
|---|---|
| `npm run dev` | Run Express server and Vite client concurrently |
| `npm run setup` | Initialize schema and seed database |
| `npm test` | Run server and client test suites |
| `npm run build` | Type-check and build the production frontend |
| `npm start` | Start the production server |
| `npm run db:reset` | Reset and re-seed the SQLite database |

---

## Project Structure

```text
dairy-farm/
├── client/                  # React + TypeScript + Vite frontend
│   └── src/features/        # animals, breeding, dashboard, employees, finances, health, milk, settings
└── server/                  # Express + better-sqlite3 API
    ├── db/migrations/       # Ordered SQL schema migrations (001–005)
    ├── routes/              # REST endpoints
    ├── services/            # Business logic & financial calculations
    ├── middleware/          # Validation & centralized error handling
    └── tests/               # 10 test suites (API consistency, backups, calculations, hardening)
```

---

## License

Released under the [MIT License](LICENSE).
