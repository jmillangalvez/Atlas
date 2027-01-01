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

## Task creation

From Pendientes, Añadir tarea opens a centred Nueva tarea dialog so the owner can enter additional details immediately. Guardar places future or undated tasks in Pendientes and tasks due today or earlier in Hoy. Cancelar or × closes the dialog without creating a task.

Nueva tarea includes Título, Descripción, Categoría, Fecha de vencimiento and optional links to existing Atlas records through a single search when available (IT-001.10). A task may have a due date in Pendientes. Manually moving it into Hoy sets the due date to today in Europe/Madrid, replacing any earlier or later date. Reopening Atlas or retrying the same move never changes it.

## Automatic movement

When a task in Pendientes reaches its due date in Europe/Madrid, Atlas automatically moves it to Hoy without changing the due date or reserving calendar time. Future and undated tasks remain in Pendientes unless selected manually.

See IT-001.11 for missed deadlines and reopening.

## Task categories

Each task can have one optional category, independent of links to other Atlas records. Start with Personal, Trabajo, Hogar, Salud, Deporte, Finanzas, Formación, Ocio and Gestiones. All categories, including defaults, can be renamed or archived. Allow new categories directly from Nueva tarea. Show a subtle category label on each categorised card and support filtering by category. Never recreate renamed or archived defaults on restart or update.

Archiving removes a category from new selections while preserving existing task assignments. Sharing categories with Calendar remains open.

## Required fields and validation

Only Título is required. Trim leading and trailing whitespace before validating and saving 1–200 characters. Duplicate titles are allowed. All other fields start empty. Descripción accepts multiline text without an application character limit. Categoría accepts at most one active category (Sin categoría). Fecha de vencimiento accepts any valid calendar date, including past dates (Sin fecha). When enabled, Vincular a accepts only distinct, existing eligible Atlas records (Sin vincular).

## Task ordering

Use automatic ordering in IT-001. Preserve the order when applying and clearing filters. No explicit priority levels.

- Pendientes shows dated tasks first, nearest deadline first, then undated tasks, newest created first.
- Hoy shows overdue tasks first, oldest deadline first, then tasks automatically added for today, then those selected manually. Keep track of how each task entered Hoy because both groups can have the same due date.
- When enabled, En progreso shows the most recently started tasks first. Completadas always shows the most recently completed tasks first.

In a later iteration, allow manual reordering within Pendientes, Hoy and En progreso by drag-and-drop and keyboard. Preserve manual order across sessions and filtering. Completadas remains automatic.

## Returning to Pendientes

Mover a Pendientes is available for tasks due today in Hoy, whether selected manually or added automatically. Return the same task to Pendientes, clear its due date without restoring any previous date, remove any warning and apply normal Pendientes ordering. Keep the title, description, category and links. The undated task stays in Pendientes until selected again. Overdue tasks cannot return. Check the Madrid date when processing the action, even if the board was open before midnight.

## Task links

A task can link to any number of eligible records, including several in the same module. Hide Vincular a in IT-001. Enable it as compatible modules become available, starting with Proyectos and Objetivos. Use one search grouped by module, show selections as removable labels and prevent duplicate links. Removing a link preserves both records and all other links. Each linked record shows the same To-Do task. Completion remains visible in each linked history without completing the linked records.

## Past deadlines and reopening (IT-001.11)

On save, a task due today or earlier goes directly to Hoy with its entered date. Silently reconcile on opening, reloading, resuming from sleep and at each Europe/Madrid midnight. Move due and overdue tasks from Pendientes into Hoy once, preserve dates and existing Hoy cards, refresh labels and ordering, and leave future and undated tasks in Pendientes. No prompts or startup notifications. Show “Vence hoy” for today. Use red text “Vencida ayer” or “Vencida hace 3 días” with the actual number of Madrid calendar days overdue. Overdue tasks cannot return to Pendientes.

## Overnight behaviour

Unfinished tasks stay in Hoy after midnight in Europe/Madrid. Show red overdue text once the selected day has passed. There is no separate rescheduling action.

## Completion history (later iteration)

Preserve the due date and actual completion time separately. A task due 15/01/2027 and completed 17/01/2027 should show both dates and indicate late completion. A task completed on 15/01/2027 remains on time even when viewed weeks later. Compare calendar days in Europe/Madrid.

## Handoff

TASK-01 is ready for [IT-001](../iterations/IT-001-foundation.md). TASK-02 remains deferred. Neither story is authorised for implementation.
