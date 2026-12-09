---
title: Organisations & Users
description: How to manage your team and workspace in RocketFlag.
---

Managing your team effectively is key to a smooth feature flagging workflow. RocketFlag uses an **Organisation** model to group projects and people.

> **Do I need an Organisation?** No. You can create [personal projects](/guides/projects-and-environments/#personal-vs-organisation-projects) (up to 3 on the free Solo tier) and use the API and SDKs without ever creating one. Create an Organisation when you want to **work with a team** or use team features: inviting members, the stale-flag Caretaker, analytics, local evaluation, and organisation-wide audit logs. You can [move existing personal projects into an Organisation](/guides/projects-and-environments/#moving-a-project-into-an-organisation) in one click.

### Creating an Organisation

1. Open the workspace switcher in the header and select **New Organisation** (or use the prompt on the first-run onboarding screen).
2. Give your organisation a name and click **Create**.

When you create a new Organisation, RocketFlag automatically starts a **14-day free trial** of the **Teams** tier in the same step (no credit card required) so you and your team can immediately try out advanced features.

### Managing Users

You can invite teammates to your Organisation to collaborate on projects.

#### Inviting Members

1. In the Organisation navigation bar, click **Invite**.
2. Enter their email address, select an initial role (**Admin**, **Editor**, **Contributor**, or **Viewer**), and click **Send Invitation**:
   - **Admin:** Full management of projects, flags, environment labels, member invitations/roles (up to Admin), project sharing, and billing.
   - **Editor:** Can create projects, manage API tokens, and create, edit, toggle, and delete flags, group flags, and audiences.
   - **Contributor:** Can create, edit, and toggle flags, group flags, and audiences, but cannot delete them.
   - **Viewer:** Read-only access to projects and flags.

> **Note on Owner Role:** The **Owner** role cannot be selected on initial invitation. To grant Owner status, invite the user first and promote them from the **Members** list once their status becomes Active.

#### Roles & Permissions

RocketFlag uses a ranked five-tier role hierarchy (`Owner > Admin > Editor > Contributor > Viewer`):

- **Owner:** Complete control over the Organisation, including member roles, promoting/demoting Owners, and deleting the organisation. Every Organisation must retain at least one active Owner.
- **Admin:** Can manage all projects (including deleting projects), flags, group flags, environment labels, member invitations/roles (up to Admin), organisation Audit Logs (Enterprise), and billing management (checkout, Stripe portal, plan changes, and cancellations). Can revoke or rotate any [API token](/api/management/). Cannot remove or demote Owners.
- **Editor:** Can manage flag content end-to-end (create, update, toggle, and delete flags and group flags), create and update projects, create, edit and delete [audiences](/guides/audiences/), and create [API tokens](/api/management/) (and revoke or rotate their own). Cannot delete projects, change Organisation settings, or manage members.
- **Contributor:** Can create, update, and toggle flags and group flags, and create and edit [audiences](/guides/audiences/). Cannot delete flags, group flags, audiences, or projects, create projects, create API tokens, change Organisation settings, or manage members.
- **Viewer:** Read-only access to Organisation projects and flags, including the list of audiences. Cannot create, update, or toggle flags, nor change settings.

> **Last Owner Guard:** An Organisation cannot demote or remove its last active Owner. You must promote another active member to Owner first.

#### Member Status

- **Pending:** The user has been invited but has not yet accepted via the invitation email.
- **Active:** The user has joined and has access to the Organisation.

### Deleting an Organisation

An Organisation **Owner** can permanently delete an Organisation from the **Settings** tab.

#### Eligibility Requirements

To prevent accidental data loss or stranded billing subscriptions, an Organisation can only be deleted when:

- **You are the sole remaining active member:** All other active members must be removed first. Outstanding (pending) invitations do not block deletion and are removed automatically with the Organisation.
- **No active subscription exists:** The Organisation must not have an active paid subscription. If you have an active subscription, cancel it in the **Billing** tab and wait for the billing period to end before deleting. Organisations on an active trial, write-locked, or in an unpaid state can be deleted immediately.

The Settings page displays any blockers upfront so you know what needs to be sorted before deleting.

#### How to Delete

1. Navigate to the Organisation and click the **Settings** tab.
2. In the **Danger Zone**, click **Delete Organisation**.
3. Type the organisation's name to confirm.
4. Click **Yes, delete organisation**.

> **Warning:** Deletion is permanent and immediate. Deleting an Organisation synchronously removes the organisation and all of its associated projects, flags, group flags, and environment configurations. All API tokens belonging to the organisation or its projects are immediately revoked and their denial logs cleared; any subsequent requests using those tokens receive `401 Unauthorized` (`Token revoked`).

### Enterprise SAML SSO

Organisations on the **Enterprise** tier can configure **SAML Single Sign-On (SSO)** via Identity Platform.

- **Seamless Sign-In:** Allows team members to sign in using your company's corporate identity provider (IdP).
- **Domain Lookup:** Users entering an email address matching a configured SAML domain are automatically routed to your identity provider.

### Tiers

RocketFlag offers tiers for solo developers and teams (Organisations start on a 14-day Teams trial and do not have a free tier):

| Feature                    | Solo (Free) | Teams         | Enterprise    |
| :------------------------- | :---------- | :------------ | :------------ |
| **Seat Limit**             | 1 User      | Unlimited     | Unlimited     |
| **Multi-Env Flags**        | Yes         | Yes           | Yes           |
| **Management API**         | No          | Yes (Preview) | Yes (Preview) |
| **CLI & MCP Server**       | No          | Yes           | Yes           |
| **Local Evaluation**       | No          | Yes           | Yes           |
| **Audiences**              | No          | Yes (Preview) | Yes (Preview) |
| **Caretaker (Stale Flags)** | No         | Yes           | Yes           |
| **Analytics (up to 30 days)** | No       | Yes           | Yes           |
| **Org-wide Audit Logs**    | No          | No            | Yes           |
| **Enterprise SAML SSO**    | No          | No            | Yes           |

### Managing Billing

Organisation **Owners and Admins** can view and manage subscription plans, activate trials, and update payment information from the **Billing** tab.

- **Purchasing a plan:** You can subscribe to the **Teams** or **Enterprise** plan directly from the billing page using the **Subscribe to Teams** / **Upgrade to Teams** or **Get Enterprise** buttons. If you prefer to speak with our team first, click **Talk to someone** to email sales directly.
- **Role permissions:** Billing management is available to Owners and Admins. Members with Editor, Contributor, or Viewer roles who cannot manage billing see an explanation of who in the organisation can manage billing.
- **Cancelling or resuming:** Period-end cancellations and resuming a pending cancellation are handled directly in the **Billing** tab (**Cancel Subscription** / **Resume Subscription**).

#### Self-Serve Billing Portal

Owners and Admins can click **Manage Payment Method** in Organisation Billing to launch the secure Stripe billing portal. The portal allows you to:

- Switch self-serve between subscription plans (e.g., Teams and Enterprise)
- Update credit card or payment details on file
- Download past invoices and receipts

Cancelling a subscription emails the organisation owner (and the Admin who scheduled the cancellation, if different) confirming the date access ends. When the paid period concludes, a second email confirms that the subscription has ended.

#### Teams Trial

New Organisations automatically start on a **14-day free trial** of the Teams tier to explore advanced features (unlimited seats, multi-environment flags, analytics, Caretaker, and audiences). No credit card is required.

- The trial can be activated once per Organisation.
- After 14 days, if no paid subscription is started, the Organisation enters a **write-locked** state.
- While write-locked, creating new projects, creating flags, editing flag configurations across all environments, managing audiences, and creating or rotating API tokens are disabled across all project routes. Helpful banners and tooltips on console controls explain why actions are locked.
- **Resource deletion and token revocation remain permitted** while write-locked so you can remove flags, group flags, or projects to wind down or clean up your workspace, and neutralise leaked API tokens, without needing to start a subscription first.
