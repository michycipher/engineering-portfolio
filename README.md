# Michelle Utomi — Software Engineer

**Real-Time Financial Systems & Frontend Architecture | UTC+1**

I build reliable, data-intensive financial and operational interfaces, focusing on data correctness, asynchronous state reconciliation, rendering performance and production reliability.

[Download CV (PDF)](./Michelle_Utomi_SE.pdf) · [Portfolio](https://michelle-utomi-portfolio.netlify.app/) · [GitHub](https://github.com/michycipher)

## MarketTrace — Real-Time Market Data Terminal

I built MarketTrace to inspect market depth, trades, and feed health in one terminal. The hosted demo streams synthetic BTC/USDT, ETH/USDT, and SOL/USDT events through the ingestor, Redis, and WebSocket gateway. It can take about a minute to wake after inactivity.

**[Replay a market-data failure](https://markettrace-demo.onrender.com/replay)** · **[Run the Canvas benchmark](https://markettrace-demo.onrender.com/benchmarks)** · [Streaming terminal](https://markettrace-demo.onrender.com/terminal) · [Engineering workspaces](https://markettrace-demo.onrender.com/workspaces)

### Engineering highlights

- **Deterministic replay.** A browser worker restores an order-book checkpoint and applies events through the selected position. Step through a sequence gap, inspect the withheld book, and seek to the recovered sequence.
- **Measured Canvas performance.** On an Apple M4 with headless Chromium, the 100,000-candle workload dropped from 31.6 ms to 0.5 ms p95 main-thread work with visible-window projection. Both strategies drew the same 96 candles. The benchmark lab exports raw timings.
- **Recovery demonstrated.** A controlled local Redis restart closed the old WebSocket with code 1013. A fresh subscription received a newer verified book after 1.33 seconds.
- Distributes fresh snapshots through Redis and a NestJS WebSocket gateway. The terminal shows snapshot age and feed status so stale data is visible.
- Stores bounded synthetic captures and command audit history in PostgreSQL. The public observatory shows dependency health and WebSocket activity. [Inspect operations](https://markettrace-demo.onrender.com/observability)

## Selected completed work

| Project | Engineering focus | Work sample |
|---|---|---|
| SohCahToa | Financial monitoring, real-time updates, pagination, RBAC and optimistic rollback | [Live demo](https://sohcahtoa-fintech-dashboard.vercel.app/) |
| LIVDOT | Operational dashboard, backend-authoritative transitions, failure recovery and 34 passing automated tests | [Live demo](https://livdot-hostdashboard.vercel.app/) · [Source](https://github.com/michycipher/livdot-host.dashboard) |
| YorisPay | Payment integration, WebSocket reconciliation, secure sessions and concurrent request handling | [Company website](https://yoris.africa/) |

## Engineering expertise

TypeScript, React, Next.js, Redux Toolkit, RTK Query, Zustand, TanStack Query, WebSockets, secure authentication, payment integrations, automated testing, CI/CD and cloud deployment.
