<!-- sdlc:auto:start adr -->
# ADR-0001: Use React 19 for Frontend

Status: Accepted  
Date: 2026-12-10

## Context and Problem Statement

Which Frontend technology does the project use? Decided in architecture v1.

## Considered Options

- React 19
- Vue
- Svelte

## Decision Outcome

Chosen option: React 19, because The product is almost entirely a responsive browser experience -- quick-add buttons, a live progress ring, a recent-days list, and in-app reminder prompts -- all driven by local component state and the browser's local storage. React 19 handles this interactive UI and local state (goal, unit, today's logs, reminder schedule) end to end, with a Vite build output to S3/CloudFront.

## Consequences

A full SPA framework is more than a static page strictly needs, but it cleanly covers the live progress ring, reminder scheduling, and responsive layout; the built bundle is static and cached at the CDN edge for near-zero cost.
<!-- sdlc:auto:end adr -->