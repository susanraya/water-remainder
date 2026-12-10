<!-- sdlc:auto:start adr -->
# ADR-0004: Use AWS for Cloud

Status: Accepted  
Date: 2026-12-10

## Context and Problem Statement

Which Cloud technology does the project use? Decided in architecture v1.

## Considered Options

- AWS
- Netlify/Vercel static hosting
- Cloudflare Pages

## Decision Outcome

Chosen option: AWS, because A free, low-traffic personal utility: CloudFront+S3 serve the responsive SPA cheaply and scale effortlessly if it gets popular, with App Runner and RDS available for the (idle) backend and database. It is the platform default and no compliance constraint pushes elsewhere.

## Consequences

AWS carries more moving parts than a one-click static host, but keeps the backend and future-sync database on one platform at near-zero cost for this traffic level.
<!-- sdlc:auto:end adr -->