# Sunny's Marketwatch

A real-time NYSE market dashboard tracking the top 50 biggest movers with live Finnhub data, institutional-grade analysis, interactive charts, and auto-refreshing news.

![Light Theme](https://img.shields.io/badge/theme-light-white) ![Finnhub](https://img.shields.io/badge/data-Finnhub%20API-blue) ![Single File](https://img.shields.io/badge/build-zero%20deps-green) ![GitHub Pages](https://img.shields.io/badge/deploy-GitHub%20Pages-black)

## Features

### Live Market Data
- **50 NYSE stocks** with real-time quotes via Finnhub API
- **Auto-refresh** — quotes every 60s, news every 90s
- **Gainers / Losers / All Movers** tabs with live counts
- **Sparkline charts** that build over time with each refresh cycle
- **Index strip** — S&P 500, NASDAQ, DOW, WTI Oil, VIX

### Interactive Price Charts
- **Finviz line charts** embedded per stock with technical overlays
- **Range selector** — 1D, 5D, 1M, 6M, 1Y, 5Y
- **Yahoo Finance link** — one-click to full interactive chart

### Technical Indicators
- **RSI (14)** — Overbought, Bullish Momentum, Bullish Centerline Crossover, Neutral, Bearish Centerline Crossover, Bearish Momentum, Oversold — with visual bar and explanation
- **MACD (12,26,9)** — MACD Line, Signal Line, Centerline position, histogram bar — differentiating Bullish Cross, Above Centerline, Bearish Cross, Below Centerline, Converging

### Institutional Analysis Tabs

**Goldman Sachs Fundamental Analysis**
- Rating (Buy / Neutral / Sell) with price target and DCF fair value
- Valuation: P/E, Forward P/E, P/FCF, EV/EBITDA
- Quality & Growth: ROE, revenue growth, net margin, debt/equity
- Investment thesis and key catalysts

**Morgan Stanley Technical Analysis**
- Trend with directional bias
- 20/50/200-DMA with price position indicators
- Bollinger Band status, chart pattern, Fibonacci level
- Support & Resistance grid (3 levels each)
- Trade plan: Entry, Stop, Target 1, Target 2, R:R

**Bridgewater Risk Assessment**
- Composite risk score 0–100 with visual gauge
- Volatility, Beta, rate sensitivity
- Max drawdown history with event and recovery time
- Recession stress test estimates
- Hedging recommendations

### Live News Feed
- **Auto-refreshing** from Finnhub every 90 seconds
- **Sentiment color-coding** — green (bullish), red (bearish), amber (mixed)
- **4-layer stock matching** — Finnhub related field, ticker scanning, company name/alias matching, sector-level keywords
- **"STOCKS AFFECTED"** section with ticker badges and full company names
- **Clickable hyperlinks** to original sources

## Quick Start

1. Download or clone this repo
2. Open `index.html` in any browser
3. That's it — no build step, no dependencies

### Use Your Own API Key

Replace the key on this line in `index.html`:

```javascript
const API_KEY = 'your-finnhub-api-key-here';
```

Get a free key at [finnhub.io](https://finnhub.io/)

### Deploy to GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages → Source: main branch**
3. Your dashboard is live at `https://yourusername.github.io/sunnys-marketwatch/`

## Tech Stack

- Pure HTML / CSS / JS — single file, zero dependencies
- Finnhub API — real-time quotes + market news
- Finviz — embedded stock charts
- DM Sans + Space Mono via Google Fonts

## Disclaimer

For **educational and informational purposes only**. The GS, MS, and Bridgewater tabs are simulated institutional-style frameworks — not actual research from these firms. Not investment advice.

## License

MIT
