# Atlas development methodology

This is the standing workflow for every Atlas chat. Work on one useful outcome at a time. Leave enough in the repository for a new chat to continue without a transcript.

## Starting or resuming work

1. Follow [AGENTS.md](../AGENTS.md), read the [briefing](../ATLAS_BRIEFING.md) and check the working tree. Preserve existing edits. Use the [index](README.md) to locate the requested story or iteration.
2. Read its module, iteration record, linked decisions, relevant dependencies and last handoff. Inspect the actual files and tests before relying on a previous report. If the record is missing, check the checkout and report the gap. Never invent prior progress or approval.
3. Briefly state the outcome, current status, scope of authorisation and next action. Continue from that point. A planning question can be answered without creating an iteration.
4. Follow the owner's latest explicit direction. The briefing holds shared decisions, the module explains the user need, and the iteration records the agreed scope and evidence. Draft examples carry no approval. If sources disagree, reconcile them against recorded decisions and current behaviour. Ask one focused question only when a consequential choice remains unresolved.

## Writing stories and selecting a slice

Keep stable module IDs such as `TASK-01`. Use “As the owner, I want to … so I can …” and give an observable example. Mark hypotheses and deferred integrations explicitly. A story may span several iterations. Split work when one outcome can be used and tested independently.

For a selected slice, copy the [template](iteration-template.md) to `docs/iterations/`, assign the next unused ID such as `IT-001` and link it from the index and affected module. Iteration 0 is planning. Leave unselected examples unnumbered. Keep acceptance IDs stable within a slice, for example `IT-001/AC-01`. Record later scope changes with their reason and date.

## Lifecycle

| Status | Evidence |
|---|---|
| Draft | Proposed outcome and story links |
| Discovery | Immediate workflow and open decisions identified |
| Specified | Scope, exclusions, business rules and measurable acceptance criteria agreed |
| Designed | Relevant interactions, data ownership and dependencies described |
| Ready | Readiness checks below satisfied |
| In progress | Explicit implementation authorisation recorded and work underway |
| Testing | Implementation available for verification and owner review |
| Completed | Completion checks below satisfied |

Combine steps in one conversation when useful. Update the record when facts change. If blocked, retain the current status and describe the blocker and next safe action. Revisit affected steps when scope changes. Avoid designing unrelated modules in advance.

## Definition of ready

- The outcome, included work and exclusions are clear. A new chat can find the relevant files or identify what must be created, prerequisites and how to run or test the slice.
- Decisions affecting implementation are settled. Link any design or describe the interaction in words. Identify affected records, integrations and failure behaviour where applicable.
- Given/When/Then examples define success, failure and relevant regressions. Use synthetic data. Apply the [shared checks](README.md#shared-checks-for-every-applicable-slice) selectively and identify deferred checks.
- The next chat can explain what to change and how to verify it without guessing. Open questions outside the slice can wait.

**Ready does not grant permission to implement.** Record the owner's explicit instruction with its date, scope and limits in the iteration. A later chat can resume under that approval while it remains valid. Respect any pause, withdrawal or change of scope. Without approval, stay in planning. Approval for one slice does not extend to another.

## Implementation and definition of done

Make the smallest coherent change within the authorised scope. Check current repository conventions. Keep unrelated work intact. If a new dependency or rule changes the agreed outcome, document it and resolve the affected scope before continuing that part.

Mark Completed only when all of the following hold.

- The agreed behaviour works and every in-scope acceptance criterion has passing evidence. Record actual commands or manual steps, results and regression checks. Label failures and unrun tests honestly. A blocked required test keeps the iteration open.
- Applicable offline, accessibility, localisation, data integrity and recovery checks are covered. Document any migration, backup or rollback steps needed to operate the change.
- Affected documentation, index and handoff reflect the delivered behaviour. The owner has reviewed and accepted the outcome. Log later improvements separately.

## Ending a chat

For any work that changes the plan or implementation, update the relevant record before handing off, even mid-iteration. For project-wide planning use the briefing and index. Keep one current handoff per slice, preserving significant decisions and test evidence.

Record the last verified state, changed paths, outstanding edits, checks and results, approval limits, blockers and one concrete next step. Include the branch and revision when useful. Never include secrets or personal records. State when work is local only. A different checkout needs the same files and edits to resume.

**Fresh-chat check.** Starting at the index, can another chat find the goal, current behaviour, agreed decisions, permission to act, verification steps and next action? Fill any gap before finishing. Never rely on “as discussed” or a previous chat being available.
