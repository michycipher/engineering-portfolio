# Michelle Utomi — Software Engineer

**Real-Time Financial Systems & Frontend Architecture | UTC+1**

I build reliable, data-intensive financial and operational interfaces, focusing on data correctness, asynchronous state reconciliation, rendering performance and production reliability.

[Download CV (PDF)](./Michelle_Utomi_SE.pdf) · [Portfolio](https://michelle-utomi-portfolio.netlify.app/) · [GitHub](https://github.com/michycipher)

## MarketTrace — Real-Time Market Data Terminal

I built MarketTrace to inspect market depth, trades, and feed health in one terminal. The hosted demo streams synthetic BTC/USDT, ETH/USDT, and SOL/USDT events through the ingestor, Redis, and WebSocket gateway. It can take about a minute to wake after inactivity.

**[Open the streaming terminal](https://markettrace-demo.onrender.com/terminal)** · [System architecture](https://markettrace-demo.onrender.com/engineering) · [API status](https://markettrace-demo.onrender.com/api/v1/system/status)

### Engineering highlights

- Rebuilds order books from REST snapshots and WebSocket updates using fixed-point arithmetic. A missing update invalidates the book and triggers resynchronisation.
- Distributes fresh snapshots through Redis and a NestJS WebSocket gateway. The terminal shows snapshot age and feed status so stale data is visible.
- Uses a custom Canvas candlestick chart, SVG depth visualisation, and virtualised order-book rows in Vue 3 and TypeScript.
- Covers exchange message parsing, invalid books, reconnects, and browser behaviour with Vitest and Playwright. The backend includes optional sampled recordings and an incident outbox in PostgreSQL.

Historical replay and documented performance benchmarks are planned.

## Selected completed work

| Project | Engineering focus | Work sample |
|---|---|---|
| SohCahToa | Financial monitoring, real-time updates, pagination, RBAC and optimistic rollback | [Live demo](https://sohcahtoa-fintech-dashboard.vercel.app/) |
| LIVDOT | Operational dashboard, backend-authoritative transitions, failure recovery and 34 passing automated tests | [Live demo](https://livdot-hostdashboard.vercel.app/) · [Source](https://github.com/michycipher/livdot-host.dashboard) |
| YorisPay | Payment integration, WebSocket reconciliation, secure sessions and concurrent request handling | [Company website](https://yoris.africa/) |

## Engineering expertise

TypeScript, React, Next.js, Redux Toolkit, RTK Query, Zustand, TanStack Query, WebSockets, secure authentication, payment integrations, automated testing, CI/CD and cloud deployment.
