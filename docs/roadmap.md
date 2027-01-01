# Atlas implementation roadmap

[Briefing](../ATLAS_BRIEFING.md) §22 · [Iteration register](README.md) · [Methodology](methodology.md) · [Architecture](architecture.md) · [Development](development.md) · [Design system](design-system.md)

**Iteration 0 · Planning only.** Decision 40 approves the direction below. No implementation is authorised. The register tracks current work and links to the scope, acceptance criteria and approval for each selected iteration.

## Approved direction

Build the minimum foundation for a useful daily workspace. Open up manual history capture early, before completing advanced features in any one module. A film watched in January should be easy to record even if posters, recommendations and annual reports arrive much later.

## Delivery milestones

These are proposed outcomes. Each may take several iterations. Review the order with the owner after each usable release.

| Milestone | What the owner can do | Dependencies and review point |
|---|---|---|
| Foundation and first working feature | Open Inicio offline in development, create a task and find it after reloading. | Establish the smallest working path through Next.js, PostgreSQL, Drizzle and tests. Use synthetic data. See [IT-001](iterations/IT-001-foundation.md). |
| Initial daily workspace | Select, progress and finish tasks. See one-off commitments alongside flexible work without losing sight of free time. | Build [Tareas](modules/task.md) and [Calendario](modules/cal.md) inside [Inicio](modules/home.md). Review when the board is useful independently. Keep more complex scheduling for later. |
| Early personal history | Manually record films, books, sporting sessions and expenses offline, including past dates and corrections. | Deliver one workflow at a time. Review which information is hardest to reconstruct. No metadata service, chart or cross-module automation is required to log a record. |
| Connected daily workflows | Handle recurring commitments, exceptions and pending confirmations. Confirm a match once and reuse actual minutes in Sport. | Define cancellation and correction rules first. Test retries, rollback, restored records and independent sessions using CAL-02 and SPORT-02. |
| Deeper modules and reflection | Explore collections, creative work, finances, goals, professional history and annual summaries. | Choose later increments from the options below once their source records exist. |
| Consolidation | Recover, export and maintain the personal installation independently. | Rehearse a clean-machine recovery, review accessibility and performance, and agree what a mature release means after real use. |

## First iteration selected

**Decision 41 — select a task for today.** [IT-001](iterations/IT-001-foundation.md) combines the minimum application shell and tooling with [TASK-01](modules/task.md).

1. Verify the supported Node.js 26 patch and npm environment, including the unresolved NVM detection issue. Use isolated development and test databases and synthetic fixtures.
2. Show the four Spanish columns on Inicio. Create “Revisar guion” in Pendientes, move it to Hoy and reload offline. Verify one persistent task and no scheduled event.
3. Check keyboard operation, validation, failed saves and repeated moves. Document setup and evidence for the next chat. Defer calendar rendering, drag-and-drop, project links and release packaging.

Unfinished tasks remain in Hoy with a red overdue message once overdue. Tasks automatically enter Hoy on their due date. Manually moving a task into Hoy replaces any manually entered due date with the Madrid date of the move. Returning a task due today to Pendientes clears the date. Overdue tasks cannot return. Later completion uses that effective date. On save, startup, resume and Madrid midnight, apply IT-001.11 silently and preserve missed deadlines. Specification and visuals approved. Await explicit implementation authorisation. IT-001 is an internal demonstration. Personal use has separate requirements.

## First personal release

Before relying on Atlas for real records, verify the applicable protections from Decisions 30–33 and 39. Demonstrate local PIN and session controls, environment isolation, protected configuration, the standalone Windows launcher, backups and isolated restoration with the recovery kit. Check corrections, recovery and portable export for supported records. Identify any excluded media. A working development build or a merge into main never activates a personal release.

## Early capture and later options

| Area | Early capability | Later options |
|---|---|---|
| [Archivo](modules/arch.md) | Manual films and separate viewings, including repeats. Add a book completion story during discovery. | Reviews, ratings, series, albums, optional metadata, covers and cultural statistics |
| [Deporte](modules/sport.md) | Log activity date and duration directly. Distinguish sessions from unique active days. | Linked confirmations, charts and heatmaps |
| [Finanzas](modules/fin.md) | Agree on accounting rules before recording expenses in exact cents. Verify corrections. | Income, categories, savings, recurring entries and reports |
| [Proyectos](modules/proj.md) | Define managed originals and recovery coverage before relying on file imports. | Standalone pieces, galleries, project tasks and creative versions |
| [Objetivos](modules/goal.md) | Establish targets and progress rules. | Connect one qualifying source at a time, then add milestones and comparisons |
| [Carrera](modules/career.md) | Discover a real professional workflow with the owner. | Define boundaries with Projects and Goals after discovery |
| [Historia](modules/time.md) | Revisit records by meaningful date in Cronología. | Resumen anual, privacy choices and portable retrospectives |

Develop [Core](modules/core.md), [Settings](modules/set.md) and [backup and export](modules/back.md) alongside the features that need them. Resolve Google Drive capacity and any alternate protection for excluded originals before depending on media recovery. Journal remains optional.

## Maintaining this roadmap

Keep detailed plans limited to the next one or two iterations. Record actual scope and checks in the iteration file. After a release, update the register and this roadmap with the delivered outcome, unresolved gaps and next priority. Preserve earlier behaviour through regression tests. Assign versions independently of iteration IDs and avoid fixing later dates before there is delivery evidence.
