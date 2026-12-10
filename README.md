# TradeAI

AI-powered trade journal and backtesting platform for Forex and Crypto traders.

Log your trades and get them scored by five AI reviewer personalities. Practice strategies bar-by-bar on historical price data without risking capital.

## Features

- **Trade Journal** — Log trades with entry, exit, stop loss, take profit, and screenshots. Each trade is reviewed by five AI personalities.
- **AI Reviewers** — Every trade is scored 1–10 on entry quality, risk management, psychology, execution, and strategy adherence:
  1. **Prop Firm Evaluator** — Would this pass a funded challenge?
  2. **Trading Psychologist** — Emotional vs disciplined execution.
  3. **Institutional Trader** — Order flow, market structure, smart money.
  4. **Quantitative Analyst** — R:R, expectancy, statistical edge.
  5. **Risk Manager** — Position sizing, stop loss, tail risk.
- **Backtest & Replay** — Replay historical OHLCV candles, place trades with hotkeys, and get AI coaching, suggestions, and a session review.
- **Strategy Docs** — Upload a strategy document (PDF or text). AI extracts the rules for you.
- **Dashboard & Insights** — Win rate, PnL, equity curve, and AI insights across your journal.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js (App Router, Server Components, Server Actions), React 19 |
| Styling | Tailwind CSS 4, shadcn/ui |
| Charts | Recharts, TradingView Lightweight Charts |
| Auth, DB, Storage | Supabase (Auth, PostgreSQL with RLS, Storage) |
| AI | NVIDIA NIM API (OpenAI-compatible) |
| Market Data | Twelve Data (Forex + Crypto OHLCV) |
| Backend API | C++ (Crow) — migration in progress |
| Validation | Zod |
| Tests | Vitest |
| Deployment | Vercel (frontend), Fly.io (backend) |

## Project Structure

```
app/            Next.js routes (journal, backtest, dashboard, auth, api)
components/     UI components
lib/
  actions/      Server Actions
  api/          Helpers for calling the C++ backend
  data/         Twelve Data client (rate limiting, pagination)
  nim/          NVIDIA NIM client
  prompts/      AI prompt templates
  replay/       Replay engine logic
  supabase/     Supabase browser and server clients
  types/        Shared TypeScript types
backend/        C++ API server (CMake, vcpkg, Docker)
supabase/       SQL schema and migrations
strategies/     Sample strategy documents
docs/           Project docs and guides
```

## Getting Started

### Prerequisites

- Node.js 20+
- A [Supabase](https://supabase.com) project
- An [NVIDIA NIM](https://build.nvidia.com) API key
- A [Twelve Data](https://twelvedata.com) API key
- For the C++ backend: CMake, a C++ compiler, and vcpkg

### 1. Install

```bash
git clone <your-repo-url>
cd Trade-AI
npm install
```

### 2. Set up the database

Run `supabase/setup.sql` in the Supabase SQL editor. Or apply the files in `supabase/migrations/` in order.

### 3. Add environment variables

Create `.env.local` in the project root:

```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
NVIDIA_NIM_API_KEY=
TWELVE_DATA_API_KEY=
CPP_API_URL=http://localhost:8080
```

Create `backend/.env` for the C++ backend.

### 4. Run

```bash
make dev        # frontend (:3000) and backend (:8080) together
```

Or run them one at a time:

```bash
npm run dev       # Next.js on http://localhost:3000
npm run dev:api   # C++ backend on http://localhost:8080
```

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the Next.js dev server |
| `npm run dev:api` | Build and start the C++ backend |
| `npm run build` | Production build |
| `npm run start` | Start the production server |
| `npm run lint` | Run ESLint |
| `npm test` | Run tests with Vitest |
| `make dev` | Run frontend and backend together |

## Rate Limits

- **Twelve Data free tier:** 8 credits/min, 800/day. The client handles rate limiting, pagination, and retries.
- **NVIDIA NIM:** Calls run server-side only, with a short delay between personality reviews.

## Security

- Every table uses Row Level Security. Users can only access their own rows.
- API keys stay on the server. NIM and Twelve Data are never called from the browser.
- Strategy docs are stored in a private bucket.

## License

No license yet. All rights reserved.
