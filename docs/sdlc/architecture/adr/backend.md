<!-- sdlc:auto:start adr -->
# ADR-0002: Use FastAPI 0.115 for Backend

Status: Accepted  
Date: 2026-12-10

## Context and Problem Statement

Which Backend technology does the project use? Decided in architecture v1.

## Considered Options

- FastAPI 0.115
- No backend (pure static hosting)
- Starlette

## Decision Outcome

Chosen option: FastAPI 0.115, because Included to serve the web app and provide a health endpoint, and to leave a clean, conventional seam for optional future cross-device sync without re-platforming. At this scope it holds no feature logic because all data is per-device in the browser.

## Consequences

Running a backend the current features do not require adds a small amount of hosting the app could skip today; it is justified as a forward-compatibility seam and kept minimal (single scale-to-low instance).
<!-- sdlc:auto:end adr -->