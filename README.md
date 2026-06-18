# 🔭 The Scouter

**Scanning the Solana network for power, performance, and decentralization.**

The Scouter is a staking discovery and analytics dashboard that helps SOL holders find the best validators to delegate to. By making validator performance and decentralization metrics transparent, we empower users to stake smarter and reduce centralization on Solana.

---

## 🎯 Grant Alignment (Solana Foundation)

- **Decentralization:** Highlights under-staked validators and educates users on why spreading stake matters.
- **Censorship Resistance:** Helps retail stakers move their SOL away from mega-validators to smaller, high-performance nodes.
- **Developer Tooling:** Open-source reference implementation for validator analytics.
- **Open Source:** 100% open-source after Mainnet Beta deployment.

---

## 🏗️ Architecture

| Folder | Purpose |
|--------|---------|
| `/contract` | Solana Rust program (Anchor) – records delegation history or gamified staking actions. |
| `/backend` | Node.js + Express API – aggregates validator data, serves analytics to the frontend. |
| `/frontend` | React.js app – the "Scouter" dashboard, wallet connection, Solana Pay integration. |
| `/docs` | Grant proposal, weekly progress reports, and research. |

---

## 🚀 Tech Stack

- **Blockchain:** Solana (Rust + Anchor)
- **Backend:** Node.js + Express + PostgreSQL
- **Frontend:** React.js + TypeScript + TailwindCSS
- **Payments:** Solana Pay
- **Wallet:** @solana/wallet-adapter-react

---

## 📅 Roadmap

| Phase | Deliverable | Timeline |
|-------|-------------|----------|
| 1 | Repo setup + data pipeline (fetch validator data) | Week 1–2 |
| 2 | Rust contract deployed on Devnet | Week 3 |
| 3 | React dashboard + wallet connect + Solana Pay | Week 4–6 |
| 4 | Testing + Mainnet Beta deployment | Week 7–8 |
| 5 | Open-source release + grant final report | Week 9–10 |

---

## 📄 License

MIT