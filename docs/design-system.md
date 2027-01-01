# Atlas design system

[Planning index](README.md) · [Product briefing](../ATLAS_BRIEFING.md) §§ 11, 15–16, 19 · [Iteration template](iteration-template.md)

Use this reference for interface work. The briefing records owner decisions. The values below are approved starting points unless marked as examples or open. Validate them with real screen sizes and synthetic Spanish content. Implement only components needed by the authorised iteration.

## Visual direction

Keep the daily workspace calm and easy to scan. Use spacing, type size and contrast to organise content. Give covers in Archivo, artwork in Proyectos and stories in Historia more room while preserving familiar navigation and controls.

Use [Inicio Concept 02](inicio-concept-02.png) for composition and [Typography Option A](inicio-typography-geist.png) for type. Written decisions take precedence over incidental details in these studies. Neither image defines feature scope.

## Identity and typography

- Use locally served Geist Sans for all text and numbers. Prefer Regular 400 and Medium 500. Reserve bold for occasional emphasis.
- Set the expanded wordmark as lowercase **atlas** in Regular 400, graphite `#18181B`, with no symbol. In the collapsed sidebar use a standalone graphite **a**. The favicon uses a white **a** on indigo. Use Atlas in prose.
- Use Lucide outline icons with stroke width 1.5. Start with 20 px sidebar icons. Keep the same symbol for the same action across modules.
- Write interface copy in Spanish. Use es-ES dates, numbers and EUR. Test longer labels such as “Confirmaciones pendientes” and amounts such as “1.234,56 €”.

## Navigation and layout

Use a persistent collapsible left sidebar with a flat list in this order. Expanded rows show an icon and label. Compact rows preserve the order and accessible names.

**Inicio · Archivo · Proyectos · Objetivos · Deporte · Finanzas · Carrera · Historia**

Inicio combines independently expandable Calendario and Tareas with pending confirmations. Neither component has a separate destination. Historia contains Cronología and Resumen anual tabs. The placement of Configuración remains open.

Use balanced density and a 4 px spacing grid. All dimensions below are CSS pixels.

| Element | Starting dimensions |
|---|---|
| Sidebar | 240 expanded, 72 collapsed, 44 per navigation row |
| Page | 80 header height, 32 horizontal margins, 32 between major sections |
| Content | 16 component gap and standard card padding |
| Reference viewport | 1680 × 960 with 1376 usable width and four 332 wide task columns when expanded |

At the reference height, allow 440 for Calendario, then 24 of space, 56 for a single confirmation, 32 of space, 296 for Tareas and 32 below the board. With the header this totals 960. Aim to show two tasks per column. Adapt to zero or many confirmations, allow scrolling and keep free time visible.

Use full spacing from 1600 wide, slightly smaller margins at 1360–1599, a compact sidebar and tighter gaps at 1120–1359, and overlay navigation at 768–1119. Below 768 the design remains open. Test resizing and zoom before fixing dimensions.

## Unified indigo identity

Decision 22 applies across all modules. Use the same indigo roles for primary actions, selected tabs, focus and active navigation. Keep inactive sidebar icons graphite. In Historia, identify the source of each entry with its label and Lucide icon. Do not assign module-specific colour palettes.

Keep success, warning and error feedback consistent across the application. Colour choices for distinguishing chart series or calendar categories remain open. The event colours in the Inicio studies are illustrative.

## Themes (Decision 24)

**Initial delivery.** Use Claro for every screen, even when Windows uses a dark appearance. Keep the existing light palette as the starting point. Define shared CSS variables by purpose, including workspace, surface, foreground, border, accent, focus and feedback. Map Tailwind and shadcn/ui styles to those roles. Use the same roles for calendar controls and charts. Defer the theme selector until multiple modes are available.

**Later delivery.** Offer Claro (default), Oscuro and Sistema in Configuración → Apariencia. Persist the choice locally across restarts. Sistema follows the operating system, including changes while Atlas is open. An explicit Claro or Oscuro choice stays fixed.

Keep layout, spacing and typography consistent. Adapt text, icons, the wordmark, surface boundaries, charts and calendar colours to each theme. Preserve the original colours of photographs, posters and artwork. Validate the dark palette, focus visibility and contrast before enabling the additional modes.

## Surfaces and borders

Use shared colour roles with Tailwind CSS and shadcn/ui. Introduce controls as needed. Keep most surfaces flat.

| Role | Starting colour | Application |
|---|---|---|
| Workspace | `#FAFAFA` | Page background |
| Primary surface | `#FFFFFF` | Task cards, forms and content |
| Secondary surface | `#F4F4F5` | Sidebar and task columns |
| Selected surface | `#EEF2FF` | Active navigation and selection |
| Graphite | `#18181B` | Wordmark and main text |
| Subtle divider | `#E5E7EB` | Calendar grid and decorative separators |
| Standard divider | `#D4D4D8` | Table rows and secondary outlines |
| Interactive boundary | `#85858F` | Inputs and controls that rely on a visible outline |
| Indigo | `#6366F1` | Accent and focus indicator |
| Error | `#DC2626` | Error indicator with explanatory text |

Avoid enclosing borders around sections, the calendar, task columns or resting task cards. Separate the sidebar by its background. Use 1 px lines for the calendar grid, input boundaries, secondary button outlines and menu edges. Prefer horizontal dividers in tables. Give dialogs a subtle border only where needed.

For primary actions, start with white text on deep indigo (`#4F46E5`). For selected labels, try `#4338CA` on the selected surface. These pairings are examples to verify in context. Use the darker interactive boundary wherever a faint divider would obscure a control.

## Corners and depth

| Radius | Components |
|---|---|
| 4 px | Small labels and badges |
| 6 px | Calendar events |
| 8 px | Buttons, inputs, navigation items and task cards |
| 12 px | Content cards and dropdown menus |
| 16 px | Dialogs |
| Fully rounded | Status dots, selected dates, progress bars and circular portraits |

Resting sections, cards and buttons sit flat. Use a very subtle shadow on interactive card hover, a soft shadow for menus, popovers and date pickers, a moderate shadow for dialogs and floating panels, and the strongest lift for a card being dragged. Remove the lift when the interaction ends.

## Components and states

Use one clear primary action per interaction. Standard buttons are 40 px high, compact buttons 32 px and prominent standalone actions 48 px.

| Variant | Treatment | Example |
|---|---|---|
| Primary | Indigo fill and white text | Guardar |
| Secondary | White surface and subtle outline | Cancelar |
| Ghost | Transparent resting surface | Modificar |
| Destructive | Red emphasis and an explicit action label | Eliminar |
| Icon only | Lucide symbol with an accessible Spanish name and hover and focus feedback | Ampliar calendario |

Use compact text for task cards, images for creative work, covers for cultural records, clear figures for metrics and visible progress for goals. Calendar events need readable labels. Timeline entries should make the date easy to find.

Choose the interaction according to the work. Examples are illustrative.

| Pattern | When to use it | Example |
|---|---|---|
| Popover | A small choice close to its trigger | Pick a date |
| Dialog | A short, focused operation | Confirm deletion |
| Side panel | Keep the surrounding workspace visible | Edit a task from the board |
| Dedicated page | Explore a substantial record | Open a creative project |

Use subtle hover feedback, a slightly darker pressed state and an indigo tint for selection. Give keyboard focus a distinct visible ring. Give disabled controls a muted appearance and show progress during loading. Pair emerald success and red error indicators with meaningful text or icons. Preserve user input on recoverable errors.

## Motion and interaction (Decision 23)

Use motion to show what changed or where something moved. Keep interactions interruptible. Use smooth easing without bounce or elastic effects. Start with these timings and refine them during review.

| Duration | Typical use |
|---|---|
| Immediate | Keyboard focus, active navigation, pointer tracking and resizing |
| 100 ms | Hover, press and tooltip feedback |
| 150 ms | Selection, toggles, tab indicators, dropdowns and popovers |
| 200 ms | Dialogs and brief notifications |
| 200–250 ms | Sidebar collapse, workspace expansion and side panels |
| Up to 300 ms | Occasional chart or milestone reveals, subject to module design |

- Keep the sidebar stationary during page changes. Update content directly or with a brief fade. When collapsing the sidebar, fade labels, align icons and transition from atlas to a. Keep Inicio usable while resizing.
- For drag and resize where supported, follow the pointer immediately, show the target and restore the original state after an invalid move. Provide a keyboard alternative. Define exact task completion and drop behaviour during discovery.
- Open menus with a short fade, dialogs with a subtle scale and panels from the right. Move focus into modal dialogs and return it to the trigger on close where available. Closing may be slightly faster than opening.
- Honour the system reduced-motion preference. Remove nonessential travel, scaling and animated layout changes. Keep focus, selection, progress and final state visible without relying on motion.
- Avoid flashing spinners for brief local reads. Use placeholders for longer loads and progress feedback for imports or backups. Distinguish pending changes from saved results. Preserve input and offer recovery on failure.
- Offer Deshacer only when the operation and its linked effects can be reversed safely. Define confirmation, recovery and undo scope per action. Check proposed shortcuts against browser commands and text editing before adoption.
- Prefer CSS, Tailwind and built-in component behaviour. Evaluate an additional library only for a specific unmet interaction. No extra animation dependency or shortcut map is approved.

## Review checklist

- Test the applicable flow offline, including local typography and icons. Check Spanish text, accents, numbers and long labels.
- Navigate by keyboard. Check visible focus, accessible names for icon-only actions, and focus returning to the trigger after an overlay closes.
- Repeat transitions with reduced motion enabled and with rapid input. Check that actions remain responsive and repeated input never duplicates a saved change.
- Check readability and contrast on the actual background. Verify that selected, error and success states remain understandable without colour.
- Check both sidebar modes, resizing, zoom, empty content, long lists and failure states. Record results in the iteration handoff.

## Open decisions

Final type scale, wordmark sizing and spacing, individual icon choices, exact shadow values, dark palette values, timing of additional themes and detailed mobile layouts remain open. Record future approvals in the briefing and update this reference alongside them.
