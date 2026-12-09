---
title: Local Evaluation
description: Evaluate flags in memory with config snapshots, ETag refresh, and automatic hit reporting (Teams and Enterprise).
---

By default, RocketFlag server SDKs evaluate each flag with a fast remote `GET` request to `https://api.rocketflag.app/v1/flags/{id}` (with an optional in-memory TTL cache).

For server workloads that want zero-latency in-memory evaluation and resilience across transient network outages, the **Node.js**, **Go**, and **Python** SDKs support opt-in **local snapshot evaluation** on Teams and Enterprise plans.

### How it works

1. Your server configures the SDK with a `read` (or `write`) **project API token (`rf_...`)**.
2. On startup, the SDK fetches `GET /api/v1/snapshot` (optionally scoped with `?env=prod`) and indexes all flags, cohorts, and audience rules in memory.
3. Every 30 seconds (configurable), the SDK polls with `If-None-Match`. When nothing has changed, the API responds `304 Not Modified` with an empty body.
4. `getFlag` / `GetFlag` / `get_flag` evaluates locally in memory using the exact same FNV-1a 64-bit sticky bucketing and audience matcher as the RocketFlag Evaluation API.
5. By default, the SDK aggregates anonymous `{ flagId, environment, hits, decisionTrue }` counts and flushes them to `POST /api/v1/snapshot/hits` every 60 seconds (and on `close()`), so dashboard charts and Caretaker dormant detection keep working. Set `reportHits` / `ReportHits` / `report_hits` to `false` to opt out.

### Resilience behaviour

- **Transient errors (`5xx`, timeouts, `429`, or `402` from a lapsed trial):** The SDK keeps serving the last-known snapshot in memory and retries with exponential backoff.
- **Cold start before the first snapshot arrives:** By default (`fallbackToRemote: true`), calls evaluate through the public remote `GET` endpoint until the snapshot loads. Set `fallbackToRemote: false` to fail closed if no snapshot is ready, or pass `bootstrapSnapshot` for instant zero-network startup (option names follow each SDK's naming convention: see [Node SDK](/dev/node-sdk/#local-evaluation-teams), [Go SDK](/dev/go-sdk/#local-evaluation-teams), and [Python SDK](/dev/python-sdk/#local-evaluation-teams)).

### Security: server SDKs only

Project API tokens (`rf_...`) and config snapshots (which contain cohort lists and audience rules) belong exclusively in backend services. **Never embed a project token in browser or React bundles.** Client-side applications should continue using `@rocketflag/react-sdk` against the unauthenticated Evaluation API.
