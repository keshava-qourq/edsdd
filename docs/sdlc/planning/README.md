# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Members self-register and sign in with email and password; passwords are stored hashed; sessions end on sign-out and are verifiable as expiring, without prescribing a cookie-based mechanism since the web app and API run on separate addresses.

**Related:** US-001, US-002, US-003

### EPIC-002 · approved · source: planning:EPIC-002

Exactly two roles exist (Member, Librarian). Librarian accounts are not self-registered: an initial librarian is seeded by an admin, and an existing librarian can promote a member to staff.

Assumption stated in input: only two roles exist; there is no separate super-admin role beyond the initial seeding.

**Related:** US-004, US-005

### EPIC-003 · approved · source: planning:EPIC-003

Members and librarians can search the book catalogue by title, author or ISBN, scaled to a few thousand books in a single branch.

**Related:** US-006

### EPIC-004 · approved · source: planning:EPIC-004

A member can borrow up to 3 books at a time on a 14-day term, is blocked while an unpaid fine is outstanding, and cannot borrow a book with no available copies. Copies are tracked per title via a simple available-count model (no per-copy barcode tracking).

**Related:** US-007, US-008, US-009

### EPIC-005 · approved · source: planning:EPIC-005

Members view their current loans and due dates on a dashboard, including any outstanding fine.

**Related:** US-010, US-011

### EPIC-006 · approved · source: planning:EPIC-006

Members return borrowed books and see any resulting fine; late returns accrue USD 0.50/day. Fines are tracked/displayed in-app only and settled offline.

Assumption stated in input: the fine stops accruing once the book is returned and there is no cap beyond accrual until return.

**Related:** US-012, US-013

### EPIC-007 · approved · source: planning:EPIC-007

The app sends an email reminder 2 days before each loan's due date via a transactional email provider.

Assumption stated in input: reminders are sent via a transactional email provider (e.g. SendGrid) requiring an API key, triggered by a scheduled daily job that checks for loans due in 2 days.

**Related:** US-014

### EPIC-008 · approved · source: planning:EPIC-008

Librarians add, edit and remove books and manage per-title copy counts, tracked with a simple available-count model (no per-copy barcode tracking).

**Related:** US-015, US-016, US-017, US-018

### EPIC-009 · approved · source: planning:EPIC-009

Librarians view a report of overdue books and clear a member's outstanding fine.

Assumption stated in input: librarians mark a fine as paid/cleared in-app (settlement handled offline), which lifts the borrowing block.

**Related:** US-019, US-020

### EPIC-010 · approved · source: planning:EPIC-010

The product is delivered as a single responsive web application that works on phone and desktop browsers.

Assumption stated in input: no native mobile app is in scope.

**Related:** US-021
<!-- sdlc:auto:end narrative -->
