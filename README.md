# POS Billing — MySQL schema

This repository is the **source of truth for the MySQL schema** used by the
POS Billing backend.

The corresponding application code lives in two sibling repos:

- [`snehajay-2026/pos-billing-server-backend`](https://github.com/snehajay-2026/pos-billing-server-backend) — the Node/Express server. Reads/writes via the `mysql2` driver. The query modules (`server/db/queries/*`) define the runtime contract.
- [`snehajay-2026/pos-billing-ui-frontend`](https://github.com/snehajay-2026/pos-billing-ui-frontend) — the React frontend. Talks to the backend over HTTPS; doesn't touch MySQL directly.

## What's here

```
schema/
├── 001_initial_ddl.sql       # Pure CREATE TABLE statements (16 tables)
└── 002_bootstrap_local.sql  # Localhost-only: CREATE DATABASE + CREATE USER + GRANT
```

The schema is split because **managed MySQL providers** (Railway, PlanetScale,
Aiven, Render, DigitalOcean) create the database and user for you. So:

- **Localhost / self-managed MySQL**: apply both files, in order.
- **Managed MySQL**: apply only `001_initial_ddl.sql`.

## Apply the schema

### Localhost

```bash
# As MySQL root:
mysql -u root -p < schema/002_bootstrap_local.sql
mysql -u root -p < schema/001_initial_ddl.sql
```

Edit `002_bootstrap_local.sql` first to set a real password in place of
`'CHANGE_ME_app_password'`. The same password goes in your server's
`.env` file as `DB_PASSWORD`.

### Railway (managed MySQL)

1. In the Railway dashboard, add the **MySQL** plugin to your project.
2. Get the connection URL Railway shows as `MYSQL_URL`.
3. From your local terminal:
   ```bash
   mysql "$(railway variables get MYSQL_URL)" < schema/001_initial_ddl.sql
   ```
4. In your server's environment, set `DB_HOST` / `DB_PORT` / `DB_USER` /
   `DB_PASSWORD` / `DB_NAME` to the values parsed from `MYSQL_URL`.

### PlanetScale / Aiven / Render

Same as Railway — apply `001_initial_ddl.sql` against the connection URL
the provider gives you. PlanetScale notably doesn't allow `CREATE USER`
(it manages users itself) and skips foreign keys, but our schema uses
neither, so it's a drop-in.

## Tables

| # | Table | Notes |
| --- | --- | --- |
| 1 | `users` | bcrypt-hashed passwords, role enum |
| 2 | `products` | DECIMAL stock (kg items), scope columns for multi-tenant filtering |
| 3 | `services` | hourly-rate catalog |
| 4 | `expenses` | free-form |
| 5 | `orders` | laundry / service orders, JSON items column |
| 6 | `invoices` | receipts, JSON discount breakdown |
| 7 | `store_settings` | scope-keyed config (`global`, `store-settings:<type>:<id>`) |
| 8 | `hotel_state` | singleton row, JSON columns for the six hotel sub-resources |
| 9 | `sessions` | row-per-session, expires_at filter at read time |
| 10 | `customers` | CRM |
| 11 | `customer_credits` | store-scoped credit balances |
| 12 | `notifications` | per-user feed |
| 13 | `shifts` | open / close shift cycles (no API routes yet) |
| 14 | `shift_cash_movements` | cash in/out during a shift (no API routes yet) |
| 15 | `payment_intents` | UPI / card intents (no API routes yet) |
| 16 | `audit_log` | append-only activity feed (no API routes yet) |

The last four tables (shifts, shift_cash_movements, payment_intents,
audit_log) are **schema-only**: no API routes exist for them yet. The
schema is in place so the deploy target is complete; the API surface
is follow-up work tracked in the server repo.

## Schema versioning

When the schema needs to change:

1. Add a new numbered file (`002_add_payment_intents.sql`, etc.) —
   never edit `001_initial_ddl.sql` after it's been applied anywhere.
2. Push to this repo.
3. Apply the new file against every environment:
   ```bash
   mysql "$MYSQL_URL" < schema/002_add_payment_intents.sql
   ```
4. Mirror the column changes in the corresponding
   `server/db/queries/<table>.js` module in the server repo.
5. Update the table list in this README.

This matches the convention used by every migration tool (Flyway,
Liquibase, knex, prisma). Starting the convention now costs nothing
and saves a rename later.

## Idempotency

Every `CREATE TABLE` uses `IF NOT EXISTS`. Re-running any of these
scripts is safe. New migration files should follow the same pattern.

## Data migration

If you're seeding MySQL from a previous JSON-files backend, the loader
script lives in the **server repo**:

```
server/scripts/load-json-to-mysql.js
```

It reads `server/data/archive-<date>/*.json` and bulk-inserts into the
matching tables. Run it after applying the schema:

```bash
node server/scripts/load-json-to-mysql.js
```

## Schema ↔ code contract

The schema here is the **source of truth** for column names and types.
When you change a column:

1. Update the schema file here
2. Apply the change to dev + staging + production MySQL
3. Update the corresponding `server/db/queries/<table>.js` in the
   server repo

Out-of-sync schema/code causes silent runtime errors (queries against
columns that don't exist, or columns that exist but the code doesn't
read). Keep them in lockstep.

## License

Internal project — no public license.