# Michelle Utomi — Software Engineer

**Real-Time Financial Systems & Frontend Architecture | UTC+1**

I build reliable, data-intensive financial and operational interfaces, focusing on data correctness, asynchronous state reconciliation, rendering performance and production reliability.

[Download CV (PDF)](./Michelle_Utomi_HFT_Updated.pdf) · [Editable CV (Word)](./Michelle_Utomi_HFT_Updated.docx) · [Portfolio](https://michelle-utomi-portfolio.netlify.app/) · [GitHub](https://github.com/michycipher)

## MarketTrace — Trading Operations & Market Replay Dashboard

**Status: In development (architecture and project scope defined).** An independent engineering project for market observability and simulated operational controls, not a live trade execution system.

### Planned architecture

- Strict TypeScript, React, Next.js, Zustand and Tailwind CSS.
- WebSocket market-data ingestion, snapshot/delta order-book reconstruction, sequence-gap detection, reconnection and stale-data indicators.
- Custom Canvas candlestick charts, SVG depth visualisation and virtualised order-book and trade tables.
- Deterministic historical replay with play, pause, seek and variable playback speed.
- Fixed-point arithmetic, Web Workers, typed arrays, bounded buffers and frame-batched rendering.
- Simulated risk controls, audit trails, accessible interfaces and regression tests using Vitest and Playwright.

### Benchmark plan

Measure frame time, rendering latency, ingestion throughput and memory for 10k, 50k and 100k data points under documented browser, hardware and workload conditions. These are planned workloads, not achieved results.

Implementation, source repository, measured results and Vercel deployment are pending. This section will be updated as milestones are completed.

## Selected completed work

| Project | Engineering focus | Work sample |
|---|---|---|
| SohCahToa | Financial monitoring, real-time updates, pagination, RBAC and optimistic rollback | [Live demo](https://sohcahtoa-fintech-dashboard.vercel.app/) |
| LIVDOT | Operational dashboard, backend-authoritative transitions, failure recovery and 34 passing automated tests | [Live demo](https://livdot-hostdashboard.vercel.app/) · [Source](https://github.com/michycipher/livdot-host.dashboard) |
| YorisPay | Payment integration, WebSocket reconciliation, secure sessions and concurrent request handling | [Company website](https://yoris.africa/) |

## Engineering expertise

TypeScript, React, Next.js, Redux Toolkit, RTK Query, Zustand, TanStack Query, WebSockets, secure authentication, payment integrations, automated testing, CI/CD and cloud deployment.
