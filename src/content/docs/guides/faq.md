---
title: FAQ & Troubleshooting
description: Answers to common questions and fixes for common issues.
---

### My flag returns `404 Not Found`. Why?

A `404` from the evaluation API means one of:

- The **Flag ID is wrong**: copy it again from the flags table in the [console](https://console.rocketflag.app).
- The flag is a **Group (Multi-Environment) Flag** and you didn't pass `env`, or the `env` value doesn't match a defined environment label. The `env` parameter is **case-sensitive**. See [Group Flags](/guides/group-flags/).

### I renamed an environment and now I get `404`.

Environment labels are matched exactly. If you rename a label in the console, update the `env` parameter in your application code to match. See [Environment Management](/guides/environment-management/#important-renaming-environments).

### My cohort request returns `400 Bad Request`.

The `cohort` value contained characters that weren't URL-encoded (a common culprit is `+`). Always URL-encode cohort values before sending them. The SDKs handle this for you. See the [API Reference](/dev/api-reference/).

### The same user sometimes sees the feature and sometimes doesn't.

Percentage rollouts are **sticky**, but only when RocketFlag has a key to bucket on. Send a stable identifier as `targetingKey` (or `cohort`) on every evaluation request and a user keeps the same result across requests and across environments. If you send neither, every request is an independent random roll, which is the usual cause of a flickering feature. The SDKs send `targetingKey` when you include it in the context. See [Sticky rollouts](/guides/feature-flags/#sticky-rollouts).

Also check that the identifier really is stable: a value that changes per session, such as an anonymous session ID that resets, gives a different bucket each time. If you need certain people always on, add them to **Always on for** ([Cohorts](/guides/feature-flags/#targeting-with-cohorts)).

### My audience doesn't match.

Audience matching is exact and case-sensitive, and an attribute that is not sent never matches, not even **is not one of**. Use the **Try it** panel in the audience editor to paste your query string and see which rule matched. Also confirm the attribute key is spelled the same in your code (keys are case-sensitive) and that it is not one of the reserved keys `cohort`, `env` or `targetingKey`. See [Audiences](/guides/audiences/).

### My analytics numbers look behind.

Analytics are processed in batches. Usage counts update frequently, but there can be a delay of up to **10–15 minutes** before the latest hits appear in the charts. Analytics require the **Teams** tier or above. See [Analytics & Stats](/guides/analytics-and-stats/).

### Can I cache flag responses?

Yes. The [Node](/dev/node-sdk/#caching-responses), [React](/dev/react-sdk/#caching-notes--limitations), [Go](/dev/go-sdk/#caching-responses), and [Python](/dev/python-sdk/#caching-responses) SDKs support opt-in in-memory caching with a configurable TTL, keyed by flag ID and user context. Caching is off by default. On **Teams** and **Enterprise** plans, server SDKs (Node, Go, and Python) also support [Local Evaluation](/guides/local-evaluation/) for zero-latency in-memory evaluation from synced config snapshots.

### I don't see the Caretaker tab / analytics / audit logs / SAML SSO.

These are tier-gated:

- **Caretaker** (stale-flag detection) and **Analytics** require the **Teams** tier or above, on a project that belongs to an Organisation.
- **Audiences** require the **Teams** tier or above. An organisation below Teams can still see its existing audiences on the **Audiences** tab, read-only, but cannot create, edit or delete them. See [Audiences](/guides/audiences/).
- **Management API**, **API Tokens**, **CLI & MCP**, and **Local Evaluation** require the **Teams** tier or above.
- **Organisation-wide Audit Logs** and **SAML SSO** require the **Enterprise** tier.

See [Tiers](/guides/organisations-and-users/#tiers).

### Which SDK should I use?

- **React apps:** the [React SDK](/dev/react-sdk/) (provider + `useFlag` hook + `<Flag>` component).
- **Node.js / other JavaScript:** the [Node SDK](/dev/node-sdk/).
- **Go services:** the [Go SDK](/dev/go-sdk/).
- **Python services:** the [Python SDK](/dev/python-sdk/).
- **Anything else:** call the [API](/dev/api-reference/) directly; it's a single `GET` request.

### My question isn't here.

Reach out through the [RocketFlag](https://rocketflag.app) website; we'd love to help.
