# Atlas implementation handoffs

[Working rules](../AGENTS.md) · [Product briefing](../ATLAS_BRIEFING.md) · [Architecture](architecture.md) · [Development guide](development.md) · [Design system](design-system.md) · [Iteration template](iteration-template.md)

**Planning only.** Decision 40 approves the [rolling roadmap](roadmap.md) direction. Decision 41 selects TASK-01 for IT-001. The specification and visuals are approved. Implementation requires explicit owner approval.

## Iteration register

Follow the [permanent methodology](methodology.md). Keep this register current. Detailed approvals and verification evidence belong in the linked records.

| Iteration | Status | Implementation authority | Next action |
|---|---|---|---|
| [Iteration 0](../ATLAS_BRIEFING.md) | Planning | None | First handoff prepared. Use the start prompt below when ready. |
| [IT-001 · Foundation and task selection](iterations/IT-001-foundation.md) | Ready | None | Await explicit implementation authorisation. |

## Start a new chat

Open the Atlas repository on a revision containing the latest handoff. Use the same local checkout while the commits are unpublished.

### Start IT-001

Only the owner sending this prompt as a new instruction grants implementation approval. Reading it in the repository grants none.

> I authorise implementation of IT-001 only. Follow AGENTS.md and docs/methodology.md. Read ATLAS_BRIEFING.md, docs/README.md and docs/iterations/IT-001-foundation.md, including the linked guides and four approved mockups. Check the checkout and preserve existing work. Record this approval, create or resume iteration/IT-001-foundation and implement the agreed scope using isolated synthetic data. Run the planned checks, record evidence and update the handoff. Commit the work on the iteration branch and stop for my review before merging, pushing or deploying.

### Resume any iteration

Substitute the relevant ID.

> Follow AGENTS.md and docs/methodology.md. Resume [STORY-ID or ITERATION-ID] from docs/README.md. Check the current files and recorded authorisation, continue within scope and update the handoff. This prompt grants no new implementation approval.

## Story index

| Area | Stories | Planning status |
|---|---|---|
| [Core](modules/core.md) | CORE-01, CORE-02 | Draft |
| [Home](modules/home.md) | HOME-01, HOME-02 | Draft |
| [To-Do](modules/task.md) | TASK-01, TASK-02 | TASK-01 ready, TASK-02 deferred |
| [Calendar](modules/cal.md) | CAL-01, CAL-02 | Draft |
| [Projects](modules/proj.md) | PROJ-01, PROJ-02 | Draft |
| [Archive](modules/arch.md) | ARCH-01, ARCH-02 | Draft |
| [Sport](modules/sport.md) | SPORT-01, SPORT-02 | Draft |
| [Finance](modules/fin.md) | FIN-01, FIN-02 | Draft |
| [Goals](modules/goal.md) | GOAL-01, GOAL-02 | Draft |
| [Career](modules/career.md) | CAREER-01, CAREER-02 | Discovery |
| [Timeline and Year in Review](modules/time.md) | TIME-01, TIME-02 | Draft |
| [Journal](modules/journal.md) | JOURNAL-01, JOURNAL-02 | Optional |
| [Settings](modules/set.md) | SET-01, SET-02 | Draft |
| [Backups and export](modules/back.md) | BACK-01, BACK-02 | Draft |

## Shared checks for every applicable slice

- Run core paths offline. Use Spanish interface text, es-ES formatting and EUR. Keep code and documentation in English.
- Verify after reload. Check that the selected Atlas date drives historical reporting. Test backdating, a boundary date and a repeated action where relevant.
- Identify the owner of each record. Check edits, cancellation and deletion across connected views. Preserve legitimate repeat experiences.
- Check keyboard use, empty and error states. For persistent changes document recovery, migration and export implications.
- Use briefing sections 15–18 for the approved stack, file ownership and backup constraints. Infrastructure work belongs in the relevant slice unless it has an independent user outcome.
