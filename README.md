# Eremos

[![Docs CI](https://github.com/EremosCore/Eremos/actions/workflows/docs-ci.yml/badge.svg)](https://github.com/EremosCore/Eremos/actions/workflows/docs-ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Stars](https://img.shields.io/github/stars/EremosCore/Eremos?style=social)](https://github.com/EremosCore/Eremos/stargazers)
[![Website](https://img.shields.io/badge/site-eremos.io-blue)](https://www.eremos.io/)
[![X](https://img.shields.io/badge/follow-@EremosCore-black?logo=x)](https://twitter.com/EremosCore)

---

**Autonomous swarm agents for early on-chain signal detection in Solana.**  
Track funding flows, detect deploy patterns, and surface actionable intelligence before the crowd.

---

<p align="center">
  <img src="docs/demo.gif" alt="Eremos in action" width="600"/>
</p>

---

## Features

- **Modular agents monitoring wallet clusters, mint patterns, and contract anomalies  
- **Signal emission with confidence scoring for early, low-noise alerts  
- **Swarm design: independent, extensible agents with shared utilities  
- **Solana-optimized for high throughput and low latency  

---

## Example Signal

```ts
[agent-observer] → fresh funding detected from kraken (wallet: 6Yxk...P2M8) at 04:41:12Z
[agent-observer] → contract probing detected within 4s (pump.fun interaction traced)
[agent-observer] → token created at 04:41:17Z (tx: 5gW...pump)
[agent-observer] → 5 bundle-linked wallets interacted within 8s of deploy
[agent-observer] → launch confidence spike (0.91) - emitting signal (elapsed: 13s)

{
  agent: "Observer",
  type: "launch_detected",
  glyph: "Δ",
  hash: "sig_c7f9a3d2bc",
  timestamp: "2025-06-12T04:41:25Z",
  source: "agent-observer",
  confidence: 0.91
}
```

---

## Tech Stack

- **Frontend:** Next.js, Tailwind CSS
- **Backend:** Node.js (TypeScript-based agent runner)
- **Language:** TypeScript (typed logic across agents, utils, and infra)
- **Chain Layer:** RPC watchers, mempool filters, native triggers
 
---

## Quick Start

```bash
git clone https://github.com/EremosCore/Eremos.git
cd Eremos
npm install
```

Set up your environment:

```bash
cp .env.example .env.local
npm run dev
```
---

## Repo Structure

- **/agents** – Agent templates and detection logic  
- **/watchers** – Blockchain observers  
- **/utils** – Shared utilities  
- **/docs** – Whitepaper, architecture, and assets  

---

## Contributing

We welcome contributions!  
Fork the repo, make improvements, and open a pull request.  
For design or conceptual ideas, reach out on Twitter [@EremosCore](https://twitter.com/EremosCore).


---

## License

MIT © Eremos LLC

---

## Links

- **Twitter/X:** [@EremosCore](https://x.com/EremosCore)
- **Website:** [Eremos.io](https://www.eremos.io/)
- **Whitepaper:** [v1.0 PDF](docs/whitepaper.pdf)

_Maintained by the Eremos Core team 💛._
