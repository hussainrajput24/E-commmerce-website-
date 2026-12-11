# Common Ground Goods

A responsive e-commerce starter with a React/Vite storefront, Supabase Auth and Postgres, and a separate Express API for order placement.

## Project layout

- `frontend/` contains the Vite app, storefront routes, Supabase browser client, and frontend styles.
- `backend/` contains the independently running Express API, validation, tests, and Supabase SQL migrations.
- The root `package.json` coordinates both packages as npm workspaces.

## Setup

1. Install dependencies from the repository root with `npm install`.
2. Create local environment files:

   ```powershell
   Copy-Item frontend/.env.example frontend/.env
   Copy-Item backend/.env.example backend/.env
   ```

3. Set the URL and anon key for the same Supabase project in both files. The frontend uses `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`; the server uses `SUPABASE_URL` and `SUPABASE_ANON_KEY`. Never put a service-role key in the frontend.
4. Apply the SQL files in `backend/supabase/migrations/` in filename order using the Supabase SQL Editor. They create products, orders, order items, the `http_request_logs` table, RLS policies, sample catalog data, and the atomic `place_order` function; the second migration restricts request-log privileges.
5. Enable email authentication in Supabase. Add your local frontend URL (normally `http://localhost:5173`) to allowed redirect URLs for signup confirmation.

## Run locally

Start the Express API and frontend in separate terminals from the repository root:

```sh
npm run dev:backend
npm run dev:frontend
```

The API listens on port `4000`; Vite proxies `/api` requests to it. `GET /api/health` checks the server. Without frontend Supabase credentials the storefront uses demo products; authentication and order placement require Supabase setup.

## Checks

```sh
npm run lint
npm run build
npm test
```

Checkout records an order without taking payment. The API verifies the customer's Supabase access token; the database function reads current product prices and creates the order and item snapshots atomically. No service-role key is needed for this flow.

Authenticated `/api/` requests are recorded in `http_request_logs` with method, route, status, duration, and user ID. Request/response bodies, authorization headers, tokens, query strings, and shipping details are not stored. RLS allows users to insert only their own log rows; the table is not readable through the public client.