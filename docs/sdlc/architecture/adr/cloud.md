<!-- sdlc:auto:start adr -->
# ADR-0004: Use AWS for Cloud

Status: Accepted  
Date: 2026-12-01

## Context and Problem Statement

Which Cloud technology does the project use? Decided in architecture v1.

## Considered Options

- AWS
- Google Cloud
- Azure

## Decision Outcome

Chosen option: AWS, because Provides modest predictable hosting for the SPA, API and database plus EventBridge Scheduler for the one dependable daily reminder job, cheaply at single-branch scale with room to grow.

## Consequences

More service choices to wire up than a single PaaS, but each piece here (S3/CloudFront, Fargate/App Runner, RDS, EventBridge) is small and managed.
<!-- sdlc:auto:end adr -->