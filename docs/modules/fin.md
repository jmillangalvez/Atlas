# Finance

[Planning index](../README.md) · [Briefing](../../ATLAS_BRIEFING.md) §§ 8, 13

## Current direction

Manual EUR records require an agreed accounting model before implementation.

## Proposed stories and acceptance examples

### FIN-01

As the owner, I want to see my monthly balance so I understand what I saved.

**Acceptance example** — Enter €100 income and €10.10 and €0.20 expenses in January. Excluding February entries, proposed January net savings display as 89,70 €.

### FIN-02

As the owner, I want to correct an expense so my totals remain reliable.

**Acceptance example** — Change the January €10.10 expense to €12.10 and save twice. Exactly two expenses remain and net savings display as 87,70 €.

## Connections and limits

Resolve accounting rules before connecting Goals. Financial details in cross-module views require a separate decision.

## First discovery question

How should transfers, refunds and savings contributions affect net savings?

## Handoff

Planning only. Neither story is approved for implementation. Before starting a slice, use the [iteration template](../iteration-template.md) and check the current briefing.
