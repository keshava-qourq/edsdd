<!-- sdlc:auto:start adr -->
# ADR-0003: Use PostgreSQL 16 for Database

Status: Accepted  
Date: 2026-12-01

## Context and Problem Statement

Which Database technology does the project use? Decided in architecture v1.

## Considered Options

- PostgreSQL 16
- MySQL
- SQLite

## Decision Outcome

Chosen option: PostgreSQL 16, because Enforces the relational integrity between members, books, loans and fines and the borrowing constraints reliably, and its built-in full-text search covers title/author/ISBN lookup at a few thousand books without a separate search engine.

## Consequences

A full relational engine is slightly more setup than a file database, but gives dependable constraint enforcement and backups that the lending rules need.
<!-- sdlc:auto:end adr -->