# Atlas architecture

[Briefing](../ATLAS_BRIEFING.md) · [Handoff index](README.md) · [Methodology](methodology.md) · [Design system](design-system.md)

**Status** Approved architecture, Iteration 0 planning. This document describes the intended structure. Create only the files needed for an authorised iteration. Check the actual working tree and the iteration record before starting. Examples do not set feature scope.

## System boundary

Atlas is one local Next.js application written in TypeScript. The browser presents the interface. Server-side code enforces access, runs module operations and connects to PostgreSQL 18 and private managed storage. Core workflows must work offline. Optional metadata providers and off-site backups can be unavailable independently.

Run natively on Windows with Node.js 26 LTS x64 and npm. Follow Decision 34 for version verification and reproducible installs. Use one root package and one committed npm lockfile. Keep a single application until an approved requirement justifies another service.

## Repository map

| Path | Responsibility |
|---|---|
| Root | Working instructions, briefing, README, licence, package metadata, runtime reference and tool configuration |
| `src/app/` | Next.js App Router layouts, pages, error handling and HTTP route handlers where needed |
| `src/modules/` | Functional modules and the workspaces that compose their operations |
| `src/components/` | Shared UI primitives, layout, feedback, forms and chart presentation |
| `src/core/` | Authentication, configuration, database connection and transactions, storage, backup and export infrastructure, dates, formatting, security, logging and errors |
| `src/styles/` | Global styles and semantic theme variables |
| `public/` | Public assets only, such as locally served fonts, icons and branding |
| `drizzle/` | One ordered, version-controlled migration history and its metadata |
| `scripts/` | Administrative entry points for backup, restoration, verification, export and maintenance as needed |
| `tests/` | Integration and end-to-end tests, synthetic fixtures and helpers |
| `docs/` | Shared references, module stories, iteration handoffs, decisions and operational procedures |

Keep application configuration files such as `next.config.ts`, `tsconfig.json` and `drizzle.config.ts` at the root. Keep actual machine settings, credentials, personal data and backups outside Git. Never serve private files from `public/`.

## Routes and ownership

Use English URLs and identifiers with Spanish interface labels. Routes compose module views and delegate work. The table maps each destination to its folder under `src/modules/` and existing planning material.

| Destination | Route | Module and responsibility |
|---|---|---|
| Inicio | `/` | [home](modules/home.md) combines the calendar, task board and pending confirmations |
| Archivo | `/archive` | [archive](modules/arch.md) owns cultural works and individual experiences |
| Proyectos | `/projects` | [projects](modules/proj.md) owns creative projects, pieces and ideas |
| Objetivos | `/goals` | [goals](modules/goal.md) owns objectives and qualification rules |
| Deporte | `/sport` | [sport](modules/sport.md) owns sessions and activity totals |
| Finanzas | `/finance` | [finance](modules/fin.md) owns transactions and financial calculations |
| Carrera | `/career` | [career](modules/career.md) owns professional records pending detailed discovery |
| Historia | `/history` | [history](modules/time.md) composes Cronología and Resumen anual from source data |
| Configuración | `/settings` | [settings](modules/set.md) presents preferences and administration, including Papelera |

[calendar](modules/cal.md) owns schedules, occurrences and confirmations. [tasks](modules/task.md) owns task state and history. Both expand within Inicio and have no dedicated page routes. Linked tasks remain visible from relevant projects and goals. Keep detail URLs and endpoint shapes open until their feature is specified.

## Where a change belongs

Start with the record owner. For example, a change to what counts as a completed task belongs in `tasks` even if requested from a project page. Keep files together until another responsibility warrants separation.

| Within a module | Use when needed |
|---|---|
| `components/` | Specialised React presentation, such as a film card |
| `features/` | Larger subdivisions such as films and books within Archive |
| `domain/` | Rules and calculations independent of React, routing and persistence |
| `validation/` | Input schemas and validation at the module boundary |
| `server/` | Queries, commands, repositories and integrations that run on the server |
| `schema/` | Drizzle table definitions owned by this module |
| Public entry points | Deliberate exports for consumers. Keep browser-safe types and components separate from server operations. |

For example, expose browser-safe exports through `index.ts` and server operations through `server/index.ts` when needed. Never re-export a server repository, secrets or database client through a browser-facing entry point. A small module does not need every folder.

## Dependency rules

1. Keep routes thin. Authenticate and validate requests on the server before private reads or writes. React components call module operations through approved boundaries. Keep SQL and credentials out of presentation code.
2. Modules may use Core, shared components and other modules' public interfaces. Do not import another module's private repository or write directly to its tables. Keep dependencies acyclic. If two workflows need reciprocal access, coordinate them above the participating operations.
3. Keep Core independent of business modules. Core provides technical mechanisms such as transactions and file access. Modules decide what qualifies for a goal, owns a file link or belongs in an export. Compose module contributions at the application or administrative entry point.
4. Shared components may use browser-safe utilities. Keep product-specific rules and specialised charts with their owner. Promote genuinely reusable presentation into `src/components/` following the design system.

## Persistence and cross-module workflows

Use one PostgreSQL database per environment. Personal, development and automated test environments must have separate databases and file roots. Core owns shared infrastructure tables. Collect module and Core schemas into one Drizzle Kit migration history. Share explicit schema references needed for foreign keys without exposing private data access. Review migrations together for ordering, existing data and recovery before applying them.

Use stable UUID v7 identities, explicit links and the meaningful activity dates defined in Decisions 25–29. One owner enforces each field's rules. Derive summaries from qualifying records and keep contributions traceable. Complete the [relationship lifecycle checklist](iteration-template.md#relationship-lifecycle-checklist) before introducing a connection.

### Example — Confirming a linked match

1. Inicio submits the occurrence identity and actual duration. The server verifies the session and validates the input.
2. The confirmation workflow opens one database transaction. Calendar records the confirmation. Sport creates or identifies the linked session through its public server operation using the same transaction.
3. Enforce one resulting session for that occurrence. On failure roll back all related writes. A retry must leave one session. Separately entered matches on the same day remain valid.
4. After commit, affected views read the saved result. Correcting 75 to 80 minutes through either view changes Sport's actual duration once. Calendar retains the original 90-minute plan. Goals and Historia use the corrected contribution.

Database rollback cannot undo filesystem or cloud operations. Define staging, cleanup and retry behaviour for those effects in the relevant iteration. Protect shared files while any live, archived or recoverable reference needs them.

## Operations, tests and handoff

- Keep access local to the PC. Apply server-side PIN and session checks to private routes and media. Follow Decisions 30–31 for credentials and recovery. Use synthetic fixtures for all development and testing.
- Keep recovery available independently of the web interface. Follow [backup and export requirements](modules/back.md) and briefing section 18. Google Drive media coverage remains open.
- Place unit and component tests beside their source. Put database and cross-module tests in `tests/integration/`, browser workflows in `tests/e2e/`, and shared test data and utilities in `tests/fixtures/` and `tests/helpers/`. Follow the [testing strategy](development.md#testing-strategy).
- Follow the [development guide](development.md). Preserve story IDs and existing file links. Add security guidance, detailed decisions under `docs/decisions/` and runbooks under `docs/operations/` as needed. Record changed boundaries, relevant paths, tests and remaining gaps in the [iteration handoff](iteration-template.md).
