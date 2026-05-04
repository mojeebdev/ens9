# 🎂 ENS Birthday — *When Did You Join the Namespace?*

A shareable birthday card generator built to celebrate the **9th Anniversary of the Ethereum Name Service** — May 4, 2017 → May 4, 2026.

Built by [@mojeebeth](https://x.com/mojeebeth) · [mojeeb.eth](https://app.ens.domains/mojeeb.eth)

---

## Why This Exists

On May 4th, 2026, ENS turned 9 years old. Nine years of on-chain identity, nine years of `.eth` names becoming the username layer of Web3. This tool lets anyone look up their ENS registration date, discover their era, and share a beautiful card on X — a small tribute to one of Ethereum's most important protocols.

> *"Your name. Your identity. On-chain, forever."*

---

## What It Does

Enter any `.eth` name or subdomain → get a shareable card showing:

- **Registration date** — exact day you joined the namespace
- **Years & days on-chain** — how long you've held your identity
- **Era badge** — Genesis OG, Early Adopter, DeFi Summer Veteran, Bear Market Builder, and more
- **Namespace age percentile** — how OG you are relative to ENS history
- **ENS history milestone bar** — visual position in ENS's 9-year journey
- **Expiry date** — pulled from on-chain data if available

Then: **download the card as a PNG** or **share directly to X** with a pre-written tweet.

---

## Tech Stack

| Layer | Choice |
|---|---|
| Framework | Vanilla HTML/CSS/JS — zero build step |
| Image export | [html2canvas](https://html2canvas.hertzen.com/) v1.4.1 |
| ENS data (primary) | [ensdata.net](https://ensdata.net) — free, no key |
| ENS data (secondary) | [ENS Subgraph](https://thegraph.com/explorer/subgraphs/5XqPmWe6gjyrJtFn9cLy613L7FVAZ7Waj2LzrWRnXSNF) via The Graph Protocol |
| ENS data (tertiary) | [ENSideas API](https://api.ensideas.com) — existence check fallback |
| Fonts | Syne · Fragment Mono · Space Grotesk (Google Fonts) |
| Hosting | Vercel (static, no build config needed) |

---

## Data Fetching

Three sources are tried in order, waterfall-style:

```
ensdata.net  →  ENS Subgraph (The Graph)  →  ENSideas
```

Each source is attempted with an 8–12 second timeout and graceful error handling. If all three fail, a curated set of demo fallbacks handles well-known names (vitalik.eth, nick.eth, etc.) for testing.

**What's returned per source:**

| Source | Date | Expiry | Address | Notes |
|---|---|---|---|---|
| ensdata.net | ✅ | ✅ | ✅ | Fastest, most complete |
| ENS Subgraph | ✅ | ✅ | ✅ | Works for subdomains too |
| ENSideas | ❌ | ❌ | ✅ | Confirms existence only |

---

## Era Classification

| Registration Year | Era Label |
|---|---|
| 2017 (May–Aug) | 🏛️ Genesis — Original Registrant |
| 2017 (rest) | 🏛️ OG · Year One |
| 2018 | ⚡ Early Adopter · Year Two |
| 2019 | 🔬 Builder Era · Year Three |
| 2020 | 🌱 DeFi Dawn Registrant |
| 2021 (Jan–Jun) | 🔥 DeFi Summer Veteran |
| 2021 (Jul–Dec) | 🚀 Bull Run Registrant |
| 2022 (Jan–May) | 🌊 Peak Cycle Holder |
| 2022 (Jun–Dec) | 🐻 Bear Market Entrant |
| 2023 | 💎 Bear Market Builder |
| 2024 | 🟣 ETF Era Pioneer |
| 2025+ | ✨ Fresh Joiner |

---

## Deploy to Vercel

This is a single static `index.html` — no framework, no build step.

**Option A — Drop and deploy:**
1. Create a new GitHub repo
2. Add `index.html` to the root
3. Connect repo to [vercel.com](https://vercel.com)
4. Deploy — Vercel auto-detects static HTML

**Option B — Vercel CLI:**
```bash
npm i -g vercel
vercel --prod
```

**Option C — With a `vercel.json` (optional, for custom routing):**
```json
{
  "routes": [
    { "src": "/(.*)", "dest": "/index.html" }
  ]
}
```

No `package.json`, no `node_modules`, no build command needed.

---

## Production Recommendations

### Rate Limiting (ENS Subgraph)
The public Graph endpoint is rate-limited. For production traffic, proxy it via a Vercel serverless function to hide your API key:

```js
// api/ens.js
export default async function handler(req, res) {
  const { query } = req.body;
  const response = await fetch(
    `https://gateway.thegraph.com/api/${process.env.GRAPH_API_KEY}/subgraphs/id/5XqPmWe6gjyrJtFn9cLy613L7FVAZ7Waj2LzrWRnXSNF`,
    { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ query }) }
  );
  const data = await response.json();
  res.json(data);
}
```

Then update the fetch URL in `index.html` to `/api/ens`.

### Environment Variables (if using proxy)
Add in Vercel dashboard → Project Settings → Environment Variables:
```
GRAPH_API_KEY=your_key_here
```

Get a free key at [thegraph.com](https://thegraph.com).

---

## Project Structure

```
/
├── index.html        ← entire app (HTML + CSS + JS, single file)
└── README.md         ← you are here
```

---

## Features Checklist

- [x] ENS name lookup with 3-source waterfall fallback
- [x] Registration date, years, days on-chain
- [x] Era classification (12 distinct eras)
- [x] Namespace age percentile + milestone bar
- [x] Expiry date chip (when available)
- [x] Download card as PNG (html2canvas, 2× scale)
- [x] Share to X with pre-written tweet
- [x] Copy tweet text to clipboard
- [x] Confetti animation on card reveal
- [x] Mobile responsive (works on 360px+)
- [x] Zero build step — single HTML file
- [x] Vercel-ready static deploy

---

## Credits

- **ENS Protocol** — [app.ens.domains](https://app.ens.domains)
- **ensdata.net** — public ENS resolution API
- **The Graph Protocol** — ENS subgraph indexing
- **html2canvas** — client-side DOM-to-canvas rendering
- Built by [@mojeebeth](https://x.com/mojeebeth) · [mojeeb.eth](https://app.ens.domains/mojeeb.eth)

---

## License

MIT — do what you want, just keep the `@mojeebeth` credit in the footer. 🙏

---

*Happy 9th Anniversary, @ensdomains. Here's to nine more years of on-chain identity.* 🎂
