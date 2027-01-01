# Settings

[Planning index](../README.md) · [Briefing](../../ATLAS_BRIEFING.md) §§ 4, 12, 18

## Current direction

Keep preferences limited. The interface uses Spanish, es-ES and EUR.

## Proposed stories and acceptance examples

### SET-01

As the owner, I want to check backup status so I know when my records were last protected.

**Acceptance example** — After a successful backup and a failed attempt, show the failure separately from the last successful recovery point.

### SET-02

As the owner, I want to understand recovery coverage so I can identify unprotected files.

**Acceptance example** — If a backup excludes media, show that limitation before recovery. Never label unknown coverage as complete.

## Connections and limits

Both controls are proposals. Backups owns verification status and coverage.

## First discovery question

Which controls should be in Settings and which can remain in local configuration?

## Handoff

Planning only. Neither story is approved for implementation. Before starting a slice, use the [iteration template](../iteration-template.md) and check the current briefing.
