# Sprint Plan

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start sprints -->
## Sprint 1: Sprint 1

Stand up the account-free, responsive app shell with device-local storage and daily goal setup

Capacity: 20 points · Committed: 18

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-001 | Story | Use the app immediately without sign-up | 2 | frontend-agent | — |
| US-002 | Story | Use the app on mobile and desktop browsers | 5 | frontend-agent | — |
| US-003 | Story | Device-only storage with no cross-device sync | 5 | frontend-agent | — |
| US-004 | Story | Free app with no payments | 1 | frontend-agent | — |
| US-005 | Story | Start with a sensible default goal and unit | 2 | frontend-agent | US-003 |
| US-006 | Story | Set a daily hydration goal | 3 | frontend-agent | US-003 |

## Sprint 2: Sprint 2

Deliver unit selection, quick-add logging, today's progress, entry editing, and reminder configuration

Capacity: 20 points · Committed: 19

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-007 | Story | Choose the measurement unit | 5 | frontend-agent | US-006 |
| US-008 | Story | Quick-add a drink | 3 | frontend-agent | US-003, US-005 |
| US-009 | Story | See today's progress toward the goal | 5 | frontend-agent | US-008, US-006 |
| US-010 | Story | Remove or adjust a logged drink | 3 | frontend-agent | US-008 |
| US-013 | Story | Configure reminder frequency and active hours | 3 | frontend-agent | US-003 |

## Sprint 3: Sprint 3

Deliver recent-days history and in-app reminder scheduling/prompts

Capacity: 20 points · Committed: 13

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-011 | Story | View recent-days intake history | 5 | frontend-agent | US-008 |
| US-012 | Story | Receive in-app reminder prompts to drink | 8 | frontend-agent | US-013, US-003 |
| ↳ US-012-T1 | Task | Implement reminder scheduling timer with active-hours check | — | frontend-agent | — |
| ↳ US-012-T2 | Task | Build in-app reminder prompt component | — | frontend-agent | — |
| ↳ US-012-T3 | Task | Wire reminder settings into the scheduler | — | frontend-agent | — |
| ↳ US-012-T4 | Task | Add reminder scheduling test suite | — | qa-agent | — |

## Unscheduled

_Nothing unscheduled._
<!-- sdlc:auto:end sprints -->
