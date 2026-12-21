# Build log

This log records why work changed Walk, Log, one entry for each project issue. Entries are grouped by Step and written on the day the work finishes.

## Entry types

- Story: the issue's user story, what changed for people using the app, and why.
- Task: what changed and why.
- Bug: what broke, the cause, and the fix.
- Spike: the question, the answer, and a link to the ADR.
- Design: what I tried, kept, or dropped and why, with a link to the Figma frame. I write these entries by hand.
- Any type: include an optional `Learned` line for a concept worth studying.

## Step 3

### 2026-10-31 · #52 Supabase setup

- PRs: [#52](https://github.com/xkh-dev/walk-log/pull/52)
- **Publishable client key**: A browser client configured with the project URL and publishable key provides managed authentication and data access without exposing a service-role key. Where: `src/lib/supabase.js`. Read more: [Initialize the Supabase client](https://supabase.com/docs/reference/javascript/initializing).

### 2026-11-06 · #51 Magic links and session state

- PRs: [#51](https://github.com/xkh-dev/walk-log/pull/51)
- **Magic-link authentication**: A magic link can authenticate without a password, and an auth-state listener keeps React screens in step with the Supabase session. Where: `src/lib/useSession.js` and `src/pages/Account.jsx`. Read more: [Supabase auth state changes](https://supabase.com/docs/reference/javascript/auth-onauthstatechange).

### 2026-11-07 · #52 Remote walk access

- PRs: [#52](https://github.com/xkh-dev/walk-log/pull/52)
- **Data adapter**: A dedicated adapter keeps Supabase reads and writes separate from browser storage, while an explicit field map translates camelCase app fields to snake_case database columns. Where: `src/lib/remoteWalks.js`. Read more: [Data model](data-model.md).

### 2026-11-08 · #52, #51 Session-aware storage and account security

- PRs: [#51](https://github.com/xkh-dev/walk-log/pull/51), [#52](https://github.com/xkh-dev/walk-log/pull/52)
- **Storage adapter**: Selecting an adapter from the current session keeps screens independent of whether walks live in browser storage or Supabase. Where: `src/lib/walks.js`. Read more: [Optional sign-in and storage by session](decisions/002-optional-sign-in-and-storage.md).
- **Display-only cache**: A per-user cache can show the last known walks while the app refreshes from Supabase without becoming another write source. Where: `src/lib/WalksProvider.jsx`. Read more: [Display-only cache](decisions/004-display-only-cache.md).
- **WebAuthn passkeys**: Passkeys provide an account sign-in method tied to a site's origin, while email links remain available as an alternative. Where: `src/pages/Account.jsx`. Read more: [Web Authentication API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Authentication_API).
- **Row-level security**: Postgres can enforce walk ownership for every client query instead of relying on the UI to hide another user's rows. Where: `supabase/schema.sql`. Read more: [Supabase row-level security](https://supabase.com/docs/guides/database/postgres/row-level-security).
- **Idempotent upsert**: A stable ID, upsert, and read-back check let sign-in transfer local walks without removing data before the account confirms it. Where: `src/lib/moveLocalWalks.js`. Read more: [Supabase JavaScript upsert](https://supabase.com/docs/reference/javascript/upsert).

### 2026-11-10 · #55 Pull request checks

- PRs: [#55](https://github.com/xkh-dev/walk-log/pull/55)
- **Continuous integration**: A GitHub Actions workflow can run the same dependency installation, production build, and lint commands for every pull request. Where: `.github/workflows/ci.yml`. Read more: [Building and testing Node.js](https://docs.github.com/actions/automating-builds-and-tests/building-and-testing-nodejs).

## Step 4

### 2026-11-11 · #57 Spreadsheet-safe CSV round trips

- PRs: [#57](https://github.com/xkh-dev/walk-log/pull/57)
- **Spreadsheet-safe CSV text**: Text that spreadsheet software might parse as a formula can be marked on export and restored on import only when the marker is followed by a formula character. Where: `src/lib/csv.js`. Read more: [OWASP CSV Injection](https://owasp.org/www-community/attacks/CSV_Injection).

### 2026-11-11 · #58 Add reusable repository prompts

- PRs: [#58](https://github.com/xkh-dev/walk-log/pull/58)
- **Reusable prompt files**: Markdown files in `.github/prompts/` make repeatable workflows available as VS Code chat commands you can invoke by name. Read more: [Prompt files in VS Code](https://code.visualstudio.com/docs/copilot/customization/prompt-files).

### 2026-11-14 · #66 Move UI text into English strings

- PRs: [#66](https://github.com/xkh-dev/walk-log/pull/66)
- **Keyed UI strings**: Keeping interface copy in a locale file lets components refer to stable keys while formatting dynamic values, dates, and plurals with `Intl`. Where: `src/strings/index.js` and `src/helpers.js`. Read more: [MDN `Intl.PluralRules`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Intl/PluralRules).

### 2026-11-16 · #67 Keep screens steady while data loads

- PRs: [#67](https://github.com/xkh-dev/walk-log/pull/67)
- **Shared session state**: A provider exposes the initial auth session and readiness to every screen, while a display-only cache keeps Settings content visible during refresh. Where: `src/lib/SessionProvider.jsx` and `src/lib/displayCache.js`. Read more: [React context](https://react.dev/learn/passing-data-deeply-with-context).

### 2026-11-24 · #88 Draft reusable Step summaries from GitHub history

- PRs: [#88](https://github.com/xkh-dev/walk-log/pull/88)
- **Project iteration metadata**: A GitHub CLI project lookup can provide a Step name and date range, then reusable commands can group merged pull requests and open issues around that range. Where: `.github/skills/write-step-summary/SKILL.md`. Read more: [GitHub CLI project commands](https://cli.github.com/manual/gh_project).

## Step 5

### 2026-12-21 · #99 Docs: Epic docs for finished epics

- PRs: pending
- What changed: Added finished epic briefs and reviews for logging walks, sign-in and sync, and the project workflow. Each brief says it was written after the epic from the Step summaries and links the issues, pull requests, and ADRs recorded for that work.
- Why: Finished epics need durable records that join the Step summaries, issues, pull requests, and decisions without recreating them in one place.

### 2026-12-21 · #97 Docs: Merge small reference docs

- PRs: pending
- What changed: Merged the product brief and roadmap into the repository overview, stats calculations into the data model, and setup guidance into Contributing. Removed the redundant reference and case-study documents and updated the docs map and links.
- Why: Fewer small documents keep one source of truth for each topic and make the repository overview the first-stop introduction to the app.

### 2026-12-18 · #96 Docs: Build log and records by type

- PRs: pending
- What changed: Project history now uses a build log for issue records, with an epics folder and type-specific entry formats. The issue, handover, and documentation rules now point to those records instead of a separate learning log.
- Why: Recording why work happened on the day it finishes keeps Step summaries and future work grounded in the original reasons instead of PR and issue details gathered weeks later.

## Related

- [Documentation index](README.md)
- [Epics](epics/)
- [Step summaries](steps/)
