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

Atlas is in Iteration 0, planning only. The owner has approved an iterative approach. We will agree on the general architecture and technology structure first, then define and deliver one small feature at a time. Implementation still needs explicit approval.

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
- **Timeline and Year in Review** let the owner revisit history across modules. Their placement in navigation remains open.
- **Journal** is a welcome idea for daily reflection. Confirm its inclusion and timing before scheduling work.
- **Core and Settings** provide shared capabilities and basic preferences. Prefer a stable interface that the owner can change in code. Extensive user configuration is unnecessary.
- **Travel and Health** are possible later additions.
- Separate Memories, Learning, People, Wishlist, Documents and Habits modules are outside current scope. Birthdays can be recurring events, creative progress can demonstrate learning and personal documents remain in Drive. Creative project files still belong in Projects.

## Language and conventions

Use English for conversations, documentation, code and identifiers. Use Spanish for the interface, Spanish (Spain) date and number conventions and EUR for currency.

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

Decide the treatment of unfinished Today tasks at midnight during To-Do discovery. Other candidates include priorities, subtasks, deadlines, optional event links and filters for completed work.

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

The possibility of using an existing calendar component rather than developing the entire calendar interface from scratch should be evaluated.

---

# 11. Home

Home is the main daily workspace. The owner should be able to organise the day directly from an interactive Calendar and To-Do board. Keep both prominent and free time easy to see. Include a section for pending event confirmations. Hiding it when empty is proposed.

The date, search, navigation and quick actions could support the main workspace. Candidate actions include adding an event, task, expense, sporting activity, creative idea or Archive experience. Keep detailed charts and collections in the relevant modules. A separate analytical overview can be reconsidered if needed.

## Timeline and Year in Review

Timeline should make it possible to revisit a period across Atlas. For example, a September view could bring together completed tasks, project milestones, books finished and sport played. The annual recap should help the owner see what changed and what they achieved once the year ends. Decide which details to surface, how to handle sensitive financial information and whether Timeline belongs within Calendar during discovery.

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
- Authentication and security when required.
- Cross-module relationships.

The Core should prevent unnecessary duplication of functionality while allowing each module to remain specialised.

# 13. Module interconnectivity

**Record once, connect everywhere.** Calendar and To-Do are primary entry points. Specialised modules can also originate records. Reuse the same underlying information across views and preserve the original context.

For example, confirming a 90-minute padel event after editing the duration to 75 minutes should count one 75-minute session in Sport, applicable goals and annual totals. Reopening or correcting it must avoid double counting. Adding a past session directly in Sport should also work without first creating a calendar event.

A proposed design distinguishes descriptive tags from links that drive behaviour. Selecting Sport could feel like adding a tag while identifying the activity explicitly. The technical mechanism remains open. Define ownership, corrections, cancellation and deletion for each connection as it is introduced.

One of the main advantages of Atlas over existing applications is the ability to connect all modules into one ecosystem.

The application should follow a single-source-of-truth philosophy.

Information should be registered once and reused wherever relevant.

Examples:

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

# 15. Proposed technology stack

The following technologies have been discussed as an initial proposal. They are not yet considered final architectural decisions.

| Component | Proposed technology |
|---|---|
| Frontend | Next.js |
| Programming language | TypeScript |
| Backend | Next.js server-side functionality |
| Database | PostgreSQL |
| ORM | Prisma |
| Styling | Tailwind CSS |
| UI components | shadcn/ui |
| Charts | Recharts |
| Calendar | FullCalendar |
| Activity heatmaps | Suitable React heatmap library |
| Local infrastructure | Docker Compose |
| File storage | Local filesystem |
| Future cloud storage | S3-compatible storage |
| Version control | Git |
| Remote code repository | Private GitHub repository |
| Future mobile support | Responsive web application / PWA |

PostgreSQL is preferred initially because it provides a clear path towards future cloud deployment and is a technology I already have experience with.

SQLite remains an alternative that can be evaluated during the architecture planning phase.

A separate NestJS backend could also be considered if justified, but unnecessary architectural complexity should be avoided.

Technology choices, licensing, costs and compatibility must be validated before implementation.

# 16. Architecture philosophy

Atlas should use a modular architecture.

The initial conceptual structure is:

- Atlas
  - Core
  - Home
  - To-Do
  - Career
  - Timeline and Year in Review
  - Journal (candidate)
  - Projects
  - Archive
  - Sport
  - Finance
  - Goals
  - Calendar
  - Settings

Each module should have clearly defined responsibilities, data models, interfaces and dependencies.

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

Files will initially be stored on the local filesystem.

The database should store references and relevant metadata rather than unnecessarily storing large binary files directly.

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

A backup strategy should include:

- Database backups.
- Multimedia file backups.
- Backup verification.
- Restoration procedures.
- Export functionality.
- Copies stored outside the computer's primary drive.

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

The default experience will be predominantly light, minimalist, clean and well organised. Use restrained colour accents and a little personality beyond pure black and white. Dark mode remains optional.

The exact colour palette, typography, logo, iconography, spacing, navigation, light and dark themes and component library have not yet been decided.

These will be established in dedicated design documentation.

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

Work in small, usable increments. Each iteration includes focused discovery, enough documentation and design for that piece, implementation after approval, testing and review. Keep earlier functionality working. Update affected documents as decisions evolve. An iteration can cover one feature such as Films within Archive.

# 22. Iteration 0 and proposed sequence

Agree on the general technology stack, module boundaries, shared information, storage, local operation, backups and visual foundations. Keep later details open. After approval, implement and test the minimum foundation needed for the first usable feature.

The suggested first feature is the To-Do board, followed by Calendar and a Sport integration to test the full confirmation flow. Build Home alongside them. The owner has confirmed the importance of Calendar and To-Do. The delivery order remains a proposal. Choose later increments together based on usefulness and dependencies.

# 23. Documentation roadmap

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
- Future authentication.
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

Read [AGENTS.md](AGENTS.md) for collaboration rules. First verify local Git capabilities in the new session. The next product discussion is the technology structure for Iteration 0. Start with one choice, such as whether a single Next.js application is sufficient for the first workflows. The stack in section 15 is provisional.
