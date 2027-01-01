# Calendar

[Planning index](../README.md) · [Briefing](../../ATLAS_BRIEFING.md) §§ 10–11, 13, 15

## Current direction

Commitments may recur. Confirmation applies to individual occurrences.

## Proposed stories and acceptance examples

### CAL-01

As the owner, I want to skip a single workday so leave does not change my normal schedule.

**Acceptance example** — Create a weekly series and remove one date. The previous and following weeks remain unchanged after reload.

### CAL-02

As the owner, I want to confirm actual activity so planned time does not inflate my totals.

**Acceptance example** — A checked linked 90-minute event contributes nothing before confirmation. Confirm 75 minutes twice. The plan stays at 90 and Sport shows one 75-minute session.

## Connections and limits

Home shows pending occurrences. Sport owns sessions. FullCalendar only presents the schedule.

## First discovery question

How should editing an already confirmed occurrence affect its linked record?

## Handoff

Planning only. Neither story is approved for implementation. Before starting a slice, use the [iteration template](../iteration-template.md) and check the current briefing.
