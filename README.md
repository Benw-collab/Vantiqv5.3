# VANTIQ V5.3

**Understand the market. Master your strategy.**

Educational market simulator and strategy lab. Not a broker. Not investment advice. No real money.

## What's new in V5

- **Expanded Academy** — Every topic has substantially more lesson text so quizzes only ask ideas that were taught. More questions per topic (typically 5) with feedback.
- **Live-style feeds for all markets**
  - Crypto: Coinbase public WebSocket (real ticker)
  - Stocks / ETFs / Forex: simulated live ticks by default so the desk feels active while you practice
  - Optional custom HTTPS quote endpoint for any market
- **Stable paper P/L across timeframes** — Last prices are remembered. Changing 1m → 1D (or any range) no longer regenerates a random last print, so equity and unrealized P/L stay consistent with the live/sim quote.
- **Residual price memory** — Simulated (and live crypto) prices are saved on this device. Reopening the app (or returning from background) continues from the last quote and applies a mild background drift for elapsed time instead of jumping back to the static catalog seed.
- **Chart zoom** — Zoom in on the recent portion of the series, zoom out, reset. Mouse wheel supported. Indicators and annotations stay consistent with the visible window.
- **Selectable multi-timeframe workspace** — Choose any combination of up to 4 timeframes (1m through 1W) instead of a fixed four-panel layout.
- **Per-annotation remove** — Annotation legend chips have an × to delete one level/marker/auto-buy/sell/range. Context menu also has “Remove nearest annotation.” Clear-all remains available.
- **Deeper tutorial system**
  - Expanded global first-run tour
  - Per-tab tips that explain buttons and workflow the first time you open each tab
  - Skip / Got it controls; restart from Settings resets the full tour and all tab tips
- **Larger symbol catalog** — More real-world stocks (e.g. TSLA, JPM, V, AMD…), ETFs (VOO, TLT, XLK…), crypto pairs, and forex crosses
- **Refreshed app icon** — Bold stylized V on the dark tile

## Run locally

```bash
# quick preview
open index.html

# recommended for PWA + offline
npx serve .
# or
python -m http.server 8080
```

## GitHub Pages

1. Push these files to a repo root (or `/docs`).
2. Enable **Pages** from the main branch.
3. Open the HTTPS URL; optionally Install as an app.

## Files

| File | Purpose |
|------|---------|
| `index.html` | Full app |
| `manifest.webmanifest` | PWA |
| `sw.js` | Offline shell |
| `icon.svg` | Modern V icon |
| `README.md` | This file |

## Data limits

- Default prices are **synthetic** (especially for stocks/ETFs/forex history and longer ranges).
- Crypto can use Coinbase’s public ticker WebSocket (live).
- Stocks/ETFs/forex use a simulated live stream for practice unless you provide a secure backend endpoint. Never put private API keys in a public frontend.
- Price memory lives in `localStorage` on this device only.

## Disclaimer

VANTIQ is for education only. Illustrative returns and paper P/L are not evidence you will profit in live markets. Do your own research and consider professional advice for real money decisions.
