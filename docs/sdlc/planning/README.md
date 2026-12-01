# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Members self-register and sign in with email and password; passwords are stored hashed. Sessions end on sign-out and sign-in security must be verifiable as an outcome, without prescribing a cookie-based mechanism since the web app and API run on separate addresses.

Covers member self-registration, sign-in, and sign-out/session-expiry stories. Passwords must never be stored in plain text.

**Related:** US-001, US-002, US-003

### EPIC-002 · approved · source: planning:EPIC-002

Exactly two roles exist: Member and Librarian. Members self-register; librarian accounts are never self-registered.

An initial librarian account is seeded by an admin outside self-registration, and an existing librarian can promote a member to staff. Assumption stated in input: only two roles exist, no separate super-admin role beyond initial seeding.

**Related:** US-004, US-005

### EPIC-003 · approved · source: planning:EPIC-003

Members and librarians can search the book catalogue by title, author, or ISBN.

Scale target given in input: a few thousand books in a single branch.

**Related:** US-006

### EPIC-004 · approved · source: planning:EPIC-004

A member can borrow up to 3 books at a time, each on a 14-day loan term, with borrowing blocked by an outstanding unpaid fine or lack of available copies.

Copies are tracked per title with a simple available-count model; no per-copy barcode tracking. Covers borrowing a book, enforcing the 3-loan limit, and blocking borrowing while a fine is outstanding.

**Related:** US-007, US-008, US-009

### EPIC-005 · approved · source: planning:EPIC-005

Members view their current loans and due dates on a dashboard, including any outstanding fine.

Covers viewing current loans/due dates (including overdue indication) and seeing an outstanding fine on the dashboard.

**Related:** US-010, US-011

### EPIC-006 · approved · source: planning:EPIC-006

Members return borrowed books and see any resulting fine. Late returns accrue a fine of USD 0.50 per day.

Assumption stated in input: fine accrual stops once the book is returned, with no cap beyond accrual until return. Fines are tracked and displayed in-app only; settlement is handled offline with no online payment processing.

**Related:** US-012, US-013

### EPIC-007 · approved · source: planning:EPIC-007

The app sends an email reminder 2 days before each loan's due date.

Assumption stated in input: reminders are sent via a transactional email provider (e.g. SendGrid) requiring an API key, triggered by a scheduled daily job that checks for loans due in 2 days.

**Related:** US-014

### EPIC-008 · approved · source: planning:EPIC-008

Librarians add, edit, and remove books and manage per-title copy counts.

Copies are tracked with a simple available-count model per title, with no individual per-copy barcode tracking. Covers adding, editing, removing books, and viewing available copies per book.

**Related:** US-015, US-016, US-017, US-018

### EPIC-009 · approved · source: planning:EPIC-009

Librarians view a report of overdue books and clear a member's outstanding fine.

Assumption stated in input: librarians mark a fine as paid/cleared in-app (settlement handled offline), which lifts the borrowing block. Covers the overdue report and fine-clearing stories.

**Related:** US-019, US-020

### EPIC-010 · approved · source: planning:EPIC-010

The product is delivered as a single responsive web application that works on phone and desktop browsers.

Assumption stated in input: no native mobile app is in scope.

**Related:** US-021

### SPRINT-1 · approved · source: planning:Sprint 1

First sprint of plan version 1 (capacity 20 points): stand up member accounts, authentication foundation, and initial catalogue data entry.

Goal: 'Stand up member accounts, authentication foundation, and initial catalogue data entry.' Capacity: 20 points. Goal wording maps to the Member Accounts & Authentication epic (EPIC-001), the Staff Accounts & Roles epic's librarian seeding (EPIC-002), and initial catalogue entry under Librarian Catalogue Management (EPIC-008); the plan input does not explicitly tag individual stories per sprint, so this mapping is inferred from the sprint goal description only.

**Related:** EPIC-001, EPIC-002, EPIC-008

### SPRINT-2 · approved · source: planning:Sprint 2

Second sprint (capacity 20 points): enable session lifecycle, staff promotion, catalogue search, and the core book-borrowing transaction.

Goal: 'Enable session lifecycle, staff promotion, catalogue search, and the core book-borrowing transaction.' Capacity: 20 points. Goal wording maps to session handling under EPIC-001, staff promotion under EPIC-002, catalogue search EPIC-003, and core borrowing under EPIC-004; mapping inferred from goal description, not an explicit per-story sprint tag in the input.

**Related:** EPIC-001, EPIC-002, EPIC-003, EPIC-004

### SPRINT-3 · approved · source: planning:Sprint 3

Third sprint (capacity 20 points): complete borrowing rule enforcement, the member loan dashboard, and catalogue editing/removal/copy visibility.

Goal: 'Complete borrowing rule enforcement, the member loan dashboard, and catalogue editing/removal/copy visibility.' Capacity: 20 points. Goal wording maps to remaining borrowing rules under EPIC-004, the Member Dashboard epic EPIC-005, and catalogue editing/removal/copy-visibility stories under EPIC-008; mapping inferred from goal description only.

**Related:** EPIC-004, EPIC-005, EPIC-008

### SPRINT-4 · approved · source: planning:Sprint 4

Fourth sprint (capacity 20 points): deliver returns, late fine accrual, fine visibility, overdue reporting, and librarian fine clearing.

Goal: 'Deliver returns, late fine accrual, fine visibility, overdue reporting, and librarian fine clearing.' Capacity: 20 points. Goal wording maps to Returns & Late Fines (EPIC-006), fine visibility on the dashboard (EPIC-005), and the Overdue Report & Fine Clearing epic (EPIC-009); mapping inferred from goal description only.

**Related:** EPIC-005, EPIC-006, EPIC-009

### SPRINT-5 · approved · source: planning:Sprint 5

Fifth and final sprint (capacity 20 points): add the daily due-date email reminder job and finalize responsive layout across the app.

Goal: 'Add the daily due-date email reminder job and finalize responsive layout across the app.' Capacity: 20 points. Goal wording maps to Due-date Email Reminders (EPIC-007) and the Responsive Web Platform epic (EPIC-010); mapping inferred from goal description only.

**Related:** EPIC-007, EPIC-010
<!-- sdlc:auto:end narrative -->
