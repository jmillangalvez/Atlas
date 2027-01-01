# Sport

[Planning index](../README.md) · [Briefing](../../ATLAS_BRIEFING.md) §§ 7, 10, 13

## Current direction

Count sessions, active days and actual duration separately.

## Proposed stories and acceptance examples

### SPORT-01

As the owner, I want to log past activity directly so I can reconstruct my history.

**Acceptance example** — Add 30 and 45 minutes on the same past day without a calendar event. The report shows two sessions, one active day and 75 minutes.

### SPORT-02

As the owner, I want to reuse a confirmed match so I only record it once.

**Acceptance example** — Confirm a planned 90-minute match as 75 minutes. Repeat the request and refresh. One linked session contributes 75 minutes to applicable totals.

## Connections and limits

Calendar supplies occurrence identity. Goals reads actual activity.

## First discovery question

Which details are required for a manually entered session?

## Handoff

Planning only. Neither story is approved for implementation. Before starting a slice, use the [iteration template](../iteration-template.md) and check the current briefing.
