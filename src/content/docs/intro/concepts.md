---
title: Concepts
description: Key terms and architectural concepts in RocketFlag.
---

Understanding these core concepts will help you get the most out of RocketFlag.

### Personal Projects vs Organisations

When you sign in for the first time without any projects or organisations, RocketFlag guides you through setting up an **Organisation** with a **14-day Teams trial** by default (no credit card required). You can also choose to start with a **personal project** (owned by just you). The free tier includes up to **3 personal projects**, which is ideal for side projects or solo work.

An **Organisation** is a shared workspace for working with a team. It's the top-level container for projects and people, and serves as your billing entity.
- **Roles:** Organisations support a five-tier role hierarchy: **Owner** (workspace & member control, organisation deletion), **Admin** (projects, members, sharing & billing), **Editor** (projects, tokens, and full flag & audience management including deletion), **Contributor** (create, edit, and toggle flags and audiences without deletion), and **Viewer** (read-only). See [Organisations & Users](/guides/organisations-and-users/#roles--permissions).
- **Tiers:** Personal/solo use is on the free **Solo** tier (up to 3 personal projects). Organisations start on a **14-day Teams trial** and use the **Teams** or **Enterprise** tiers (with unlimited seats on paid plans; Organisations do not have a free tier).
- **Team features:** Inviting members, the stale-flag [Caretaker](/guides/stale-flags/), analytics, organisation-wide audit logs, and enterprise SAML SSO require an Organisation (on the relevant tier).

A personal project can be [moved into an Organisation](/guides/projects-and-environments/#moving-a-project-into-an-organisation) at any time: your flag IDs stay the same, so nothing breaks in your code.

### Projects

A **Project** is a logical grouping of related feature flags. A project is either **personal** (owned by you) or owned by an **Organisation**. Projects come in two types:
1. **Single Environment:** A simple container for flags, often tied to a specific environment like "Production".
2. **Multi-Environment (Group Flags):** A more advanced project type that allows you to manage the same flag across multiple environments (e.g., Dev, Staging, Prod) within a single view.

### Feature Flags

A **Flag** is the core entity of the service. It represents a feature or a conditional path in your application.
- **Enabled:** A global toggle to turn the feature on or off.
- **Traffic Percentage:** Control the rollout by enabling the flag for a specific percentage of users (0-100%). Rollouts are sticky: send a stable `targetingKey` and the same user always gets the same answer. See [Sticky rollouts](/guides/feature-flags/#sticky-rollouts).
- **Cohorts (Always on for):** Target specific users or groups by providing a list of identifiers (emails, IDs, etc.). A cohort match is always on.
- **Audience:** Restrict the flag to requests whose attributes match a reusable [audience](/guides/audiences/).

### Group Flags (Multi-Env)

**Group Flags** are flags that exist across multiple environments. Each environment can have its own:
- Enabled status
- Traffic percentage
- Audience
- Environment-specific cohorts (which override global cohorts)

### Cohorts

**Cohorts** are lists of identifiers used for targeting. When you query a flag, you can provide a `cohort` parameter. If that value exists in the flag's cohort list, the flag will evaluate to `true` (if enabled), whatever the traffic percentage. In the console this list is labelled **Always on for**.

### Audiences

An **Audience** is a named set of rules over attributes such as `plan` or `region`, defined once per project and picked on any flag or environment. Rules are OR'd, the conditions inside a rule are AND'd, and matching is exact. Your application sends attributes as flat query parameters alongside `targetingKey`. See [Audiences](/guides/audiences/).

### Audit Logs

Every change to flags (creation, update, toggle, deletion) and organisation settings (member invitations, role updates, removals, organisation deletion) is recorded in the **Audit Logs**, providing a history of who changed what and when. When a user account is deleted, audit history is preserved with personal details anonymised.

### Caretaker (Stale & Dormant Flags)

The **Caretaker** automatically classifies each flag to help you find ones that are ready to retire:

- **Stale:** Fully rolled out and unchanged for more than **30 days** while still receiving high traffic.
- **Dormant:** Has received **no evaluations for 60+ days**.

Flagged flags get a **Caretaker** badge, and RocketFlag can generate a removal prompt for your AI coding agent to clean them out of your codebase. Caretaker is available on the **Teams** tier and above. See [Managing Stale Flags](/guides/stale-flags/) for the full workflow.

