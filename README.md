# CREMA

**Take crypto. Or don't. Know in one sip.**

CREMA is a SaaS concept for cafés. It tells a coffee shop whether accepting crypto payments pays off, and whether to convert crypto to EUR right away or hold part of it. The recommendation uses fee data, FX reference rates and market volatility, and it does not chase hype.

## What's inside

- `index.html` is a self-contained landing page (no build step) with:
  - an animated hero (coffee cup, steam drawn as candlesticks, orbiting coins, particle field)
  - scroll-reveal sections, a ticker, a hype-filter meter and tilting pricing cards
  - a live **demo**: sliders, a cup that fills with the CREMA score, a flip-card verdict, count-up KPIs, and a 12-month forecast chart with a best-to-worst band

Demo data is fictional. Planned data sources: ECB EUR reference rates, aggregated exchange market data (90-day volatility), and processor fee schedules.

## Run locally

Open `index.html` in a browser.

## Deploy

- **GitHub Pages:** push to a repo, go to Settings → Pages, deploy from `main` / root.
- **Vercel / Netlify:** import the repo. It's a static site, so no configuration is needed.

## Demo model (simplified)

```
revenue        = orders × ticket
fee saving     = tourist share × revenue × (card fee − crypto fee)
extra profit   = new-customer revenue × (35% margin − crypto fee)
conversion fee = 0.5% of the crypto revenue that is converted
risk           = held crypto × market volatility × 0.6
net / month    = fee saving + extra profit − conversion − risk − €25 software
payback        = €300 setup / net
```

Not financial advice.
