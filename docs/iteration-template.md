# Iteration [ID] — [Outcome]

Copy into `docs/iterations/` before filling in. Prefix the methodology, development guide and index links with `../` in the copy.

Follow the [methodology](methodology.md).

**Status** Draft · **Implementation authorisation** None recorded

**Owner instruction** Record date, explicit scope, limits and subsequent changes. **Owner acceptance** Pending.

## Git record

- Branch and base revision on stable `main` — `iteration/IT-XXX-description` or `fix/description`
- Existing edits to preserve and last verified commit when resuming
- Relevant commits, story IDs, tests and migration paths
- Owner acceptance, merge commit and post-merge verification, when applicable
- Local or published status, optional pull request, explicit permissions and remaining branch cleanup

Follow the development guide's Git workflow. Record pending steps honestly. Leave unfinished work on its branch.

## Context

Link the module, story IDs, briefing sections, prior iteration and relevant existing code. Record current behaviour and any assumptions needing confirmation.

List prerequisites, setup, run and verification steps, using synthetic data. Identify dependencies that can wait.

## Scope and decisions

Describe the user outcome, included actions, exclusions and dependencies. Separate approved rules from open questions. Record the owner's decision and date for each consequential choice.

## Interaction and data

Describe the entry point, Spanish controls, normal flow, keyboard use, empty state and failure recovery. Identify record ownership, dates, validation, repeated actions and effects on other modules. Note storage, migration, export and recovery implications or explain why they do not apply.

## Relationship lifecycle checklist

Complete once per cross-module connection before implementation (Decision 28). If none are in scope, state that briefly. Link applicable answers to acceptance IDs and flag deferred integrations separately.

**Connection** — Name the modules and classify the relationship as a shared reference, generated record, calculation or aggregated view.

- [ ] **Ownership** — Which module owns each record and shared field?
- [ ] **Creation** — Which explicit action or configured rule establishes the link? How many links are valid?
- [ ] **Direction** — What is referenced, generated or calculated? How can the owner inspect contributing records?
- [ ] **Editing** — How does each relevant view submit corrections to the same owner? Which plans, dates or totals change or stay intact?
- [ ] **Cancellation** — What remains of the plan and what happens to completed activity?
- [ ] **Archiving and deletion** — Which records, files, links and contributions survive archiving, Papelera and permanent deletion? When is confirmation required?
- [ ] **Restoration** — How are identities, links and totals restored once? What if a dependency is missing?
- [ ] **Repetition and failure** — How are retries distinguished from genuine repeats? Which writes must succeed together? Test a failure and retry.
- [ ] **History** — Which date and time zone determine reporting? How does a date correction affect both periods?

## Acceptance and verification

| Story / criterion | Given | When | Then | Test level and file or manual steps | Result and evidence |
|---|---|---|---|---|---|
| [Story ID] / AC-01 | Initial state | Action | Observable outcome | Planned verification | Pending |

Include a failure case and an applicable regression check. Review the [shared checks](README.md#shared-checks-for-every-applicable-slice). Record readiness gaps and any deferred checks.

### Testing and quality checks

Follow the [development guide](development.md#testing-strategy). Record Pass, Fail, Blocked or Not applicable for each check with evidence or a reason. Add the actual commands and results. A missing required check prevents completion.

- [ ] Confirm isolated database, credentials, storage and synthetic fixtures before writes or cleanup.
- [ ] List tests added or changed and link each acceptance criterion to its results. Include relevant regressions, retries and failure recovery.
- [ ] Run `npm run check` during implementation and `npm run check:full` before closing when available. Identify failed, skipped or unavailable suites and production build status.
- [ ] Verify offline operation with localhost reachable. Check accessibility with automation and manual keyboard and focus testing.
- [ ] Review applicable viewports and screenshot differences. Record deliberate baseline updates and remaining coverage gaps.

## Handoff

- Last verified state, branch or revision, changed files and outstanding local edits
- Commands or manual checks, results, unrun checks and remaining risks
- Current approval limits, blockers and next action
- Links to design references, related decisions and next iteration when known

Update the index and affected module records. Check the definition of done before marking Completed.
