# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-001 · approved · source: architecture:summary

The app is a free, account-free, browser-only water reminder: React 19 handles the entire UX and persists all data to local storage on the device, while FastAPI/PostgreSQL exist only as an unused seam for a possible future cross-device sync feature.

Approved v1 architecture summary: React 19 renders quick-add logging, a live progress ring, recent-days history, and in-app reminder prompts, reading/writing daily goal, unit, today's logs, and reminder schedule entirely to the device's local storage -- nothing leaves the device, no sign-up or login exists. FastAPI 0.115 on AWS does only one job today: serve the built web app and expose a health endpoint, leaving a clean place to add optional cross-device sync later. PostgreSQL 16 is provisioned per the approved stack but the app writes nothing to it at this scope. The SPA and the API are served from two separate origins per the platform deployment model.

### ARCH-002 · approved · source: architecture:component:web_app

React 19 SPA is the entire user-facing product: quick-add logging, progress ring, settings, history, reminders, and all validation, with all state persisted to local storage on-device only.

Component: React Web App (SPA), React 19. Owns the entire user experience: quick-add drink logging, today's progress ring toward the goal, goal/unit settings with sensible defaults, remove/adjust a logged drink, recent-days history list, in-app reminder prompts on an interval/active-hours schedule, and all validation. Reads and writes every piece of data (logs, goal, unit, reminder settings) to the browser's local storage on that device only -- no server round-trip for feature data.

**Related:** US-008, US-009, US-010, US-012, US-013

### ARCH-003 · approved · source: architecture:component:api_service

FastAPI 0.115 app server currently only serves the built SPA and a health endpoint; it holds no feature logic and exists as a future integration seam.

Component: FastAPI App Server, FastAPI 0.115. Serves the built web application and exposes a health endpoint. Holds no feature logic today because all data is per-device in the browser; it exists as a clean seam for optional future cross-device sync without re-platforming.

### ARCH-004 · approved · source: architecture:component:database

PostgreSQL 16 is provisioned per the approved stack but idle -- it carries no user data at this scope and is reserved as the default store for a possible future sign-in-and-sync feature.

Component: PostgreSQL (provisioned, idle), PostgreSQL 16. Provisioned per the approved stack as the default store for a possible future sign-in-and-sync feature. The app writes nothing to it at this scope; it carries no user data today.

### ARCH-005 · approved · source: architecture:critical_path:quick_add

Quick-add taps append to today's local-storage log, recompute total/remaining and the progress ring immediately, and flag goal-met when the total reaches the goal; a new day resets the running total while prior days stay in history.

Critical path: Quick-add a drink and update today's progress. User taps a quick-add button (glass/bottle). The app appends an entry to today's log in local storage, recomputes today's total and remaining amount in the selected unit, updates the progress ring immediately, and signals goal-met when the total reaches or exceeds the goal. A new calendar day starts the running total at zero while prior days stay in history.

**Related:** US-008, US-009, US-010

### ARCH-006 · approved · source: architecture:critical_path:reminders

When reminders are enabled, an interval timer checks the active-hours window and shows a drink-water prompt only inside it; dismissing or logging closes the prompt and reschedules. No notification fires once the tab is closed.

Critical path: In-app reminder scheduling. When reminders are enabled, a timer checks at each interval whether the current time is within the active-hours window. If inside the window a drink-water prompt is shown, if outside no prompt appears. Dismissing the prompt or logging a drink closes it and schedules the next interval. No notification fires when the tab is closed.

**Related:** US-012, US-013, NFR-006

### ARCH-007 · approved · source: architecture:entities

Three local-storage entity shapes cover settings, individual drink entries, and per-day summaries -- these shapes are designed to map directly onto PostgreSQL if sync is added later.

Entities: settings (daily_goal, unit, reminders_enabled, reminder_interval_minutes, active_hours_start, active_hours_end); drink_entry (id, day, amount, preset, logged_at); day_summary (day, total_amount, goal_at_day). All currently persisted only in browser local storage.

### ARCH-008 · approved · source: architecture:endpoints

The API server exposes exactly two endpoints: a health check for the deployment platform and a root route that serves the built SPA; no feature data is exchanged.

Endpoints: GET /health -- liveness/readiness check for the FastAPI app server used by the deployment platform. GET / -- serves the built React web application (or redirects to the static SPA origin, depending on deploy); no feature data is exchanged.

### ARCH-009 · approved · source: architecture:deployment_nodes

Three AWS deployment nodes: static SPA hosting on S3+CloudFront, a FastAPI app server on App Runner/ECS Fargate, and an idle RDS PostgreSQL 16 instance, with the SPA and API served from two separate origins.

Deployment nodes: SPA Static Hosting -- AWS S3 + CloudFront, static React 19 build (origin 1). API Server -- AWS App Runner (or ECS Fargate), FastAPI 0.115 on Python 3.12 / Uvicorn (origin 2). PostgreSQL -- AWS RDS for PostgreSQL 16, provisioned and idle. The SPA and API are intentionally served from two separate origins per the platform deployment model.

### ARCH-010 · approved · source: architecture:tech_decision:frontend

React 19 was chosen over Vue/Svelte to drive the entire interactive browser experience and local-storage state end to end, built with Vite and deployed to S3/CloudFront.

Technology decision: Frontend = React 19 (alternatives considered: Vue, Svelte). Rationale: the product is almost entirely a responsive browser experience -- quick-add buttons, a live progress ring, a recent-days list, and in-app reminder prompts -- all driven by local component state and the browser's local storage. React 19 handles this interactive UI and local state (goal, unit, today's logs, reminder schedule) end to end, with a Vite build output to S3/CloudFront.

### ARCH-011 · approved · source: architecture:tech_decision:backend

FastAPI 0.115 was chosen over no backend or Starlette solely to serve the web app, provide a health endpoint, and leave a clean seam for future sync -- it holds no feature logic today.

Technology decision: Backend = FastAPI 0.115 (alternatives considered: no backend/pure static hosting, Starlette). Rationale: included to serve the web app and provide a health endpoint, and to leave a clean, conventional seam for optional future cross-device sync without re-platforming. At this scope it holds no feature logic because all data is per-device in the browser.

### ARCH-012 · approved · source: architecture:tech_decision:database

PostgreSQL 16 was named as the default future store (over no database at this scope, or SQLite) because the documented local-storage entity shapes map directly onto it when sign-in/sync is added.

Technology decision: Database = PostgreSQL 16 (alternatives considered: none at this scope, SQLite). Rationale: named as the default store should the team later add sign-in and intake sync across devices. The documented local-storage entity shapes map directly onto it when that feature arrives. No data is written to it today.

### ARCH-013 · approved · source: architecture:tech_decision:cloud

AWS was chosen over Netlify/Vercel/Cloudflare Pages as the platform default for this free, low-traffic utility, with no compliance constraint pushing toward an alternative.

Technology decision: Cloud = AWS (alternatives considered: Netlify/Vercel static hosting, Cloudflare Pages). Rationale: a free, low-traffic personal utility -- CloudFront+S3 serve the responsive SPA cheaply and scale effortlessly if it gets popular, with App Runner and RDS available for the (idle) backend and database. It is the platform default and no compliance constraint pushes elsewhere.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start building-blocks -->
## Building Block View

| ID | Name | Technology | Responsibility | Depends on |
|---|---|---|---|---|
| web_app | React Web App (SPA) | React 19 | Entire user experience: quick-add drink logging, today's progress ring toward the goal, goal/unit settings with sensible defaults, remove/adjust a logged drink, recent-days history list, in-app reminder prompts on an interval/active-hours schedule, and all validation. Reads and writes every piece of data (logs, goal, unit, reminder settings) to the browser's local storage on that device only. | api_service |
| api_service | FastAPI App Server | FastAPI 0.115 | Serves the built web application and exposes a health endpoint. Holds no feature logic today because all data is per-device in the browser; it exists as a clean seam for optional future cross-device sync without re-platforming. | database |
| database | PostgreSQL (provisioned, idle) | PostgreSQL 16 | Provisioned per the approved stack as the default store for a possible future sign-in-and-sync feature. The app writes nothing to it at this scope; it carries no user data today. | — |

```mermaid
graph TD
  c_web_app["React Web App (SPA)"]
  c_api_service["FastAPI App Server"]
  c_database["PostgreSQL (provisioned, idle)"]
  c_web_app --> c_api_service
  c_api_service --> c_database
```
<!-- sdlc:auto:end building-blocks -->

<!-- sdlc:auto:start runtime -->
## Runtime View

### Quick-add a drink and update today's progress

User taps a quick-add button (glass/bottle). The app appends an entry to today's log in local storage, recomputes today's total and remaining amount in the selected unit, updates the progress ring immediately, and signals goal-met when the total reaches or exceeds the goal. A new calendar day starts the running total at zero while prior days stay in history (US-008, US-009, US-010).

- **Components:** web_app
- **Modules:** logging/quickAdd, storage/localStore, state/hydrationStore, progress/progressRing, domain/units
- **Key functions:** addDrink(presetId, nowTs), removeEntry(entryId), adjustEntry(entryId, newAmount), computeTodayTotal(entries, unit), computeRemaining(total, goal), isGoalMet(total, goal), convertUnit(amount, fromUnit, toUnit), persist(key, value)

```mermaid
sequenceDiagram
  participant U as User
  participant UI as React UI
  participant S as Hydration Store
  participant LS as Browser Local Storage
  U->>UI: Tap glass quick-add
  UI->>S: addDrink(preset, now)
  S->>LS: persist today log
  S->>S: computeTodayTotal and remaining
  S-->>UI: updated total, remaining, goalMet
  UI-->>U: progress ring updates instantly
```

### In-app reminder scheduling

When reminders are enabled, a timer checks at each interval whether the current time is within the active-hours window. If inside the window a drink-water prompt is shown, if outside no prompt appears. Dismissing the prompt or logging a drink closes it and schedules the next interval. No notification fires when the tab is closed (US-012, US-013, NFR-006).

- **Components:** web_app
- **Modules:** reminders/scheduler, reminders/settings, storage/localStore, ui/reminderPrompt
- **Key functions:** startScheduler(settings), isWithinActiveHours(now, start, end), onIntervalElapsed(), showPrompt(), dismissPrompt(), scheduleNext(intervalMinutes), validateReminderConfig(interval, start, end)

```mermaid
sequenceDiagram
  participant T as Interval Timer
  participant SC as Scheduler
  participant UI as React UI
  participant U as User
  T->>SC: interval elapsed
  SC->>SC: isWithinActiveHours(now)
  alt inside active hours
    SC->>UI: showPrompt()
    UI-->>U: drink water prompt
    U->>UI: dismiss or log drink
    UI->>SC: scheduleNext(interval)
  else outside active hours
    SC->>SC: scheduleNext(interval) with no prompt
  end
```
<!-- sdlc:auto:end runtime -->

<!-- sdlc:auto:start deployment-view -->
## Deployment View

| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| SPA Static Hosting | AWS S3 + CloudFront | Static React 19 build (origin 1) | CDN edge caching, effectively unlimited for low traffic | dev |
| API Server | AWS App Runner (or ECS Fargate) | FastAPI 0.115 on Python 3.12 / Uvicorn (origin 2) | 1 small instance, scale-to-low; near-zero cost at low traffic | dev |
| PostgreSQL | AWS RDS for PostgreSQL 16 | PostgreSQL 16 (provisioned, idle) | Single smallest instance; no application load today | dev |

| Source | Target | Protocol |
|---|---|---|
| SPA Static Hosting | API Server | HTTPS |
| API Server | PostgreSQL | TCP/TLS (5432) |

```mermaid
graph LR
  n_SPA_Static_Hosting["SPA Static Hosting<br/>AWS S3 + CloudFront"]
  n_API_Server["API Server<br/>AWS App Runner (or ECS Fargate)"]
  n_PostgreSQL["PostgreSQL<br/>AWS RDS for PostgreSQL 16"]
  n_SPA_Static_Hosting -->|"HTTPS"| n_API_Server
  n_API_Server -->|"TCP/TLS (5432)"| n_PostgreSQL
```
<!-- sdlc:auto:end deployment-view -->

<!-- sdlc:auto:start decisions -->
## Architecture Decisions

| Layer | Choice | ADR |
|---|---|---|
| Frontend | React 19 | [ADR-0001](adr/frontend.md) |
| Backend | FastAPI 0.115 | [ADR-0002](adr/backend.md) |
| Database | PostgreSQL 16 | [ADR-0003](adr/database.md) |
| Cloud | AWS | [ADR-0004](adr/cloud.md) |
<!-- sdlc:auto:end decisions -->

<!-- sdlc:auto:start links -->
## Related Documents

- [Data Model](data-model.md)
- [API Specification](api/openapi.yaml)
- [Architecture Decision Records](adr/README.md)
<!-- sdlc:auto:end links -->
