# Deployment Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start how-it-deploys -->
Pushes to `main` run `.github/workflows/deploy.yml`, which builds the API image (if there is a backend) and deploys the SPA to AWS Amplify. Commits touching only `docs/sdlc/**` don't deploy. Deployments can also be started from the platform's Deployment tab.
<!-- sdlc:auto:end how-it-deploys -->

<!-- sdlc:auto:start environments -->
| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| Web SPA Host | React 19 static build on S3 + CloudFront | Static assets (Vite build) | CDN-served, no app scaling needed | dev |
| Lending API | FastAPI 0.115 on AWS (ECS Fargate or App Runner) | Python 3.12 / Uvicorn | Single small container, vertical headroom; 1-2 tasks | dev |
| Database | PostgreSQL 16 on Amazon RDS | PostgreSQL 16 | Single small instance with encryption at rest and automated backups | dev |
| Reminder Scheduler | AWS EventBridge Scheduler | Managed cron (once daily) | Managed, single daily trigger | dev |
| Email Provider | SendGrid | SaaS API over HTTPS | Provider-managed | dev |
<!-- sdlc:auto:end environments -->

<!-- sdlc:auto:start live -->
_Not deployed yet._
<!-- sdlc:auto:end live -->

<!-- sdlc:auto:start topology -->
```mermaid
graph LR
  n_Web_SPA_Host["Web SPA Host<br/>React 19 static build on S3 + CloudFront"]
  n_Lending_API["Lending API<br/>FastAPI 0.115 on AWS (ECS Fargate or App Runner)"]
  n_Database["Database<br/>PostgreSQL 16 on Amazon RDS"]
  n_Reminder_Scheduler["Reminder Scheduler<br/>AWS EventBridge Scheduler"]
  n_Email_Provider["Email Provider<br/>SendGrid"]
  n_Web_SPA_Host -->|"HTTPS"| n_Lending_API
  n_Lending_API -->|"PostgreSQL/TLS"| n_Database
  n_Reminder_Scheduler -->|"HTTPS"| n_Lending_API
  n_Lending_API -->|"HTTPS"| n_Email_Provider
```
<!-- sdlc:auto:end topology -->
