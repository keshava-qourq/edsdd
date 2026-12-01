# Traceability Matrix

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start legend -->
Built from recorded links, not written by a model: requirement key → plan item (`source_stable_key`) → development ticket (`stable_key`) → the ticket's test steps → the last live deployment that started after the work finished. **AC tests** counts the story's acceptance criteria that have a test case, and those whose test cases all passed in the latest finished E2E run. **Tests** counts the tests written for the story, and **Result** how many last passed, how many failed and when, as of this page's generation; the Documentation tab shows them live.
<!-- sdlc:auto:end legend -->

<!-- sdlc:auto:start matrix -->
| Requirement | Epic | Title | Plan items | Sprint | Design | Code | Commits | Ticket | Test step | Tests | Result | AC tests | Deployed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| US-001 | EPIC-001 | Member self-registration | US-001 | 1 | POST /auth/register, backend, database, frontend, members | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-002 | EPIC-001 | Member sign-in | US-002 | 1 | POST /auth/login, backend, database, frontend, members, sessions | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-003 | EPIC-001 | Sign out and session expiry | US-003 | 2 | POST /auth/logout, backend, database, sessions | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-004 | EPIC-002 | Seed initial librarian account | US-004 | 1 | backend, database, members | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-005 | EPIC-002 | Promote a member to librarian | US-005 | 2 | POST /members/{id}/promote, backend, database, frontend, members | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-006 | EPIC-003 | Search the catalogue | US-006 | 2 | GET /catalogue, backend, books, database, frontend | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-007 | EPIC-004 | Borrow a book | US-007, US-007-T1, US-007-T2, US-007-T3 | 2 | POST /loans, backend, books, database, fines, frontend, loans, members | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-008 | EPIC-004 | Enforce the three-loan limit | US-008 | 3 | POST /loans, backend, loans | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-009 | EPIC-004 | Block borrowing while a fine is outstanding | US-009 | 3 | POST /loans, backend, database, fines, loans | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-010 | EPIC-005 | View current loans and due dates | US-010 | 3 | GET /me/dashboard, backend, frontend, loans | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-011 | EPIC-005 | See outstanding fine on dashboard | US-011 | 4 | GET /me/dashboard, backend, fines, frontend | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-012 | EPIC-006 | Return a book | US-012 | 4 | POST /loans/{id}/return, backend, books, database, frontend, loans | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-013 | EPIC-006 | Accrue and show a late fine on return | US-013 | 4 | POST /loans/{id}/return, backend, database, fines, loans | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-014 | EPIC-007 | Send reminder email two days before due date | US-014, US-014-T1, US-014-T2, US-014-T3 | 5 | POST /internal/jobs/reminders, backend, email, loans, members, scheduler | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-015 | EPIC-008 | Add a book to the catalogue | US-015 | 1 | POST /books, backend, books, database, frontend | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-016 | EPIC-008 | Edit a book | US-016 | 3 | PATCH /books/{id}, backend, books, database, frontend | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-017 | EPIC-008 | Remove a book | US-017 | 3 | DELETE /books/{id}, backend, books, database, frontend, loans | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-018 | EPIC-008 | See available copies per book | US-018 | 3 | GET /books/{id}, backend, books, frontend | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-019 | EPIC-009 | View overdue books report | US-019 | 4 | GET /reports/overdue, backend, books, frontend, loans, members | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-020 | EPIC-009 | Clear a member's fine | US-020 | 4 | POST /fines/{id}/clear, backend, database, fines, frontend, members | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-021 | EPIC-010 | Use the app on phone and desktop | US-021 | 5 | frontend | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
<!-- sdlc:auto:end matrix -->
