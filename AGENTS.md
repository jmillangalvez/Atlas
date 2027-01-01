# Working on Atlas

Every Atlas conversation must read and follow the [development methodology](docs/methodology.md) and read [ATLAS_BRIEFING.md](ATLAS_BRIEFING.md) before proposing changes. Use the [handoff index](docs/README.md) to resume the requested work. Keep the briefing current as the owner approves changes.

## Repository access and authorisation

- Check the index and current iteration record for status. Require explicit owner approval for the relevant slice before writing application code, scaffolding, installing dependencies or creating migrations. Honour existing valid approval within its recorded scope.
- On resuming in Codex, briefly confirm your understanding and check repository access first. Inspect the repository root, branch, status, Git identity availability and remote connectivity without exposing credentials. Verify staging and commit permissions without altering project history or the owner's index. Report any capability you cannot verify. A successful remote read does not prove push access.
- Preserve existing edits. Do not push without explicit authorisation. Section 15 of the briefing records approved technology decisions. Avoid repeating completed discovery.

## Git workflow

- Follow [Decision 38](docs/development.md#git-workflow). Check the branch, index and working tree before editing. Preserve existing work. General planning documents may go directly on stable `main`.
- Create or resume `iteration/IT-XXX-description` for authorised implementation or `fix/description` for independent fixes. Keep related tests, migrations and handoffs with the change.
- Review staged paths and content. Exclude unrelated edits, secrets, personal data, dependencies and build outputs. Make small English Conventional Commits.
- Merge only tested, owner-accepted work into `main` using `--no-ff`. Verify integration before any approved branch cleanup. Require explicit permission for pushes, publishing pull requests, rewriting shared history, force-pushing or deleting branches.

## Collaboration

- For module work, start with [the handoff index](docs/README.md) and follow the [technical architecture reference](docs/architecture.md) and [development guide](docs/development.md). Treat draft stories as proposals. Update the relevant iteration record with decisions, verification and remaining work before handing off.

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
