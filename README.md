# 📊 prices bot

An hourly market snapshot bot for Telegram, running serverless on a
[Cloudflare Worker](https://workers.cloudflare.com/). Every hour it collects
prices from four public sources, draws two charts, writes a short market
outlook, and posts it all to a Telegram channel — no server, no PC left on.

## What it posts

A two-photo album with a styled Persian caption:

1. **Iran market** — 18k gold and tether (USDT/IRR) in toman
2. **Global market** — Bitcoin, Ethereum and NVIDIA (NVDA) in USD

Each photo is a 7-day percentage-change line chart, so assets with very
different prices can share one axis. The caption adds a **daily outlook**
box: BTC/ETH weekly trend, 14-day RSI with a one-word mood
(bullish / bearish / neutral / overbought / oversold), the most notable
altcoin of the day, and the Crypto Fear & Greed index.

## How it works

```
Cron (hourly) ──▶ Cloudflare Worker ──▶ TGJU          gold, tether
                                     ──▶ Kraken        BTC, ETH, altcoins
                                     ──▶ Yahoo Finance NVDA
                                     ──▶ alternative.me Fear & Greed
                                     ──▶ QuickChart    chart images
                                     ──▶ Telegram Bot API (sendMediaGroup)
```

- **Resilient by design:** every source is fetched with `Promise.allSettled`.
  If one API is down, the post still goes out with the remaining markets
  instead of failing entirely.
- **Locked manual trigger:** `GET /run?key=RUN_KEY` forces an immediate
  post for testing; without the secret key it returns `403`.
- **No dependencies:** a single `worker.js`, plain `fetch`, no build step.

## Setup

1. Create a Telegram bot with [@BotFather](https://t.me/BotFather) and add
   it as an admin to your channel.
2. Create a Cloudflare Worker and paste in `worker.js`.
3. Set Worker secrets/variables:
   - `BOT_TOKEN` — your bot token (secret)
   - `CHANNEL_ID` — your channel's chat id, e.g. `-1001234567890`
   - `RUN_KEY` — any random string (secret), guards the manual trigger
4. Add a Cron Trigger, e.g. `30 * * * *` (UTC) for top-of-the-hour Tehran time.

## Notes

The outlook is trend/momentum based and is **not** financial advice.
CoinGecko is deliberately avoided: it rate-limits Cloudflare egress IPs,
so crypto prices come from Kraken's public API instead.
