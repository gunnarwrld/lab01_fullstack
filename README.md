# Global Net Worth Tracker

A DA219B fullstack lab app that stores savings, investment and cash accounts in MongoDB and shows a USD net-worth total in a React dashboard. It is finished coursework, not a bank connection and not a multi-user product. The previous README notes it shares no code with the later [FinanceTracker](https://github.com/gunnarwrld/personal-finance-web-app) app.

## Highlights

- **Account CRUD.** `GET`/`POST /api/accounts`, `PUT`/`DELETE /api/accounts/:id`. Types allowed by the schema: `savings`, `investment`, `cash`.
- **USD totals with hardcoded rates.** `GET /api/stats/networth` converts with `USD: 1`, `SEK: 0.0978`, `EUR: 1.082`. Any other currency is treated as rate `1`.
- **Dashboard refresh every 30 seconds.** `NetWorthSummary` and `AccountList` poll and clear the interval on unmount. The list can search by country or type and sort by column.
- **Snapshot history per account.** Each row can load `GET /api/snapshots?accountId=`. `backend/seed.js` writes six monthly snapshots per seeded account.
- **No auth.** Create assigns the first user in the database. Seed must run before the first create, or the API returns 500.

## Architecture

```text
React (Vite)
    |  fetch http://localhost:8000/api
Express (backend/server.js)
    |  routes -> controllers -> Mongoose models
MongoDB
```

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/api/accounts` | List accounts. Optional `?country=` and `?type=` |
| `POST` | `/api/accounts` | Create. Body: `name`, `type`, `country`, `currency`, `balance`, `institution` |
| `PUT` | `/api/accounts/:id` | Update |
| `DELETE` | `/api/accounts/:id` | Delete |
| `GET` | `/api/stats/networth` | `{ totalUSD, byCountry, byType }` |
| `GET` | `/api/snapshots?accountId=` | Snapshots for one account, newest first |
| `POST` | `/api/snapshots` | Create a snapshot |

The frontend never calls `POST /api/snapshots`. History rows appear after seeding.

## Quick start

You need Node.js, npm, and MongoDB (local or Atlas). The root `package.json` only installs `concurrently`.

```bash
npm install
npm install --prefix backend
npm install --prefix frontend
```

Create `backend/.env` (gitignored). The frontend always calls port 8000, so set `PORT=8000`. If `PORT` is missing, `server.js` listens on 5000.

```
PORT=8000
MONGODB_URI=mongodb://127.0.0.1:27017/financetracker
```

Seed from the repo root. The seed script deletes existing users, accounts and snapshots first. If `MONGODB_URI` is missing or still contains `<`, it uses `mongodb://127.0.0.1:27017/financetracker`.

```bash
node backend/seed.js
npm run dev
```

Vite prints the frontend URL. The API is `http://localhost:8000/api` when `PORT=8000`.

## Tests and CI

There are no automated tests and no CI workflow. `npm test` in `backend/` is the npm placeholder and exits with an error.

## Limits

- Finished DA219B coursework, not maintained.
- Demo rates only. No live FX feed.
- One shared user. No login, no per-user isolation.
- `api.js` is hardcoded to `http://localhost:8000/api`.
- Checking accounts are not a schema type. The old README listed checking; the model does not.
- Unknown currencies convert at rate 1, which inflates the USD total.

## License

No licence file yet.
