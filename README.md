<div align="center">

# ClickAway Incremental (Spare Change)

**Fork of ClickAway exploring a pivot to an incremental treasure-hunt game at `/couch`, built on React 19, Vite 7, Express 5, and Supabase Postgres.**

![React 19](https://img.shields.io/badge/React-19.2-149ECA?style=flat-square&logo=react&logoColor=white)
![Vite 7](https://img.shields.io/badge/Vite-7.3-646CFF?style=flat-square&logo=vite&logoColor=white)
![Express 5](https://img.shields.io/badge/Express-5.1-000000?style=flat-square&logo=express&logoColor=white)
![Supabase Postgres](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?style=flat-square&logo=supabase&logoColor=white)

[Spare Change (/couch)](#spare-change-couch) · [Architecture](#architecture) · [Local setup](#local-setup) · [Scripts](#scripts)

</div>

---

ClickAway Incremental branches from [ClickAway](https://github.com/QuinOG/ClickAway) to prototype **Spare Change**, a standalone incremental game served at `/couch` with no login required, while keeping the full ClickAway reaction game, Armory, Shop, and Postgres backend intact on the remaining routes.

## Spare Change (`/couch`)

Spare Change is a treasure-hunt incremental game set in an old couch and an unlocked car back seat. Players click spawned glints before they expire to collect coins, lint, and collectibles, build streaks, and save up to move into new districts.

| Mechanic | Value or rule |
| --- | --- |
| Engine | Pure deterministic TypeScript/JS engine (`src/features/spareChange/engine.js`) with a `mulberry32` seeded RNG stored in save state. |
| Glint timing | Spawns every `1000 ms`, lasts `3500 ms`, starts at `3` maximum concurrent glints. |
| Combos and magnet | Each consecutive find adds `+0.1x` multiplier up to `2.0x`. Reaching a `10` combo charges the magnet. |
| Locations | Starts at the Couch. Guarantees the Car Key drop by `$30.00` (`3000` cents) earned to unlock the Car back seat. |
| Collectibles and lint | 21 item types across common, mid, and rare tiers (coins, lint balls at `25` lint, buttons, arcade tokens, earrings, gift cards, silver dollars). |
| Moving day prestige | At `$70.00` (`7000` cents) saved, players can move to a new district for a fresh run. |
| Offline catch-up | Saves to `localStorage` and simulates up to `8` hours of offline progress at `50%` rate (capped at `4000` catch-up rolls). |

## Architecture

```mermaid
flowchart LR
  Browser["Browser Route"] -->|"/couch"| SC["SpareChangePage.jsx"]
  SC --> Engine["spareChange/engine.js (mulberry32 RNG)"]
  Engine --> LS["localStorage Save"]

  Browser -->|"/game, /armory, /shop, /ladder, /duels"| Main["ClickAway MainApp"]
  Main --> API["Express 5 API (:4000)"]
  API --> DB["Supabase PostgreSQL"]
```

## Local setup

### Play Spare Change only (frontend only)

Spare Change runs completely in the browser without a database or `.env` file.

```bash
git clone https://github.com/QuinOG/ClickAway-Incremental.git
cd ClickAway-Incremental
npm install
npm run dev
```

Open `http://localhost:5173/couch`.

### Run the full ClickAway stack (frontend and backend)

1. Copy `.env.example` to `.env` and set `JWT_SECRET` and `SUPABASE_DB_URL`.

```bash
cp .env.example .env
```

2. Start both the Express server and Vite dev server.

```bash
npm run dev:all
```

- Spare Change prototype: `http://localhost:5173/couch`
- ClickAway frontend: `http://localhost:5173`
- Express health check: `http://localhost:4000/api/health`

## Scripts

| Command | Action |
| --- | --- |
| `npm run dev` | Starts the Vite frontend (`:5173`). Enough to run `/couch`. |
| `npm run server` | Starts the Express backend (`:4000`). |
| `npm run dev:all` | Starts both frontend and backend together. |
| `npm run build` | Builds the production frontend bundle. |
| `npm run lint` | Runs ESLint. |
| `npm test` | Runs Node unit tests (`tests/*.test.js`) and Vitest UI tests. |
| `npm run test:browser` | Runs Playwright browser tests. |

<details>
<summary>Project structure</summary>

```text
ClickAway-Incremental/
├── server/                    Express 5 API, auth, Postgres pool, and 14 SQL migrations
├── src/
│   ├── features/
│   │   ├── spareChange/       SpareChangePage.jsx, engine.js, useSpareChange.js, spareChange.css
│   │   ├── armory/            Loadouts, parts gallery, and test range
│   │   ├── game/              ClickAway arena, HUD, and overlays
│   │   └── shop/              Cosmetic catalog and equip flows
│   ├── pages/                 Route-level pages
│   └── App.jsx                Routes /couch to SpareChangePage and all other paths to MainApp
├── tests/                     Unit, UI, and Playwright tests
└── .env.example               Backend and Supabase environment template
```

</details>
