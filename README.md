<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <img alt="Kachi Celestine. Senior software engineer: payments and AI platforms. Lagos, Nigeria, UTC+1." src="./assets/header-light.svg" width="100%">
</picture>

I build products end to end, from the data model to the deploy pipeline. I care most about the parts that have to be right: money that moves exactly once, AI features that keep working when a model doesn't, and a delivery process that makes the safe change the fast one.

**[kachicelestine.com](https://www.kachicelestine.com)** · [LinkedIn](https://www.linkedin.com/in/kachicelestine/) · [kachicelestine2@gmail.com](mailto:kachicelestine2@gmail.com) · Open to senior full-stack roles, including EV charging, remote or relocation

## Now

- **[ProWorkMan](https://www.proworkman.com)**, senior software engineer and tech lead. A marketplace for ID-checked pros where every job is paid through escrow. I lead the architecture, built the payments infrastructure and mentor two engineers.
- **[Cver AI](https://cverai.com)**, senior software engineer. An AI career platform for skilled immigrants with 10k+ monthly active users. I built the engineering foundation and led a team of five.

## Selected work

### Escrow that can't pay out twice

**ProWorkMan** · TypeScript, Next.js, AWS, Paystack

Each milestone is a state machine backed by an append-only ledger, not a balance column. A release carries an idempotency key and runs in one database transaction, so a double-click, a retried webhook or two admins acting at once all end in a single payout. Tests fire concurrent releases at one milestone and assert exactly one.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/release-dark.svg">
  <img alt="Releasing a milestone: a release request carries an idempotency key. One database transaction checks the current state and stops if it's already released, appends entries to the ledger, and marks the milestone released. A queue-backed payout worker, safe to retry, then pays out." src="./assets/release-light.svg" width="100%">
</picture>

[Read the case study →](https://www.kachicelestine.com/work/proworkman)

### LLM generation that survives a provider outage

**Cver AI** · Anthropic and OpenAI APIs, SSE, AWS ECS, Kafka

Generation runs through one pipeline across two providers, with exponential backoff and circuit breakers, so a failing provider is cut off instead of failing the user's request. Output streams to the browser over SSE, and long-running work goes to Kafka-backed workers, off the request path. Content-generation failures fell from 8% to under 0.5%.

[Read the case study →](https://www.kachicelestine.com/work/cver-ai)

### AI search that can't break search

**ProWorkMan** · LLM structured output, rule-based fallback

A one-line request becomes a short brief, matched to one of 69 services. The model's output is checked against the real service list before anyone sees it. If the model times out or returns something invalid, a rule-based matcher answers instead, and the page labels which one did, so a bad match can be traced to its source.

### A faster merchant dashboard

**Airwallex** (contract) · React, React Query

React UI for a dashboard serving 100k+ merchants: multi-currency wallets, FX conversions and payment workflows. Reworking data fetching with React Query and pagination cut the transactions view's time to interactive from 4.3 s to 1.9 s.

## How I work

- **Build the foundation before the features.** Architecture, CI/CD and observability come first, so the product grows on top of them instead of around them.
- **Design for the failure, not the demo.** Every dependency gets a fallback, and anything that moves money is safe to retry.
- **Make the safe way the fast way.** Review checklists, CI and zero-downtime deploys are the default path, so reviews get shorter, not longer.
- **Grow the engineers around me.** Design reviews, code review and pairing, toward engineers who own features end to end.

## Tools I reach for

TypeScript · Node.js · Go · React · Next.js · PostgreSQL · AWS (ECS, S3, queues) · Kafka · Anthropic and OpenAI APIs · GitHub Actions · Vitest · Playwright

## In public

- **[Charge Success Platform](https://github.com/kachicelestine/charge-success-platform)**: an OCPP gateway and Kafka pipeline that measures whether EV drivers actually get a charge, next to the uptime chargers report. It relays every message before recording it, so analytics never hold up a charge. Each run replays the stored messages and compares every attempt with the live result. Simulated chargers so far. [Case study](https://www.kachicelestine.com/work/charge-success-platform).
- **[task-scheduler-go](https://github.com/kachicelestine/task-scheduler-go)**: a distributed task scheduler in Go on PostgreSQL, with leader election, leases, fencing tokens, retries and a dead-letter queue. A chaos test kills and pauses leaders and workers, then checks every guarantee from the data. The benchmarks traced the throughput ceiling to PostgreSQL's `NOTIFY` commit lock, not the disk, and the fix roughly doubled it.
- **[Lychee](https://github.com/kachicelestine/lychee)**: a social-commerce marketplace on Next.js 16 and PostgreSQL, in 16 bounded contexts. Stablecoin checkout with escrow on a double-entry ledger, where every money movement is keyed to its cause and posts once. Concurrency tests against real Postgres found a payout double-spend, now fixed.
- **[Motion Lab](https://github.com/kachicelestine/animation-and-motion)**: the web animation stack, branch by branch, in 112 runnable demos, from CSS and WAAPI to Canvas, WebGL and WebGPU.

Most of my production work lives in private company repositories. The [case studies](https://www.kachicelestine.com/#work) cover the architecture and the decisions behind it, and I'm glad to go deeper on any of it.
