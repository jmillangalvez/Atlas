# Backups and export

[Planning index](../README.md) · [Briefing](../../ATLAS_BRIEFING.md) §§ 17–18

## Current direction

Restic and rclone to Google Drive are approved. Multimedia coverage remains open.

## Proposed stories and acceptance examples

### BACK-01

As the owner, I want to recover my records after disk failure so I can resume using Atlas.

**Acceptance example** — Restore a test backup into an isolated location. Compare record counts, links and included files with the test source. Report exclusions and leave live data untouched.

### BACK-02

As the owner, I want to read exported history without Atlas so I retain access to my information.

**Acceptance example** — Export a film with two viewings. Open the export independently and verify both dates and reviews remain linked to the film.

## Connections and limits

Coordinate database and file recovery. Scheduling, retention, recovery credentials, export formats and restore procedure remain open.

## First discovery question

After checking Drive capacity, which originals should be included and how will excluded files be protected?

## Handoff

Planning only. Neither story is approved for implementation. Before starting a slice, use the [iteration template](../iteration-template.md) and check the current briefing.
