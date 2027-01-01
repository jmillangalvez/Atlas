# IT-001 — Application foundation and task selection

**Status** Ready · **Implementation authorisation** None · **Delivery acceptance** Pending

[TASK-01](../modules/task.md) · [Briefing](../../ATLAS_BRIEFING.md) §§ 10–11, 15–16, 19, 22 · [Methodology](../methodology.md) · [Architecture](../architecture.md) · [Development](../development.md) · [Design](../design-system.md)

## Context and Git record

Decision 41 selects this outcome for planning. No application exists yet. After explicit authorisation, verify the current main revision and preserve existing edits before creating or resuming `iteration/IT-001-foundation`. Record the base, commits, verification and any integration in the handoff.

## Outcome and limits

As the owner, I want to create a task and select it for today so I can plan flexible work without reserving time.

- Establish Node.js 26 LTS, npm, strict TypeScript, Next.js, local PostgreSQL 18, Drizzle and applicable checks. Verify the NVM environment first. Use isolated synthetic development and test data only.
- Deliver the initial Inicio shell, sidebar, wordmark, favicon and four-column board. Expose implemented destinations only. Use [Concept 02](../inicio-concept-02.png) for style and [Geist](../inicio-typography-geist.png) for typography.
- Defer editing, completion, deletion, drag-and-drop, Calendar, PIN and personal deployment. En progreso and Completadas are visible but have no transitions in this slice.

## IT-001.1 — Overnight behaviour

Keep unfinished cards in Hoy and show a red text warning after the selected day ends. Use the relative labels in IT-001.11. Persist the Madrid calendar date when the owner moves a task from Pendientes to Hoy. Derive overdue status by comparing dates in Europe/Madrid. Refresh at local midnight and on resume or reload. A repeated move request for a card already in Hoy must not reset its date.

## IT-001.2 — Late completion (updated by IT-001.4)

Offer no separate rescheduling action. Preserve the effective due date except for manual selection and the permitted return in IT-001.9. The later completion workflow will compare actual completion with the effective due date and show late finishes in history.

## IT-001.3 — Task creation (approved)

From Pendientes, Añadir tarea opens a centred Nueva tarea dialog so the owner can enter additional details immediately. Guardar places future or undated tasks in Pendientes and tasks due today or earlier in Hoy. Cancelar or × closes the dialog without creating a task.

## IT-001.4 — Task fields and due date override (approved)

Nueva tarea includes Título, Descripción, Categoría, Fecha de vencimiento and optional links to existing Atlas records through a single search when available (IT-001.10). A task may have a due date in Pendientes. Manually moving it into Hoy sets the due date to today in Europe/Madrid, replacing any earlier or later date. Reopening Atlas or retrying the same move never changes it.

## IT-001.5 — Automatic movement (approved)

When a task in Pendientes reaches its due date in Europe/Madrid, Atlas automatically moves it to Hoy without changing the due date or reserving calendar time. Future and undated tasks remain in Pendientes unless selected manually.

See IT-001.11 for missed deadlines and reopening.

## IT-001.6 — Task categories (approved)

Each task can have one optional category, independent of links to other Atlas records. Start with Personal, Trabajo, Hogar, Salud, Deporte, Finanzas, Formación, Ocio and Gestiones. All categories, including defaults, can be renamed or archived. Allow new categories directly from Nueva tarea. Show a subtle category label on each categorised card and support filtering by category. Never recreate renamed or archived defaults on restart or update.

Archiving removes a category from new selections while preserving existing task assignments. Sharing categories with Calendar remains open.

## IT-001.7 — Required fields and validation (approved)

Only Título is required. Trim leading and trailing whitespace before validating and saving 1–200 characters. Duplicate titles are allowed. All other fields start empty. Descripción accepts multiline text without an application character limit. Categoría accepts at most one active category (Sin categoría). Fecha de vencimiento accepts any valid calendar date, including past dates (Sin fecha). When enabled, Vincular a accepts only distinct, existing eligible Atlas records (Sin vincular).

## IT-001.8 — Task ordering (approved)

Use automatic ordering in IT-001. Preserve the order when applying and clearing filters. No explicit priority levels.

- Pendientes shows dated tasks first, nearest deadline first, then undated tasks, newest created first.
- Hoy shows overdue tasks first, oldest deadline first, then tasks automatically added for today, then those selected manually. Keep track of how each task entered Hoy because both groups can have the same due date.
- When enabled, En progreso shows the most recently started tasks first. Completadas always shows the most recently completed tasks first.

In a later iteration, allow manual reordering within Pendientes, Hoy and En progreso by drag-and-drop and keyboard. Preserve manual order across sessions and filtering. Completadas remains automatic.

## IT-001.9 — Returning to Pendientes (approved)

Mover a Pendientes is available for tasks due today in Hoy, whether selected manually or added automatically. Return the same task to Pendientes, clear its due date without restoring any previous date, remove any warning and apply normal Pendientes ordering. Keep the title, description, category and links. The undated task stays in Pendientes until selected again. Overdue tasks cannot return. Check the Madrid date when processing the action, even if the board was open before midnight.

## IT-001.10 — Task links (approved)

A task can link to any number of eligible records, including several in the same module. Hide Vincular a in IT-001. Enable it as compatible modules become available, starting with Proyectos and Objetivos. Use one search grouped by module, show selections as removable labels and prevent duplicate links. Removing a link preserves both records and all other links. Each linked record shows the same To-Do task. Completion remains visible in each linked history without completing the linked records.

## IT-001.11 — Past deadlines and reopening (approved, 1 January 2027)

On save, a task due today or earlier goes directly to Hoy with its entered date. Silently reconcile on opening, reloading, resuming from sleep and at each Europe/Madrid midnight. Move due and overdue tasks from Pendientes into Hoy once, preserve dates and existing Hoy cards, refresh labels and ordering, and leave future and undated tasks in Pendientes. No prompts or startup notifications. Show “Vence hoy” for today. Use red text “Vencida ayer” or “Vencida hace 3 días” with the actual number of Madrid calendar days overdue. Overdue tasks cannot return to Pendientes.

## Specification review · 1 January 2027

The owner approved the consolidated specification, including scope, exclusions, eleven decisions and AC-01 through AC-44 (AC-30 deferred). This approval is limited to the specification. Decisions 1–10 were confirmed in the preceding planning conversation. Their individual dates were not recorded. The subsequent visual and interaction review is recorded below.

| TASK-01 user need | Expected result | Primary criteria |
|---|---|---|
| Capture a task quickly, with details when useful | Save once offline, validate and recover from errors | AC-01, 03–04, 13–15, 25–29, 37, 42 |
| Organise and find tasks by category | Manage defaults, filter and restore board order | AC-21–24, 31–33 |
| Choose work for today and correct a same-day choice | Move the same task without reserving time | AC-02, 05, 07, 11, 16–17, 34–36 |
| See missed deadlines even after time away | Reconcile dates consistently and preserve overdue history | AC-09–10, 12, 18–20, 38–41 |
| Use the board locally by keyboard | Accessible shell, dialog and recovery | AC-06, 08, 43–44 |

## Approved visual and interaction review · 1 January 2027

The owner accepted all four views without changes. Use these references for IT-001 composition and the design system for production dimensions and local Geist typography. Captures use a 1024 CSS px preview with external fonts blocked, so font metrics may differ.

- [Populated board](IT-001-board.png) — Añadir tarea at top right, neutral category labels, red overdue text, forward and return arrows only when eligible.
- [Nueva tarea](IT-001-new-task.png) — centred form, title and description above the category and date row.
- [Gestionar categorías](IT-001-categories.png) — creation above the list, rename and archive controls per row.
- [Empty board](IT-001-empty.png) — compact sidebar and four visible empty states.

The header action opens the Pendientes creation flow described in IT-001.3. Apply the written rules for persistence, date transitions, keyboard access and validation.

Show Pendientes, Hoy, En progreso and Completadas in that order, including empty columns. Focus Título when Nueva tarea opens. From the card choose Mover a Hoy. All actions must be keyboard accessible. Keep failed input available for retry.

- Use the light design system and collapsible sidebar. Show Sin tareas in empty columns. Keep Añadir tarea reachable on an empty board. Cards show title, category if present, date in es-ES when set, relative status when applicable and eligible actions. No inactive navigation links or placeholder actions.
- Keep focus inside the modal. Escape cancels and returns focus to the trigger. Label × as Cerrar. On invalid submission focus the first invalid field. After a successful save or move, announce the destination and preserve a logical keyboard position.
- Offer Gestionar categorías next to the board filter, Nueva categoría in the picker and Todas to clear the filter. Keep an active filter during moves. If it hides a saved card, explain how to clear it. Break equal ordering keys consistently by creation time then ID.
- Treat the Madrid date as a calendar day, including daylight saving transitions. Reconcile before accepting stale moves. Keep unsaved input through automatic refreshes. If refresh fails, show a recoverable error with Reintentar and avoid presenting stale data as current.

To-Do owns the task. Persist its identity, entered details, effective due date and board column in local PostgreSQL. Reuse the same record across views. Create no timed event. Include tasks in database recovery and later export. Review any schema change and recovery steps before applying it.

Persist category identities and archive state, task creation time and automatic or manual entry into Hoy. Derive relative labels at display time. Commit each change atomically. Reuse an operation identity on retry, including after a lost response. A fresh submission may repeat the same title. Reject stale actions that would undo a later change.

## Relationship lifecycle

No persistent cross-module relationship is created here. Inicio displays To-Do data directly. TASK-02 and AC-30 are deferred. Complete the relationship checklist when the first target module is connected.

Before enabling links, specify target eligibility, archiving, deletion and recovery for each module. Inicio presents the To-Do record directly. Recheck AC-05 when Calendar exists.

## Acceptance criteria

The original five example IDs are retained. All results are pending.

| ID | Given | When | Then |
|---|---|---|---|
| AC-01 | Empty board, offline | Save Revisar guion and reload | One card appears in Pendientes |
| AC-02 | Existing card | Move it to Hoy twice and reload | One task with the original identity is in Hoy and none in Pendientes |
| AC-03 | Empty or whitespace-only title | Submit using the keyboard | Show Escribe un título and save nothing |
| AC-04 | Save fails | Retry after recovery | All inputs are retained and exactly one card is saved |
| AC-05 | A task is selected | Inspect the stored change | No event or time reservation is created. Repeat in Calendar when available |
| AC-06 | Isolated development setup | Start Atlas without external Internet | Inicio and all four Spanish columns render with local assets |
| AC-07 | One selected task | Restart Atlas on the same Madrid date | The same task appears once in Hoy |
| AC-08 | Keyboard only | Create a task and select it | Both actions succeed with visible focus |
| AC-09 | Unfinished task selected today, no warning | Keep Inicio open across Madrid midnight | The same card stays in Hoy with a red overdue message |
| AC-10 | Atlas closed before midnight | Reopen several days later and reload | One card remains in Hoy with its original date and overdue text |
| AC-11 | Overdue card in Hoy | Retry its original move request | No duplicate, date change or loss of the warning |
| AC-12 | Task first selected on 15/01/2027 | Open it on 17/01/2027 | Due date remains 15/01/2027 and no rescheduling action is offered |
| AC-13 | Pendientes is visible | Select Añadir tarea | A centred Nueva tarea dialog opens with focus on Título |
| AC-14 | A draft contains input | Close with Cancelar or × | No task is created |
| AC-15 | Nueva tarea | Save a description, category and future due date and reload | Pendientes retains all entered details |
| AC-16 | A task due 20/01/2027 | Move it into Hoy on 15/01/2027 | Its due date becomes 15/01/2027 after manual selection |
| AC-17 | A task without a due date | Move it into Hoy | Its due date becomes the current Madrid date |
| AC-18 | Pendientes contains tasks due tomorrow, later and without a date | Cross Madrid midnight | Only the newly due task moves to Hoy, once, without an overdue warning or calendar event |
| AC-19 | Task due 15/01/2027 in Pendientes while Atlas is closed | Open on 17/01/2027 and reload | One card in Hoy dated 15/01/2027 shows Vencida hace 2 días in red |
| AC-20 | A new task is due today | Save and reload | It appears once in Hoy today without manual selection |
| AC-21 | Fresh board with the nine defaults | Rename Trabajo and archive Ocio, then restart | The new name persists and neither original option returns to the picker |
| AC-22 | Nueva tarea contains a draft | Create Viajes inline, select it and save | Draft values persist and the card shows Viajes |
| AC-23 | Tasks with different categories and one without a category | Filter by Viajes and clear the filter | Only matching cards appear until cleared. All cards then return in their original columns |
| AC-24 | A task has a category | Rename and then archive its category | The task retains the renamed label. New tasks cannot select the archived category |
| AC-25 | All optional fields empty | Save two separate drafts titled “ A ” | Two distinct tasks with title A and no optional values are saved |
| AC-26 | Titles with surrounding spaces | Submit 200 and 201 characters after trimming | Accept 200 and reject 201 without truncation or losing the draft |
| AC-27 | A long multiline description | Save and reload | Text and line breaks are preserved |
| AC-28 | Madrid date 15/01/2027 | Try 31/02/2027 then 14/01/2027 | Reject the invalid date and accept the past date without changing it |
| AC-29 | Selected category archived before submission | Save | Reject the inactive selection and preserve the draft |
| AC-30 | Link search available in a later slice | Submit a missing or ineligible target | Reject the link and preserve the draft |
| AC-31 | Two different future deadlines and two undated tasks created at different times | Load Pendientes | Nearest deadline, later deadline, newer undated task, older undated task |
| AC-32 | Two overdue tasks with distinct dates, one automatically due today and one manually selected today | Reload Hoy | Oldest overdue first, then more recent overdue, automatic, manual |
| AC-33 | A board with several categories | Apply a category filter and clear it | Visible tasks keep their relative order and clearing restores the full order |
| AC-34 | A future-dated task manually moved to Hoy | Select Mover a Pendientes that day and reload | Same task and details, no due date or warning, in normal undated order |
| AC-35 | A task automatically moved to Hoy today | Return it to Pendientes and cross midnight | It remains undated in Pendientes and is not automatically moved again |
| AC-36 | A task becomes overdue while its card is open | Attempt to return it after Madrid midnight | Action is unavailable and a stale request cannot clear the date or move the card. The red warning remains |
| AC-37 | IT-001 without compatible modules | Open Nueva tarea | Vincular a is hidden and the task can be saved without links |
| AC-38 | Madrid date 15/01/2027 | Save a task due 12/01/2027 | It immediately appears once in Hoy with its original date, red Vencida hace 3 días and no return action |
| AC-39 | Windows sleeps on 10/01/2027 | Resume twice on 15/01/2027 | Tasks due on 14 and 15 appear once in Hoy with Vencida ayer and Vence hoy respectively. Future and undated tasks remain in Pendientes. No prompts or startup notifications |
| AC-40 | Hoy contains a task due today and one due yesterday | Cross Madrid midnight with a draft open | Labels become Vencida ayer and Vencida hace 2 días. The draft stays intact |
| AC-41 | Madrid clock spans a 23-hour or 25-hour calendar day | Compare consecutive dates across each clock change | Counts advance once per local midnight regardless of elapsed hours |
| AC-42 | Save commits but the response is lost | Retry the same submission | Exactly one stored task and one card |
| AC-43 | Empty board and keyboard only | Open and cancel with Escape, then create, filter and move | Focus is visible and predictable, all actions reachable and empty states clear |
| AC-44 | Reconciliation fails during resume | Restore access and select Reintentar | Error clears, missed tasks appear once and original dates survive |

## Testing and quality checks

After authorisation, follow the architecture map for src/app, src/modules, src/core and shared UI. Verify NVM, Node and npm, PostgreSQL 18 and separate development and test credentials before writes. Scaffold only after approval. Review the initial Drizzle migration and seed defaults once. Verify clean setup and repeat startup on isolated synthetic data. Record tested setup, migration, local launch and recovery commands in the development guide as scripts become available. On migration failure stop, inspect applied state and restore the isolated pre-change snapshot or rebuild a verified disposable test database. Never reset personal data.

| Planned verification | Criteria (all pending except deferred AC-30) |
|---|---|
| Vitest domain and component tests with controlled Madrid clock | 03, 09, 12–14, 16–18, 20, 23, 25–29, 31–36, 38–41 |
| PostgreSQL integration in tests/integration with forced failures and retries | 01–02, 04–05, 07, 10–11, 15–22, 24–25, 29, 32, 34–36, 38–39, 42, 44 |
| Offline Playwright in tests/e2e with localhost reachable, axe and manual keyboard review | 01, 03–04, 06–10, 13–15, 18–24, 31–40, 43–44 |

Record per-ID results and evidence, including manual Windows sleep/resume. Run npm run check and npm run check:full per the development guide, including production build verification. Check at 1680 × 960 CSS px and narrower reference viewports. Record failures, skipped checks and risks. Calendar integration, link validation, personal backup and deployment checks await their respective slices.

## Handoff

The [start prompt](../README.md#start-it-001) is for the owner to send in a fresh conversation. Use the local checkout containing this record, the four PNG references and the [roadmap](../roadmap.md). This specification supersedes the earlier task-board draft. Before branching, verify the current main revision and record the actual base. Preserve any unrelated edits.

After authorisation, first verify the toolchain and isolated databases. Establish the offline Inicio shell and a single persistent task creation and selection path. Then cover category management, automatic date transitions, ordering, returns and failure recovery. Record results for the 43 applicable criteria, including any blocked checks. Leave the branch available for owner review.

Planning on main only. No implementation branch, application code or test runs. All eleven functional topics are agreed. Readiness review passed for scope, exclusions, design references, ownership, prerequisites, failure recovery and verification coverage. AC-30 remains deferred. Await explicit implementation authorisation before starting the foundation or creating an implementation branch.
