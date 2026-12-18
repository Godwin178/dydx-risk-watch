# dYdX Risk & Funding Watch

Free, read-only, plain-English risk tool for dYdX perpetual markets.

- **Liquidation distance calculator** — market, side, entry, size, leverage →
  estimated liquidation price, distance in % and $, margin, unrealised P&L,
  comfortable / watch / danger band. Uses each market's published
  maintenance margin fraction. Estimate only, not financial advice.
- **Funding cost calculator** — what hourly funding costs/earns on a position.
- **Live markets table** — oracle price, next funding rate, who pays whom,
  annualised rate, 24h volume, from the public dYdX Indexer API
  (`https://indexer.dydx.trade/v4/perpetualMarkets`, no auth).
  Labelled demo data fallback if the API is unreachable.

No wallet connection, no account, no API key, no trading, no custody.
Position inputs never leave the browser.

Built by Godwin Okhiku (solo builder, Nigeria), maker of
[GrantScope](https://grantscope-live.vercel.app),
[Glassbox](https://glassbox-opensource.vercel.app) and
[DropCheck](https://drop-check-godwin178.vercel.app).

## Run locally
Open `index.html` in any browser, or `python3 -m http.server`.

## Deploy
Static site — GitHub Pages (Settings → Pages → deploy from `main`, root)
or Vercel (import repo, no build command).

## Roadmap (6 weeks)
- Weeks 1–2: Funding transparency dashboard + historical funding chart
- Weeks 3–4: Liquidation-distance watchlist + threshold alerts + test cases
- Weeks 5–6: Hardening, docs, open-source release (MIT), user guide

MIT licence (planned).
