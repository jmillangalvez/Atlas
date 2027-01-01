# Core

[Planning index](../README.md) · [Briefing](../../ATLAS_BRIEFING.md) §§ 12–13, 15, 17

## Current direction

Shared infrastructure supports modules. Each module owns its business rules.

## Proposed stories and acceptance examples

### CORE-01

As the owner, I want to import a file once so I can keep it after moving the source.

**Acceptance example** — Import a photograph, move the source and reopen the saved record. The managed copy still opens and the original filename is available.

### CORE-02

As the owner, I want to recover from a failed import so I can retry safely.

**Acceptance example** — Interrupt copying before completion. No usable attachment is reported, the source is unchanged and retry produces one working attachment.

## Connections and limits

Projects supplies the attachment context. See Backups for recovery.

## First discovery question

How should importing identical files twice behave?

## Handoff

Planning only. Neither story is approved for implementation. Before starting a slice, use the [iteration template](../iteration-template.md) and check the current briefing.
