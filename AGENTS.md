# Working on Atlas

Read [ATLAS_BRIEFING.md](ATLAS_BRIEFING.md) before proposing changes. Sections 4, 10–13 and 21–24 cover current decisions, workflows and next steps. Keep the briefing current as the owner approves changes.

## Handoff on 31 December 2026

- Iteration 0 is in planning. Only the handoff documents have been requested. The owner has not authorised application development. Wait for explicit approval before writing application code, scaffolding, installing dependencies or creating migrations.
- On resuming in Codex, briefly confirm your understanding and check repository access first. Inspect the repository root, branch, status, Git identity availability and remote connectivity without exposing credentials. Verify staging and commit permissions without altering project history or the owner's index. Report any capability you cannot verify. A successful remote read does not prove push access.
- The previous Work session could edit files in the Atlas repository on Windows but could not write to its .git directory or resolve github.com. Recheck in the current environment. Preserve existing edits, including these handoff files. No push has been requested.
- Next discuss the general technology structure. Compare a single Next.js application and a separate backend in terms of actual Atlas workflows. PostgreSQL is preferred. The stack and first implementation slice remain open. Avoid repeating discovery already covered in the briefing.

## Collaboration

- Speak with the owner in English. Write documentation, code and identifiers in English. Use Spanish for visible interface text, es-ES formatting and EUR.
- Keep discussions focused. Ask one concrete question at a time when a decision needs the owner. Offer a recommendation with a short explanation. Avoid long questionnaires.
- Support product analysis, design, architecture and technical writing. Challenge avoidable complexity. Distinguish approved decisions, proposals, open issues and future possibilities. Discuss consequential choices with the owner.
- Work in small iterations. Discover the immediate need, document the relevant rules and acceptance criteria, design, implement once authorised, test and review together. Do not require complete specifications for every module upfront.
- Keep Markdown documentation in the repository. Add detailed specifications and decision records when useful. Update affected documents alongside changes and report what was tested and what remains uncertain.

## Product principles

- Atlas is a private, single-user, local-first Windows web application. Core workflows must work offline with no mandatory recurring infrastructure cost. Preserve a feasible path to remote access without building multi-user infrastructure.
- Home combines an interactive Calendar, a Trello-style task board and pending event confirmations. Keep free time visible. Selecting Today does not schedule an event.
- Record once and reuse information across modules. Preserve actual dates and repeat experiences. Check corrections, cancellations and repeated actions for double counting. Keep connected tasks visible in their project or goal history.
- Protect personal data. Keep private records, multimedia, database contents, backups and secrets outside version control. Design for export, verified backups and recovery from the beginning.
- Track personal history from 1 January 2027. The owner will enter earlier records manually once features are ready. No temporary spreadsheet is needed.
