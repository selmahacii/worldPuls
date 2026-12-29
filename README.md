# World Pulse

Flights, crypto, markets and sport, live on one 3D globe.

<img src=".github/assets/poster.svg" width="100%" alt="World Pulse. Flights, crypto, markets and sport, live on one 3D globe. The server asks public sources for fresh data. It sends each change to the page through a WebSocket. The globe draws planes, pulses and scores. Turn layers on and off.">

## How it works

1. The server asks public sources for fresh data.
2. It sends each change to the page through a WebSocket.
3. The globe draws planes, pulses and scores. Turn layers on and off.

## What is inside

- Flights from OpenSky
- Bitcoin transactions from Blockchain.com, prices from CoinGecko
- Market indices from Yahoo Finance, scores from ESPN

## Good to know

A Bitcoin transaction has no address on a map. Its position on the globe is an estimate, for the picture only.

## Run it

```bash
npm install
npm run dev        # http://localhost:3004
```

These commands come from the project files. They have not been tested again for this page.

## Built with

Next.js, Three.js, WebSocket, TypeScript.

## Licence

See [LICENSE](LICENSE).

---

Made by [Selma Haci](https://github.com/selmahacii).
