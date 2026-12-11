# Basketball Engine
Manual-entry prediction engine, no API keys. Next.js + TypeScript.

    npm install && npm test && npm run dev

Deploy: push to GitHub, import in Vercel.

CSV columns (header required): `date,home,away,home_pts,away_pts,line`. Dates like 2026-12-11; `line` is the bookmaker total and optional.
Engine: `engine/model.ts` (ridge team ratings, time decay), `predict.ts` (cautious verdict), `backtest.ts` (walk-forward test), `csv.ts` (zod-validated import).
Settings to tune against your backtest: `halfLife`, `lambda` (model.ts), `shrink` and the 4/7-point gaps (predict.ts).
