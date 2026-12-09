---
title: Projects & Environments
description: Organising your flags into projects and environments.
---

Projects are the primary way to organise your feature flags in RocketFlag.

### Personal vs Organisation Projects

Every project is owned either by **you** (a personal project) or by an **Organisation** (a shared workspace).

- **Personal projects** need no setup: create one as soon as you sign in. The free Solo tier includes up to **3 personal projects**, making them ideal for trying RocketFlag, side projects, and solo work.
- **Organisation projects** are owned by an Organisation so your team can collaborate. They unlock team features (inviting members, [audiences](/guides/audiences/), [API tokens](/api/management/), [local evaluation](/guides/local-evaluation/), the stale-flag [Caretaker](/guides/stale-flags/), [analytics](/guides/analytics-and-stats/), and organisation-wide [audit logs](/guides/audit-logs/)) and remove the personal-tier project limit. See [Organisations & Users](/guides/organisations-and-users/).

Not sure which to pick? Start with a personal project and [move it into an Organisation](#moving-a-project-into-an-organisation) whenever you're ready: your flag IDs don't change.

### Creating a Project

When you first sign in with no existing projects or organisations, RocketFlag guides you to set up an Organisation and start a 14-day Teams trial, or to create a personal project.

When you create a project from your personal dashboard, click **New Personal Project**. To create a project inside an Organisation, open that Organisation first and click **New Project**.

1. Navigate to the **Projects** page (or open your Organisation).
2. Click **New Personal Project** (or **New Project** in an Organisation).
3. Choose your project type:
   - **Single Environment:** A straightforward container for flags.
   - **Multi Environment:** For managing flags across Dev, Staging, and Production.
4. Enter a **Name** (and, for Single Environment projects, an initial **Environment** such as "Production" or "Main"). For Multi Environment projects, you add environments afterwards via **Environment Labels**.
5. Click **Create**.

### Project Types

#### Single Environment Projects
Use this if you have a simple application or if you prefer to have entirely separate projects for each of your environments (e.g., one project called "My App - Dev" and another called "My App - Prod").

#### Multi-Environment Projects (Recommended)
This type allows you to define "Environment Labels" (like `dev`, `staging`, `prod`) at the project level. When you create a flag within this project, you can manage its state for each of these environments simultaneously.

### Managing Environment Labels (Multi-Env)

If you are using a Multi-Environment project:
1. Open your project and click the **Environment Labels** button.
2. Add the names of your environments (e.g., `dev`, `qa`, `prod`).
3. These labels will now be available as targets for all Group Flags in this project.

Renaming or deleting an environment label requires confirmation if active environment-restricted [API tokens](/api/management/) are scoped to that environment, as their requests will be refused once the environment name no longer matches.

### Project Visibility

Every project that belongs to an Organisation is visible to **all members of that Organisation**. Owners and Admins can manage all projects and environment labels; Editors can create projects and create, manage, and delete flags within them; Contributors can create, edit, and toggle flags without deleting them; Viewers have read-only access. See [Organisations & Users](/guides/organisations-and-users/#roles--permissions) for full role details.

### Sharing a Project with Specific People

For personal projects on legacy individual subscriptions, you can share a project with specific people by email (useful for granting access to a collaborator). For Organisation projects, share access by inviting members to the Organisation itself.

1. On the **Projects** page, click the **Share** (people) icon on the project you want to share.
2. In the **Shared with** box, enter a **comma-separated list of email addresses** (e.g. `alice@example.com,bob@example.com`).
3. Click **Update**.

Adding an email shares the project with that person; removing an email revokes their access. People you share with will find the project in their **Projects shared with me** section when they sign in.

### Moving a Project into an Organisation

If you have a personal project (one that isn't yet part of an Organisation), you can move it into an Organisation so your team can collaborate on it.

1. On the **Projects** page, click the **Move to Organisation** icon on the project.
2. Choose the **destination Organisation**. *(You must be an Owner or Admin of the destination Organisation.)*
3. Click **Move Project**.

All existing flags and evaluations continue to work without interruption: flag IDs don't change, so your application keeps working through the move.

### Deleting a Project

To delete a project, find it on the **Projects** page (or in your Organisation's project list), click the **Delete Project** (trash) icon in the Actions column, and confirm. For Organisation projects, deleting a project requires the **Admin** or **Owner** role.

> **Warning:** Deleting a project permanently removes the project and all of its flags. All API tokens scoped to the deleted project are immediately revoked and their denial history is cleared; any scripts or CI workflows still using those tokens receive `401 Unauthorized` (`Token revoked`). Project audit logs are preserved under the parent organisation.
