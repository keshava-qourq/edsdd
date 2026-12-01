<!-- sdlc:auto:start adr -->
# ADR-0001: Use React 19 for Frontend

Status: Accepted  
Date: 2026-12-01

## Context and Problem Statement

Which Frontend technology does the project use? Decided in architecture v1.

## Considered Options

- React 19
- Vue
- Svelte

## Decision Outcome

Chosen option: React 19, because Builds the interactive member dashboard with live loan counts and due dates, the searchable catalogue, and the librarian management views as one responsive codebase for phone and desktop, served as a static Vite build from its own origin.

## Consequences

A client-rendered SPA needs the token stored client-side and sent as a Bearer header since the API is on a separate origin; no SSR, which is fine for an authenticated app of this size.
<!-- sdlc:auto:end adr -->