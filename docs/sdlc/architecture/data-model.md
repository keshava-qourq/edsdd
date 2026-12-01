# Data Model

<!-- sdlc:auto:start entities -->
### members

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| email | citext | False | — | False |
| password_hash | text | False | — | False |
| role | text | False | — | False |
| created_at | timestamptz | False | — | False |

### books

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| title | text | False | — | False |
| author | text | False | — | False |
| isbn | text | False | — | False |
| total_copies | integer | False | — | False |
| available_copies | integer | False | — | False |
| created_at | timestamptz | False | — | False |

### loans

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| member_id | uuid | False | members.id | False |
| book_id | uuid | False | books.id | False |
| borrowed_at | timestamptz | False | — | False |
| due_date | date | False | — | False |
| returned_at | timestamptz | False | — | True |
| status | text | False | — | False |

### fines

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| member_id | uuid | False | members.id | False |
| loan_id | uuid | False | loans.id | False |
| amount_usd | numeric(8,2) | False | — | False |
| status | text | False | — | False |
| settlement_note | text | False | — | True |
| cleared_by | uuid | False | members.id | True |
| cleared_at | timestamptz | False | — | True |
| created_at | timestamptz | False | — | False |

### sessions

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| token | text | True | — | False |
| member_id | uuid | False | members.id | False |
| created_at | timestamptz | False | — | False |
| expires_at | timestamptz | False | — | False |
| revoked_at | timestamptz | False | — | True |
<!-- sdlc:auto:end entities -->

<!-- sdlc:auto:start relationships -->
| Source | Target | Type |
|---|---|---|
| members | loans | one-to-many |
| books | loans | one-to-many |
| members | fines | one-to-many |
| loans | fines | one-to-many |
| members | sessions | one-to-many |
<!-- sdlc:auto:end relationships -->

<!-- sdlc:auto:start er-diagram -->
```mermaid
erDiagram
  members {
    uuid id PK
    citext email
    text password_hash
    text role
    timestamptz created_at
  }
  books {
    uuid id PK
    text title
    text author
    text isbn
    integer total_copies
    integer available_copies
    timestamptz created_at
  }
  loans {
    uuid id PK
    uuid member_id FK
    uuid book_id FK
    timestamptz borrowed_at
    date due_date
    timestamptz returned_at
    text status
  }
  fines {
    uuid id PK
    uuid member_id FK
    uuid loan_id FK
    numeric_8_2_ amount_usd
    text status
    text settlement_note
    uuid cleared_by FK
    timestamptz cleared_at
    timestamptz created_at
  }
  sessions {
    text token PK
    uuid member_id FK
    timestamptz created_at
    timestamptz expires_at
    timestamptz revoked_at
  }
  members ||--o{ loans : "one-to-many"
  books ||--o{ loans : "one-to-many"
  members ||--o{ fines : "one-to-many"
  loans ||--o{ fines : "one-to-many"
  members ||--o{ sessions : "one-to-many"
```
<!-- sdlc:auto:end er-diagram -->
