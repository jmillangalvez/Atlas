# ATLAS — Personal Operating System

**Tagline:** A map of your life.

**Project status:** Planning and documentation — pre-development.

---

# 1. Project introduction

Atlas is a private, personalised web application designed to become my personal digital ecosystem. Its purpose is to centralise, organise, record, preserve and analyse different aspects of my life within a single interconnected platform.

The original inspiration comes from Notion. However, after evaluating its capabilities and limitations, I have decided to develop a custom application rather than depend on Notion or another existing productivity platform.

Atlas is not intended to become a Notion clone. It should not be a generic productivity application, but a collection of specialised modules designed specifically around my personal needs, interests, activities and habits.

The application will initially be exclusively for personal use, with a single user, and will run locally on my Windows computer.

In the future, it may be deployed online to allow access from different computers, smartphones and tablets.

# 2. Vision

Atlas should become a long-term digital representation of my life: a place where I can record what I experience, what I create, what I achieve and what I want to accomplish.

It should combine:

- A personal cultural archive.
- A multidisciplinary creative portfolio.
- A creative project management system.
- A personal finance tracker.
- A sports and physical activity tracker.
- An annual goal management system.
- A personal calendar.
- A daily workspace connecting Calendar, To-Do and the rest of Atlas.

The application should evolve alongside my life, allowing new functionality and modules to be added in the future.

Atlas should be something I enjoy opening and using every day.

# 3. Fundamental principles

All design and development decisions should respect the following principles:

- **Personal:** Built around my specific needs.
- **Modular:** Each space has its own functionality and interface.
- **Interconnected:** Modules can share information and interact with each other.
- **Expandable:** New modules can be added without redesigning the entire system.
- **Private:** Personal information must remain protected.
- **Data ownership:** I must retain control of my information and files.
- **Local-first:** Initially hosted and used entirely on my computer.
- **Zero recurring infrastructure costs:** No mandatory paid services during the initial phase.
- **Cloud-ready:** Prepared for potential future online deployment.
- **Visually appealing:** The experience should be modern, elegant and enjoyable.
- **Practical:** Recording information should require as little effort as possible.
- **Maintainable:** Avoid unnecessary technical complexity and overengineering.
- **Long-term preservation:** Information and creative files should remain accessible for years.

# 4. Product decisions and scope

## Where we are on 31 December 2026

Atlas is in Iteration 0, planning only. The owner has approved an iterative approach and the application architecture in section 15. We will settle the remaining technology choices as needed, then define and deliver one small feature at a time. Implementation still needs explicit approval.

This file incorporates the original briefing and subsequent discovery. Confirmed decisions guide the project. Lists of potential features, examples, technical candidates and proposed workflows are options to discuss when relevant. Initial scope describes the direction of the product across several iterations. The first release is still open.

## A day with Atlas

The past, present and future matter equally. Detailed history makes progress visible, daily organisation keeps commitments manageable and future goals provide motivation.

- **Morning.** Check commitments and free time, then move a realistic selection of tasks into Today.
- **During the day.** Choose tasks as time permits. Capture activities, expenses, creative work and other updates once, wherever convenient.
- **Evening.** Confirm relevant events, review progress and optionally write a journal entry.

Personal tracking begins on **1 January 2027**, independently of the release date. The owner will record information elsewhere and enter it manually later. Support backdating to the actual experience date. A temporary spreadsheet and a dedicated launch import are unnecessary.

## Scope

- **Home** combines Calendar and To-Do, with event confirmations.
- **Calendar and To-Do** organise time commitments and flexible work across Atlas.
- **Projects, Archive, Sport, Finance, Goals and Career** provide specialised views and workflows. Career is confirmed. Its boundaries still need discovery.
- **Historia** brings together Timeline (Cronología) and Year in Review (Resumen anual) as tabs on one page.
- **Journal** is a welcome idea for daily reflection. Confirm its inclusion and timing before scheduling work.
- **Core and Settings** provide shared capabilities and basic preferences. Prefer a stable interface that the owner can change in code. Extensive user configuration is unnecessary.
- **Travel and Health** are possible later additions.
- Separate Memories, Learning, People, Wishlist, Documents and Habits modules are outside current scope. Birthdays can be recurring events, creative progress can demonstrate learning and personal documents remain in Drive. Creative project files still belong in Projects.

## Language and conventions

Use English for conversations, documentation, code and identifiers. Use Spanish for the interface, Spanish (Spain) date and number conventions and EUR for currency.

## Decision 25 — Dates and time (approved)

Use **Europe/Madrid** as the default time zone, **es-ES** formatting, a 24-hour clock and Monday as the first day of the week.

- Use one date per experience in Atlas. Default to today in Madrid for a new manual entry and allow the owner to select an earlier date. Do not require or retain a separate registration date for the experience.
- Use the chosen date for history, statistics and qualifying goal progress. A viewing entered in March with 15/01/2027 selected counts in January. Editing its review leaves the date unchanged. Correcting the date moves its contribution exactly once. Preserve repeat experiences separately.
- Store date-only values as calendar dates. Do not invent a time or shift the day when the display time zone changes. Use precise instants for timed actions and preserve the scheduling time zone for recurring events. A weekly 19:00 Madrid event stays at 19:00 across daylight saving changes.
- Keep distinct dates where the workflow needs them, including planned versus actual events, task deadlines versus completion and goal period boundaries. Scheduled activity alone does not count as completed work. Use the transaction, activity or completion date appropriate to each report.

## Decision 29 — Monetary values, measurements and formatting (approved)

Centralise reusable formatting in Core and add support as each workflow needs it. Keep raw values separate from Spanish display strings.

- **Money.** Use EUR and store ordinary amounts as integer cents. Use exact arithmetic and define rounding rules for calculations requiring extra precision. Display two decimals, a decimal comma, period grouping and a space before the euro symbol, for example 1.250,00 €. Accept unambiguous entries such as 25,5 or 25.50. Ask for clarification when separators are ambiguous. The accounting model remains open for Finance discovery.
- **Duration.** Store elapsed time in integer seconds. Present 5400 seconds as 1 h 30 min. Accept hours and minutes for routine entries and show seconds where useful.
- **Measurements.** Use metric units. Store distance and elevation in metres, weight in grams, temperature in °C and energy in kcal where applicable. Derive speed and pace from distance and elapsed time when possible. Store file sizes in bytes and image dimensions in pixels.
- **Precision.** Use es-ES formatting. Preserve calculation precision and round for display. Omit unnecessary trailing zeros outside money. Show percentages with up to one decimal place by default. Allow progress above 100%, for example 27 of 24 books gives 112,5 %.
- **Missing values.** Distinguish zero from unknown, unrated or undefined values. Show a dash or a contextual label such as Sin valorar. Defer rating scales to Archive discovery.

---

# 5. Projects

## Purpose

Projects will be my personal creative space, where I can store, organise, develop and preserve artistic creations, creative ideas and projects across multiple disciplines.

It should combine the functionality of a private creative portfolio, an idea repository and a creative project management system.

## Creative disciplines

The module should support, among others:

- Drawing
- Painting
- Illustration
- Photography
- Music
- Audio recordings
- Video
- Filmmaking
- Writing
- Poetry
- Scripts and screenplays
- Graphic design
- Digital art
- Other creative disciplines

The system must allow new disciplines to be added in the future.

## Potential functionality

- Create and organise creative projects.
- Store individual creative pieces.
- Record ideas and inspiration.
- Upload images, videos, audio files and documents.
- Add written content and notes.
- Create multimedia galleries.
- Play audio and video directly within the application.
- Organise projects by category, discipline, status and tags.
- Record creation and modification dates.
- Track project milestones and progress.
- Preserve different versions of creative work.
- Connect related projects and creative pieces.
- Search and filter the entire creative collection.

Possible project statuses could include Idea, Planned, In Progress, On Hold, Completed and Archived.

A project may contain multiple creative pieces, files, notes and ideas.

The module should also support standalone creative pieces that do not necessarily belong to a larger project.

## Visual approach

Projects should be visually oriented, using galleries, artwork previews, project covers, multimedia players and dedicated project pages rather than relying exclusively on database tables.

It should feel like a private digital creative studio.

---

# 6. Archive

## Purpose

Archive will be my personal cultural consumption database.

It will allow me to record, organise, rate and review the cultural and artistic content I consume throughout my life.

## Content categories

Initial categories should include:

- Films
- TV shows
- Books
- Music albums

Potential future categories include:

- Video games
- Documentaries
- Short films
- Podcasts
- Comics and graphic novels
- Theatre
- Exhibitions
- Concerts
- Other cultural experiences

The system should be designed to support additional media types.

## Potential functionality

- Add items to my personal archive.
- Record consumption dates.
- Rate content using a personalised rating system.
- Write personal reviews and observations.
- Mark favourites.
- Organise content using categories, genres and tags.
- Maintain watchlists, reading lists and listening lists.
- Track consumption status.
- Record repeated consumption, such as rewatching a film or rereading a book.
- Search, sort and filter content.
- Visualise consumption statistics.
- Generate monthly and annual summaries.
- Create personal rankings and collections.

## Experience history

Preserve each viewing, reading or listening experience separately from the work itself. For instance, watching the same film twice can produce two dates, two ratings and two sets of notes. Editing the second review must leave the first intact. Decide how to display an overall rating and count repeats towards goals during Archive discovery.

## External metadata

Where appropriate, Atlas should be able to retrieve information automatically from external APIs.

Potential services include:

- TMDB for films and television.
- Open Library or Google Books for books.
- MusicBrainz for music.
- Other appropriate APIs for future content types.

Retrieved information could include covers, posters, titles, release dates, directors, authors, artists, genres, descriptions and other relevant metadata.

Manual creation and editing must remain available, including when external services are unavailable.

External APIs are optional enhancements and should not become mandatory for core functionality.

## Visual approach

Archive should be inspired by the visual experience of platforms such as Letterboxd, Goodreads and music collection applications, while combining different media types into one personalised ecosystem.

Cover art, posters, ratings, reviews and statistics should play an important role.

---

# 7. Sport

## Purpose

Sport will record and analyse my physical activity over time.

Its main objective is to help me understand how regularly I practise sport, which activities I perform and how much time I dedicate to them.

It should focus initially on consistency and general activity tracking rather than attempting to replicate an advanced professional fitness platform.

## Potential functionality

- Register sporting activities.
- Create and manage different sport categories.
- Record activity dates.
- Record activity duration.
- Add notes about individual sessions.
- Record optional sport-specific information.
- Visualise weekly, monthly and yearly activity.
- Calculate total hours of sport.
- Calculate the number of active days.
- Track activity frequency.
- Analyse time dedicated to each sport.
- Compare different periods.
- Track streaks and consistency.
- Define sporting goals.
- Generate annual activity summaries.

## Visualisations

Potential visualisations include:

- GitHub-style activity heatmaps.
- Weekly activity charts.
- Monthly activity charts.
- Hours per sport.
- Sport distribution charts.
- Annual activity calendars.
- Progress indicators.
- Historical comparisons.

The module should distinguish between the number of activities and the number of unique active days.

## Future possibilities

Integration with fitness trackers or services such as Apple Health, Garmin or Strava could be considered in the future, but should not be required for the initial version.

---

# 8. Finance

## Purpose

Finance will provide a private overview of my personal financial situation.

I want to manually register the money I receive and the money I spend, understand where my money goes and calculate how much I save each month.

The initial version should prioritise simplicity, accuracy and useful financial visualisations.

## Potential functionality

- Register income.
- Register expenses.
- Categorise transactions.
- Add descriptions and dates.
- Manage recurring transactions.
- View monthly income.
- View monthly expenses.
- Calculate monthly net savings.
- Calculate savings rates.
- View annual financial summaries.
- Compare different months and years.
- Analyse expenses by category.
- Establish budgets.
- Establish savings goals.
- Search and filter transactions.
- Export financial data.

Potential future functionality could include multiple accounts, transfers between accounts, subscriptions, assets and net worth tracking.

The exact accounting model must be defined before implementing Finance to avoid incorrect calculations or double-counting.

## Visualisations

- Monthly income versus expenses.
- Monthly savings.
- Cumulative savings.
- Expense distribution by category.
- Monthly financial balance.
- Historical financial evolution.
- Budget progress.
- Year-on-year comparisons.

## Privacy

Financial information is particularly sensitive.

The module should remain private, and direct connections to banking services are not necessary for the initial version.

Financial amounts should be stored and calculated accurately.

---

# 9. Goals

## Purpose

Goals will allow me to establish, organise and monitor my personal objectives throughout each year.

It should encourage continuous progress and provide an overview of my achievements.

## Potential functionality

- Create annual goals.
- Create goals with custom time periods.
- Organise goals by category.
- Define target values.
- Track current progress.
- Establish deadlines.
- Create milestones.
- Add notes and reflections.
- Track completion status.
- Review historical goals.
- Generate annual summaries.
- Support both measurable and non-measurable goals.

## Types of goals

Examples include:

- Read 24 books in a year.
- Watch 100 films.
- Practise 200 hours of sport.
- Save €6,000.
- Complete 10 creative projects.
- Learn a new skill.
- Complete a personal challenge.

## Automatic progress tracking

One of the most important features of Atlas is that goals should be able to connect to other modules.

For example:

- Completing a book in Archive updates a reading goal.
- Registering a sports activity updates a sporting goal.
- Registering financial transactions updates a savings goal.
- Completing a creative project updates a creative goal.

Goals should also support manual progress updates when they are not connected to another module.

The underlying objective is to avoid entering the same information multiple times.

---

# 10. Calendar and To-Do

## Calendar

Calendar represents commitments with a time or date, such as work, a padel match, a music lesson or a birthday. Regular and recurring commitments are central. One-off events are equally valid. Empty time should stay visible so the owner can choose what to do as the day unfolds.

Use Apple Calendar as a reference for clarity. Week and month layouts, quick creation and drag-and-drop are candidates for design review.

## Confirmation rules

- An event can carry a **Requiere confirmación** checkbox. A recurring series can supply the setting for individual occurrences. Allow exceptions such as removing a single workday for leave.
- When a checked event ends, show the occurrence in Home's pending confirmations. Keep it pending across days until resolved. Scheduled time alone cannot count as completed activity for these events.
- Allow confirmation as planned, adjustment of actual details or cancellation. Suggested controls are **Completado**, **Modificar** and **Cancelado**. Use actual details for connected records and totals. Preserve the plan for comparison.
- An unchecked event needs no prompt. For example, a regular workday can pass automatically. A birthday can remain a calendar entry with no additional effects. Only explicit connections should generate activity in other modules.
- Open questions include default checkbox values, corrections to earlier occurrences and how each linked activity behaves when confirmation is off.

## To-Do

Tasks describe outcomes to accomplish whenever time permits. A deadline can be useful without reserving any time. Moving a card to Today does not create an event.

The confirmed Trello-inspired board has four columns. Spanish labels are initial wording.

| Column | Interface | Meaning |
|---|---|---|
| Backlog | Pendientes | Work available to choose from |
| Today | Hoy | Tasks deliberately selected for today |
| In Progress | En progreso | Work already underway |
| Done | Completadas | Finished work retained in history |

A task created under a project or goal also appears on the global board. Changes from either view refer to the same task. A completed script task should remain discoverable in the associated video's project history. Completing a task does not by itself establish that the entire project or goal is finished.

**IT-001.1 — Overnight behaviour (approved).** Unfinished tasks stay in Hoy when the Madrid date changes. Show a red text warning on each overdue card indicating that its due date has passed. Manually moving into Hoy sets the due date to that Madrid calendar day.

**IT-001.2 — Late completion (updated by IT-001.4).** Use the effective due date after any move into Hoy. There is no separate rescheduling action. When completion is introduced, record the actual completion separately. If its Madrid calendar date is later than the due date, show both dates and identify the task as completed late. Completed tasks no longer carry an active overdue warning.

**IT-001.3 — Task creation (approved).** From Pendientes, Añadir tarea opens a centred Nueva tarea dialog so the owner can enter additional details immediately. Guardar places future or undated tasks in Pendientes and tasks due today or earlier in Hoy. Cancelar or × closes the dialog without creating a task.

**IT-001.4 — Task fields and due date override (approved).** Nueva tarea includes Título, Descripción, Categoría, Fecha de vencimiento and optional links to existing Atlas records through a single search when available (IT-001.10). A task may have a due date in Pendientes. Manually moving it into Hoy sets the due date to today in Europe/Madrid, replacing any earlier or later date. Reopening Atlas or retrying the same move never changes it.

**IT-001.5 — Automatic movement (approved).** When a task in Pendientes reaches its due date in Europe/Madrid, Atlas automatically moves it to Hoy without changing the due date or reserving calendar time. Future and undated tasks remain in Pendientes unless selected manually.

See IT-001.11 for missed deadlines and reopening.

**IT-001.6 — Task categories (approved).** Each task can have one optional category, independent of links to other Atlas records. Start with Personal, Trabajo, Hogar, Salud, Deporte, Finanzas, Formación, Ocio and Gestiones. All categories, including defaults, can be renamed or archived. Allow new categories directly from Nueva tarea. Show a subtle category label on each categorised card and support filtering by category. Never recreate renamed or archived defaults on restart or update.

Archiving removes a category from new selections while preserving existing task assignments. Sharing categories with Calendar remains open.

**IT-001.7 — Required fields and validation (approved).** Only Título is required. Trim leading and trailing whitespace before validating and saving 1–200 characters. Duplicate titles are allowed. All other fields start empty. Descripción accepts multiline text without an application character limit. Categoría accepts at most one active category (Sin categoría). Fecha de vencimiento accepts any valid calendar date, including past dates (Sin fecha). When enabled, Vincular a accepts only distinct, existing eligible Atlas records (Sin vincular).

**IT-001.8 — Task ordering (approved).** Use automatic ordering in IT-001. Preserve the order when applying and clearing filters. No explicit priority levels.

- Pendientes shows dated tasks first, nearest deadline first, then undated tasks, newest created first.
- Hoy shows overdue tasks first, oldest deadline first, then tasks automatically added for today, then those selected manually. Keep track of how each task entered Hoy because both groups can have the same due date.
- When enabled, En progreso shows the most recently started tasks first. Completadas always shows the most recently completed tasks first.

In a later iteration, allow manual reordering within Pendientes, Hoy and En progreso by drag-and-drop and keyboard. Preserve manual order across sessions and filtering. Completadas remains automatic.

**IT-001.9 — Returning to Pendientes (approved).** Mover a Pendientes is available for tasks due today in Hoy, whether selected manually or added automatically. Return the same task to Pendientes, clear its due date without restoring any previous date, remove any warning and apply normal Pendientes ordering. Keep the title, description, category and links. The undated task stays in Pendientes until selected again. Overdue tasks cannot return. Check the Madrid date when processing the action, even if the board was open before midnight.

**IT-001.10 — Task links (approved).** A task can link to any number of eligible records, including several in the same module. Hide Vincular a in IT-001. Enable it as compatible modules become available, starting with Proyectos and Objetivos. Use one search grouped by module, show selections as removable labels and prevent duplicate links. Removing a link preserves both records and all other links. Each linked record shows the same To-Do task. Completion remains visible in each linked history without completing the linked records.

**IT-001.11 — Past deadlines and reopening (approved).** On save, a task due today or earlier goes directly to Hoy with its entered date. Silently reconcile on opening, reloading, resuming from sleep and at each Europe/Madrid midnight. Move due and overdue tasks from Pendientes into Hoy once, preserve dates and existing Hoy cards, refresh labels and ordering, and leave future and undated tasks in Pendientes. No prompts or startup notifications. Show “Vence hoy” for today. Use red text “Vencida ayer” or “Vencida hace 3 días” with the actual number of Madrid calendar days overdue. Overdue tasks cannot return to Pendientes.

## Calendar feature candidates

- Create personal events.
- Edit and delete events.
- Support all-day and multi-day events.
- Support recurring events.
- Categorise events.
- Add event descriptions.
- Display monthly, weekly and daily views.
- Filter displayed events.
- Display upcoming commitments.
- Display historical activities.
- Connect events to other modules.

## Module integration

The calendar could display information such as:

- Creative project deadlines.
- Goal deadlines and milestones.
- Sporting activities.
- Upcoming recurring expenses.
- Important personal dates.
- Cultural events.
- Other relevant activities.

Calendar entries generated by other modules should preserve their relationship with the original information rather than unnecessarily duplicating records.

## Future integration

Integration with Google Calendar or other external calendar services may be considered later.

However, the initial calendar should be capable of working independently and locally.

Home and Calendar will use FullCalendar Standard with custom Atlas components (section 15, Decision 06).

---

# 11. Home

## Decision 11 — Unified daily workspace (approved)

Inicio is the sole workspace for Calendario and Tareas. Show the interactive calendar and task board together by default, keeping free time visible. Either component can expand independently within Inicio and collapse back to the combined view. Neither has a separate page or sidebar entry.

Calendar and To-Do retain their own business rules (section 16). Linked tasks remain visible in their project or goal. Include pending event confirmations in Inicio. Hiding that section when empty is proposed.

The date, search, navigation and quick actions could support the main workspace. Candidate actions include adding an event, task, expense, sporting activity, creative idea or Archive experience. Keep detailed charts and collections in the relevant modules. A separate analytical overview can be reconsidered if needed.

## Decision 12 — Historia (approved)

Historia is a single destination in the flat sidebar. Its two tabs let the owner switch between detailed history and annual reflection without adding separate sidebar entries.

- **Cronología** (Timeline) lets the owner revisit a period across Atlas. A September view could bring together completed tasks, project milestones, books finished and sport played.
- **Resumen anual** (Year in Review) summarises changes and achievements for a selected year.

The default tab, details to surface and treatment of sensitive financial information remain open.

## Career and Journal

Career will cover professional development. Ask about the owner's actual workflow before defining records, milestones or connections to Projects and Goals. Journal could support end-of-day writing and reflection. Its scope and relationship to daily activity are open.

# 12. Core

Atlas should have a shared Core containing functionality used across multiple modules.

Potential shared functionality includes:

- Application navigation.
- User settings.
- Database access.
- File storage.
- File management.
- Search.
- Tags and shared classification where appropriate.
- Date and time handling.
- Notifications and reminders.
- Backup and restoration.
- Data import and export.
- Application configuration.
- Shared UI components.
- Local PIN authentication and session management (Decision 30).
- Cross-module relationships.

The Core should prevent unnecessary duplication of functionality while allowing each module to remain specialised.

# 13. Module interconnectivity

**Record once, connect everywhere.** Calendar and To-Do are primary entry points. Specialised modules can also originate records. Reuse the same underlying information across views and preserve the original context.

For example, confirming a 90-minute padel event after editing the duration to 75 minutes should count one 75-minute session in Sport, applicable goals and annual totals. Reopening or correcting it must avoid double counting. Adding a past session directly in Sport should also work without first creating a calendar event.

## Decision 28 — Cross-module relationships and data integrity (approved)

Use explicit links or configured rules for automation. Descriptive tags, names and keywords never trigger changes by themselves. A configured goal can include all qualifying activities without requiring a manual link for each one.

| Relationship | Rule |
|---|---|
| Shared reference | Multiple views use the same record, such as a project task on Inicio. |
| Generated record | Persist a link between distinct records, such as an occurrence and its resulting Sport session. |
| Calculated relationship | Derive progress and totals from qualifying source records wherever practical. Make contributions inspectable and any cached totals rebuildable. |
| Aggregated view | Historia combines source information without creating separate authoritative copies. |

**Editing from either module (Option C).** Allow corrections from either relevant view through the authoritative owner of each field. For a linked match, Calendar owns the plan and Sport owns the actual duration. Correcting 75 to 80 minutes from either view leaves the 90-minute plan intact. Both views show 80 actual minutes and the session contributes 80 minutes once to qualifying totals.

Use PostgreSQL transactions for related database changes. If session creation or linking fails, the confirmation must also roll back. Use constraints and idempotent operations so retries, double submissions and repeated restores have one effect while genuine repeated experiences remain distinct. Recalculate affected periods and views after corrections, cancellation, deletion or restoration according to Decisions 25–27.

Complete the relationship lifecycle checklist in the [iteration template](docs/iteration-template.md) before implementing each connection. The following examples illustrate potential integrations. Individual rules and delivery order remain subject to discovery.

| Source module | Action | Connected result |
|---|---|---|
| Archive | Finish a book | Update an annual reading goal |
| Archive | Watch a film | Update cultural consumption statistics |
| Sport | Register a session | Update sporting statistics and goals |
| Finance | Register an expense | Update monthly financial calculations |
| Finance | Record savings | Update savings goals |
| Projects | Complete a project | Update creative goals |
| Projects | Set a deadline | Display it in Calendar |
| Goals | Create a milestone | Display it in Calendar |
| Sport | Register an activity | Display it in activity history |
| All modules | Register information | Refresh relevant views without duplicate entry |

Document each connection and its rules before implementing that connection.

# 14. Initial deployment strategy

Atlas will initially be a localhost web application running on my Windows PC.

This is an intentional decision to avoid recurring infrastructure costs while developing and using the first version.

## Initial characteristics

- Single user.
- Localhost access.
- No public domain required.
- No paid web hosting required.
- No paid cloud database required.
- No mandatory cloud storage.
- Local database.
- Local multimedia storage.
- Core functionality available without Internet access.

The only practical limitations should be my computer's resources and available storage capacity.

External API integrations may require Internet access.

## Decision 30 — Local access and authentication (approved)

Keep Atlas on localhost. Use a single personal **four-digit PIN** and **persistent local sessions**. Unlocking must work offline. A valid session in the same browser profile can survive reloads and browser restarts. A new profile or an expired or revoked session requires the PIN. No username, email or external identity provider is needed.

The PIN provides a local privacy lock. It does not encrypt data or authorise remote access. Enforce access on the server for private records and media, throttle failed attempts and keep the PIN out of logs and client storage. Define session lifetimes, locking and offline PIN recovery before implementing authentication. Keep backup encryption credentials independent of the PIN.

## Decision 31 — Configuration, secrets and recovery kit (approved)

Core centralises configuration and credential access behind a replaceable interface. Validate settings at startup and report actionable errors without exposing sensitive values. No cloud secrets service is required.

| Information | Handling |
|---|---|
| Application defaults and sanitised examples | Version control with fictional values only |
| Machine settings such as ports and storage paths | Local configuration file outside the repository |
| Personal preferences | PostgreSQL or local browser preferences as appropriate |
| Disposable development credentials | Git-excluded local environment files |
| Permanent database credentials, API keys and session secrets | Windows user-scoped protection through DPAPI |
| Backup credentials | Protect the Restic password locally and keep an independent recovery copy. Encrypt the local rclone configuration containing Google Drive credentials and protect its unlock secret separately. |

Store only salted PIN verification data using a modern password hash with a separate server-side secret. Apply progressive delays to failed attempts. Use opaque, revocable session IDs in HttpOnly cookies. Provide manual locking and revoke existing sessions on PIN change or reset.

Exclude actual configuration, credentials, personal records, media, generated previews, logs, database dumps, backups and recovery materials from Git. Windows-protected credentials alone cannot be relied on after losing the original Windows installation.

## Decision 39 — Windows startup, shutdown and updates (approved)

Launch Atlas on demand from a Windows shortcut into a dedicated standalone browser-powered window. Retain regular browser access as a fallback. Reuse an existing healthy server. Closing the window leaves the server running until explicitly stopped or the Windows session ends. Locking requires the PIN again. Automatic startup at sign-in is a possible later preference.

Bind exclusively to loopback. Use port 3000 for development and 3100 for personal use. Keep versioned personal production builds separate from the development checkout, dependencies and data. PostgreSQL and scheduled backups operate independently of the Atlas server.

Install updates explicitly from accepted, tested releases. A merge or GitHub change never triggers installation. Pause writes, secure a current recovery point before migrations, verify the activated release and retain at least the previous working build. Assess database compatibility before rollback. See the [Windows operating workflow](docs/development.md#windows-operating-workflow) for details.

## Future deployment

The architecture must be designed with potential future deployment in mind.

Possible future access methods include:

- Local network access.
- Private VPN access, such as Tailscale.
- Self-hosted remote access.
- Cloud hosting.
- Access from smartphones and tablets.

Migrating online should not require rebuilding the application.

However, online deployment will introduce additional security, authentication, backup and infrastructure requirements.

# 15. Technology stack

## Decision 01 — Application architecture (approved 31 December 2026)

Atlas will use a **modular monolith**. One **Next.js** application written in **TypeScript** will provide the React interface and server-side functionality. **PostgreSQL** will store structured data locally.

The initial workflows share one web interface. Running a separate NestJS backend would add another service and an API to maintain on Windows. Within one application, modules can call server-side business logic directly. For example, confirming a Calendar occurrence and recording the linked Sport session can succeed or fail together in one database transaction.

Keep business rules separate from React components, database queries and file storage. A separate backend remains an option if a future client needs an independently maintained API. Remote browser access alone does not require that split.

PostgreSQL fits the relationships between modules, builds on the owner's existing experience and supports a later move to hosted infrastructure. The trade-off is running and backing up a local database service.

## Decision 02 — Database access and migrations (approved 31 December 2026)

Use **Drizzle ORM** for PostgreSQL schema definitions and queries in TypeScript, and **Drizzle Kit** to generate and manage SQL migrations.

The owner is comfortable with joins, aggregations and subqueries. Drizzle keeps those operations close to SQL while providing TypeScript checks. This suits reports such as counting distinct active days separately from Sport sessions. Compared with Prisma, we accept more explicit queries for some relationships. Drizzle Kit also supplies a migration workflow alongside the schema definitions.

## Decision 03 — Local infrastructure (approved 31 December 2026)

Run Atlas natively on Windows. The Next.js application will run locally under Node.js and connect to the owner's existing PostgreSQL 18 installation. Daily use will require no Docker runtime.

Reusing the existing Windows service reduces setup and resource use. The trade-off is that Atlas shares a PostgreSQL installation with any other databases on that instance. Document the local prerequisites and keep connection settings and storage paths configurable. Docker Compose remains an option for isolated testing or future deployment.

## Decision 04 — Styling and shared components (approved 31 December 2026)

Use **Tailwind CSS** for styling and **shadcn/ui** as the foundation for shared interface components. Tailwind supports consistent spacing, typography and colours while leaving room for distinct layouts such as the Home task board and Projects galleries.

Adopt shadcn/ui components as features need them. Atlas can customise their source code and takes responsibility for reviewing updates and testing accessibility after changes. The visual identity and specialised controls such as the scheduling calendar remain open.

## Decision 05 — Charts (approved 31 December 2026)

Use **Recharts** as the primary charting library. Its integration with shadcn/ui supports a consistent visual style for reports such as monthly savings and weekly Sport totals.

Defer calendar heatmaps and other specialised visualisations until a module needs them. No additional visualisation library has been selected.

## Decision 06 — Interactive calendar (approved 31 December 2026)

Use **FullCalendar Standard** with React and custom Atlas components for Home and Calendar. The Standard edition provides scheduling views and interactions without a paid licence. Atlas can tailor the controls and event presentation to each workspace.

Keep scheduling rules and persistence independent of FullCalendar. Atlas owns recurrence, exceptions, confirmations, planned and actual details, and links to other modules. For example, cancelling one occurrence must leave the rest of the series intact. The recurrence implementation and detailed interface design remain open.

## Decision 07 — Atlas-managed local storage (approved 31 December 2026)

Atlas will copy imported files into its own local storage outside the Git repository. This uses additional disk space but keeps the imported copy available if the source is moved, renamed or deleted. See section 17 for import behaviour and section 18 for recovery requirements.

## Decision 08 — Encrypted off-site backups (approved 31 December 2026)

Use **Restic** to create and encrypt backup snapshots locally and **rclone** to transfer them to the owner's existing **Google Drive** account. Atlas will continue to run locally when Google Drive is unavailable. See section 18 for the open multimedia coverage decision.

## Decision 34 — Development runtime and package management (approved)

Use **Node.js 26 LTS (x64)** and **npm** for a single Next.js application on Windows. During the first authorised setup, validate the current compatible 26.x patch against the required dependencies. Record that exact Node.js version in `.nvmrc` and document the tested npm version. Verify the active versions before working. NVM for Windows is preferred once its installation detection issue is resolved. Preserve the environment used by other projects.

- Use npm exclusively. Commit `package.json` and `package-lock.json` together when changing dependencies. Use `npm install` for intentional dependency changes and `npm ci` to reproduce the locked installation.
- Add packages only when required by an authorised feature. Prefer maintained, project-local dependencies, check licensing and compatibility, and separate development tools from runtime dependencies. Review and test upgrades deliberately. Avoid automatic major upgrades.
- Use `npm run dev`, `npm run build` and `npm run start` for development, production builds and local production use. Use `npm run lint`, `npm run typecheck` and `npm test` for quality checks. These are future script conventions. No setup or implementation is authorised by this decision.

## Decision 36 — Coding conventions, formatting and linting (approved)

Follow the [development guide](docs/development.md) for all implementation work. Use strict TypeScript, explicit public module contracts, runtime validation and the `@/` alias for `src/`. Keep technical identifiers in English, database names in snake_case, and visible messages in Spanish. Preserve server-only boundaries and shared design tokens.

Use the ESLint CLI with flat Next.js Core Web Vitals and TypeScript configurations. Use Prettier with automatic Tailwind class sorting and disable conflicting lint rules. Standardise on UTF-8, LF, two-space indentation, a preferred width of 100 characters, single-quoted strings, double-quoted JSX attributes, semicolons, trailing commas and parenthesised arrow parameters.

Expose formatting, linting, type checking, tests, builds and aggregate verification through npm scripts. Resolve errors, explain warnings and record verification in iteration handoffs. Defer mandatory Git hooks.

## Decision 37 — Automated testing and quality checks (approved)

Use Vitest for unit and integration tests, React Testing Library with user-event for component behaviour, isolated PostgreSQL 18 for database workflows and Playwright for browser journeys. Combine axe-core with manual accessibility checks. Verify offline operation with localhost available. Introduce selective visual regression tests on stable screens and add regression tests for defects where practical.

Use synthetic fixtures and separate test credentials, databases and storage. Refuse unsafe targets before setup or cleanup. Never use personal data or live Google Drive in automated tests.

Run `npm run check` during development and `npm run check:full` before completing implementation iterations as applicable tooling becomes available. Use risk-based V8 coverage as guidance. Require passing evidence for every in-scope acceptance criterion. See the [development guide](docs/development.md) and [iteration template](docs/iteration-template.md). Add testing dependencies progressively during authorised work.

## Decision 38 — Git branching and commits (approved)

Use Git with a private GitHub remote. Keep `main` stable. General planning documents may be committed directly on `main`. Use `iteration/IT-XXX-description` for authorised implementation and `fix/description` for independent fixes. Include related documentation, tests and migrations. Review staged content and make small English Conventional Commits.

Merge passing, owner-accepted work with `--no-ff`. Verify integration before approved branch cleanup. Pull requests are optional. Publishing, pushing, rewriting shared history, force-pushing and branch deletion require explicit approval. Use Semantic Versioning and milestone tags independently of iteration IDs. Consider worktrees if parallel work becomes necessary. Follow the [Git workflow](docs/development.md#git-workflow).

## Remaining candidates (open)

| Component | Proposed technology |
|---|---|
| Future cloud storage | S3-compatible storage |
| Future mobile support | Responsive web application / PWA |

Technology choices, licensing, costs and compatibility must be validated before implementation.

# 16. Architecture philosophy

## Decision 09 — Module architecture and data ownership (approved)

Within the modular monolith, each functional module owns its records and business rules. Other parts of Atlas use the owning module's operations to read or change those records. This keeps corrections consistent across views and gives independent implementation chats a clear place to make changes.

| Functional module | Responsibility |
|---|---|
| Calendar | Scheduled events, recurrence, exceptions and confirmations |
| To-Do | Tasks, their status and completion history |
| Projects | Creative projects, pieces and ideas |
| Archive | Cultural works and individual experiences |
| Sport | Physical activity sessions and activity totals |
| Finance | Financial transactions and calculations |
| Goals | Objectives and rules for measuring progress |
| Career | Professional development records, with detailed boundaries still open |

Core provides shared infrastructure for database access, file storage, backups, configuration and common utilities. The shared interface provides the application layout, navigation, design system and reusable components.

Home, Timeline and Year in Review combine information from multiple modules. Completing a task from Home uses To-Do's operation. Year in Review uses Sport's totals. Neither view maintains a separate copy of the underlying records.

Module ownership does not require a separate page or sidebar entry. Settings remains in scope and Journal remains a candidate. Define the details of each connection as it is introduced (section 13).

## Decision 26 — Identifiers and record ownership (approved)

- Use UUID v7 as the default internal identifier for independent persistent records. Keep it stable through edits, moves, archiving, restoration and exports. Never reuse an identifier for a different record. Each intentional duplicate, repeat experience or new session receives its own ID.
- UUID v7 embeds a generation time. Never use it as an experience date, registration field or reporting date. Follow Decision 25 for historical placement.
- Each record has one authoritative module as defined in Decision 09. Core owns managed files. A task linked to a project still belongs to To-Do. A Calendar occurrence and its linked Sport session have separate identities and owners. Ownership here refers to module responsibility within a single-user application. No multi-user infrastructure is required.
- Use explicit relationships and the owning module's operations across views. Enforce references with PostgreSQL foreign keys where applicable. Combine database constraints and business rules to prevent repeated requests from creating duplicate effects. For example, confirming the same linked padel occurrence twice produces one session. Two legitimate viewings of the same film on the same day remain distinct.
- Define allowed link counts and deletion behaviour for each relationship during discovery. Names, descriptive tags and dates alone never establish identity or trigger cross-module actions.

## Decision 27 — Editing, archiving, deletion and recovery (approved)

| Action | Behaviour |
|---|---|
| Editar | Allow corrections to historical records. Keep the same identity and reflect corrections in all affected views, periods and totals. Keep the latest corrected state by default. Introduce explicit version history selectively, for example for creative work. |
| Archivar | For record types where archiving is useful, hide the item from active views and make it discoverable and reversible through an archived filter. Preserve its status, files, links and historical contributions. |
| Cancelar | Record that a planned activity did not happen. Preserve the plan and cancellation without crediting completed activity. |
| Eliminar | Move the record to the global Papelera by default. Exclude it from normal views, search, statistics, goal progress, Cronología and Resumen anual. |
| Restaurar | Preserve identity, meaningful dates, previous state and valid links. Reconnect available managed files and reinstate qualifying contributions exactly once. |
| Eliminar definitivamente | Require explicit confirmation before permanent removal from the live installation, including when emptying Papelera. |

### Global Papelera

Provide one Papelera in Configuración across modules. Retain items **indefinitely** until the owner explicitly removes them permanently or empties Papelera. No automatic expiry. The deletion time is recovery metadata, separate from the single experience date in Decision 25.

- Offer Deshacer for safely reversible actions. Before consequential or bulk deletions, explain affected records and files and request confirmation.
- Never silently delete independent linked records. Removing a project must not silently erase its completed tasks. Removing a scheduled event must not silently erase an actual Sport session. Define any dependent records affected by each operation during module discovery.
- If restoration encounters a missing or deleted dependency, explain the conflict and offer only valid choices, including cancelling restoration. Never silently drop a relationship.
- Keep each managed file while any active, archived or recoverable record needs it. Removing one reference must leave other references intact.
- Papelera supports individual recovery. Backups protect against loss or corruption of the installation. Warn that earlier encrypted snapshots may retain permanently deleted data until those snapshots are removed.

## Decision 35 — Repository and source structure (approved)

Follow the [technical architecture reference](docs/architecture.md) for all implementation work. Create directories progressively within a single application. This decision approves the organisation only.

- Use the Next.js App Router in `src/app/` with thin routes, English URLs and Spanish labels. Calendar and To-Do remain separate modules within Inicio without dedicated pages.
- Organise code by functional owner under `src/modules/`. Share infrastructure through `src/core/`, reusable UI through `src/components/` and global styles through `src/styles/`. Use explicit public module interfaces, separate browser-safe and server-only exports and avoid circular imports.
- Keep Drizzle schemas with their owners and maintain one coordinated migration history in `drizzle/`. Use one database per environment and isolate personal, development and test storage.
- Keep public assets in `public/` and administrative tools in `scripts/`. Place unit tests alongside source files and integration tests, end-to-end tests, helpers and synthetic fixtures under `tests/`. Maintain implementation references and handoffs under `docs/`.

## Separation of responsibilities

The architecture should separate:

- Presentation.
- Business logic.
- Data access.
- Database persistence.
- File storage.
- External integrations.
- Application configuration.

Where appropriate, abstractions should allow infrastructure to change without requiring changes to business logic.

For example, the Projects module should not need to know whether a multimedia file is stored on the local filesystem or in a future cloud storage service.

# 17. Data and multimedia storage

Atlas will store two main types of information.

## Structured data

Examples:

- Financial transactions.
- Ratings.
- Reviews.
- Project information.
- Goal progress.
- Sporting activities.
- Calendar events.
- Metadata.
- Relationships between records.

Structured data will be stored in a database.

## Files

Examples:

- Photographs.
- Drawings.
- Videos.
- Music.
- Audio recordings.
- PDFs.
- Documents.
- Project resources.
- Other creative files.

Importing a file leaves the source untouched. Later edits to the source do not automatically change the Atlas copy. How to add new versions of creative work remains open.

PostgreSQL will store references and metadata for managed files. The storage location, naming scheme and duplicate handling remain open. Referencing external working files is a future possibility.

File storage should be abstracted to support potential future migration to cloud storage.

# 18. Backups and data ownership

Atlas may eventually contain years of irreplaceable personal information and creative work.

Backup and restoration functionality must therefore be considered a fundamental requirement, not an optional future feature.

The following must remain separate:

- Application source code.
- Database data.
- Multimedia files.
- Configuration and secrets.
- Backup files.

The private Git repository should contain source code and appropriate documentation, not personal financial records, private multimedia, database contents or secrets.

## Multimedia coverage (open)

The owner will check available Google Drive storage before deciding which managed originals to include in off-site backups. Until then, do not assume that Google Drive can restore the full media collection. The recovery plan must identify any excluded files and how to recover them.

## Independent recovery kit (Decision 31)

Keep the kit securely off the Atlas computer and outside the encrypted repository it unlocks. It must remain accessible after loss of the original PC. Include the repository location, Restic password, Google Drive access recovery and rclone reconnection instructions, installation and database role recreation steps, configuration recovery, offline PIN reset, restoration and verification procedures. Document how to recreate or replace machine-bound secrets and revoke old sessions.

Keep actual secrets out of the documentation. Refresh the kit after credential or configuration changes and test recovery without the original Windows profile. The storage medium and detailed reset procedure remain open.

## Decision 32 — Backup scheduling, retention and restoration (approved)

### Schedule and coverage

Run a daily backup at **22:00 Europe/Madrid** through Windows Task Scheduler under the appropriate Windows user, independently of the browser. Do not wake the PC. Catch up after missed runs, prevent overlaps and retry failures. Continue local backups offline while space permits. Protect pending material until transfer succeeds and report failures or insufficient space.

Use PostgreSQL native archive and restore tools. Coordinate the database dump, included originals and recoverable configuration into one consistent recovery point. Include a manifest with its ID, timestamp, application and schema versions, file counts, exclusions and integrity information. A pending transfer must preserve the matching file versions. Use Restic and rclone for encrypted Google Drive snapshots (Decision 08). Explicitly report partial coverage.

### Retention

| Recovery points | Keep |
|---|---|
| Protected local database backups | Latest 7 successful daily copies, plus material awaiting transfer |
| Google Drive automatic snapshots | 14 daily, 8 weekly, 12 monthly and annual snapshots indefinitely |
| Explicitly protected manual backups | Until manually removed |
| Required before significant database migrations | At least 30 days and until the migration is verified |
| Required before replacing an existing installation | Until recovery is verified |

Protect these exceptions during automated cleanup. Same-drive copies alone cannot recover a failed disk.

### Verification and status

Check completion on every run, repository integrity weekly and stored data in rotating subsets monthly. Test isolated restoration quarterly and before relying on Atlas as the only copy of important records. Report successful transfer, integrity checks, tested restoration and coverage separately.

Manage manual backups, verification, restoration and history in Configuración. Keep routine successes quiet. Warn after 48 hours without a successful cloud backup and escalate to a persistent critical warning after 7 days. Keep capacity warnings visible. Flag failed integrity checks or missing recovery credentials immediately as critical.

### Recovery procedure

1. Use Papelera for ordinary deleted records. For installation recovery, select a snapshot, verify integrity and coverage, and create a safety backup if replacing existing data.
2. Restore into a separate database and file directory. Check schema compatibility, record counts, links, file references and integrity. Report exclusions. Leave the live installation untouched during preparation.
3. Present the recovery summary and obtain explicit confirmation before switching. Recreate machine-bound credentials as needed and invalidate old sessions. Preserve the previous installation until the recovered one passes verification.
4. Maintain an independent recovery procedure using the kit from Decision 31. Defer selective historical database record recovery until a concrete need arises.

Keep development and automated tests isolated from personal data with separate databases, storage directories and synthetic fixtures.

## Decision 33 — Data export and portability (approved)

Provide local, on-demand exports that can be read independently of Atlas and PostgreSQL. Introduce them alongside the relevant modules. Offer complete exports in Configuración and module, filtered and individual exports in the relevant views. Preview the selected scope and exclusions before generation. Never upload exports automatically.

| Format | Purpose and conventions |
|---|---|
| Versioned JSON | Primary structured format. Preserve stable IDs, relationships, metadata, history and precision. Use ISO dates, UTC timestamps, scheduling time zones where relevant, EUR with integer cents, explicit units, booleans and null for missing values. |
| CSV | Spreadsheet-friendly tables in UTF-8 with semicolon delimiters and decimal commas. Protect against spreadsheet formula injection. |
| Markdown | Portable notes, reviews and creative text. |
| ICS | Calendar interoperability, including supported recurrence, exceptions and time zones. Preserve Atlas-specific links and confirmations in JSON. |
| Original files | Optional copies in original formats, with readable folders, original names where possible, safe collision handling and links to records. |
| PDF | Optional later presentation format for reports and portfolios. |

Include active, completed and archived records, historical experiences and relationships within scope. Exclude Papelera unless explicitly requested. Omit thumbnails, temporary files and disposable caches. Identify missing or out-of-scope references and media. Export selection is independent of Google Drive backup coverage.

Include a versioned manifest and checksums for verification. A complete export includes a README explaining formats, fields and relationships. Record export time, Atlas and schema versions, modules, record and file counts, exclusions and file mappings. Design for future reimport without making import or full installation recovery part of the initial export feature.

Require PIN reauthentication for complete or sensitive exports. Offer encrypted archives and warn before producing sensitive unencrypted output. Keep exports outside Git and clean up temporary files. Always exclude secrets, credentials, tokens, PIN verification data, sessions and recovery material.

The application should avoid vendor lock-in and ensure that I can access and recover my information independently of any external provider.

# 19. Visual identity

## Name

Atlas

## Tagline

A map of your life.

## Alternative supporting phrase

Everything you create, experience, pursue and become.

## Brand concept

Atlas represents a map of my personal world.

Each module represents a different territory of my life, and the application connects these territories into a single ecosystem.

## Initial design direction

The visual identity should be:

- Minimalist.
- Elegant.
- Modern.
- Timeless.
- Personal.
- Creative.
- Calm.
- Consistent.
- Visually engaging.

Each module should share a common design system while maintaining an interface suited to its particular purpose.

For example:

- Projects should prioritise creative galleries.
- Archive should prioritise covers and cultural collections.
- Sport should prioritise activity visualisations.
- Finance should prioritise financial information and charts.
- Goals should prioritise progress and achievements.
- Calendar should prioritise chronological organisation.

The default experience will be light, minimalist, clean and well organised. Use restrained colour accents and a little personality beyond pure black and white. See Decision 24 for theme delivery.

## Decision 10 — Main navigation (approved)

Use a persistent, collapsible left sidebar. Expanded items show an icon and a Spanish label. Compact mode shows icons only. Keep the list flat, with no group headings or nested sections.

Inicio provides access to Calendario and Tareas. Historia contains the Cronología and Resumen anual tabs (section 11, Decisions 11–12).

## Decision 13 — Sidebar order (approved)

Keep the main destinations in this order in both expanded and compact modes.

1. Inicio
2. Archivo
3. Proyectos
4. Objetivos
5. Deporte
6. Finanzas
7. Carrera
8. Historia

Configuración remains in scope. Pinning it to the bottom of the sidebar is a proposal.

## Decision 14 — Visual direction (approved)

Combine Apple-inspired simplicity, Scandinavian minimalism and selected editorial touches. Use clear hierarchy, familiar controls and restrained spacing to keep everyday tasks easy to scan. Give artwork, covers and personal history more visual prominence in Archivo, Proyectos and Historia. Keep navigation and shared controls consistent across modules.

## Decision 15 — Inicio Concept 02 (preferred direction, open to refinement)

Use [Inicio Concept 02](docs/inicio-concept-02.png) as a visual reference. The mockup illustrates the preferred look. It does not settle the exact layout, controls or feature scope.

- Display the wordmark as lowercase **atlas** without a logo icon. Keep Atlas as the project name in prose.
- Retain the cool neutrals and indigo of Option B. Starting colours are snow (`#FAFAFA`), white (`#FFFFFF`), silver (`#E5E7EB`), graphite (`#18181B`) and indigo (`#6366F1`).
- Prefer regular and medium weights. Use size, spacing and contrast for hierarchy. Reserve bold text for occasional emphasis.
- Use fine line icons, subtle surfaces and whitespace between sections. Avoid redundant borders around the calendar and board. Keep functional grid lines and control states easy to see.

## Decision 16 — Typography (approved)

Use **Geist Sans** for both the lowercase **atlas** wordmark and the entire interface, including navigation, headings, body text, controls and numbers. A single family keeps the brand and daily workspace visually consistent. Serve the font locally so it remains available offline.

Use [Typography Option A](docs/inicio-typography-geist.png) for the typeface and [Inicio Concept 02](docs/inicio-concept-02.png) for the overall visual direction. Decision 17 specifies the primary wordmark.

## Decision 17 — Primary wordmark (approved)

Display **atlas** in lowercase Geist Sans Regular (400), graphite (`#18181B`), without an accompanying symbol. Use this treatment in the expanded sidebar. Keep Atlas capitalised in prose.

## Decision 18 — Favicon and collapsed sidebar (approved)

- **Browser favicon (Option B)** — A white lowercase Geist Sans **a** on an indigo background. The contrast helps identify Atlas among browser tabs.
- **Collapsed sidebar** — A standalone lowercase Geist Sans Regular **a** in graphite (`#18181B`), with no tile or surrounding container. This preserves the expanded wordmark's appearance.

The favicon study used `#4F46E5` for indigo. Refine the exact dimensions and corner radius at small sizes. Windows shortcuts and future mobile icons remain open.

## Decision 19 — Iconography (approved)

Use **Lucide** outline icons with a default stroke width of **1.5** throughout Atlas. This keeps navigation and controls visually consistent with the lighter typography of Concept 02. Individual icon choices and sizes remain open.

## Decision 20 — Interface density and spacing (approved)

Use balanced density and a 4 px base spacing system. Use multiples of 4 CSS px for gaps, padding and margins.

### Layout dimensions (approved starting point)

The observed Windows display is 2520 × 1680 at 150% scaling. At 100% browser zoom the desktop work area after the taskbar is 1680 × 1072 logical pixels. Browser controls further reduce the viewport. Size the layout to the available viewport and allow for window resizing and zoom.

Start design reviews at 1680 × 960 CSS px. Treat the following dimensions as defaults to validate with real content. Avoid hard-coding the reference viewport.

| Element | Starting size (CSS px) |
|---|---|
| Sidebar width | 240 expanded, 72 collapsed |
| Navigation row height and sidebar icon size | 44 and 20 respectively |
| Page header height and horizontal page margins | 80 and 32 respectively |
| Section spacing | 32 |
| Component gaps and card padding | 16 |
| Standard button height | 40 |

At the reference width, Inicio has 1376 px of content with the sidebar expanded and 1544 px collapsed. Four equal columns with three 16 px gutters give 332 px per column when expanded.

At the reference height, allow 80 px for the header, 440 px for Calendar, a 24 px gap, 56 px for one pending confirmation, a 32 px gap, 296 px for the task board and 32 px below it. Aim to show at least two tasks per column. Adapt to the number of confirmations, reduce gaps on shorter screens and preserve scrolling and independent expansion.

| Viewport width (CSS px) | Initial behaviour |
|---|---|
| 1600 and above | Full balanced desktop layout |
| 1360–1599 | Reduce margins slightly |
| 1120–1359 | Compact sidebar and reduced spacing |
| 768–1119 | Overlay navigation |
| Below 768 | Mobile layout to be designed later |

## Decision 21 — Components, borders, shadows and surfaces (approved starting point)

Use the [Atlas design system](docs/design-system.md) for shared Tailwind CSS and shadcn/ui conventions. Keep resting surfaces flat. Separate the snow workspace, light grey columns, white cards and pale indigo selections with colour and spacing. Reserve thin borders for controls, grids and useful dividers. Increase shadow strength from hovered cards through overlays to actively dragged cards.

Start with 8 px corners on controls and task cards, 12 px on content cards and menus, and 16 px on dialogs. Use primary, secondary, ghost, destructive and icon-only buttons. Adapt cards to their content. Select popovers, dialogs, side panels or pages according to task complexity and the context the owner needs to retain. Support keyboard navigation, visible focus and clear feedback for selection, loading, errors and success.

## Decision 22 — Unified indigo identity (approved)

Use the same neutral palette and indigo accent across every module. Keep primary actions, selections, focus indicators and active navigation consistent. Identify modules through labels, icons and content, without assigning a separate colour to each module. Preserve semantic feedback colours. Chart series and calendar categories can be evaluated separately when their workflows are designed.

## Decision 23 — Animations and interactions (approved)

Use subtle, purposeful motion with smooth easing and no bounce. Start with 100–250 ms for routine transitions. Keep keyboard focus, pointer tracking and action feedback immediate. Minimise page transitions, respect reduced motion and support keyboard operation throughout. Offer undo where reversal is safe and provide clear recovery on failure.

Start with CSS, Tailwind and existing component capabilities. Add animation dependencies only for a demonstrated need. The [design system](docs/design-system.md) records timing, feedback and verification guidance. Define shortcuts, drag behaviour and undo rules within the relevant workflows.

## Decision 24 — Appearance themes (approved)

Launch with Claro as the only theme and retain it as the default. Use semantic colour variables from the first implementation. Later, offer Claro, Oscuro and Sistema in Configuración → Apariencia, remember the choice locally and follow the operating system when Sistema is selected. Preserve original media colours across themes. Validate the dark palette before release.

## Remaining visual decisions

Refine the type scale, wordmark size and spacing, remaining colour roles and icon sizes as components are designed.

# 20. Project constraints and exclusions

Atlas is not currently intended to be:

- A commercial product.
- A SaaS platform.
- A multi-user collaboration application.
- A social network.
- A public portfolio.
- A replacement for every existing productivity application.
- A generic database builder.
- A Notion clone.

Features such as subscriptions, billing systems, complex roles, public profiles, team management and multi-tenant infrastructure are unnecessary for the initial scope.

The application should remain focused on my personal requirements.

Potential future expansion should not justify unnecessary complexity in the first version.

# 21. Delivery approach

Follow the [development methodology](docs/methodology.md) for all Atlas conversations. The [handoff index](docs/README.md) links the current work, module stories and iteration records. Readiness, implementation authorisation and owner acceptance are separate decisions.

Work in small, usable increments. Each iteration includes focused discovery, enough documentation and design for that piece, implementation after approval, testing and review. Keep earlier functionality working. Update affected documents as decisions evolve. An iteration can cover one feature such as Films within Archive.

# 22. Iteration 0 and implementation roadmap

Agree on the general technology stack, module boundaries, shared information, storage, local operation, backups and visual foundations. Keep later details open. After approval, implement and test the minimum foundation needed for the first usable feature.

## Decision 40 — Combined delivery strategy (approved)

After the essential foundation, deliver an initial daily workspace in Inicio, then introduce early manual entry for films, books, sporting activities and expenses. This lets the owner capture history from 1 January 2027 while advanced scheduling, integrations, statistics and richer module experiences are still evolving.

Use the [rolling implementation roadmap](docs/roadmap.md). Detail only the next one or two iterations and review priorities after each usable release. Later module order, release versions and dates remain open.

## Decision 41 — IT-001 foundation and task selection (scope selected)

Combine the minimum development foundation with [TASK-01](docs/modules/task.md). In Inicio, create a task in Pendientes, move it to Hoy without reserving calendar time and retain it across reloads and restarts. Show all four board columns. Use synthetic data in isolated development and test environments.

[IT-001](docs/iterations/IT-001-foundation.md) is **Ready**. On 1 January 2027 the owner approved the consolidated scope, exclusions, eleven decisions and 44 acceptance criteria (AC-30 deferred). The owner also approved all four mockups without changes. The iteration links the visual references and records the readiness review. Implementation remains unauthorised.

# 23. Documentation roadmap

The [implementation handoff index](docs/README.md) links module stories, draft acceptance examples and an iteration template. These planning materials do not approve feature scope, delivery order or implementation.

Use the following as a reference for documentation that can grow over time. Write each part when it helps the current iteration. The sections below are not prerequisites for starting the first feature. Keep documents in this Git repository.

## 00 — Project Overview

- Project vision.
- Mission and objectives.
- Scope.
- Fundamental principles.
- Project constraints.
- Success criteria.

## 01 — Product Requirements Document (PRD)

- Functional requirements.
- Non-functional requirements.
- User needs.
- User stories.
- Use cases.
- Feature priorities.
- MVP definition.
- Acceptance criteria.
- Out-of-scope functionality.

## 02 — Module Specifications

Create a dedicated functional specification for each module:

- Core.
- Home.
- To-Do.
- Career.
- Timeline and Year in Review.
- Journal, if approved.
- Projects.
- Archive.
- Sport.
- Finance.
- Goals.
- Calendar.
- Settings.

Each specification should define:

- Purpose.
- Scope.
- Functional requirements.
- Main entities.
- Business rules.
- User workflows.
- Interface requirements.
- Visualisations.
- Search and filtering.
- Integration with other modules.
- Edge cases.
- Future enhancements.
- Acceptance criteria.

## 03 — Data Model

- Conceptual data model.
- Entity definitions.
- Entity relationships.
- Cross-module dependencies.
- Data ownership.
- Data validation rules.
- Database design.
- Entity-relationship diagrams.

## 04 — System Architecture

- Technology stack evaluation.
- Architecture decisions.
- Frontend architecture.
- Backend architecture.
- Database architecture.
- Module boundaries.
- Storage architecture.
- External APIs.
- Local deployment.
- Future online deployment.
- Security.
- Performance considerations.

## 05 — UI/UX and Design System

- Brand identity.
- Logo.
- Colour palette.
- Typography.
- Iconography.
- Layout principles.
- Navigation structure.
- Shared components.
- Light and dark themes.
- Responsive behaviour.
- Accessibility.
- Wireframes.
- Module-specific interface designs.

## 06 — Security, Privacy and Backups

- Local access security.
- Local PIN and session controls, with a separate security review before remote access.
- Personal data protection.
- Financial data protection.
- File permissions.
- Secret management.
- Backup strategy.
- Restoration procedures.
- Data export and portability.

## 07 — Development Roadmap

- MVP scope.
- Implementation phases.
- Module dependencies.
- Development priorities.
- Milestones.
- Testing strategy.
- Release criteria.
- Future functionality.

## 08 — Architecture Decision Records (ADRs)

Maintain a record of important technical and architectural decisions.

Each decision should document:

- The problem.
- The available alternatives.
- The selected solution.
- The reasoning.
- Advantages and disadvantages.
- Consequences.
- Decision status.

This will help preserve the reasoning behind the project as it evolves.

# 24. Continuing in Codex

For a module or iteration chat, use the [new chat instructions](docs/README.md) and check the relevant iteration record before proposing work.

Read [AGENTS.md](AGENTS.md) for collaboration rules. Section 4 covers dates, time, measurements and formatting. Sections 13–16 and 18 record approved integration, local access, technology, ownership, recovery and export decisions. Sections 11 and 19 cover Inicio, Historia, the sidebar and visual direction. Resume from the [IT-001 handoff](docs/iterations/IT-001-foundation.md#handoff). Revisit multimedia backup coverage once the owner has checked available Google Drive storage. Implementation approval remains open.
