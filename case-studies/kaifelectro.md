# KAIFelectro — field-service dispatch platform

**Engineering case study · pre-production alpha · 29 December 2026**

KAIFelectro is an in-development platform for coordinating electrical-service work in Saint Petersburg. The product goal is to turn customer requests into traceable orders, match them to qualified technicians, and give the operator a single workspace for service delivery.

The business application code is private. This public case study describes the workflow and synthetic engineering evidence, not customer data or implementation secrets. Development is AI-assisted.

## Product scope

- Customer-facing web application and Telegram entry point.
- Technician workspace and Telegram workflow for availability, assignments and job progress.
- Operator dashboard for dispatch, estimates, support, audit history and reporting.
- Versioned price lists and estimates; price drafts, explicit approval and history; customer confirmation before changes to an agreed scope.
- Separate labor and material lines; per-line warranty information and downloadable completion documents.
- Qualification-based routing and a separate intake path for larger commercial projects.

## System overview

```mermaid
flowchart LR
    Client[Customer web / Telegram] --> API[Application API]
    Technician[Technician workspace / Telegram] <--> API
    Owner[Operator dashboard] <--> API
    API <--> DB[(Order and audit storage)]
    API --> Dispatch[Qualification-aware dispatch]
    Dispatch --> Technician
    API --> Documents[Estimates and completion PDFs]
    API --> Reporting[Operational reports]
```

Stack: Next.js, TypeScript, FastAPI, Python, SQLite and Telegram Bot API. Mac and Windows development packages share the same application code.

## Engineering decisions

| Problem | Approach |
| --- | --- |
| Multiple technicians accepting the same order | Atomic assignment and state-transition checks |
| Retried requests and outdated buttons | Idempotent operations, versioned state and stale-action rejection |
| Estimates changing after approval | Immutable approved versions and explicit re-approval |
| Customers or workers accessing another person's order | Scoped access checks and role-specific tests |
| Service restarts and network interruptions | Persistent order state, recovery scenarios and bounded retries |
| Service quality and safety | Qualification screens, dispatch gates and human review |

## Verification snapshot

The internal engineering report for the price-editor milestone dated 29 December 2026 records:

- **327 passing Python tests and 8 passing Node tests**, on macOS, with a successful Next.js production build.
- The same automated suites passed against the unpacked Mac and Windows candidate archives on Mac. This is **not** a Windows execution test.
- Synthetic concurrency checks and negative-input tests covered duplicate actions, invalid amounts, access restrictions, qualification and order-state transitions.
- A local synthetic dispatch scenario with 100 seeded technicians and 30 parallel requests resulted in 30 unique reservations. This is not a real-user metric or Telegram delivery SLA.

These are project-reported local test results, not independently audited CI results. Real customer orders, payment processing, statutory fiscal receipts, production security acceptance, full live Telegram validation and installation on the target Windows computer remain outside this verified scope.

## Example workflow (illustrative, not a live customer)

```mermaid
flowchart TD
    A[Request created] --> B[Eligible technician offered job]
    B --> C[Assignment accepted]
    C --> D[Versioned estimate]
    D --> E[Customer approval]
    E --> F[Work completed]
    F --> G[Completion document and history]
```

## Next acceptance milestone

Complete a real test order using designated Telegram test accounts, review the document from order history, validate the Windows package on its intended computer, and complete legal/security/operational review before public launch.

Screenshots and recorded demonstrations will be added only from a reviewed synthetic test environment.
