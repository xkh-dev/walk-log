# Walk, Log — Copilot instructions

When you change Walk, Log, follow these instructions to preserve the product, code, data, and privacy boundaries.

Walk, Log is a contemplative walk journal. People log walks (where, when, how long, with whom) to build a personal record and notice gentle patterns — never to compete, score, or be nudged.

## Product principles

- No streaks, points, badges, goals, or motivational/competitive language. Ever.
- Logging must feel effortless: optional fields, fast, no guilt. Never block saving because a field is empty.
- Walk first, log later. Walks are often logged after they happen; don't add pressure to log in the moment.
- Privacy by default. The app works without an account; signing in is optional. No geolocation.
- The walk comes first, the app second — calm, spacious, unobtrusive.
- Preserve the user's own words; never rewrite their entries.

## Tech

- Vite + React, plain JavaScript (no TypeScript for now), React Router, and Oxlint.
- `npm run build` runs the Vite build; `npm run lint` runs Oxlint.
- Supabase is used for email-link and passkey auth. The Supabase client and session hook live in `src/lib/`.
- `src/lib/walks.js` selects localStorage for signed-out walks and Supabase for signed-in walks. Signed-in walks are cached for display in a separate `walks-cache:<userId>` localStorage key; that cache is never a storage source and must never be uploaded.
- On sign-in, walks from the `walks` localStorage key are uploaded to the account; only walks confirmed in the account are removed locally. Upload failures leave local walks intact. The signed-in cache is never uploaded.

## Structure

- `src/pages/` — screens with their own route in `src/App.jsx`
- `src/components/` — reusable UI used inside pages
- `src/lib/` — non-UI code (storage, Supabase, CSV, session, and walk data access)
- Keep `src/constants.js`, `src/helpers.js`, CSS files, `src/App.jsx`, and `src/main.jsx` at the `src/` root.
- Put new files where they belong by this rule, not by how they're navigated.

## Design system — use it, never bypass it

- Use the CSS variables in `src/theme.css` for colors, shadows, and radii. Do not hardcode these values. Available tokens include `--bg-dark`, `--bg`, `--bg-light`, `--text`, `--text-muted`, `--primary`, `--day-untyped`, `--shadow-s`, `--shadow-m`, `--shadow-l`, `--shadow-inset`, `--radius-panel`, and `--radius-pill`.
- Depth: layered backgrounds by lightness; no borders (contrast + shadow define edges); interactive elements are raised (`--shadow-s`), pressed/selected states are recessed (`--shadow-inset`). Light comes from above.
- Light is the default theme; dark is an optional alternate token set. Anything you build must work in both via tokens.
- Reuse existing components (`PillGroup`, `WalkCard`) before making new ones.
- New screens follow the loading and stability rules in [`docs/design-system.md`](../docs/design-system.md#loading-and-stability).

## Data

- Screens get walks only through `useWalks()` from `src/lib/WalksProvider.jsx`. The provider uses `src/lib/walks.js` as the storage choice layer; screens must not call `storage.js` or `remoteWalks.js` directly.
- App fields are camelCase, DB columns snake_case. Keep the mapping in `src/lib/remoteWalks.js`.
- Never include `userId` in Supabase write payloads. The database must derive `user_id` from the authenticated user (`auth.uid()`).
- A walk's `id` is stable for its lifetime. Never give an existing walk a new `id`; remote writes use upserts by `id`.
- `date` is the local walk day (`YYYY-MM-DD`), built from local date parts, never `toISOString()`. `createdAt` is a UTC timestamp. If adding `updatedAt` for sync, it must also be a UTC timestamp.
- Changing the walk format: bump `schemaVersion`, handle older versions on import, and update `docs/data-model.md`.

## Database

- The database schema and row-level security policies are defined in `supabase/schema.sql`. Keep `docs/data-model.md` aligned with that schema.
- Before adding schema changes, ask first. Keep schema changes reproducible in the repo and update `docs/data-model.md`.
- Enable RLS on every table exposed through the Data API, with policies matching its access model. For user-owned walks, restrict access to the authenticated user's rows using `auth.uid()`; update policies need both `USING` and `WITH CHECK`.

## Security and privacy

- Only use the publishable key in the client. Never expose a service-role or secret key.
- Never commit `.env.local`, tokens, or passwords.
- Don't log walk contents (place, companion) to the console in committed code.
- No analytics, trackers, or third-party scripts without asking.

## Errors

- Await every user-initiated save, edit, and delete before navigating or closing a sheet.
- For user-initiated failures, show a short calm message and keep what the user entered.
- If the automatic sign-in transfer fails, keep unconfirmed local walks and retry on the next app session without blocking sign-in.

## Accessibility

- Use `<button>` for actions and React Router `<Link>` for navigation. Every input needs a label.
- Provide comfortable tap targets. Don't rely on color alone.

## Working style

- Read the relevant file and any relevant file in `docs/` before editing. Docs may describe planned work; check the current code before treating it as implemented.
- Make the smallest focused change. No large unsolicited refactors.
- Match existing patterns and naming (e.g. `whereType`, `whenType`, `whoType`). Use single quotes, semicolons, and `export default` at the bottom.
- Keep user-facing UI text in `src/strings/en.js` and use `t()` from `src/strings/index.js` in components and screens. Pass dynamic values as placeholders instead of building translated phrases inline.
- No new dependencies without asking.
- State assumptions briefly; keep explanations short.
- Create branches by the branch rule in `CONTRIBUTING.md`. I commit, push, open pull requests, and merge; don't run these steps unless I ask. Never commit to `main`.
- Every PR description includes `Closes #N` when it finishes the issue or `Refs #N` when it's part of the issue. GitHub only closes issues with `Closes`, `Fixes`, or `Resolves`.
- PR titles follow the [commit title rules](commit-instructions.md#title), never the branch name.

## GitHub issues and project board

- Use the GitHub CLI (`gh`) for issues and the `Steps` project in `xkh-dev/walk-log`.
- Issues follow `.github/ISSUE_TEMPLATE/task.md`. An issue's Goals define when the work is done; its Non-goals are out of bounds. Don't paste chat replies or status updates into issue bodies; use comments.
- Use an issue type for every open issue: Epic, Story, Task, Bug, Spike, or Design. The Steps board doesn't use a Kind field.
- Name a Story for a change people using the app would notice. Start its body with a `## User story` section.
- Name a Task for work only code, docs, or tools would notice. Start documentation Task titles with `Docs:`.
- Use Epic for work with sub-issues that spans more than one Step. Name an Epic by its outcome without an area prefix.
- Use Bug for broken behavior, Spike for a question that ends in an ADR, and Design for Figma work that ends in a frame and build-log entry.
- Use `Area: Thing` titles for ordinary issues. Use "and" instead of "+" or "&". Keep this rule for open and closed issues.
- Put an issue under an Epic when it belongs to a larger outcome. Don't add an Epic with only one issue or create a Misc Epic.
- Closed issues keep their type, Epic, and title. Rebuild a missing task-style body from the issue, its commits, and Step summaries. Keep duplicate or empty closed issues closed, without a type and off the board.
- Work step by step, oldest first, then backlog.
- Before any GitHub write command, show the exact command. Check `gh auth status` first. If the required scope is missing, run the `gh auth refresh` command GitHub recommends and wait for browser authorization to finish; never ask for or share tokens.
- Create issues with the user's exact title and body, writing the body to a temporary file first:
  `gh issue create --repo xkh-dev/walk-log --title "<title>" --body-file "<temp-file>" --project "Steps"`
- Keep the requested project backlog status as `Back, Log`. Discover the project number and ID with `gh project list --owner xkh-dev --format json`; discover the Status field ID and `Back, Log` option ID with `gh project field-list <project-number> --owner xkh-dev --format json`.
- Find the new issue's project item ID with `gh project item-list <project-number> --owner xkh-dev --limit 100 --format json`, then set only its Status using `gh project item-edit --id <item-id> --field-id <status-field-id> --project-id <project-id> --single-select-option-id <back-log-option-id>`.
- Verify the created issue and its project Status. If issue creation reports a project error, check whether the issue was created before retrying without `--project`, to avoid duplicates. Don't modify other issues or project items. Remove temporary body files after use.

## Ask before

- Deleting or migrating user data
- Changing the database schema, RLS, or auth settings
- Pushing anything to main

## Before committing

- Run Markdown linting, `npm run build`, `npm run lint`, and `npm test`; fix what breaks.
- Commit messages follow `.github/commit-instructions.md`.
- List what to test by hand in your summary.
- Follow the [docs map](../docs/README.md) when updating documentation.

## Docs

Docs live in `docs/`. When editing Markdown, follow `.github/instructions/docs.instructions.md`.
Update docs in the same PR as the change, using this map:

- Product behavior and boundaries → `README.md`, `docs/product-brief.md`, `docs/case-study.md`
- Shipped behavior and planned work → `docs/roadmap.md`
- Walk fields, CSV, database columns, or RLS → `docs/data-model.md`, `supabase/schema.sql`
- Data flow, sessions, sync, auth, migration, or caching → `docs/architecture.md`
- Tokens, themes, or shared components → `docs/design-system.md`
- Stats calculations → `docs/stats-plan.md`
- Setup, environment variables, or local tooling → `docs/tooling.md`, `.env.example`
- Browser verification steps → `docs/testing.md`
- A choice between real options → a new ADR in `docs/decisions/`, using `docs/decisions/template.md`
- Project records and concepts → `docs/build-log.md` and `docs/epics/`
- Step summaries and `/write-step-summary` → `docs/steps/template.md`, `docs/steps/`, and `.github/skills/write-step-summary/SKILL.md`
- Branching, commits, issues, pull requests, or review workflow → `CONTRIBUTING.md`, `.github/copilot-instructions.md`, `.github/instructions/docs.instructions.md`, `.github/commit-instructions.md`, `.github/pull_request_template.md`, `.github/ISSUE_TEMPLATE/task.md`, and the relevant `.github/skills/` file
- Any new project documentation → add it to `docs/README.md`
- Update `docs/README.md` whenever you add or move a document it indexes. Its index covers `README.md`, `CONTRIBUTING.md`, every file in `docs/`, and the Markdown guidance and templates under `.github/`.
- If nothing applies, say "Docs: not needed" in the PR.

## Related

- [Documentation index](../docs/README.md)
- [Markdown writing rules](instructions/docs.instructions.md)
- [Contributing](../CONTRIBUTING.md)
