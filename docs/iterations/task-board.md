# Candidate iteration — Select a task for today

**Status** Draft · **Implementation authorisation** None · [TASK-01](../modules/task.md) · [Briefing](../../ATLAS_BRIEFING.md) §§ 10–11, 15

## Outcome and limits

Select flexible work offline without scheduling it. This example proposes a board within Inicio with creation and selection only. It can ship before Calendar without introducing a separate task page. Delivery order is open. Project links, completion history, reordering, drag-and-drop, deadlines and Calendar integration can follow separately.

## Proposed interaction

Show Pendientes, Hoy, En progreso and Completadas in that order, including empty columns. From Pendientes use Añadir tarea, enter a title and select Guardar. From the card choose Mover a Hoy. Both actions must be keyboard accessible. Keep failed input available for retry.

To-Do owns the task. Persist its identity, title and board position as a column in local PostgreSQL. Reuse the same record across views. Create no timed event. Include tasks in database recovery and later export. Review any schema change and recovery steps before applying it.

## Candidate acceptance tests

| ID | Given | When | Then |
|---|---|---|---|
| AC-01 | Empty board, offline | Save Revisar guion and reload | One card appears in Pendientes |
| AC-02 | Existing card | Move it to Hoy twice and reload | One task with the original identity is in Hoy and none in Pendientes |
| AC-03 | Blank title | Submit using the keyboard | Show Escribe un título and save nothing |
| AC-04 | Save fails | Retry after recovery | The title is retained and exactly one card is saved |
| AC-05 | A task is selected | Inspect the stored change | No event or time reservation is created. Repeat in Calendar when available |

## Handoff

No implementation or tests run. First confirm whether this is the desired first slice. Before approval resolve overnight behaviour for Hoy and review the proposed interaction, validation and recovery cases. Record the agreed decisions, design and verification results here.
