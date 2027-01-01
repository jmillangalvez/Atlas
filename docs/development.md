# Atlas development guide

[Briefing](../ATLAS_BRIEFING.md) · [Architecture](architecture.md) · [Design system](design-system.md) · [Methodology](methodology.md) · [Iteration index](README.md)

**Status — Iteration 0, planning only.** Decisions 34–39 establish engineering and operating conventions. Git conventions apply now. The npm scripts, configuration files and launcher described here are planned. This guide grants no permission to scaffold, install packages, create migrations or implement features.

## Starting an authorised iteration

1. Follow [AGENTS.md](../AGENTS.md). Read the iteration scope, owner approval, relevant module stories and last handoff. Inspect the checkout and preserve unrelated edits.
2. Verify the active Node.js and npm versions and inspect the actual scripts in the root package manifest. During initial setup, verify NVM for Windows recognises its installations before switching versions. Preserve other projects' environments.
3. Use Node.js 26 LTS x64 and npm on Windows. Validate the compatible patch, record it in `.nvmrc` and document the tested npm version. Use project-local tools and a single root package.
4. Once a lockfile exists, use `npm ci` for a clean, reproducible install. Use `npm install` for intentional dependency changes. Review and commit manifest and lockfile changes together. Check licensing, maintenance and compatibility. Separate development tools from runtime dependencies and test upgrades deliberately.
5. Confirm the selected database and storage roots belong to development or testing before writing. Use synthetic data. Keep personal data, logs, backups and secrets outside Git. Follow briefing sections 14 and 18.

## Windows operating workflow

Decision 39 separates everyday use from development. Users should be able to launch Atlas without a terminal, Internet connection or a build step.

| Environment | Local endpoint | Code and data |
|---|---|---|
| Development | `http://127.0.0.1:3000` | Development checkout, `npm run dev`, synthetic data in `atlas_development` |
| Personal | `http://127.0.0.1:3100` | Accepted production build with isolated dependencies, personal database `atlas` |

Bind both servers explicitly to loopback. Keep versioned releases and the launcher outside the Git checkout. Keep private media, logs, configuration and protected credentials outside replaceable release directories. Validate actual paths during setup. Neither branch switching nor development package changes should affect a running personal release.

### Launch, lock and stop

1. A Windows shortcut requests the personal installation. Verify the expected Atlas instance and database are healthy. If absent, start one server and wait for readiness. Handle repeated launches without duplicating processes. If an unrelated process occupies the port, report the conflict without terminating it or opening its page.
2. Open the dedicated standalone browser window, with a regular browser tab as fallback. Honour the PIN and valid persistent sessions. Verify browser compatibility, offline startup and profile behaviour before selecting the launch mechanism. Browser app mode and an installable PWA remain candidates.
3. Closing the window leaves the server available. Locking requires fresh PIN authentication. Provide a deliberate stop action that gracefully finishes or safely aborts outstanding writes and stops only the personal Atlas process. End the process when the Windows session ends. Keep automatic sign-in startup off initially.
4. Never stop the shared PostgreSQL service or disable independent scheduled backups when stopping Atlas. Give actionable Spanish diagnostics without recording private content or secrets.

### Controlled updates and rollback

1. Prepare a versioned production build from an accepted revision on `main`. Verify the release candidate with isolated data, including migration and startup checks. Installation is a separate owner decision. Never auto-update from GitHub.
2. Before modifying the personal installation, pause writes, coordinate with backup jobs and verify a current recovery point covering the latest data. If backup preparation fails, stop the update and return the current release to service.
3. Stop the personal server, apply approved migrations and activate the staged release. Start it and verify the version, database, managed storage, authentication and essential offline workflows before resuming normal use.
4. Retain at least the previous working release. Reactivate it only when compatible with the database and storage. Otherwise follow Decision 32 for isolated recovery, explain any risk to newer records and obtain explicit confirmation before switching. Record the outcome and remaining risks.

## Language and naming

Use English for technical identifiers, URLs, comments, diagnostics and documentation. Use Spanish for visible text, accessible labels and actionable errors. Use Core formatting helpers for es-ES, EUR and Europe/Madrid conventions.

| Subject | Convention | Example |
|---|---|---|
| Variables and functions | camelCase, descriptive verbs for operations | `completedTasks`, `calculateProgress` |
| Booleans | Readable predicates | `isCompleted`, `hasDeadline` |
| Components, types and interfaces | PascalCase | `TaskCard`, `TaskDetails` |
| Hooks | camelCase starting with use | `useTaskBoard` |
| Global constants | UPPER_SNAKE_CASE | `DEFAULT_TIME_ZONE` |
| Directories and ordinary source files | Lowercase, kebab-case for multiple words | `archive/`, `task-repository.ts` |
| React component and hook files | Match the exported component or hook | `TaskCard.tsx`, `useTaskBoard.ts` |
| Tests | Identify the tested behaviour and level | `progress.test.ts`, `confirmation.integration.test.ts`, `task-board.spec.ts` |
| Documentation | Descriptive kebab-case for new guides | `design-system.md` |

Preserve established story IDs, existing document paths, framework-required filenames and generated shadcn/ui naming.

### PostgreSQL and Drizzle

Use plural English snake_case tables such as `sport_activities`. Use snake_case columns, `id` primary keys and descriptive foreign keys such as `project_id`. Map them to camelCase TypeScript properties through Drizzle. Use `is_archived` for a boolean, `activity_date` for a date and `completed_at` for an instant. Name measured fields with units such as `duration_seconds` and `amount_cents`. These examples describe naming only. Introduce fields when the workflow requires them.

## TypeScript and application boundaries

- Enable strict TypeScript checking, including null checks and no implicit any. Prefer local inference and explicit public contracts. Avoid `any` unless narrowly justified. Accept untrusted values as `unknown` and validate them at runtime on the server. Evaluate `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes` during setup.
- Map `@/` to `src/`. Import other modules only through public entry points. Keep private repositories, secrets and database access on the server. Avoid cycles. Core remains independent of module business rules. Enforce import restrictions through lint rules where practical.
- Use functional React components. Prefer Server Components for rendering where appropriate. Limit Client Components to browser interaction. Keep state local where practical and introduce global state tooling only for an identified need.
- Keep routes thin and rules with the owning module. Use shared shadcn/ui components, Tailwind and semantic CSS variables. Keep raw palette values in design tokens. Follow the [architecture](architecture.md) for cross-module transactions and test locations.

## Errors and documentation

Validate before persistence. Distinguish invalid inputs from unexpected failures. Preserve input and offer a recovery action when possible. For example, show “No se ha podido guardar la actividad. Inténtalo de nuevo.” and use a diagnostic identifier such as `SPORT_ACTIVITY_SAVE_FAILED` internally. Never display raw database errors or log secrets or personal content. Never silently discard a failure.

Comment on non-obvious reasoning, particularly rounding, historical dates, recurrence exceptions, security and consistency across modules. Document consequential public operations with inputs, outputs, side effects and failure behaviour.

## Formatting and linting

| Setting | Standard |
|---|---|
| Encoding and line endings | UTF-8, LF, final newline |
| Indentation and preferred print width | 2 spaces, 100 characters |
| Strings and JSX attributes | Single quotes in TypeScript and JavaScript, double quotes for JSX attributes |
| Punctuation | Semicolons, trailing commas where supported, parentheses around arrow parameters |
| Tailwind classes | Automatic sorting with `prettier-plugin-tailwindcss` |

Use Prettier for formatting and the ESLint CLI with flat configuration for code quality. Include the Next.js Core Web Vitals and TypeScript presets, then disable conflicting formatting rules with `eslint-config-prettier`. Check unused imports, React Hooks, accessibility and module boundaries. Document any necessary suppression at the narrowest scope. Review automated fixes and keep formatting changes within the task.

When setup is authorised, align `.editorconfig`, `.gitattributes`, `.prettierrc`, `.prettierignore`, `eslint.config.mjs`, `tsconfig.json` and `package.json`. Apply LF rules to text and preserve binary assets. Avoid unrelated line-ending churn. Mandatory Git hooks are deferred.

## Planned npm commands

| Command | Purpose |
|---|---|
| `npm run dev` | Start local development |
| `npm run build` | Create and verify a production build |
| `npm run start` | Run the built application locally |
| `npm run lint` | Check code quality and imports |
| `npm run lint:fix` | Apply available lint fixes and review the diff |
| `npm run format` | Format intended files |
| `npm run format:check` | Verify formatting without editing files |
| `npm run typecheck` | Check TypeScript without emitting output |
| `npm test` | Run unit and component tests once |
| `npm run test:watch` | Rerun tests during editing |
| `npm run test:integration` | Run isolated database and cross-module tests |
| `npm run test:e2e` | Run browser journeys |
| `npm run test:visual` | Compare selected stable screens with reviewed baselines |
| `npm run test:coverage` | Report Vitest coverage using V8 |
| `npm run check` | Run format:check, lint, typecheck and npm test without auto-fixing files |
| `npm run check:full` | Run check, integration tests, production build, end-to-end tests, applicable visual checks and coverage reporting |

## Testing strategy

Introduce tools as authorised features need them. Map each criterion to the simplest reliable test and add broader checks for risks that cross boundaries.

| Level | Tool and location | Example |
|---|---|---|
| Unit | Vitest beside the source | Verify exact cents, Madrid date boundaries and unique active days |
| Component | Vitest, React Testing Library and user-event beside the component | Submit a blank title by keyboard and verify Spanish feedback and retained input |
| Integration | Vitest and PostgreSQL 18 in `tests/integration/` | Force a linked session write to fail, check rollback, retry and confirm one contribution |
| Browser | Playwright in `tests/e2e/` | Unlock Atlas, move a task to Hoy, reload and verify its state without an event |

Exercise async Server Components through browser flows. Test the production build against isolated test resources. Run axe-core with Playwright and manually check keyboard navigation, focus, meaningful labels, readability and reduced motion. Verify offline behaviour by blocking external network access while keeping localhost available. Check local assets, core workflows and graceful handling of unavailable integrations.

### Isolation before setup and cleanup

- Separate `atlas`, `atlas_development` and `atlas_test` databases with distinct roles and storage roots. The test role must have no access to personal data. Use only synthetic fixtures in development and tests.
- Validate the explicit test environment, actual connected database, role and resolved file paths before test writes or resets. Abort on missing, ambiguous or non-test targets. Restrict cleanup to verified test resources, including browser server processes.
- Simulate external APIs by default. Never send test data to the owner's Google Drive. Use disposable local backup fixtures for recovery tests.

### Coverage and regressions

Use coverage reports to find untested branches. Indicative targets are 95–100% for money, goal calculations and core dates, 90–100% for cross-module rules, at least 90% for validation and at least 85% for general business logic. These are review guides. A high percentage cannot replace evidence for a critical behaviour.

For defects, reproduce the failure in a test where practical, verify it fails for the expected reason, apply the fix and rerun affected suites. Cover corrections, retries, legitimate repeats, archiving, deletion and restoration as features appear.

Use selective Playwright screenshots once layouts stabilise. Start at 1680 × 960 CSS px and check 1440 × 900, 1280 × 800 and 1024 × 768 where relevant. Fix synthetic data, dates, fonts, browser version and animation state. Review changes before replacing baselines and record intentional differences.

## Verification and handoff

Resolve type and lint errors, explain warnings, pass formatting and applicable automated checks, and verify the production build where relevant. Check the diff for unrelated edits. Record commands, results, failures, unrun checks and remaining risks against the [iteration criteria](iteration-template.md). Update affected documentation and follow the methodology for owner acceptance.

Run the standard check regularly and the full check before closing an implementation iteration once applicable infrastructure exists. Record any unavailable checks explicitly. A blocked required test keeps the iteration open.

## Git workflow

Decision 38 keeps `main` stable. Work locally by default. A commit, merge or tag does not grant permission to publish it.

| Work | Branch | Example |
|---|---|---|
| General planning and documentation only | `main` | Approve a shared convention or prepare an iteration |
| Authorised implementation | `iteration/IT-XXX-description` | `iteration/IT-002-task-board` |
| Independent bug correction | `fix/description` | `fix/duplicate-sport-session` |

### Start or resume

Inspect the current branch, base revision, staged changes and working tree. Preserve existing edits, including work from another chat. Record the branch and base in the iteration. Start new work from verified stable `main` or resume the recorded branch after comparing it with the handoff. Keep implementation documentation, tests and required migrations on that branch. Prefer sequential work. Separate worktrees are an option for simultaneous branches later.

### Commit

Use small, coherent English Conventional Commits. Write a short imperative summary such as `feat(tasks): persist task selection`. Use a scope when it clarifies ownership. Types include `feat`, `fix`, `docs`, `refactor`, `test`, `style`, `perf`, `build`, `ci`, `chore` and `revert`. Include iteration and story IDs in the body where applicable.

Stage intended paths only. Review `git diff --cached --stat`, the staged diff and `git diff --cached --check`. Inspect binary assets separately. Exclude secrets, private data, backups, dependencies, generated builds and unrelated changes. Verify status and record the commit IDs after committing.

### Review, integrate and release

1. Review the branch diff, verification evidence and handoff. Resolve conflicts without discarding other work. Recheck the combined result if the base changes.
2. Record owner acceptance. Only then integrate passing work into `main` with `git merge --no-ff`, identifying the iteration or fix. Verify the merged state and record the integration result. Leave unfinished work on its branch.
3. Pull requests are optional for significant reviews. Obtain explicit owner authorisation before publishing or pushing to GitHub. Obtain separate explicit approval for rewriting shared history, force-pushing or deleting temporary branches. Clean up only after successful integration and verification.
4. Use Semantic Versioning for usable releases and Git tags such as `v0.1.0` for release milestones. Iteration IDs track delivery work independently. Multiple iterations may contribute to a release.
