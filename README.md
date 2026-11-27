# CryptoWatchtower — free crypto intelligence website

A responsive React + Vite website designed for free deployment on Cloudflare Pages. It uses the public DEX Screener API for market discovery and a Cloudflare Pages Function to securely proxy live Honeypot.is token simulations.

## Live features in this starter
- Live DEX market pairs and token search via DEX Screener.
- Market filters, pair age, price, 24-hour change, liquidity and volume.
- Honeypot.is scanner for EVM token contracts: provider risk classification, honeypot result, buy/sell tax, simulation status and token holder count when returned.
- API errors and inconclusive simulations are shown as such; the site does not invent a safety score.

## Coming Soon modules
Rug-pull risk scoring, liquidity lock and holder concentration analysis, broad new-token alerting, early momentum detection, AI token analysis and Telegram alerts are intentionally labelled as Coming Soon. These require additional provider integrations, backend data storage, scheduled jobs and/or user notification infrastructure.

## Honeypot API integration
The scanner calls `/api/honeypot`, implemented in `functions/api/honeypot.js`. The Pages Function validates EVM addresses and proxies requests to `https://api.honeypot.is/v2/IsHoneypot`. Honeypot.is documentation currently says authentication is not required; if an API key becomes required, add `HONEYPOT_API_KEY` as a Cloudflare Pages secret (never put it in browser code).

Honeypot.is currently documents support for Ethereum (1), BNB Smart Chain (56) and Base (8453), and Uniswap V2/V3-based exchanges. The UI only offers those three chains for this provider. This scanner is EVM-only; Solana and other non-EVM tokens are not sent to this endpoint.

## Run locally
1. Install Node.js LTS.
2. Unzip the project and open a terminal in `cryptoradar`.
3. Run `npm install`.
4. Run `npm run dev` for the Vite frontend. The Cloudflare Pages Function requires the Pages runtime; to test the complete site locally, install Wrangler and run `npx wrangler pages dev dist` after building with `npm run build`.
5. Open the local URL shown in the terminal.

## Free deployment on Cloudflare Pages
1. Create a GitHub repository and upload the contents of this folder to its root.
2. In Cloudflare, open Workers & Pages → Create → Pages → Connect to Git.
3. Select the repository. Choose Vite as the framework preset.
4. Build command: `npm run build`. Build output directory: `dist`.
5. Deploy. Cloudflare supplies a free `*.pages.dev` subdomain. A custom domain generally costs extra.

The `functions/` directory must be included at the repository root alongside `src/`, `index.html` and `package.json` so Cloudflare Pages deploys the API function.

## Data, security and commercial notes
- DEX Screener data is market-pair discovery, not a complete authoritative feed of every new token.
- Honeypot.is results are provider simulations, not an audit or guarantee that a token is safe.
- Review each provider's current terms, rate limits, attribution and commercial-use rules before monetising.
- Free hosting and API quotas can change. Ads/affiliate monetisation are not included in this starter.
- Do not advertise this as covering every blockchain. The live scanner is currently EVM-focused; multi-chain expansion needs chain-specific security providers.
