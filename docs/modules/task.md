# To-Do

[Planning index](../README.md) · [Briefing](../../ATLAS_BRIEFING.md) §§ 4, 10–11

## Current direction

The board has four columns. Tasks can be selected independently of scheduled time.

## Proposed stories and acceptance examples

### TASK-01

As the owner, I want to select a task for today so I can plan without reserving time.

**Acceptance example** — Create “Revisar guion” in Pendientes. Move it to Hoy and reload. It appears once in Hoy and the calendar is unchanged.

### TASK-02

As the owner, I want to finish a linked task so its project retains the work history.

**Acceptance example** — Move a project task through En progreso to Completadas. Reload both views. The same task is complete in both and the project remains open.

## Connections and limits

The standalone board can precede Projects and Goals. Defer linked tests until the source module exists.

## First discovery question

What happens to unfinished Hoy tasks at midnight?

## Handoff

Planning only. Neither story is approved for implementation. Before starting a slice, use the [iteration template](../iteration-template.md) and check the current briefing. See the [standalone board example](../iterations/task-board.md).
