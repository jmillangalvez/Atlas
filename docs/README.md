# Atlas implementation handoffs

[Working rules](../AGENTS.md) · [Product briefing](../ATLAS_BRIEFING.md) · [Architecture](architecture.md) · [Development guide](development.md) · [Design system](design-system.md) · [Iteration template](iteration-template.md) · [Example board slice](iterations/task-board.md)

**Iteration 0 · Planning only.** No feature or delivery order is approved. The briefing records decisions and takes precedence over draft examples. A story expresses a user outcome. Its examples are candidate tests, including any sample values or behaviours beyond confirmed requirements.

## Iteration register

Follow the [permanent methodology](methodology.md). Keep this register current. Detailed approvals and verification evidence belong in the linked records.

| Iteration | Status | Implementation authority | Next action |
|---|---|---|---|
| [Iteration 0](../ATLAS_BRIEFING.md) | Planning | None | Discuss starting, stopping and updating Atlas locally on Windows. See Decisions 03, 30, 32, 34 and 38. |
| [Unnumbered TASK-01 example](iterations/task-board.md) | Draft | None | Review only if selected. |

## Start a new chat

Use the same checkout or a revision containing the latest handoff. Substitute the relevant ID.

> Follow AGENTS.md and docs/methodology.md. Resume [STORY-ID or ITERATION-ID] from docs/README.md. Check the current files and recorded authorisation, continue within scope and update the handoff. This prompt grants no new implementation approval.

## Story index

| Area | Stories | Planning status |
|---|---|---|
| [Core](modules/core.md) | CORE-01, CORE-02 | Draft |
| [Home](modules/home.md) | HOME-01, HOME-02 | Draft |
| [To-Do](modules/task.md) | TASK-01, TASK-02 | Example slice drafted |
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
