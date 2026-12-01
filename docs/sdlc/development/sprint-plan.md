# Sprint Plan

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start sprints -->
## Sprint 1: Sprint 1

Stand up member accounts, authentication foundation, and initial catalogue data entry.

Capacity: 20 points · Committed: 18

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-001 | Story | Member self-registration | 5 | backend-agent | — |
| US-002 | Story | Member sign-in | 5 | backend-agent | US-001 |
| US-004 | Story | Seed initial librarian account | 3 | devops-agent | US-001 |
| US-015 | Story | Add a book to the catalogue | 5 | backend-agent | — |

## Sprint 2: Sprint 2

Enable session lifecycle, staff promotion, catalogue search, and the core book-borrowing transaction.

Capacity: 20 points · Committed: 19

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-003 | Story | Sign out and session expiry | 3 | backend-agent | US-002 |
| US-005 | Story | Promote a member to librarian | 3 | backend-agent | US-004, US-002 |
| US-006 | Story | Search the catalogue | 5 | backend-agent | US-015 |
| US-007 | Story | Borrow a book | 8 | backend-agent | US-006, US-002, US-015 |
| ↳ US-007-T1 | Task | Implement POST /loans with eligibility checks (loan limit, fine block, copy availability) | — | backend-agent | — |
| ↳ US-007-T2 | Task | Add loans table and atomic copy-decrement transaction | — | backend-agent | — |
| ↳ US-007-T3 | Task | Wire borrow action into catalogue/search UI | — | frontend-agent | — |

## Sprint 3: Sprint 3

Complete borrowing rule enforcement, the member loan dashboard, and catalogue editing/removal/copy visibility.

Capacity: 20 points · Committed: 18

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-008 | Story | Enforce the three-loan limit | 2 | backend-agent | US-007 |
| US-009 | Story | Block borrowing while a fine is outstanding | 3 | backend-agent | US-007 |
| US-010 | Story | View current loans and due dates | 5 | frontend-agent | US-007 |
| US-016 | Story | Edit a book | 3 | backend-agent | US-015 |
| US-017 | Story | Remove a book | 3 | backend-agent | US-015, US-007 |
| US-018 | Story | See available copies per book | 2 | frontend-agent | US-015 |

## Sprint 4: Sprint 4

Deliver returns, late fine accrual, fine visibility, overdue reporting, and librarian fine clearing.

Capacity: 20 points · Committed: 20

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-011 | Story | See outstanding fine on dashboard | 2 | frontend-agent | US-013, US-010 |
| US-012 | Story | Return a book | 5 | backend-agent | US-007 |
| US-013 | Story | Accrue and show a late fine on return | 5 | backend-agent | US-012 |
| US-019 | Story | View overdue books report | 5 | backend-agent | US-012 |
| US-020 | Story | Clear a member's fine | 3 | backend-agent | US-013, US-005 |

## Sprint 5: Sprint 5

Add the daily due-date email reminder job and finalize responsive layout across the app.

Capacity: 20 points · Committed: 13

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-014 | Story | Send reminder email two days before due date | 8 | integration-agent | US-012, US-010 |
| ↳ US-014-T1 | Task | Implement due-in-2-days reminder job handler | — | backend-agent | — |
| ↳ US-014-T2 | Task | Configure daily EventBridge Scheduler trigger | — | devops-agent | — |
| ↳ US-014-T3 | Task | Integrate SendGrid email send using SENDGRID_API_KEY secret | — | integration-agent | — |
| US-021 | Story | Use the app on phone and desktop | 5 | frontend-agent | US-006, US-010 |

## Unscheduled

_Nothing unscheduled._
<!-- sdlc:auto:end sprints -->
