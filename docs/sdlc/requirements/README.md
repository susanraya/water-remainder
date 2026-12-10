# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### REQ-TECH-STACK · approved · source: requirements:technology-stack

Product owner approved an exact technology stack sized for a lightweight, account-free, device-only hydration tracker.

Backend: FastAPI 0.115 -- app has no server-side business logic today (all data is per-device browser storage); included only to serve the web app and leave a clean extension point for a possible future cross-device sync feature. Cloud: AWS -- app is a free, low-traffic personal utility; AWS hosts it at near-zero cost and scales if needed; no regional/compliance constraints stated. Database: PostgreSQL 16 -- not used by the current feature set (everything is stored in browser local storage); named only as the default choice if sign-in/cross-device sync is added later. Frontend: React 19 -- carries almost the entire product: quick-add buttons, live progress ring, recent-days list, in-app reminder prompts, and all local state (goal, unit, today's logs) read from/written to local storage.

### REQ-SERVICES · approved · source: requirements:technology-stack

Describes the intended role of each named service/component given the device-only data model.

FastAPI backend: serves the web application only; no API endpoints handling user data are required since nothing is persisted server-side. AWS: hosting platform for the static/served app; chosen as platform default, not for any specific scaling or compliance need. PostgreSQL 16: provisioned as a forward-looking placeholder only -- the app currently writes nothing to it; it would only become active if a future decision adds accounts and cross-device sync.

### REQ-SCOPE · approved · source: requirements:scope

Defines what the lightweight hydration app will and will not include for this delivery.

In scope: quick-add drink logging (glass/bottle buttons); today's hydration progress toward a daily goal; daily goal setting with selectable unit (ml/oz/glasses); in-app reminder prompts on an interval/active-hours schedule; reminder settings (frequency and active hours); recent-days intake history view; remove or adjust a logged drink; immediate use with no sign-up/login; responsive web app for mobile and desktop; device-only storage with no cross-device sync (lost if cleared); sensible default daily goal and starting unit; in-app reminders only (no email or browser push); free app with no payments or billing. Out of scope: native mobile app (iOS/Android) with system push notifications; email and browser push reminder notifications.

### REQ-FEAT-GETTING-STARTED · approved · source: requirements:functional:getting-started

Covers instant, account-free use of the app on any device at no cost, with data persisted locally on that device.

- Start using instantly: logging, goals, history and reminders usable immediately; no sign-up, login, registration or account anywhere. 
- Works on mobile and desktop: layout adapts to screen size; controls remain readable/usable on small screens and make use of desktop space. 
- Saves data on this device: goal, unit, settings and logged drinks persist in the browser across visits on the same device; does not move between browsers/devices; lost if browser data is cleared. 
- Free with no payments: every feature free; no payment, subscription, paywall or billing prompt ever shown.

### REQ-FEAT-GOAL-UNITS · approved · source: requirements:functional:daily-goal-units

Covers setting a daily hydration goal and the unit it is measured in, with sensible defaults for new users.

- Sensible default goal and unit: new user with no saved settings sees a reasonable default goal and unit already applied, and can log drinks against it without configuring anything. 
- Set a daily hydration goal: users enter and save their own goal amount, used for today's progress; empty, zero or negative values are rejected and the previous valid goal is kept. 
- Choose the measurement unit: users choose ml, oz or glasses; goal, today's progress and logged amounts are shown in that unit; choice is saved on the device.

### REQ-FEAT-LOGGING-PROGRESS · approved · source: requirements:functional:logging-progress

Covers one-tap drink logging, viewing today's progress toward the goal, and correcting logged entries.

- Quick-add a drink: single-tap quick-add buttons (e.g. glass, bottle) add that amount to today's intake; repeated taps accumulate; every entry saved on the device. 
- See today's progress: shows amount drunk and amount remaining toward goal in the selected unit; clearly indicates when goal is reached/exceeded; resets to zero at the start of a new day. 
- Remove or adjust a drink: users can delete or change the amount of a logged entry; today's total recalculates and the change is saved on the device.

### REQ-FEAT-HISTORY · approved · source: requirements:functional:recent-days-history

Covers a simple recent-days intake history view with no advanced analytics.

- View recent-days history: simple list of recent days with total intake per day in the selected unit. 
- Empty-state message shown when there is no previous data. 
- No streaks, charts or advanced analytics are included in this view.

### REQ-FEAT-REMINDERS · approved · source: requirements:functional:reminders

Covers in-app-only reminder prompts on a configurable interval and active-hours schedule.

- In-app reminder prompts: while the app is open and within active hours, a prompt appears each time the reminder interval elapses; no prompt appears outside active hours; dismissing a prompt or logging a drink closes it and schedules the next one. 
- Configure reminder schedule: users set interval and active-hours window, and can turn reminders off entirely; invalid settings (end hour before start hour, empty interval) are rejected and the previous valid settings are kept.

### NFR-001 · approved · source: requirements:nfr:NFR-001

Privacy requirement: all user data (logs, goal, unit, reminder settings) stays only in the device's browser local storage.

Nothing is stored on a server. Data saved in one browser or device never appears in another browser or device.

### NFR-002 · approved · source: requirements:nfr:NFR-002

Availability requirement (accepted risk): no backup or recovery exists for locally stored data.

Clearing browser data wipes logs, goal and settings, and the app behaves as a fresh install. There is no backup, export or recovery mechanism. Accepted risk, per requirements input.

### NFR-003 · approved · source: requirements:nfr:NFR-003

Scalability requirement (accepted risk): the app is single-user-per-device with no sync, shared accounts, or concurrency handling.

Low-scale, single-user-per-device personal utility. No cross-device sync, no shared accounts, no multi-user or concurrency handling. Accepted risk, per requirements input.

### NFR-004 · approved · source: requirements:nfr:NFR-004

Usability requirement: layout and controls must be responsive across mobile and desktop browser sizes.

Target: no horizontal scrolling or overlapping elements on mobile; all core features accessible on desktop with the larger viewport.

### NFR-005 · approved · source: requirements:nfr:NFR-005

Performance requirement: logging a drink must update today's total and progress immediately while the app is open.

Quick-add logging records the amount and updates today's total/progress toward the goal instantly.

### NFR-006 · approved · source: requirements:nfr:NFR-006

Availability requirement (accepted risk): reminders only fire while the app is open in the browser.

No reminder, email or browser push is delivered when the app is closed; reminders can be missed if the tab is not open. Accepted risk, per requirements input.

### NFR-007 · approved · source: requirements:nfr:NFR-007

Usability requirement: a first-time visitor must be able to start logging immediately via sensible defaults.

No sign-up, login or setup required; a sensible default daily goal and starting unit are already applied for first-time visitors.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start summary -->
**Requirements version:** v1  
**Delivery scope:** lightweight  
**Approved:** 2026-12-10

**Capabilities in scope:** Quick-add drink logging (glass/bottle buttons), Today's hydration progress toward the daily goal, Daily hydration goal setting with selectable unit (ml/oz/glasses), In-app reminder prompts on an interval / active-hours schedule, Reminder settings (frequency and active hours), Recent-days intake history view, Remove or adjust a logged drink, Immediate use with no sign-up or login, Responsive web app for mobile and desktop browsers, Device-only storage with no cross-device sync, lost if cleared, Sensible default daily goal and starting unit, In-app reminders only (no email or browser push), Free app with no payments or billing

**Approved technology stack:**

| Layer | Choice | Rationale |
|---|---|---|
| backend | FastAPI | Because all data is stored per-device in the browser and there are no accounts, payments, or sync, this app genuinely needs no server logic to function. FastAPI is included only to serve the web app and to leave a clean place to add a feature later (for example optional cross-device sync) without re-platforming. For now its job is minimal. |
| cloud | AWS | The app is a free, low-traffic personal utility, so hosting needs are tiny: serve a responsive web page to whoever visits. AWS comfortably hosts this at near-zero cost and scales effortlessly if it ever gets popular, and it is the platform default here. No regional or compliance constraints were stated that would push elsewhere. |
| database | PostgreSQL | The product deliberately keeps every user's logs, goal, and settings in their own browser's local storage, so no shared database is required to deliver the described features. PostgreSQL is named here as the default should you later decide to let people sign in and sync intake across devices; until then the app writes nothing to it. |
| frontend | React | This product is almost entirely a browser experience: quick-add buttons, a live progress ring toward the daily goal, a recent-days list, and in-app reminder prompts that pop while the tab is open. All of that is interactive front-end work, and React handles the responsive mobile/desktop UI and the local state (goal, unit, today's logs) that drives every screen. Since there are no accounts and data lives in the browser, React reading and writing the device's local storage covers nearly the whole app. |
<!-- sdlc:auto:end summary -->

<!-- sdlc:auto:start epics -->
## EPIC-001: Immediate Access and Responsive Web App

Anyone can open the app in a mobile or desktop browser and start using it immediately with no sign-up, login or account. All data (logs, goal and settings) is stored in the browser's local storage on that device only; there is no cross-device sync and data is lost if the user clears their browser data. The app is free with no payments, subscriptions or billing. This is a low-scale, single-user-per-device personal utility.

Assumptions surfaced: delivered as a responsive web app only (no native mobile app, no system push); data is per-device local storage with no sync and is lost if browser data is cleared; the app is free with no billing; no login or user accounts.

### US-001: Use the app immediately without sign-up

**Priority:** critical

> As a person who wants to drink more water, I want to start using the app straight away without creating an account or logging in, so that there is no barrier to tracking my water intake.

| ID | Given | When | Then |
|---|---|---|---|
| AC-001 | a first-time visitor opens the app in a browser | the app loads | they can immediately access logging, goal, history and reminder features with no prompt to sign up, log in or create an account |
| AC-002 | the app is open | the user looks for an account, sign-in or registration option | no such option exists because the app has no user accounts |

### US-002: Use the app on mobile and desktop browsers

**Priority:** high

> As a user on different devices, I want the app to work and adapt to both mobile and desktop browser screen sizes, so that I can track hydration comfortably on whichever device I am using.

| ID | Given | When | Then |
|---|---|---|---|
| AC-003 | the app is opened on a mobile browser | the page renders | the layout and controls are usable and readable without horizontal scrolling or overlapping elements |
| AC-004 | the app is opened on a desktop browser | the page renders | the layout adapts to the larger viewport and all core features remain accessible |

### US-003: Device-only storage with no cross-device sync

**Priority:** high

> As a user, I want my goal, settings and intake logs to be saved in my browser on this device, so that my data persists between visits on the same device without needing an account.

| ID | Given | When | Then |
|---|---|---|---|
| AC-005 | the user has logged drinks and set a goal | they close and later reopen the app in the same browser on the same device | their goal, settings and logged intake are still present |
| AC-006 | the user has data saved in one browser or device | they open the app in a different browser or on a different device | none of their previous data appears, because data is stored per-device with no cross-device sync |
| AC-007 | the user clears their browser data for the app | they reopen the app | their logs, goal and settings are gone and the app behaves as a fresh install, consistent with local-storage-only persistence |

### US-004: Free app with no payments

**Priority:** medium

> As a user, I want to use every feature of the app for free, so that I never have to pay or enter billing details.

| ID | Given | When | Then |
|---|---|---|---|
| AC-008 | the user is using any feature of the app | they use logging, goals, history or reminders | no payment, subscription, paywall or billing prompt is ever shown and all features are available at no cost |

## EPIC-002: Daily Hydration Goal

Users can set a daily hydration goal in a selectable unit (ml, oz or glasses). The app provides a sensible default goal and starting unit so a new user can begin immediately without configuring anything. The goal and unit are saved to the device's local storage.

Assumption surfaced: the daily goal is user-configurable with a sensible default value and default unit; the exact default values are not fixed by the understanding and should be a reasonable choice for each unit.

### US-005: Start with a sensible default goal and unit

**Priority:** high

> As a new user, I want a sensible default daily goal and unit already set, so that I can start tracking without configuring anything first.

| ID | Given | When | Then |
|---|---|---|---|
| AC-009 | a user opens the app for the first time with no saved settings | the app loads | a sensible default daily goal and default unit are already applied and shown |
| AC-010 | the default goal and unit are shown | the user has not changed anything | they can begin logging drinks against that default goal immediately |

### US-006: Set a daily hydration goal

**Priority:** high

> As a user, I want to set my own daily hydration goal amount, so that the app tracks progress toward a target that suits me.

| ID | Given | When | Then |
|---|---|---|---|
| AC-011 | the user is on the goal settings | they enter a new daily goal amount and save it | the new goal is stored on the device and used for today's progress calculation |
| AC-012 | the user enters an invalid goal such as empty, zero or a negative number | they try to save | the app rejects the value and keeps the previous valid goal |

### US-007: Choose the measurement unit

**Priority:** medium

> As a user, I want to choose whether my goal and intake are measured in ml, oz or glasses, so that I can use the unit I am most comfortable with.

| ID | Given | When | Then |
|---|---|---|---|
| AC-013 | the user is on the goal or unit settings | they select ml, oz or glasses as their unit | the goal, today's progress and logged amounts are displayed in the selected unit and the choice is saved on the device |

## EPIC-003: Drink Logging and Today's Progress

Users log drinks using quick-add buttons (for example a glass or a bottle) and immediately see today's progress toward the daily goal. Users can remove or adjust a logged drink to correct mistakes. Logged intake is stored on the device.

Assumption surfaced: logging is via quick-add buttons representing common drink sizes; the specific preset sizes are a reasonable choice and expressed in the user's selected unit.

### US-008: Quick-add a drink

**Priority:** critical

> As a user, I want to log a drink with a single tap using quick-add buttons, so that recording my water intake is fast and effortless.

| ID | Given | When | Then |
|---|---|---|---|
| AC-014 | the app is open on today's view | the user taps a quick-add button such as glass or bottle | that amount is added to today's intake and the entry is saved on the device |
| AC-015 | the user taps a quick-add button multiple times | each tap registers | each drink is recorded and today's total increases accordingly |

### US-009: See today's progress toward the goal

**Priority:** critical

> As a user, I want to see how much I have drunk today compared with my goal, so that I know whether I am on track to stay hydrated.

| ID | Given | When | Then |
|---|---|---|---|
| AC-016 | the user has logged one or more drinks today | they view today's progress | the app shows the total logged so far and the remaining amount toward the daily goal in the selected unit |
| AC-017 | the user reaches or exceeds their daily goal | today's progress updates | the app clearly indicates the goal has been met |
| AC-018 | a new calendar day begins on the device | the user opens or returns to the app | today's progress starts from zero while previous days remain in history |

### US-010: Remove or adjust a logged drink

**Priority:** high

> As a user, I want to remove or change a drink I logged by mistake, so that my today's total stays accurate.

| ID | Given | When | Then |
|---|---|---|---|
| AC-019 | the user has logged drinks today | they remove a logged entry | the entry is deleted, today's total decreases by that amount and the change is saved on the device |
| AC-020 | the user has logged a drink with an incorrect amount | they adjust that entry's amount | today's total recalculates to reflect the corrected amount |

## EPIC-004: Recent-Days Intake History

Users can view a simple history of their recent days' water intake so they can see their pattern over time. This is a basic recent-days view only — there are no streaks, charts or advanced analytics. History is read from the device's local storage.

Assumption surfaced: history is a simple recent-days list; no streaks or advanced analytics are included at this scope.

### US-011: View recent-days intake history

**Priority:** medium

> As a user, I want to see my water intake over recent days, so that I can understand my hydration pattern over time.

| ID | Given | When | Then |
|---|---|---|---|
| AC-021 | the user has logged intake on previous days | they open the history view | the app shows a simple list of recent days with the total intake for each day in the selected unit |
| AC-022 | the user has no previous days of data | they open the history view | the app shows an empty-state message rather than an error |
| AC-023 | the user is viewing history | they look at the view | no streaks, charts or advanced analytics are shown, consistent with the simple recent-days scope |

## EPIC-005: In-App Hydration Reminders

While the app is open in the browser, it shows in-app reminder prompts to drink water on a schedule the user configures. Users set the reminder frequency (an interval) and the active hours during which reminders should appear. Reminders are in-app only — there is no email and no browser push notification, so reminders only appear while the app is open. Reminder settings are saved on the device.

Assumption surfaced: reminders are interval/active-hours based and appear in-app only while the app is open; email and browser push are out of scope.

### US-012: Receive in-app reminder prompts to drink

**Priority:** high

> As a user with the app open, I want to be prompted in the app to drink water at my configured times, so that I remember to keep hydrating through the day.

| ID | Given | When | Then |
|---|---|---|---|
| AC-024 | the user has reminders enabled and the app is open within their active hours | a reminder interval elapses | an in-app prompt to drink water is shown |
| AC-025 | the current time is outside the user's active hours | a reminder interval would otherwise elapse | no reminder prompt is shown |
| AC-026 | a reminder prompt is shown | the user dismisses it or logs a drink | the prompt closes and the next reminder is scheduled for the following interval |
| AC-027 | the app is not open in the browser | a reminder time passes | no email or push notification is sent, because reminders are in-app only |

### US-013: Configure reminder frequency and active hours

**Priority:** high

> As a user, I want to set how often reminders appear and during which hours, so that reminders fit my daily routine and do not disturb me at the wrong times.

| ID | Given | When | Then |
|---|---|---|---|
| AC-028 | the user is on the reminder settings | they set a reminder interval and active-hours window and save | the settings are stored on the device and used to schedule in-app reminders |
| AC-029 | the user does not want reminders | they turn reminders off | no reminder prompts appear until reminders are turned on again |
| AC-030 | the user enters an invalid reminder configuration such as an end hour before the start hour or an empty interval | they try to save | the app rejects the configuration and keeps the previous valid settings |
<!-- sdlc:auto:end epics -->
