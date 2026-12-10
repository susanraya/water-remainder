<!-- sdlc:auto:start adr -->
# ADR-0003: Use PostgreSQL 16 for Database

Status: Accepted  
Date: 2026-12-10

## Context and Problem Statement

Which Database technology does the project use? Decided in architecture v1.

## Considered Options

- PostgreSQL 16
- None at this scope
- SQLite

## Decision Outcome

Chosen option: PostgreSQL 16, because Named as the default store should the team later add sign-in and intake sync across devices. The documented local-storage entity shapes map directly onto it when that feature arrives.

## Consequences

It is provisioned but idle today, a small standing cost for zero current benefit; retained to match the approved stack and avoid a future migration.
<!-- sdlc:auto:end adr -->