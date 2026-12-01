<!-- sdlc:auto:start adr -->
# ADR-0002: Use FastAPI 0.115 for Backend

Status: Accepted  
Date: 2026-12-01

## Context and Problem Statement

Which Backend technology does the project use? Decided in architecture v1.

## Considered Options

- FastAPI 0.115
- Django REST Framework
- Flask

## Decision Outcome

Chosen option: FastAPI 0.115, because Encodes the lending rules (3-loan limit, 14-day term, USD 0.50/day fines, fine blocking) as clear endpoints and pairs naturally with the daily reminder job, comfortably serving a few hundred members and a few thousand books.

## Consequences

Being async-first and un-opinionated means auth sessions and scheduling are assembled explicitly rather than provided by a framework, which keeps this small service lean.
<!-- sdlc:auto:end adr -->