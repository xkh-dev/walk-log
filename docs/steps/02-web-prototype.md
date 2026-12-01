# Step 2: Web Prototype

**Dates:** 02.09.2026–15.09.2026

## Goal

Turn the wireframes into a working web prototype: log walks, revisit them, and see simple patterns, all stored in the browser.

Outcome: a three-tab React app with a bottom-sheet Log form, edit and delete, a date-based All Walks calendar, Stats, safe CSV import and export, and a documented data model ready for a database.

## Done

### For walkers

*The first web prototype made it possible to log walks, revisit them, and see simple patterns in one place.*

#### Log a walk in a sheet

Open the Log form as a bottom sheet with close and save buttons. The same layout is used for creating and editing. ([#9](https://github.com/xkh-dev/walk-log/issues/9))

#### Fill in more walk details

Choose a city (Moscow by default), add a place or companion with recent-entry suggestions, and pick a date with the native date picker. A known place fills in its place type, and durations display consistently (60m → 1h). ([#18](https://github.com/xkh-dev/walk-log/issues/18), [#45](https://github.com/xkh-dev/walk-log/issues/45))

#### Save walks in this browser

Walks are saved locally and stay available in the same browser. ([#5](https://github.com/xkh-dev/walk-log/issues/5))

#### Move between the main screens

Switch between the Walk home, Stats, and All Walks screens. The tab bar hides on focused screens like the Log sheet. ([#4](https://github.com/xkh-dev/walk-log/issues/4), [#6](https://github.com/xkh-dev/walk-log/issues/6), [#7](https://github.com/xkh-dev/walk-log/issues/7), [#8](https://github.com/xkh-dev/walk-log/issues/8))

#### See patterns in Stats

Totals in hours and approximate km, an atmosphere bar for time of day, and an environmental landscape column for place types. ([#11](https://github.com/xkh-dev/walk-log/issues/11))

#### Edit or delete a walk

Tap a walk to open it in the form, update it, or delete it after confirming. ([#13](https://github.com/xkh-dev/walk-log/issues/13))

#### Browse walks by date

All Walks groups walks under day headings. Tapping a day on the calendar scrolls to it. Days are colored by place type, and a walk without a place type uses a neutral color. ([#16](https://github.com/xkh-dev/walk-log/issues/16))

#### Import and export walks

Use CSV to back up, restore, or move walks. Re-importing skips walks that already exist, so nothing is duplicated. ([#15](https://github.com/xkh-dev/walk-log/issues/15))

### Design and research

- Built a prototype design system: layered theme tokens (OKLCH colors, elevation and inset shadows, light by default with a dark option) and shared option data for where, when, and who with emoji and colors. ([#20](https://github.com/xkh-dev/walk-log/issues/20))
- Turned the Stats sketches into the first working charts. ([#11](https://github.com/xkh-dev/walk-log/issues/11))
- Researched Supabase's free tier and compared sign-in options: start with email magic links, add Google next, keep passkeys for later, and leave Apple sign-in for the iOS phase because it needs a paid developer account.

### Behind the scenes

#### Code and data

- **Components:** one reusable `PillGroup` handles every set of pills. Tapping a selected pill clears it again, following Nielsen's "user control and freedom" heuristic.
- **Storage layer:** `storage.js` holds all data access (`getWalks`, `saveWalk`, `updateWalk`, `deleteWalk`, import). Later the backend can sit behind the same functions without rewriting the screens.
- **Immutable updates:** edits create new arrays and objects with `map`, `filter`, and `...` spread instead of changing saved data in place.
- **Routing:** React Router with clean URLs (`/`, `/log`, `/stats`, `/walks`). `/log/:id` reuses one form for editing, and the URL decides the mode. ([#10](https://github.com/xkh-dev/walk-log/issues/10))
- **Derived, not stored:** calendar colors, recent places and recent companions are worked out from saved walks, not kept as separate data.
- **Dates:** a walk's `date` is its local calendar day, and `createdAt` is its exact save time in UTC. Building dates from local parts fixed an off-by-one-day bug caused by `toISOString()` in Moscow time.
- **Identity:** every walk has a stable UUID `id`. An object's own key is `id`; references use names like `userId` and `walkId`.
- **Import rules:** CSV import skips walks whose `id` already exists and never assigns new IDs. Matching by content was rejected because two real walks can look identical.
- **Database prep:** added `userId` and `schemaVersion` to CSV columns and documented the walk fields, import rules, and planned Supabase table in the [data model](../data-model.md).
- **Bug fixes:**
  - Pinned the dev server to port 5173 after walks seemed to disappear; browser storage is separate for each port.
  - Fixed the bottom sheet stretching instead of fitting its content, and removed duplicate CSS rules.

#### Tooling and workflow

- Moved the repository to the project root after finding it had been published from `src/`.
- Wrote the product brief, README, Copilot instructions, and design-system docs as project memory. ([#2](https://github.com/xkh-dev/walk-log/issues/2), [#12](https://github.com/xkh-dev/walk-log/issues/12))
- Set up the project board with Board and Map views, web iterations, fidelity phases, and work-kind fields. ([#24](https://github.com/xkh-dev/walk-log/issues/24))
- Started building features directly in VS Code with Copilot, reviewing each change before committing.

## Decisions

- Use one sheet with close and save buttons for both creating and editing walks.
- Let the URL decide create vs edit mode (`/log` vs `/log/:id`).
- Keep all data access in `storage.js` so the backend can be added behind it.
- Link calendar days by date, not walk ID, and scroll to that date when selected.
- Calculate colors and display text from saved values rather than storing them.
- Store `date` as the local day and `createdAt` as the UTC save time.
- Make CSV import safe to repeat by skipping existing IDs; never assign a new ID to an existing walk.
- Prioritize data foundations before visual design.
- Start backend work with Supabase and email magic-link sign-in.

## Not done

- Weekly quote rotation.
- `/test` page with preloaded walks for testing.
- Calendar polish: Monday-start weeks, contrast for untyped days, and month switching.
- Supabase setup (moved to the next step).

## Retro

### Worked

- Keeping all data access in one storage layer made new features easy to add.
- Sound data modeling kept stable IDs, display-only values, local dates, and UTC timestamps separate.
- Project documentation kept Copilot and new chats on track without repeating context.
- Reviewing Copilot's reasoning caught a bad default: CSV import duplicating every walk.
- The Log form details were finished in one session in VS Code.
- The stack stayed within the free-tools budget.

### Didn't work

- Bugs were easy to miss: the timezone offset, duplicating CSV imports, and the sheet sizing.
- Some work went past the step's end date, and the phase plan was reshuffled several times.
- Commit messages stopped using Conventional Commits prefixes, and cards didn't close automatically until `Closes #N` was in a commit message.

### Change next step

- Run the Supabase test: create the project and the `walks` table with access rules, connect with `.env` and the publishable key, then write and read back one walk. Follow with magic-link sign-in and local/cloud sync.
- Test the tricky cases on purpose: late-night dates, re-importing a CSV, and empty fields.
- Check that entering a known place fills in its place type.
- Return to Conventional Commits and include `Closes #N` in the final commit for each card.
- Post a GitHub project status update at the end of each step.
- Keep the backlog items: disable saving until something is entered, and confirm before closing a sheet with unsaved input.

## Related

- [Step summary template](template.md)
- [Documentation index](../README.md)

## Goal

Outcome:

## Done

### For walkers

*The first web prototype made it possible to log walks, revisit them, and see simple patterns in one place.*

#### Move between the main screens

Use the Walk home, Stats, and All Walks screens from the tab bar. ([#4](https://github.com/xkh-dev/walk-log/issues/4), [#6](https://github.com/xkh-dev/walk-log/issues/6), [#7](https://github.com/xkh-dev/walk-log/issues/7), [#8](https://github.com/xkh-dev/walk-log/issues/8))

#### Save walks in this browser

Save walks locally so they remain available in the same browser. ([#5](https://github.com/xkh-dev/walk-log/issues/5))

#### Log a walk in a sheet

Open the Log form as a bottom sheet, keeping its layout consistent for creating and editing a walk. ([#9](https://github.com/xkh-dev/walk-log/issues/9))

#### Edit or delete a walk

Update a saved walk or remove it after confirming the deletion. ([#13](https://github.com/xkh-dev/walk-log/issues/13))

#### Browse walks by date

Use the calendar to jump to a day; its colors come from the walk's place type, and an untyped walk uses a neutral color. ([#16](https://github.com/xkh-dev/walk-log/issues/16))

#### Fill in more walk details

Choose a city, add a place or companion with recent-entry suggestions, and enter a date with the native date picker. The form remembers a known place's type and formats durations consistently. ([#18](https://github.com/xkh-dev/walk-log/issues/18), [#45](https://github.com/xkh-dev/walk-log/issues/45))

#### Import and export walks

Use CSV to restore or move walk data. Re-importing skips IDs that already exist instead of creating new IDs or treating similar-looking walks as duplicates. ([#15](https://github.com/xkh-dev/walk-log/issues/15))

### Design and research

- Established a prototype design system with layered theme tokens and reusable options for where, when, and who. ([#20](https://github.com/xkh-dev/walk-log/issues/20))
- Sketched Stats charts for atmosphere, environmental landscape, and friendly totals. ([#11](https://github.com/xkh-dev/walk-log/issues/11))
- Researched Supabase's free tier and compared sign-in choices; the initial direction was email magic links, with passkeys later and Apple sign-in deferred to the iOS phase.

### Behind the scenes

- Set up the project board with Board and Map views, web iterations, fidelity phases, and work-kind fields. ([#24](https://github.com/xkh-dev/walk-log/issues/24))
- Moved the repository to the project root after discovering it had been published from `src/`.
- Added clean routes for the main screens and hid the tab bar on focused screens. ([#10](https://github.com/xkh-dev/walk-log/issues/10))
- Wrote the product brief, README, and prototype design-system documentation. ([#2](https://github.com/xkh-dev/walk-log/issues/2), [#12](https://github.com/xkh-dev/walk-log/issues/12))
- Defined the walk data shape and local storage. Pinning the development server to port 5173 resolved the apparent data loss caused by browser storage being separate for each port.
- Kept a walk's date as its local calendar day and `createdAt` as its UTC save time; building dates from local parts avoided the timezone offset seen with `toISOString()`.
- Documented walk identity, CSV fields, import rules, and the planned Supabase table in the [data model](../data-model.md). An object's own key is `id`; references use names such as `userId` and `walkId`.
- Added `userId` and `schemaVersion` to CSV columns to prepare the data for a database.
- Fixed the bottom sheet's content sizing and removed duplicate CSS rules.

## Decisions

- Use one sheet with close and save buttons for both creating and editing walks.
- Link calendar days by date, not walk ID, and scroll to that date when selected.
- Calculate calendar colors from place type rather than storing presentation values.
- Make CSV import safe to repeat by skipping walks whose IDs already exist; never assign a new ID to an existing walk.
- Prioritize data foundations before visual design.
- Start backend work with Supabase and email magic-link sign-in.

## Not done

## Retro

### Worked

- Project documentation kept Copilot and new chats on track without repeating the project context.
- Sound data modeling kept stable IDs, display-only values, local dates, and UTC timestamps distinct.
- The Log form work was finished in one session in VS Code.
- The stack stayed within the free-tools budget.

### Didn't work

- The timezone offset, repeated CSV imports, and sheet sizing were easy to miss.
- Commit messages stopped using Conventional Commits prefixes, and cards did not close automatically until `Closes #N` was added to the final commit.

### Change next step

- Run the planned Supabase test: create the project and table with access rules, connect with `.env` and the publishable key, then write and read back one walk. Follow with magic-link sign-in and local/cloud sync.
- Return to Conventional Commits and include `Closes #N` in the final commit for each card.
- Check that entering a known place fills in its place type.
- Consider calendar improvements: Monday-start weeks, contrast for untyped days, and month switching.
- Post a GitHub project status update at the end of each phase.
- Keep the backlog items to disable saving until something is entered and confirm before closing a sheet with unsaved input.

## Related

- [Step summary template](template.md)
- [Documentation index](../README.md)
