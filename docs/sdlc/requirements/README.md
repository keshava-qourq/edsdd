# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### REQ-TECH-STACK · approved · source: requirements:technology-stack

Product owner approved a fixed technology stack: FastAPI backend, AWS hosting, PostgreSQL 16 database, React 19 frontend.

- Backend: FastAPI 0.115 -- hosts the borrowing rules (3-loan limit, 14-day loans, USD 0.50/day fines, blocking unpaid-fine members, daily reminder job); fast to build, pairs with a scheduled job, scales comfortably for a few hundred members/few thousand books.
- Cloud: AWS -- modest predictable hosting plus a reliable daily scheduled job for reminder emails; room to grow if branches are added later.
- Database: PostgreSQL 16 -- enforces relational integrity across members, books (with available-copy counts), loans (due dates) and fines; built-in text search covers title/author/ISBN search at this scale.
- Frontend: React 19 -- single responsive web app for members and librarians, covering phone and desktop, powering the member dashboard, searchable catalogue and librarian book-management view.
Design must stay against exactly this stack; no substitutions.

### REQ-SERVICES · approved · source: requirements:runtime-services

One external runtime service is approved: SendGrid for transactional email reminders.

- Email: SendGrid (SaaS), configured via env var SENDGRID_API_KEY -- sends the 2-day-before-due reminder emails reliably; named explicitly in requirements, needs only an API key.
API keys needed by the app: SENDGRID_API_KEY (must be held as a secret, never exposed -- see NFR-006).

### REQ-SCOPE · approved · source: requirements:scope

Delivery scope is 'lightweight', requirements version 1, approved. In-scope capabilities cover accounts, catalogue search, borrowing/returns, dashboard, catalogue management, and reporting; no per-copy barcode tracking and no native mobile app.

In scope: member self-registration and login (email + password); catalogue search by title, author or ISBN; borrowing a book (up to 3 active loans per member, 14-day term); member dashboard of current loans and due dates; returning a book; late fine accrual at USD 0.50/day shown on return; catalogue entry management (add, edit, remove); available-copies count shown per book; per-title copy counts only (no individual per-copy barcode tracking); single responsive web app for phone and desktop (no native mobile app).

### REQ-FEAT-SIGNIN · approved · source: requirements:functional:sign-in-accounts

Covers member self-registration, sign-in, and sign-out/session expiry.

- Member self-registration: create account with email + password; rejected with a clear message if the email is already in use; otherwise account is created so the user can sign in.
- Member sign-in: sign in with email + password, taken to dashboard; an incorrect password keeps the user signed out and shows an authentication error.
- Sign out and session expiry: signing out ends the session (must sign in again); a session also expires after inactivity, after which any further action prompts re-sign-in.

### REQ-FEAT-STAFF-ROLES · approved · source: requirements:functional:staff-roles

Covers seeding the initial librarian account and promoting members to librarian.

- Seed initial librarian account: set up outside self-registration so staff can manage the catalogue from day one; this account can sign in and use all librarian features.
- Promote a member to librarian: a signed-in librarian can promote an existing member to staff, granting librarian features; members cannot perform this action.

### REQ-FEAT-CATALOGUE-SEARCH · approved · source: requirements:functional:catalogue-search

Covers searching the book catalogue.

- Search the catalogue: members and librarians search by title keyword, author name, or ISBN; matching books show title, author, ISBN and number of copies currently available; a search with no matches shows a clear 'no results' message.

### REQ-FEAT-BORROW-RETURN · approved · source: requirements:functional:borrowing-returns

Covers borrowing rules (availability, 3-loan limit, fine block), returning books, and late fine accrual.

- Borrow a book: member in good standing borrows an available book; creates a loan due 14 days from today and reduces available-copies by one; refused with a message if zero copies are available.
- Three-loan limit: a member may hold at most 3 active loans; a 4th attempt is refused with a limit-reached message.
- Block borrowing while fine is unpaid: an outstanding unpaid fine blocks all borrowing until staff clear it; once cleared and under the 3-loan limit, borrowing succeeds again.
- Return a book: closes the loan and increases available-copies by one; returning on or before the due date incurs no fine.
- Late fine on return: late return calculates and shows a fine of USD 0.50/day late, recorded as outstanding; fine keeps accruing daily until return, then stops; member is told fines are settled offline with staff, no online payment.

### REQ-FEAT-MEMBER-DASHBOARD · approved · source: requirements:functional:member-dashboard

Covers the member's view of current loans, due dates, and outstanding fine.

- View current loans and due dates: dashboard shows each borrowed book with its due date; past-due loans marked overdue; a message is shown if there are no active loans.
- See outstanding fine: dashboard shows any outstanding fine amount in USD plus a note it must be cleared by staff, so the member understands any borrowing block.

### REQ-FEAT-EMAIL-REMINDERS · approved · source: requirements:functional:email-reminders

Covers the due-date reminder email sent via the transactional email provider.

- Due-date reminder email: sent to a member's registered address for any active loan due in exactly two days, identifying the book and due date; loans not due in two days generate no reminder; delivered via the configured transactional email provider (SendGrid).

### REQ-FEAT-CATALOGUE-MGMT · approved · source: requirements:functional:catalogue-management

Covers librarian catalogue management: add, edit, remove books, and viewing available copies.

- Add a book: librarian adds title, author, ISBN and copy count; book appears in catalogue with that many available copies; members cannot add books.
- Edit a book: librarian edits title, author, ISBN, or total copy count; changes saved and reflected in search; increasing/decreasing total copy count adjusts available-copies consistently with copies on loan.
- Remove a book: librarian removes a book with no active loans so it disappears from catalogue/search; removal prevented with a message if copies are still on loan.
- See available copies per book: librarian sees total copies and number currently available.

### REQ-FEAT-OVERDUE-FINES · approved · source: requirements:functional:overdue-fines

Covers the overdue books report and librarian clearing of member fines.

- Overdue books report: librarian opens a report listing each overdue loan with book, member, due date and days overdue; shows a message when none are overdue.
- Clear a member's fine: librarian marks a member's outstanding fine as paid/cleared, removing the outstanding fine and lifting the borrowing block, recording that settlement was handled offline; members cannot clear fines.

### REQ-NFR-001 · approved · source: requirements:NFR-001

[security] Passwords must be stored only as hashes, never in plain text.

Member and librarian passwords must be stored only as a hash so that anyone inspecting stored data cannot read any account's password.

### REQ-NFR-002 · approved · source: requirements:NFR-002

[security] Sessions must end on sign-out and expire after inactivity, verifiable without relying on browser cookies since the web app and API run on separate web addresses.

A signed-in session must end immediately on sign-out and expire after a period of inactivity, after which a further action forces re-sign-in.

### REQ-NFR-003 · approved · source: requirements:NFR-003

[security] Sign-in failure messages must not reveal which field (email or password) was wrong.

Sign-in error message must be generic so an attacker cannot tell which part of the credentials was incorrect.

### REQ-NFR-004 · approved · source: requirements:NFR-004

[security] Librarian-only actions must be denied to members; public self-registration must only ever create Member accounts.

Actions reserved for librarians -- promoting a member to staff, adding/editing/removing books, clearing a fine -- must be denied to ordinary members. Public registration must never create a Librarian account.

### REQ-NFR-005 · approved · source: requirements:NFR-005

[privacy] A member's loans, due dates and fines must be visible only to that member and to librarians.

No other member may view another member's current loans, due dates, or outstanding fine.

### REQ-NFR-006 · approved · source: requirements:NFR-006

[security] The email provider's API key must be held as a configured secret, never exposed.

The transactional email provider API key (<email-provider-api-key>) must be held as a configured secret, never exposed in the app or to users.

### REQ-NFR-007 · approved · source: requirements:NFR-007

[scalability] App must comfortably handle a single small library's volume without special scaling work.

Target: a few hundred members and a few thousand books in one branch, including catalogue search by title, author or ISBN.

### REQ-NFR-008 · approved · source: requirements:NFR-008

[availability] A scheduled job must reliably run once a day to find loans due in exactly two days and send reminders.

Target: once per day execution of the due-date reminder job.

### REQ-NFR-009 · approved · source: requirements:NFR-009

[usability] Every page must be responsive: usable without horizontal scrolling on phone, desktop-appropriate layout on desktop.

Phone-sized viewports must show usable layout/controls without horizontal scrolling; desktop viewports show the same features in a desktop-appropriate layout.

### REQ-NFR-010 · approved · source: requirements:NFR-010

[compatibility] Delivered as a single web app working on phone and desktop browsers, no native mobile app.

One web codebase must cover both phone and desktop browser usage; no separate native mobile app is in scope.

### REQ-NFR-011 · approved · source: requirements:NFR-011

[compliance] (accepted risk) Fines are tracked/displayed in-app only and settled offline; no online payment processing.

This is an accepted limitation of scope: the app never processes payments online; fine settlement happens offline with staff.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start summary -->
**Requirements version:** v1  
**Delivery scope:** lightweight  
**Approved:** 2026-12-01

**Capabilities in scope:** Member self-registration and login with email and password, Catalogue search by title, author or ISBN, Borrow a book, up to 3 active loans per member on a 14-day term, Member dashboard of current loans and due dates, Return a book, Late fine accrual at USD 0.50 per day shown on return, Book catalogue entry (add, edit, remove), Available-copies count shown per book, Per-title copy counts, no individual per-copy barcode tracking, Single responsive web app for phone and desktop, no native mobile app

**Approved technology stack:**

| Layer | Choice | Rationale |
|---|---|---|
| backend | FastAPI | The rules of this app — borrow up to 3 at a time, 14-day loans, USD 0.50/day fines, blocking a member with an unpaid fine, and the daily reminder job — all live in the backend. FastAPI is a good fit for a system of this size: it is quick to build these clear rules into, pairs naturally with the scheduled daily email job, and comfortably serves a few hundred members and a few thousand books without any special scaling work. |
| cloud | AWS | A single small library needs modest, predictable hosting plus one dependable scheduled daily job for reminder emails — AWS covers both comfortably and cheaply at this scale, and its scheduler can trigger the daily due-date check reliably. It gives you room to grow if the library adds branches later, without you having to move platforms. |
| database | PostgreSQL | Your data is highly relational — members, books with available-copy counts, loans with due dates, and fines that depend on loans — and the borrowing rules need to be applied reliably (e.g. not letting a 4th loan slip through, or letting a blocked member borrow). PostgreSQL enforces those relationships and counts dependably, and at a few thousand books its built-in text search is more than enough to find by title, author or ISBN without any extra search engine. |
| frontend | React | Members and librarians both work through a single responsive web app on phone and desktop browsers. React handles the interactive screens this product needs — a member dashboard with live loan counts and due dates, a searchable catalogue, and a librarian book-management view — and renders cleanly from small phone screens up to a desktop, which is exactly the reach you asked for. No native mobile app means one codebase covers every user. |
<!-- sdlc:auto:end summary -->

<!-- sdlc:auto:start epics -->
## EPIC-001: Member Accounts & Authentication

Members self-register and sign in with email and password. Passwords are stored hashed, never in plain text. Sessions end when the member signs out, and sign-in security is verifiable as an outcome without prescribing a cookie-based mechanism (the web app and API run on separate web addresses).

### US-001: Member self-registration

**Priority:** critical

> As a prospective library member, I want to create an account with my email and a password, so that I can sign in and borrow books.

| ID | Given | When | Then |
|---|---|---|---|
| AC-001 | I am on the registration page and no account exists for my email | I submit a valid email and a password | my member account is created and I can sign in |
| AC-002 | an account already exists for the email I enter | I submit the registration form | registration is rejected with a message that the email is already in use |
| AC-003 | I submit the registration form | my account is stored | my password is stored only as a hash and never in plain text |

### US-002: Member sign-in

**Priority:** critical

> As a registered member, I want to sign in with my email and password, so that I can access my dashboard and borrow books.

| ID | Given | When | Then |
|---|---|---|---|
| AC-004 | I have a registered account | I submit my correct email and password | I am signed in and taken to my dashboard |
| AC-005 | I have a registered account | I submit an incorrect password | I am not signed in and I see an authentication error that does not reveal which field was wrong |

### US-003: Sign out and session expiry

**Priority:** high

> As a signed-in user, I want my session to end when I sign out and to expire after a period of inactivity, so that my account cannot be used by someone else on my device.

| ID | Given | When | Then |
|---|---|---|---|
| AC-006 | I am signed in | I choose to sign out | my session ends and I must sign in again to access my dashboard |
| AC-007 | I am signed in and my session has reached its expiry period | I attempt a further action | I am treated as signed out and prompted to sign in again |

## EPIC-002: Staff Accounts & Roles

The system has exactly two roles: Member and Librarian. Members self-register. Librarian (staff) accounts are not self-registered: an initial librarian is seeded by an admin, and an existing librarian can promote a member to staff. Assumption: only two roles exist; there is no separate super-admin role beyond the initial seeding.

### US-004: Seed initial librarian account

**Priority:** high

> As a system administrator setting up the app, I want an initial librarian account to be seeded outside of self-registration, so that staff can manage the catalogue from day one.

| ID | Given | When | Then |
|---|---|---|---|
| AC-008 | the application is being set up | the initial librarian account is seeded | that account can sign in and access librarian features |
| AC-009 | the public registration page | any visitor registers | the new account is created with the Member role only and never with the Librarian role |

### US-005: Promote a member to librarian

**Priority:** medium

> As a librarian, I want to promote an existing member to staff, so that additional librarians can be added without self-registration.

| ID | Given | When | Then |
|---|---|---|---|
| AC-010 | I am signed in as a librarian and viewing an existing member | I promote that member to librarian | the member gains the Librarian role and can access librarian features |
| AC-011 | I am signed in as a member (not a librarian) | I attempt to access the promote-to-staff action | the action is denied |

## EPIC-003: Catalogue Search

Members and librarians can search the book catalogue by title, author or ISBN. Scale target is a few thousand books in a single branch.

### US-006: Search the catalogue

**Priority:** critical

> As a member, I want to search books by title, author or ISBN, so that I can find a book I want to borrow.

| ID | Given | When | Then |
|---|---|---|---|
| AC-012 | books exist in the catalogue | I search by a title keyword, author name, or ISBN | I see the matching books listed |
| AC-013 | I search for a term that matches no book | the results are returned | I see a clear 'no results' message |
| AC-014 | I view a book in the search results | the result is displayed | I see its title, author, ISBN and the number of copies currently available |

## EPIC-004: Borrowing & Loan Rules

A member can borrow up to 3 books at a time, each on a 14-day loan term. A member is blocked from borrowing while they have an outstanding unpaid fine, and cannot borrow a book with no available copies. Copies are tracked per title with a simple available-count model (no per-copy barcode tracking).

### US-007: Borrow a book

**Priority:** critical

> As a member in good standing, I want to borrow an available book, so that I can read it and return it within the loan term.

| ID | Given | When | Then |
|---|---|---|---|
| AC-015 | I have fewer than 3 active loans, no outstanding unpaid fine, and the book has at least one available copy | I borrow the book | a loan is created with a due date 14 days from today and the book's available-copies count decreases by one |
| AC-016 | a book has zero available copies | I attempt to borrow it | the loan is refused with a message that no copies are available |

### US-008: Enforce the three-loan limit

**Priority:** high

> As a member, I want to be prevented from borrowing a fourth active book, so that I stay within the borrowing limit.

| ID | Given | When | Then |
|---|---|---|---|
| AC-017 | I already have 3 active loans | I attempt to borrow another book | the loan is refused with a message that I have reached the limit of 3 active loans |

### US-009: Block borrowing while a fine is outstanding

**Priority:** high

> As a member with an outstanding unpaid fine, I want to be told why I cannot borrow, so that I know I must settle the fine with staff first.

| ID | Given | When | Then |
|---|---|---|---|
| AC-018 | I have an outstanding unpaid fine | I attempt to borrow any book | the loan is refused with a message that I must have my fine cleared by staff before borrowing |
| AC-019 | my fine has been cleared by staff and I have fewer than 3 active loans | I attempt to borrow an available book | the loan succeeds |

## EPIC-005: Member Dashboard of Current Loans

Members view their current loans and due dates on a dashboard, including any outstanding fine.

### US-010: View current loans and due dates

**Priority:** high

> As a member, I want to see my current loans and their due dates, so that I know what I have borrowed and when it is due.

| ID | Given | When | Then |
|---|---|---|---|
| AC-020 | I have active loans | I open my dashboard | I see each borrowed book with its due date |
| AC-021 | a loan is past its due date | I view my dashboard | that loan is shown as overdue |
| AC-022 | I have no active loans | I open my dashboard | I see a message that I have no current loans |

### US-011: See outstanding fine on dashboard

**Priority:** medium

> As a member, I want to see any outstanding fine I owe, so that I understand why I may be blocked from borrowing.

| ID | Given | When | Then |
|---|---|---|---|
| AC-023 | I have an outstanding unpaid fine | I open my dashboard | I see the fine amount in USD and a note that it must be cleared by staff |

## EPIC-006: Returns & Late Fines

Members return borrowed books and see any resulting fine. A late return accrues a fine of USD 0.50 per day late. Assumption: the fine stops accruing once the book is returned and there is no cap beyond accrual until return. Fines are tracked and displayed in-app only; they are settled offline with no online payment processing.

### US-012: Return a book

**Priority:** critical

> As a member, I want to return a book I borrowed, so that the loan is closed and a copy becomes available again.

| ID | Given | When | Then |
|---|---|---|---|
| AC-024 | I have an active loan for a book | I return it | the loan is closed and the book's available-copies count increases by one |
| AC-025 | I return a book on or before its due date | the return is recorded | no fine is applied |

### US-013: Accrue and show a late fine on return

**Priority:** high

> As a member returning a book late, I want to see the fine that applies, so that I know how much I owe.

| ID | Given | When | Then |
|---|---|---|---|
| AC-026 | I return a book 3 days after its due date | the return is recorded | a fine of USD 1.50 (3 days x USD 0.50) is calculated and shown to me, and recorded as outstanding against my account |
| AC-027 | a book is overdue but not yet returned | a day passes | the fine continues to accrue at USD 0.50 per day until I return the book, after which it stops accruing |
| AC-028 | I have been shown a fine on return | I view how the fine is settled | I am told it is settled offline with staff and that there is no online payment in the app |

## EPIC-007: Due-date Email Reminders

The app sends an email reminder 2 days before each loan's due date. Assumption: reminders are sent via a transactional email provider (e.g. SendGrid) that requires an API key, triggered by a scheduled daily job that checks for loans due in 2 days.

### US-014: Send reminder email two days before due date

**Priority:** medium

> As a member with an active loan, I want to receive an email reminder two days before a book is due, so that I can return it on time and avoid a fine.

| ID | Given | When | Then |
|---|---|---|---|
| AC-029 | a daily scheduled job runs and I have an active loan due in exactly 2 days | the job processes due-date reminders | a reminder email is sent to my registered email address identifying the book and its due date |
| AC-030 | a loan is not due in 2 days | the daily job runs | no reminder is sent for that loan |
| AC-031 | the transactional email provider is configured with an API key stored as <email-provider-api-key> | a reminder is sent | it is delivered through that provider |

## EPIC-008: Librarian Catalogue Management

Librarians add, edit and remove books and manage per-title copy counts. Copies are tracked with a simple available-count model per title, with no individual per-copy barcode tracking.

### US-015: Add a book to the catalogue

**Priority:** high

> As a librarian, I want to add a book with its details and number of copies, so that members can find and borrow it.

| ID | Given | When | Then |
|---|---|---|---|
| AC-032 | I am signed in as a librarian | I add a book with title, author, ISBN and a copy count | the book appears in the catalogue with that number of available copies |
| AC-033 | I am signed in as a member (not a librarian) | I attempt to add a book | the action is denied |

### US-016: Edit a book

**Priority:** medium

> As a librarian, I want to edit a book's details and copy count, so that the catalogue stays accurate.

| ID | Given | When | Then |
|---|---|---|---|
| AC-034 | a book exists in the catalogue | I edit its title, author, ISBN or total copy count | the changes are saved and reflected in search results |
| AC-035 | I increase or decrease the total copy count | I save the change | the available-copies count is adjusted consistently with the books currently on loan |

### US-017: Remove a book

**Priority:** medium

> As a librarian, I want to remove a book from the catalogue, so that books no longer held are not shown to members.

| ID | Given | When | Then |
|---|---|---|---|
| AC-036 | a book has no active loans | I remove it | it no longer appears in the catalogue or search results |
| AC-037 | a book has one or more active loans | I attempt to remove it | the removal is prevented with a message that copies are still on loan |

### US-018: See available copies per book

**Priority:** medium

> As a librarian, I want to see how many copies of each book are available, so that I know what members can currently borrow.

| ID | Given | When | Then |
|---|---|---|---|
| AC-038 | books exist with some copies on loan | I view a book | I see its total copies and the number currently available |

## EPIC-009: Overdue Report & Fine Clearing

Librarians view a report of overdue books and clear a member's outstanding fine. Assumption: librarians mark a fine as paid/cleared in-app (settlement handled offline), which lifts the borrowing block.

### US-019: View overdue books report

**Priority:** high

> As a librarian, I want to see a report of overdue loans, so that I can follow up with members who have not returned books.

| ID | Given | When | Then |
|---|---|---|---|
| AC-039 | one or more loans are past their due date | I open the overdue report | I see each overdue loan with the book, the member, the due date and the days overdue |
| AC-040 | no loans are overdue | I open the overdue report | I see a message that there are no overdue loans |

### US-020: Clear a member's fine

**Priority:** high

> As a librarian, I want to mark a member's outstanding fine as paid/cleared, so that the member's borrowing block is lifted after settling offline.

| ID | Given | When | Then |
|---|---|---|---|
| AC-041 | a member has an outstanding unpaid fine | I mark the fine as paid/cleared | the fine no longer shows as outstanding and the member's borrowing block is lifted |
| AC-042 | I am signed in as a member (not a librarian) | I attempt to clear a fine | the action is denied |
| AC-043 | the app provides no online payment | I clear a fine | the clearing records that settlement was handled offline |

## EPIC-010: Responsive Web Platform

The product is delivered as a single responsive web application that works on phone and desktop browsers. Assumption: no native mobile app is in scope.

### US-021: Use the app on phone and desktop

**Priority:** medium

> As a user on any device, I want the app to adapt to my screen size, so that I can use it comfortably on a phone or a desktop browser.

| ID | Given | When | Then |
|---|---|---|---|
| AC-044 | I open the app on a phone-sized browser viewport | any page loads | its layout and controls are usable without horizontal scrolling |
| AC-045 | I open the app on a desktop browser viewport | any page loads | the same features are available in a desktop-appropriate layout |
<!-- sdlc:auto:end epics -->
