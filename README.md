# Team Manager — club management for community sport

> **Showcase repository.** This repo describes the product and how it is built. It contains no application source code, no member data and no secrets. The product codebase itself is private.

Team Manager is a club management platform for **community club sport**: rugby, football, softball, baseball, netball and any other sport run by volunteers around seasons, teams, coaches and families. It replaces a season's worth of spreadsheets with one place where the volunteer **committee** runs registrations, teams, kit, communications and reporting, and where **coaches and team managers** get exactly what they need on match day from their phones.

The first club using it is **Tawa Rugby Football Club's junior section** in Wellington, New Zealand. The core model (club, seasons, members, teams, grades, coaches, comms, shop orders and reports) is not tied to one sport. The parts that are sport-specific today are named as such below: registration import currently reads the **Rugby Xplorer** CSV export, and grades and reports use the rugby club's grade names (Tackle, Rippa, Nursery).

It has two front doors:

| Portal | Who uses it | Sign-in |
|---|---|---|
| **Club app** (committee and admin portal) | Club committee and administrators | Google Workspace, restricted to the club's domain |
| **Coach portal** | Approved coaches and team managers | Email one-time code, then committee approval and team assignment |

A third small surface, **Team Manager Surveys**, serves public and invite-code surveys to parents, players and volunteers.

## Features at a glance

- **Members and registrations** — import a registration export, de-duplicate members, verify, assign, and keep cross-season history.
- **Teams** — rosters by grade, placeholder players, smart team suggestions, shirt allocation, printable rosters and team mail lists.
- **Season rollover** — build next season's teams from last season's squads, with a return survey and a publish step.
- **Email campaigns** — branded email to teams, grades, roles or the whole club, with preview, test-send, audiences, stats and one-click unsubscribe.
- **SMS** — bulk text with cost estimates and STOP opt-out handling.
- **Surveys** — a survey builder with invite codes, audiences, results and CSV export.
- **Coach portal** — a phone-first portal for coaches and team managers: squad, match reports, first aid, incidents and club documents.
- **Shop** — club shop orders synced and matched to families, with pick-up tracking.
- **Reports** — team sizes, financials, AGM pack, leavers, prize giving packs and report history.
- **AI help** — a dashboard assistant over live club summaries, wording help for email and SMS, and a documentation assistant.

---

## Screenshots

All screenshots are captured from the **staging** environment, which holds made-up demo data only. Every name, team and figure below is fake and belongs to a QA test account; no real member or child data appears anywhere in this repository. Signed-in screens are captured at desktop width (1440 px).

### Dashboard

![Club app dashboard](screenshots/05-dashboard.png)

**Dashboard.** The committee's home screen: season-scoped counts for members, teams, players on teams and coaches, an AI assistant with suggested questions, season details, this month's email delivery stats and a financial summary, with quick actions into each area.

### Teams

![All teams grouped by grade](screenshots/06-all-teams.png)

**All teams.** Every team for the season, grouped by grade, with coach, player count against target, registered vs placeholder players, staff count and a "short of players" warning where a squad needs attention.

![Team suggestions for unassigned players](screenshots/07-team-suggestions.png)

**Team suggestions.** Unassigned players matched to a suggested team by grade, wanted grade and age, with other fitting options and capacity shown alongside, so the committee can assign players in one click.

### Season rollover

![Prepare next season](screenshots/12-next-season.png)

**Prepare next season.** The committee picks a source and target season and builds a draft of next season's teams from last season's squads. A step-by-step process overview sits alongside: check the grade matrix, generate the draft, review exceptions, send the return survey, review answers, then publish.

### Email

![Email composer with the audience picker open](screenshots/08-email-audience.png)

**Email composer and audience picker.** The committee writes a campaign and picks who gets it: whole groups (all coaches and team managers, all members, committee, shop orders not picked up), year groups, or specific teams. The recipient count updates live, duplicates are counted once, and unsubscribed addresses are always excluded. On staging, sending is stubbed so nothing is delivered.

![Branded email preview](screenshots/09-email-preview.png)

**Email preview.** Before sending, the committee sees the branded email exactly as one real recipient would, can switch to preview as someone else, and can send a test to themselves. Every email carries a plain explanation of why it was received and a one-click unsubscribe link.

### Surveys

![Survey builder](screenshots/10-survey-builder.png)

**Survey builder.** Create a survey with a title, description and questions of different types, add page breaks for multi-step forms, preview it, and set access and audience in survey settings. Responses, history and uploaded files live in the same editor.

### Coach portal

![Coach portal home](screenshots/11-coach-portal-home.png)

**Coach portal home.** A coach's view of their own team: write this week's match report, see club dates set by the committee, and read and agree to committee documents such as the code of conduct.

### Public pages

| | |
|---|---|
| ![Club app sign-in page, desktop](screenshots/01-club-sign-in.png) | ![Club app sign-in page, mobile](screenshots/02-club-sign-in-mobile.png) |
| **Club app sign-in (desktop).** Committee members sign in with their club Google account; the app checks the email domain after sign-in. | **Club app sign-in (mobile).** Most volunteers use the app on a phone, so every screen is built mobile-first. |

![Team Manager about page hero](screenshots/03-about-hero.png)

**About page.** The product's public description for the first club: registrations, club shop orders matched to families, and one place for teams, kit pick-ups, comms and reports.

![Team Manager Surveys landing page](screenshots/04-survey-landing.png)

**Surveys landing page.** Respondents arrive from an invitation email that carries their survey link and personal code.

---

## What it does

### Club app (committee and administrators)

- **Dashboard** — season-scoped counts, charts and shortcuts, plus "orders to pick up". An optional AI assistant answers "how many…" questions from live club summaries.
- **Registrations and members** — import the national registration CSV (today, **Rugby Xplorer** for the rugby club); members are de-duplicated by their national registration ID. Searchable, filterable registration list with member profiles, cross-season history, linked shop orders and an import preview step. Committee can restrict which seasons are visible.
- **Teams** — rosters by grade (for the rugby club: Tackle, Rippa and Nursery), placeholders for players not yet registered, smart **team suggestions** (age, grade, preference, availability), **shirt allocation**, printable PDF rosters and per-team mail lists.
- **Season rollover** — a return survey asks families about next season, proposals are built per player, the committee locks and publishes next season's teams, and the next registration import automatically marks matching proposals as Secured or Held with a reason.
- **Staff** — coaches and team managers on rosters, reconciled against the registration system's role flags.
- **Comms**
  - **Email** — branded bulk email to teams, grades, roles or the whole club, with committee CC, approved sender identities, preview-before-send and AI help with formatting.
  - **Email campaigns** — saved campaigns and templates with member merge fields, preview as a real recipient, test-send to yourself, filtered audiences, aggregate open / click / unsubscribe stats, and a one-click unsubscribe on every email backed by a single club-wide suppression list.
  - **SMS** — bulk text with cost estimates, send history, AI-suggested wording and STOP opt-out handling.
  - **Surveys** — create, publish, close and reopen surveys; per-person invite codes; public, invite-code or email-code access; audiences by members, teams, coaches or committee; response reporting and CSV export.
  - **QR codes** — a QR designer with PNG export and saved history.
- **Shop** — club shop (**Shopify**) orders and inventory sync automatically and are matched to families. One tap at training marks an order picked up. Gear bought through the registration system is tracked alongside.
- **Reports** — team sizes, products by team, financials with drill-down, free vs paid registrations, an **AGM pack**, report history, a leavers report with email lists, and **Prize Giving** packs (team posters, gear-return checklist, medal list). Exports respect the on-screen filters and never include medical or emergency-contact fields.
- **Portal management** — approve coach portal accounts and assign teams, review match reports, manage club dates, junior convenor contacts and committee documents, and work through **incidents** reported from the coach portal (including preparing the regional union's complaint form for eligible incident types).
- **Helpful docs** — club policies and handbook links.
- **Help** — how-to guides grouped by audience, searchable FAQs, a feedback inbox, version and diagnostics, and a **documentation assistant** that answers from the product docs only (it never reads member data).
- **Admin** (administrators only) — imports, season scope, email and SMS provider settings, integrations, UI feature flags, audit and backups.

### Coach portal (coaches and team managers)

A lightweight, phone-first web app with four tabs: **Home, Squad, First Aid, Me**.

- **Squad** — the coach's own team roster only.
- **Match reports** — submit a report after each game.
- **First Aid** — emergency guidance, junior convenor call buttons and the club's concussion document.
- **Incidents** — report an injury, safeguarding, behaviour, facilities, equipment or other incident. Safeguarding and "urgent" reports trigger an alert email to the committee that carries no names or details, only a link.
- **Club dates and documents** — upcoming club dates and committee documents to read and sign ("I accept" with an audit trail).
- **Complaints** — a private channel to the committee.

### Privacy by design

- Every read and write checks the user's role on the server. Code roles are `administrator` (configuration and imports) and `committee` (everything else).
- Medical and emergency-contact fields are never exported to CSV, PDF, email or API.
- Database queries load only the columns a screen actually needs.
- Audit records store ids and field names, not personal values.
- Staging holds fake data only, and staging can never send real email or SMS.

---

## Tech stack

| Layer | Technology |
|---|---|
| Web framework | **Next.js 16** (App Router), **React 19**, **TypeScript** |
| Styling | **Tailwind CSS 4** |
| Hosting / runtime | **Cloudflare Workers** via **OpenNext** (`@opennextjs/cloudflare`) |
| Database | **Cloudflare D1** (SQLite) with **Drizzle ORM** and sequential Drizzle migrations |
| Object storage | **Cloudflare R2** (separate public and private buckets) |
| Sessions and rate limits | **Cloudflare KV** |
| Background jobs | **Cloudflare Workflows** — email send, hourly Shopify sync, email reconciliation every 10 minutes, scheduled backups |
| Heavy club pages | Optional **Cloudflare Container** for signed-in committee pages, with the Worker keeping login, webhooks, cron and static assets |
| Coach portal and Surveys | Static sites (vanilla JS) on **Cloudflare Pages**, calling the Team Manager Worker's API |
| Auth | Google Workspace OAuth (club app); email one-time codes (coach portal and surveys) |
| Email | **SMTP2GO** with delivery webhooks, signed unsubscribe tokens and RFC 8058 one-click unsubscribe |
| SMS | **Ezitxt**, including inbound STOP handling |
| Shop | **Shopify Admin API** with webhooks and scheduled sync |
| AI | **xAI Grok** via the OpenAI-compatible SDK: dashboard assistant, email and SMS wording help, documentation assistant |
| Documents and charts | jsPDF, pdf-lib, Recharts, qr-code-styling, PapaParse |
| Validation and sanitising | Zod, DOMPurify |
| Testing and quality | Vitest, ESLint, GitHub Actions CI |

### Architecture

```mermaid
flowchart LR
    subgraph Users
        C[Committee and admins<br/>browser or phone]
        K[Coaches and team managers<br/>phone]
        P[Parents and players]
    end

    subgraph Cloudflare
        W[Team Manager Worker<br/>Next.js via OpenNext]
        CT[Container<br/>signed-in club pages]
        CP[Coach portal<br/>static site]
        SF[Surveys<br/>static site]
        D1[(D1<br/>SQLite)]
        R2[(R2<br/>public and private)]
        KV[(KV<br/>sessions and rate limits)]
        WF[Workflows<br/>email send, Shopify sync,<br/>email reconcile, backups]
    end

    subgraph External services
        G[Google Workspace OAuth]
        RX[Registration CSV<br/>Rugby Xplorer today]
        SH[Shopify]
        SM[SMTP2GO email]
        EZ[Ezitxt SMS]
        X[xAI Grok]
    end

    C --> W
    W -. optional .-> CT
    K --> CP --> W
    P --> SF --> W
    W --> D1
    W --> R2
    W --> KV
    W --> WF
    WF --> W
    C -- sign in --> G
    RX -- import --> W
    SH <-- API and webhooks --> W
    W --> SM
    W --> EZ
    W --> X
```

**Environments.** Production and staging are fully separate Workers, each with its own D1 database, KV namespace, R2 buckets and Workflows. Staging runs with fake data, outbound email and SMS stubbed, and a locked-down test sign-in for QA accounts.

---

## How it is built

Team Manager is built by **Joel Johnson** with an AI engineering team: **Joel's Grok Bot team**.

```mermaid
flowchart TB
    J[Joel Johnson<br/>product owner and final approver]
    TL[Engineering Team Lead bot<br/>plans, splits and orchestrates]
    J --> TL
    TL --> FE[Frontend bot]
    TL --> BE[Backend bot]
    TL --> DS[Design bot]
    TL --> DO[DevOps bot]
    TL --> QA[QA bot]
    TL --> SEC[Security bot]
    TL --> RC[Risk and Compliance bot]
```

- **Engineering Team Lead** breaks work into small tasks and hands them to the specialist bots: **Frontend, Backend, Design, DevOps, QA, Security**, and **Risk and Compliance**.
- **All code is written through T3 Code threads** (Claude Code and Grok Build). Agents build; humans and bots gate.
- Every change goes on its own branch as a review-only pull request. Agents never push to the product's `main`, never merge and never deploy.

### Planned and run on a GitHub Projects board

![Team Manager GitHub Projects board](screenshots/00-project-board.png)

**The project board.** Every piece of work, from a design idea to a production release, is a card on a **GitHub Projects** kanban board. Cards move right as agents pick up and finish work, and each column is a gate the card has to pass before it moves right.

| Column | What happens there |
|---|---|
| **Backlog** | Ideas, follow-ups and bugs waiting to be planned. |
| **In Design** | The Design bot works out the screens and flow, checked at phone, tablet and desktop widths. UI work cannot start building without design sign-off. |
| **In Build** | A T3 Code thread (Claude Code or Grok Build) builds the change on its own branch and opens a review-only pull request. |
| **In Review (R&C/Security)** | Risk and Compliance rates the change, the Security bot reviews anything touching auth, data, secrets or infrastructure, and CI must be green. |
| **Ready for Staging** | Approved and merged, waiting for the next staging deploy. |
| **On Staging** | Deployed to staging and tested by the QA bot on fake data. |
| **Awaiting** (production approval) → **Prod** | Joel reviews what is on staging and approves the production deploy. Only then does the change ship. |

### Gates

```mermaid
flowchart LR
    B[Build<br/>T3 Code thread] --> D{Design sign-off<br/>any UI change}
    D --> RC{Risk and Compliance<br/>rating}
    D --> S{Security review<br/>auth, data, secrets, infra}
    RC --> CI{CI green<br/>lint, tests, build}
    S --> CI
    CI --> M[Merge]
    M --> ST[Staging<br/>QA on fake data]
    ST --> JA{Joel's production<br/>approval}
    JA --> P[Production]
```

1. **CI** — lint, unit tests and build must pass.
2. **Design sign-off** — required first for any UI change, checked at phone, tablet and desktop widths.
3. **Risk and Compliance rating** — every change is rated. Anything above Low risk needs Joel's approval.
4. **Security review** — required for anything touching auth, secrets, data access or infrastructure.
5. **Joel's production approval** — every production deploy, every deletion and every token revoke.

Work is released as versioned GitHub Releases with plain-language release notes.

---

## About this repository

This is a read-only showcase. It holds this README, screenshots from the staging environment (made-up demo data only) and a snapshot of the project board.

© Joel Johnson. All rights reserved.
