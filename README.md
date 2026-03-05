# Fuddle

On-chain Wordle-style word game for [BEAM Privacy](https://beam.mw) blockchain.

## Overview

Fuddle is a daily word tournament game running entirely on-chain via BEAM smart contracts. Players compete in 3 tournament tiers (BEAM, FOMO, BEAMX) across different word difficulties (4/5/6 letters), with prize pools funded by entry fees and donations.

## Features

- **On-chain gameplay** — all game logic runs via BEAM smart contracts
- **3 tournament tiers** — BEAM, FOMO, and BEAMX prize pools
- **3 difficulty levels** — 4, 5, or 6 letter words
- **Letter shop** — buy hint letters using BEAM
- **Loot boxes** — random letter packs at discount
- **Leaderboards** — per-tournament and global rankings
- **DEX auto-swap** — non-BEAM tiers accept BEAM and auto-swap via DEX
- **Round history** — browse past tournaments and results

## Install in BEAM Wallet

1. Download `fuddle.dapp` from [Releases](https://github.com/vsnation/fuddle/releases)
2. Open BEAM Desktop Wallet
3. Go to **DApp Store** → **Install DApp from file**
4. Select `fuddle.dapp`

## Build .dapp

```bash
zip -r fuddle.dapp manifest.json app/
```

## Project Structure

```
├── manifest.json              # BEAM dApp manifest
├── app/
│   ├── index.html             # Full game (single-file SPA)
│   ├── BeamDappConnector.js   # BEAM wallet integration library
│   ├── appicon.svg            # App icon
│   ├── appicon.png            # App icon (raster)
│   ├── fonts/                 # Space Mono font files
│   └── shaders/
│       └── fuddle_app.wasm    # Game contract app shader
```

## Wallet Support

| Environment | Status |
|-------------|--------|
| Desktop Wallet (Qt) | Supported |
| Mobile Wallet (Android) | Supported |
| Mobile Wallet (iOS) | Supported |
| Web Extension (Chrome) | Supported |

## Contract

Current contract ID: `d08237dd9491a42383f7d01e07bf2f61be9e3e0a8a9cfc7c98a50914343644c0`

## License

MIT
