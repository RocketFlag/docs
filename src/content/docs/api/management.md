---
title: Management API
description: Read and change flags from the CLI, scripts, and CI with a bearer token. List projects, inspect credentials, and list, get, create, and patch flags over HTTPS.
---

The Management API lets the [RocketFlag CLI](/dev/cli-and-mcp/), a deploy pipeline, or an internal tool read and change feature flags over HTTPS. It is small and flat: four flag endpoints, one projects endpoint, one introspection endpoint, one session revocation endpoint, and two local-evaluation endpoints, with JSON in and JSON out.

:::caution[Preview]
API tokens and this API are a first iteration. They are marked **Preview** in the console and may change as we learn how teams use them. The changelog lists every change.
:::

It is separate from the [Evaluation API](/dev/api-reference/), which your applications call to ask "is this flag on for this user?". The Management API changes what the answer is going to be.

## Base URL

```text
https://api.rocketflag.app
```

Every REST route lives under `/api/v1`. RocketFlag also hosts a stateless Streamable HTTP Model Context Protocol (MCP) endpoint at `POST /mcp/v1`.

| Method and path | What it does | Required permission |
| :--- | :--- | :--- |
| `GET /api/v1/token` | Describes the project API token (`rf_...`) or user CLI session (`rfu_...`) you are calling with | `read` |
| `GET /api/v1/projects` | Lists the projects accessible to the calling credential | `read` |
| `POST /api/v1/session/revoke` | Revokes the calling user CLI session (`rfu_...`) | user session |
| `GET /api/v1/flags` | Lists the project's flags | `read` |
| `GET /api/v1/flags/{id}` | Returns one flag | `read` |
| `POST /api/v1/flags` | Creates a flag | `write` |
| `PATCH /api/v1/flags/{id}` | Changes a flag's state | `write` |
| `GET /api/v1/snapshot` | Returns a project evaluation snapshot (`ETag` / `304`) | `read` (`rf_...` project token only) |
| `POST /api/v1/snapshot/hits` | Reports aggregated local-evaluation hit counts | `read` (`rf_...` project token only) |
| `POST /mcp/v1` | Stateless Streamable HTTP MCP server for AI coding assistants | `read` (tool-dependent, `rf_...` only) |

There is no delete, no rename, and no way to edit a flag's description or tags through the API. Those stay in the console. Audience definitions are also managed in the console: the API only lets you attach or detach an audience on a flag with `audienceId`.

---

## Auth

Send a bearer credential in the `Authorization` header on every request:

```bash
curl https://api.rocketflag.app/api/v1/flags \
  -H "Authorization: Bearer $ROCKETFLAG_TOKEN"
```

The Management API accepts two types of bearer credentials:

1. **Project API tokens (`rf_...`):** Created in the console under **Project > Tokens** on organisation projects (**Teams and Enterprise plans**, or an active Teams trial). A project API token belongs to a single project, so you do not need to pass a project ID header: the token decides which project you are talking to. Designed for CI/CD pipelines, headless scripts, and the hosted MCP server (`https://api.rocketflag.app/mcp/v1`).
2. **User CLI session tokens (`rfu_...`):** Minted when a developer signs in with `rocketflag login` and confirms in the browser (**available on all plans**: Free, Pro, Teams, and Enterprise). A user session represents your signed-in RocketFlag account across all of your personal and organisation projects, lasts for **7 days**, and can be revoked at any time from **My Account > CLI Sessions** in the console or by running `rocketflag logout` (`POST /api/v1/session/revoke`).

### Selecting a project (`X-RocketFlag-Project`)

- **With a user CLI session (`rfu_...`):** Because a user account can access multiple personal and organisation projects, every call to `/api/v1/flags*` must include the `X-RocketFlag-Project: <projectId>` header to name the target project. Omitting it returns `400 Missing project`. You can discover accessible project IDs with `GET /api/v1/projects` (or `rocketflag projects list`).
- **With a project API token (`rf_...`):** The token is already bound to a single project, so `X-RocketFlag-Project` is not required. Passing an `X-RocketFlag-Project` header that conflicts with the token's project returns `400 Invalid request`.

```bash
curl https://api.rocketflag.app/api/v1/flags \
  -H "Authorization: Bearer $ROCKETFLAG_USER_SESSION" \
  -H "X-RocketFlag-Project: Pj2cV8yN4bRk7ZsD1qXm"
```

### Project API tokens (`rf_...`)

Each project API token has:

| Setting | Meaning |
| :--- | :--- |
| **Permission** | `read` can call the `GET` routes. `write` can also create and patch flags. |
| **Environments** | Optional. On a multi-environment project you can limit a token to specific environments (such as `staging` only) using checkboxes, or choose **All** for all environments. The limit is stored by environment name, so renaming an environment does not update tokens limited to it: their requests for that environment are refused until you revoke them and create new ones. The console marks the stale name on the token's page. |
| **Expiry** | Optional. A token with an expiry stops working after that time. |

Project API tokens are available on the **Teams and Enterprise plans**, and to organisations on an active Teams trial. If the organisation moves to a plan without it, or a trial ends, calls with an `rf_...` token return `402` until it is back on Teams or Enterprise. The same applies while the organisation's subscription has lapsed, for example over an unpaid invoice: every call with a project token, reads included, returns `402` until the subscription is back in good standing. Tokens do not need to be recreated afterwards. In the console, an organisation below Teams can still see its existing tokens on **Project > Tokens**, read-only: it cannot create or rotate them there (revoking an existing token remains permitted to allow neutralising leaked credentials).

#### Creating and managing project tokens

- **Where.** Project tokens belong to organisation projects. A personal project cannot have `rf_...` tokens (use `rocketflag login` with a user session instead).
- **Who.** An Editor, Admin, or Owner can create a token. Revoking or rotating a token is open to the person who created it and to any Admin.
- **Permission.** The creation dialog requires an explicit choice between **Read** (read-only queries) and **Write** (create, toggle, and patch flags) before creating a token. Neither is pre-selected by default, preventing accidentally generating a read-only token when configuring developer tools or deployment scripts.
- **Environments.** On a multi-environment project, the creation dialog offers a checkbox for each environment label plus an **All** checkbox. **All** is ticked by default and gives access to all environments (including future ones). Unticking **All** allows you to select one or more specific environments.
- **Expiry.** The console offers Never, 30 days, 90 days, and 365 days. A token can last at most 365 days.
- **Limit.** A project can have at most 50 active tokens. An expired token that has not been revoked still uses a slot, so revoke tokens you no longer need.
- **Activity.** Each token has its own page in the console. It shows when the token was last used, its recent activity, and any recent denials.
- **Lifecycle & deletion.** Revoking a token takes effect within about a minute. Deleting a project or organisation immediately revokes all associated tokens and purges their denial history; subsequent requests using them return `401 Unauthorized` (`Token revoked`). If a user account is deleted, tokens they created for an organisation are preserved with creator details anonymised.

### User CLI sessions (`rfu_...`)

- **Plan availability.** Available on **every plan** (Free, Pro, Teams, and Enterprise), across personal projects, shared personal projects, and organisation projects.
- **Role-based project access.** Reads (`GET /api/v1/flags*`) require `Viewer` or higher on organisation projects, or owner/collaborator access on personal projects. Writes (`POST /api/v1/flags` and `PATCH /api/v1/flags/{id}`) require `Contributor`, `Editor`, `Admin`, or `Owner` on organisation projects, or owner/collaborator access on personal projects. If the user has no access to the project named in `X-RocketFlag-Project`, the API returns `404 Not found`; if a `Viewer` attempts a write, it returns `403 Insufficient permission`.
- **Plan and billing gates on writes.** If an organisation's trial has expired or its subscription is write-locked, flag writes on that organisation's projects return `402 Payment required`. Attaching or changing a non-empty `audienceId` on a flag requires Teams or Enterprise eligibility on the project (`402 Payment required` on Free or Pro), while detaching (`null`) or keeping the existing `audienceId` is permitted on any plan.
- **Audit attribution.** Flag creations and state changes made with an `rfu_...` user session record the user's email and display name in the project's audit log.

| Status | Cause |
| :--- | :--- |
| `401` | The header is missing or malformed, or the token or CLI session is unknown, revoked, or expired. |
| `402` | For `rf_...` tokens: the organisation is not on the Teams or Enterprise plan (or an active Teams trial), or its subscription has lapsed. For `rfu_...` user sessions: the target organisation is write-locked on a write request, or a write attaches an `audienceId` on a project without Teams eligibility. |

```json
{
  "error": "Missing bearer token",
  "detail": "Send Authorization: Bearer rf_... with a token created in the console",
  "docs": "https://docs.rocketflag.app/api/management#auth"
}
```

:::note
Revoking a project token takes effect within about a minute, because the API caches token lookups for up to 60 seconds. If you suspect a leak, revoke first and investigate after.
:::

---

## Token

`GET /api/v1/token` describes the credential that made the request. Use it at the top of a script to fail early if a credential cannot do what you need.

### With a project API token (`rf_...`)

```bash
curl https://api.rocketflag.app/api/v1/token \
  -H "Authorization: Bearer $ROCKETFLAG_TOKEN"
```

```json
{
  "kind": "token",
  "id": "Tk6eW3hB9uLa1NxQ5oSd",
  "name": "GitHub Actions",
  "project": {
    "id": "Pj2cV8yN4bRk7ZsD1qXm",
    "name": "Storefront",
    "environments": ["staging", "production"]
  },
  "permission": "write",
  "environments": ["staging"],
  "expiresAt": 1798675200000,
  "createdBy": "usr_a1b2c3d4",
  "createdByName": "Alex Rivera"
}
```

| Field | Notes |
| :--- | :--- |
| `kind` | `"token"` for a project API token (`rf_...`), or `"user"` for a user CLI session (`rfu_...`). |
| `project.environments` | The project's configured environment labels (`string[]`) on a multi-environment project, or `[]` on a single-environment project, alongside top-level `environments` which lists the token's own environment restriction. Never `null`. |
| `permission` | `read` or `write`. |
| `environments` | The environments the project token is limited to (`string[]`). An empty array (`[]`) means the token is unrestricted and can access every environment. Never `null`. |
| `expiresAt` | Unix time in milliseconds. `0` means the token never expires. |
| `createdBy` | Optional user ID of the member who created the token (`omitempty`). |
| `createdByName` | Optional display name of the member who created the token (`omitempty`). |

### With a user CLI session (`rfu_...`)

When called with an `rfu_...` user session, `GET /api/v1/token` returns `kind: "user"`, the session ID, device name (`name`), 7-day expiry (`expiresAt`), and `user` details. If you also pass `X-RocketFlag-Project: <projectId>` for a project the user can access, the response includes `project` and the user's effective `permission` (`read` or `write`) on that project:

```bash
curl https://api.rocketflag.app/api/v1/token \
  -H "Authorization: Bearer $ROCKETFLAG_USER_SESSION" \
  -H "X-RocketFlag-Project: Pj2cV8yN4bRk7ZsD1qXm"
```

```json
{
  "kind": "user",
  "id": "Cs8kP2mV9xLq4NwR1tYz",
  "name": "dev-laptop",
  "expiresAt": 1794643200000,
  "user": {
    "id": "usr_9xK3mV2pLq8N",
    "email": "alex@example.com",
    "name": "Alex Rivera"
  },
  "project": {
    "id": "Pj2cV8yN4bRk7ZsD1qXm",
    "name": "Storefront",
    "environments": ["dev", "test", "prod"]
  },
  "permission": "write"
}
```

---

## Projects

`GET /api/v1/projects` lists the projects accessible to the calling credential.

- **With a user CLI session (`rfu_...`):** Returns all personal projects, shared personal projects, and organisation projects where the user has at least `Viewer` access, sorted by organisation name and then project name.
- **With a project API token (`rf_...`):** Returns a single-element array containing the project the token belongs to.

```bash
curl https://api.rocketflag.app/api/v1/projects \
  -H "Authorization: Bearer $ROCKETFLAG_TOKEN"
```

```json
{
  "projects": [
    {
      "id": "Pj9xK3mV2pLq8NwR4tYz",
      "name": "Side Project",
      "organisationId": "",
      "organisationName": "",
      "environments": [],
      "permission": "write"
    },
    {
      "id": "Pj2cV8yN4bRk7ZsD1qXm",
      "name": "Storefront",
      "organisationId": "Org7mK2pV9xLq4NwR1tY",
      "organisationName": "Acme Corp",
      "environments": ["dev", "test", "prod"],
      "permission": "write"
    }
  ]
}
```

| Field | Notes |
| :--- | :--- |
| `id` | The project ID (`20` characters). Pass this in `X-RocketFlag-Project` when calling `/api/v1/flags*` with a user CLI session. |
| `name` | Human-readable project name. |
| `organisationId` | Organisation ID, or `""` for a personal project. |
| `organisationName` | Organisation display name, or `""` for a personal project. |
| `environments` | Configured environment labels (`string[]`) on a multi-environment project, or `[]` on a single-environment project. |
| `permission` | Effective permission for the caller on that project: `"read"` or `"write"`. |

---

## Revoke session

`POST /api/v1/session/revoke` immediately revokes the active `rfu_...` user CLI session and returns `204 No Content` with an empty body. This is the endpoint called by `rocketflag logout`.

```bash
curl -X POST https://api.rocketflag.app/api/v1/session/revoke \
  -H "Authorization: Bearer $ROCKETFLAG_USER_SESSION"
```

Calling `POST /api/v1/session/revoke` with a project API token (`rf_...`) returns `400 Invalid request` (project API tokens are managed in the console under **Project > Tokens**).

---

## List

`GET /api/v1/flags` returns every flag in the target project. (When calling with an `rfu_...` user CLI session, include `-H "X-RocketFlag-Project: <projectId>"`.)

```bash
curl https://api.rocketflag.app/api/v1/flags \
  -H "Authorization: Bearer $ROCKETFLAG_TOKEN"
```

Add `?name=` to filter to flags whose name matches exactly, or `?creator=` to filter by creator (`me` for the token owner or signed-in CLI user, a creator's display name substring, or a creator user ID):

```bash
curl "https://api.rocketflag.app/api/v1/flags?name=new-checkout&creator=me" \
  -H "Authorization: Bearer $ROCKETFLAG_TOKEN"
```

```json
{
  "flags": [
    {
      "id": "Zt4nQ8wK2mVx7LpB3hYc",
      "name": "new-checkout",
      "description": "Gate the new checkout flow",
      "tags": ["payments"],
      "kind": "flag",
      "enabled": true,
      "trafficPercentage": 50,
      "cohorts": ["beta-testers"],
      "audienceId": null,
      "createdBy": "u1a2b3c4",
      "createdByName": "Sarah Chen",
      "createdViaApi": true,
      "createdAt": 1790726000000,
      "updatedAt": 1790726400000
    }
  ]
}
```

The list is always an object with a `flags` array, and the array is `[]` when nothing matches, never `null`. An environment-restricted token still lists every flag, but on a multi-environment project, each flag's `environments` map is filtered to the token's environment scope.

### The flag representation

Every endpoint that returns a flag uses the same shape. `id`, `name`, `tags` (always an array, `[]` when empty), `kind`, `createdAt` and `updatedAt` are always present. `kind` is `flag` for a single-environment project and `groupflag` for a multi-environment one. Optional management metadata includes `description`, `createdBy` (creator user ID), `createdByName` (creator display name), and `createdViaApi` (`true` when created using an `rf_...` project API token). Unauthenticated public evaluation endpoints (`/v1/flags/*`) and local-evaluation snapshots (`/api/v1/snapshot`) never include creator or prose metadata. Then the state comes in one of two forms.

**Flat.** A single flag, or a group flag fetched with `?env=`, carries its state at the top level:

| Field | Type | Notes |
| :--- | :--- | :--- |
| `enabled` | boolean | The master switch. |
| `trafficPercentage` | integer | 0 to 100. |
| `cohorts` | array of strings | Always an array. `[]` when there are none. |
| `audienceId` | string or `null` | The [audience](/guides/audiences/) applied to the flag, or `null` for everyone. |
| `environment` | string | Only on a group flag fetched with `?env=`: the environment you asked for. |

**With `environments`.** A group flag fetched without `?env=` carries one entry per environment and no flat state:

```json
{
  "id": "Gp9rS5dH1jXe6UaM0fTw",
  "name": "new-checkout",
  "tags": [],
  "kind": "groupflag",
  "environments": {
    "production": {
      "enabled": false,
      "trafficPercentage": 0,
      "cohorts": [],
      "audienceId": null,
      "updatedAt": 1790730000000
    },
    "staging": {
      "enabled": true,
      "trafficPercentage": 100,
      "cohorts": ["qa-team"],
      "audienceId": "k3j9x2m7q1pz",
      "updatedAt": 1790730000000
    }
  },
  "createdAt": 1790720000000,
  "updatedAt": 1790730000000
}
```

`environments` is always present on this shape, as `{}` for a project that has no environments yet. When called with an environment-restricted token, `environments` contains only the environments within the token's allowed scope. Each environment's `updatedAt` is currently the flag's own `updatedAt`, so do not rely on it to tell you when one environment changed. For a group flag, the `cohorts` you read for an environment is the effective list: the environment's own override if it has one, otherwise the flag-wide list.

---

## Get

`GET /api/v1/flags/{id}` returns one flag.

```bash
curl https://api.rocketflag.app/api/v1/flags/Gp9rS5dH1jXe6UaM0fTw \
  -H "Authorization: Bearer $ROCKETFLAG_TOKEN"
```

For a group flag, add `?env=` to get one environment as a flat flag:

```bash
curl "https://api.rocketflag.app/api/v1/flags/Gp9rS5dH1jXe6UaM0fTw?env=staging" \
  -H "Authorization: Bearer $ROCKETFLAG_TOKEN"
```

```json
{
  "id": "Gp9rS5dH1jXe6UaM0fTw",
  "name": "new-checkout",
  "tags": [],
  "kind": "groupflag",
  "environment": "staging",
  "enabled": true,
  "trafficPercentage": 100,
  "cohorts": ["qa-team"],
  "audienceId": "k3j9x2m7q1pz",
  "createdAt": 1790720000000,
  "updatedAt": 1790730000000
}
```

Passing `?env=` on a single-environment project is a `400` that tells you to drop the parameter. An unknown environment is a `400` that lists the valid ones. Passing an environment that the token is not permitted to use is a `403` ([Environment not permitted](#security)). A flag id that does not exist, or that belongs to another project, is a `404`, and the two cases look identical on purpose.

---

## Create

`POST /api/v1/flags` creates a flag. It needs `write` permission. The body depends on the project type.

**Single-environment project.** Put the state at the top level. Only `name` is required:

```bash
curl -X POST https://api.rocketflag.app/api/v1/flags \
  -H "Authorization: Bearer $ROCKETFLAG_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "new-checkout",
    "description": "Redesigned checkout flow",
    "tags": ["checkout"],
    "enabled": false,
    "trafficPercentage": 0,
    "cohorts": ["beta-testers"]
  }'
```

**Multi-environment project.** Put the state inside `environments`, keyed by environment name. Any environment you leave out starts disabled at 0% with no cohorts, and `{}` is a valid value for an environment that should take those defaults:

```bash
curl -X POST https://api.rocketflag.app/api/v1/flags \
  -H "Authorization: Bearer $ROCKETFLAG_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "new-checkout",
    "environments": {
      "staging": { "enabled": true, "trafficPercentage": 100 },
      "production": {}
    }
  }'
```

A successful create returns `201` and the new flag in the [standard representation](#the-flag-representation). Sending flat state to a multi-environment project, or `environments` to a single-environment one, is a `400` that names the fix. Problems in the body are all reported together, each naming its path, for example `environments.staging.trafficPercentage must be a whole number between 0 and 100`.

`audienceId` is optional. Absent or `null` means no audience. An id that is not one of the project's audiences is a `400`.

The API has no endpoint that lists audiences. To find an audience's id, open the **Audiences** tab in the console or edit the audience, where each audience displays its id with a copy button.

:::note
A token restricted to some environments can still create flags, but a body that sets state for an environment outside its list is refused with `403`. In the response, the created flag's `environments` map is filtered to the token's permitted environments.
:::

---

## Patch

`PATCH /api/v1/flags/{id}` changes a flag's state. It needs `write` permission. For a group flag you must say which environment with `?env=`.

```bash
curl -X PATCH "https://api.rocketflag.app/api/v1/flags/Zt4nQ8wK2mVx7LpB3hYc" \
  -H "Authorization: Bearer $ROCKETFLAG_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"enabled": true}'
```

```json
{
  "changed": true,
  "flag": {
    "id": "Zt4nQ8wK2mVx7LpB3hYc",
    "name": "new-checkout",
    "tags": [],
    "kind": "flag",
    "enabled": true,
    "trafficPercentage": 50,
    "cohorts": ["beta-testers"],
    "audienceId": null,
    "createdAt": 1790720000000,
    "updatedAt": 1790733600000
  }
}
```

### Merge patch rules

The body is a merge patch. The rules are the same for every key:

- A key that is present **replaces** the stored value.
- A key that is absent is **left alone**.
- The accepted keys are `enabled`, `trafficPercentage` (a whole number from 0 to 100), `cohorts` (an array of strings) and `audienceId`.
- `null` is rejected for every key except `audienceId`.
- Unknown keys are rejected by name.

`cohorts` replaces the whole list, it does not append. Send `[]` to clear it:

```bash
curl -X PATCH "https://api.rocketflag.app/api/v1/flags/Zt4nQ8wK2mVx7LpB3hYc" \
  -H "Authorization: Bearer $ROCKETFLAG_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"cohorts": []}'
```

`audienceId` takes an audience id to attach it, and `null` to detach it so the flag applies to everyone again. See [Create](#create) for how to find an audience's id:

```bash
curl -X PATCH "https://api.rocketflag.app/api/v1/flags/Zt4nQ8wK2mVx7LpB3hYc" \
  -H "Authorization: Bearer $ROCKETFLAG_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"audienceId": null}'
```

On a group flag, `audienceId` is per environment, so the patch applies to the environment named in `?env=`. Also on a group flag, `cohorts` sets that environment's own override. Sending `cohorts: []` removes the override, and the environment goes back to inheriting the flag-wide list, so the response shows that inherited list.

A few consequences of how group flag cohorts work:

- The flag-wide cohort list cannot be set or read as such through the API. Create and patch only write per-environment overrides, and reads show the effective list.
- With no override set, sending cohorts equal to the inherited list changes nothing and does not create an override.
- While the flag-wide list is not empty, there is no way to say "this environment has no cohorts". An empty list always means "inherit".

### Changes that change nothing

If the patch leaves the flag exactly as it is, the response is `200` with `"changed": false` and the current flag. Nothing is written: no `updatedAt` bump, no audit entry. That makes a patch safe to repeat, so a pipeline can set the desired state on every run without noisy history.

### Validation errors

Every problem in a body is reported at once, joined with `; `. An unknown key:

```bash
curl -X PATCH "https://api.rocketflag.app/api/v1/flags/Zt4nQ8wK2mVx7LpB3hYc" \
  -H "Authorization: Bearer $ROCKETFLAG_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"rollout": 25}'
```

```json
{
  "error": "Invalid request",
  "detail": "unknown field \"rollout\"",
  "docs": "https://docs.rocketflag.app/api/management#patch"
}
```

A `null` where it is not allowed, and an out of range percentage, in one response:

```json
{
  "error": "Invalid request",
  "detail": "\"enabled\" cannot be null; \"trafficPercentage\" must be a whole number between 0 and 100",
  "docs": "https://docs.rocketflag.app/api/management#patch"
}
```

A `PATCH` with an empty body, or a body with no keys such as `{}`, is refused so a typo cannot pass as a successful no-op:

```json
{
  "error": "Invalid request",
  "detail": "no fields to update; send at least one of enabled, trafficPercentage, cohorts, audienceId",
  "docs": "https://docs.rocketflag.app/api/management#patch"
}
```

The "request body is empty; send a JSON object" detail applies only to `POST /api/v1/flags`, where a body is always required.

An `audienceId` that does not exist on the project is a `400` with the detail `Audience "a1b2c3d4e5f6" does not exist on this project`.

---

## MCP

RocketFlag serves a stateless Model Context Protocol (MCP) endpoint over Streamable HTTP at `POST /mcp/v1`, authenticated with the same bearer tokens (`Authorization: Bearer rf_...`) as the REST API. It is designed for AI coding assistants such as Claude Code, Cursor, and Antigravity.

Send JSON-RPC 2.0 requests to `POST /mcp/v1`. Calling `/mcp/v1` with `GET` or `DELETE` returns `405 Method Not Allowed` with `Allow: POST, OPTIONS`.

```bash
curl -X POST https://api.rocketflag.app/mcp/v1 \
  -H "Authorization: Bearer $ROCKETFLAG_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/list"
  }'
```

Supported JSON-RPC methods:

- `initialize`: Negotiates protocol version (`2025-03-26`) and returns server capabilities.
- `ping`: Health-check returning `{}`.
- `tools/list`: Lists available management tools and their input schemas.
- `tools/call`: Executes a management tool.
- Notifications (requests without an `id`, such as `notifications/initialized`) receive `202 Accepted` with an empty body.

The hosted MCP server exposes six management-plane tools:

| Tool | Token permission | Description |
| :--- | :--- | :--- |
| `whoami` | `read` | Inspects the active token, project ID and mode, allowed environments, stale-environment warnings, and optional token creator metadata (`createdBy`, `createdByName`). Call this first. |
| `list_flags` | `read` | Lists all flags in the project, optionally filtered by exact flag name (`name`) or creator (`creator`: `me`, creator display name, or user ID). |
| `get_flag` | `read` | Fetches a flag by ID (`id`), optionally projected to a specific environment (`env`). |
| `create_flag` | `write` | Creates a new flag. Accepts top-level properties on single-environment projects or an `environments` map on multi-environment projects. |
| `update_flag` | `write` | Updates a flag's state (`enabled`, `trafficPercentage`, `cohorts`, `audienceId`). Requires `env` on multi-environment projects. |
| `toggle_flag` | `write` | Toggles or explicitly sets `enabled`. Requires `env` on multi-environment projects. |

For client setup instructions (Claude Code, Cursor, Antigravity) and full tool schemas, see the [CLI & MCP Server reference](/dev/cli-and-mcp/#mcp-server-httpsapirocketflagappmcpv1).

---

## Errors

Every error from `/api/v1` and `/mcp/v1` has the same body:

| Field | Meaning |
| :--- | :--- |
| `error` | A short title. Stable enough to branch on. |
| `detail` | What went wrong and, where possible, how to fix it. Written for people, so log it rather than parse it. |
| `docs` | A link to the section of this page that explains the failure. |

```json
{
  "error": "Not found",
  "detail": "No flag with that id in this project",
  "docs": "https://docs.rocketflag.app/api/management#get"
}
```

| Status | When | Where to look |
| :--- | :--- | :--- |
| `400` | The body or query failed validation (every problem is listed), a patch is empty or has an unknown or null key, `X-RocketFlag-Project` is missing on a user CLI session request or conflicts with a project token, or the request does not fit the project type (missing or unneeded `env`, unknown environment). | [Auth](#auth), [Patch](#patch), [Create](#create) |
| `401` | Missing, malformed, unknown, revoked, or expired token or user CLI session. | [Auth](#auth) |
| `402` | For `rf_...` project tokens: the organisation is not on the Teams or Enterprise plan (or an active Teams trial), or its subscription has lapsed. For `rfu_...` user sessions: the organisation is write-locked on a write request, or a write attaches an `audienceId` on a project without Teams eligibility. | [Auth](#auth) |
| `403` | A read-only token or `Viewer` user on a write route, an environment outside a project token's list, or calling `/mcp/v1` or `/api/v1/snapshot*` with an `rfu_...` user CLI session. The detail names the environment, permission, or token requirement. | [Security](#security) |
| `404` | No such flag, or it belongs to another project (or a project the user cannot access). Also any path under `/api/v1` or `/mcp/v1` that does not exist. | [Get](#get) |
| `405` | Calling `/mcp/v1` with an unsupported method (e.g. `GET` or `DELETE`). Supported methods are `POST` and `OPTIONS`. | [MCP](#mcp) |
| `413` | The request body is larger than 1 MiB. | [Create](#create), [Patch](#patch), [MCP](#mcp) |
| `429` | Too many requests, or too many failed authentication attempts. | [Rate limits](#rate-limits) |
| `500` | Something unexpected on our side. Retry, and contact support if it persists. | [Errors](#errors) |

A `403` for an environment looks like this:

```json
{
  "error": "Environment not permitted",
  "detail": "This token cannot use the \"production\" environment. It is limited to: staging",
  "docs": "https://docs.rocketflag.app/api/management#security"
}
```

And for a read-only token trying to write:

```json
{
  "error": "Insufficient permission",
  "detail": "This token has read permission. This endpoint needs a token with write permission",
  "docs": "https://docs.rocketflag.app/api/management#security"
}
```

---

## Local evaluation

Server SDKs can fetch an entire project's evaluation configuration in one request and report aggregated hit counts back to RocketFlag. Both endpoints require a **project API token (`rf_...`)** (interactive `rfu_...` CLI sessions are rejected with `403`).

### `GET /api/v1/snapshot`

Returns a deterministic JSON snapshot of the project's flags, effective cohorts, and audience snapshots, along with a strong SHA-256 `ETag` and `Cache-Control: no-store`. Send `If-None-Match` on subsequent polls to receive `304 Not Modified` when nothing has changed.

- Optional `?env=<name>` projects multi-environment group flags to a single environment (enforcing token environment restrictions). Single-environment projects reject `?env=` with `400`.

### `POST /api/v1/snapshot/hits`

Ingests aggregated hit counts from local-evaluation SDKs into the same BigQuery and Firestore hit batchers used by the Evaluation API:

```json
{
  "entries": [
    { "flagId": "flag_123", "environment": "prod", "hits": 420, "decisionTrue": 105 }
  ]
}
```

- Up to 500 entries per request (`1 <= hits <= 10000000`, `0 <= decisionTrue <= hits`). Unknown or recently deleted flag IDs are skipped gracefully (`{ "accepted": N, "skipped": M }`).

---

## Rate limits

There are two limits, and a healthy script will not notice either.

- **600 requests per minute per IP address**, applied before the request reaches the API. A CI fleet behind one NAT shares this budget. A request over the limit gets a plain `429` with no JSON envelope, because it is refused at the edge.
- **20 failed authentication attempts per minute per IP address**, for requests that send no token, a malformed token, or a token or session that does not exist. After that the API answers `429` with the envelope and the detail `Wait a minute before retrying`. A valid credential that is merely misconfigured (wrong permission, revoked, wrong environment) does not count towards this, so a bad pipeline cannot lock itself out. While an IP address is limited, every request from it gets `429`, including requests with a valid token. The window is a fixed 60 seconds from the first failure, counted separately on each server instance.

On a `429`, wait a minute and retry. Do not loop faster.

---

## Security

A `403` means the credential is real but may not do what you asked. The usual causes are a `read` token (or `Viewer` role) on a write route, an `?env=` outside a project token's environment list, and a create body that sets state for an environment the token may not change, for example the detail `This token cannot change the "production" environment` with the title `Forbidden`.

- **The secret is shown once.** RocketFlag stores only a SHA-256 hash of a project token or user CLI session secret. Copy the `rf_...` value when you create a project token and put it straight into your CI secret store. If you lose it, create a new token (or run `rocketflag login` again for a user session).
- **Keep it out of URLs.** Always send the credential in the `Authorization` header. A secret in a query string ends up in logs, proxies, and shell history.
- **Use the least access that works.** For CI and automation, a `read` project token is enough for anything that only checks state, and a pipeline that only touches staging should have a token limited to `staging`.
- **Rotate and revoke from the console.** For project tokens, rotating creates a replacement with the same name, permission, environments, and expiry, and revokes the original under **Project > Tokens**. For user CLI sessions, revoke active sessions from **My Account > CLI Sessions** or run `rocketflag logout`. Deleting a project or organisation immediately revokes all associated project tokens and purges their denial history.
- **Denials are reported.** When a real project token is refused (revoked, expired, wrong permission, or an environment it may not use), the attempt is recorded on the token's page in the console, and the token's creator and the organisation's owners get an email, at most once per token per 24 hours. A sudden denial usually means a pipeline was edited or a secret leaked, so it is worth a look.
- **Every change is audited.** Writes made with a project token appear in the audit log as `token:<id>` with the token's name. Writes made with a user CLI session appear under the user's email and display name.
- **Do not call it from a browser.** The Management API can change production flags. Keep tokens in server-side code and CI secrets, never in a frontend bundle. For client-side flag checks, use the [Evaluation API](/dev/api-reference/), which needs no secret.

### CORS

The API answers cross-origin requests from any origin (`Access-Control-Allow-Origin: *`, without credentials). It allows `GET`, `POST`, `PATCH` and `OPTIONS`, and the `Content-Type`, `Content-Length`, `Accept-Encoding`, `Authorization`, `X-RocketFlag-Client`, `X-RocketFlag-Project`, `Mcp-Session-Id`, and `Mcp-Protocol-Version` request headers. Preflight `OPTIONS` requests on `/api/v1` and `/mcp/v1` are answered without a token. That means a browser can technically call the API, which can be handy for an internal tool. It also means any page that holds a token exposes it to everyone who can open that page, so only do this where you fully trust every viewer.
