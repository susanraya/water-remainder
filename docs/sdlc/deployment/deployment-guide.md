# Deployment Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start how-it-deploys -->
Pushes to `main` run `.github/workflows/deploy.yml`, which builds the API image (if there is a backend) and deploys the SPA to AWS Amplify. Commits touching only `docs/sdlc/**` don't deploy. Deployments can also be started from the platform's Deployment tab.
<!-- sdlc:auto:end how-it-deploys -->

<!-- sdlc:auto:start environments -->
| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| SPA Static Hosting | AWS S3 + CloudFront | Static React 19 build (origin 1) | CDN edge caching, effectively unlimited for low traffic | dev |
| API Server | AWS App Runner (or ECS Fargate) | FastAPI 0.115 on Python 3.12 / Uvicorn (origin 2) | 1 small instance, scale-to-low; near-zero cost at low traffic | dev |
| PostgreSQL | AWS RDS for PostgreSQL 16 | PostgreSQL 16 (provisioned, idle) | Single smallest instance; no application load today | dev |
<!-- sdlc:auto:end environments -->

<!-- sdlc:auto:start live -->
_Not deployed yet._
<!-- sdlc:auto:end live -->

<!-- sdlc:auto:start topology -->
```mermaid
graph LR
  n_SPA_Static_Hosting["SPA Static Hosting<br/>AWS S3 + CloudFront"]
  n_API_Server["API Server<br/>AWS App Runner (or ECS Fargate)"]
  n_PostgreSQL["PostgreSQL<br/>AWS RDS for PostgreSQL 16"]
  n_SPA_Static_Hosting -->|"HTTPS"| n_API_Server
  n_API_Server -->|"TCP/TLS (5432)"| n_PostgreSQL
```
<!-- sdlc:auto:end topology -->
