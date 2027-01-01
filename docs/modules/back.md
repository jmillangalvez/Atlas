# Backups and export

[Planning index](../README.md) · [Briefing](../../ATLAS_BRIEFING.md) §§ 17–18

## Current direction

Decision 32 sets daily backups at 22:00 Europe/Madrid, retention, verification and isolated restoration. See briefing section 18 for the full policy. Multimedia coverage remains open.

## Proposed stories and acceptance examples

### BACK-01

As the owner, I want to recover my records after disk failure so I can resume using Atlas.

**Acceptance example** — Restore a test backup into an isolated location. Compare record counts, links and included files with the test source. Report exclusions and leave live data untouched.

### BACK-02

As the owner, I want to read exported history without Atlas so I retain access to my information.

**Acceptance example** — Export a film with two viewings. Open the export independently and verify both dates and reviews remain linked to the film.

## Connections and limits

Coordinate database and file recovery. Test with synthetic fixtures in isolated storage. Decision 33 defines export scope, formats and safeguards. Per-module field mappings, recovery kit storage and detailed PIN reset steps remain open.

## First discovery question

After checking Drive capacity, which originals should be included and how will excluded files be protected?

## Handoff

Planning only. Neither story is approved for implementation. Before starting a slice, use the [iteration template](../iteration-template.md) and check the current briefing.
