# Contributing

When you change Walk, Log, use this workflow to keep the work focused and prepare it for review. Keep logging optional, protect personal walk data, and preserve the calm product experience.

## Set up

Install Node.js and npm using versions supported by the Vite version in `package.json`. From the repository root, copy the example environment file, add your Supabase project values, install packages, and start Vite:

```bash
cp .env.example .env.local
npm install
npm run dev
```

Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` in `.env.local`. Vite exposes `VITE_` variables to browser code, so use only a publishable key. Never put a service-role or secret key in this file. `.env.local` is ignored by Git.

Install GitHub CLI and sign in through its browser flow:

```bash
gh auth login --hostname github.com --web --git-protocol https
gh auth status
```

Use `gh` for repository issues, pull requests, and project-board work. Check `gh <command> --help` when a command or flag is unfamiliar. Never paste an access token into chat or commit one to the repository.

The app uses a Supabase project for authentication and signed-in walk storage. The database schema and row-level security policies are in [`supabase/schema.sql`](supabase/schema.sql). The browser client uses the project URL and publishable key; it doesn't use a secret key.

Ask before changing the database schema, row-level security, or authentication settings. Keep approved schema changes reproducible in the repository and update the [data model](docs/data-model.md).

Open the repository folder in VS Code and sign in to GitHub Copilot. Review proposed commands and edits before approving them. Follow the [Copilot instructions](.github/copilot-instructions.md) and [Markdown writing rules](.github/instructions/docs.instructions.md). Don't share tokens, passwords, or real `.env.local` values in chat.

Run the production build, JavaScript linter, tests, and documentation checks:

```bash
npm ci
npm run build
npm run lint
npm test
npx --yes markdownlint-cli2 --config .markdownlint.jsonc 'README.md' 'CONTRIBUTING.md' '.github/**/*.md' 'docs/**/*.md'
```

The pull request CI workflow builds the app, runs the linter and tests, and runs the documentation workflow.

## Branch and pull request workflow

1. Start from a clean `main`, pull its latest changes, and create a focused branch. Use `<issue-number>-<short-name>` when there's an issue. The short name is two to four lowercase words from the issue title, joined by hyphens (for example, `72-start-task-handover`). Without an issue, use a short descriptive name without a number.
2. Keep commits scoped to the change. Don't commit directly to `main`.
3. Review the changes, then commit, push, and open a pull request when the work is ready. Describe what changed and why, link related issues, and record any decisions made while resolving ambiguity.
4. Address review feedback and wait for required checks before merging. Pull requests merge with squash, using the PR title as the single commit title.

Use the [pull request template](.github/pull_request_template.md). Every PR description includes `Closes #N` when it finishes the issue or `Refs #N` when it's part of it. GitHub only closes issues with `Closes`, `Fixes`, or `Resolves`. PR titles follow the [commit title rules](.github/commit-instructions.md#title), never the branch name. Issues use the [task issue template](.github/ISSUE_TEMPLATE/task.md), a trimmed Google design doc: Context, Goals, and Non-goals, plus Design and Alternatives considered when they help. Give every open issue an Epic, Story, Task, Bug, Spike, or Design type. Use `Area: Thing` titles, use `Docs: Thing` for documentation, and give Epics outcome-only titles. Write goals as outcomes anyone can check, and keep chat replies and status updates in comments.

## Commit messages

Follow the [commit message instructions](.github/commit-instructions.md). Keep that file as the source of truth for title and body formatting.

## Before opening a pull request

- Run Markdown linting, `npm run build`, `npm run lint`, and `npm test`.
- Complete the relevant [manual checks](docs/testing.md) for user-facing changes.
- Review the diff for secrets, unrelated changes, and undocumented behavior.
- Update the relevant docs using the [docs map](.github/copilot-instructions.md#docs).
- Add a [build log](docs/build-log.md) entry for Story, Task, Bug, and Spike issues.
- The pull request workflow checks Markdown and links.

## Reusable Copilot commands

- `/start-task <issue-number>` — require a clean `main`, create a branch by the rule above, implement the issue, update the build log or write a Spike ADR, run checks, then hand over the review, commit, push, PR, merge, and cleanup steps with prepared commands and PR text. It doesn't commit, push, open a PR, wait for checks, merge, or clean up for you.
- `/new-issue <description>` — pick an issue type, follow the Issues rules below, match an open Epic when relevant, and create the issue in the Steps project.
- `/write-adr <decision>` — draft the next numbered ADR using `docs/decisions/template.md`.
- `/write-step-summary <step number> [notes]` — draft or refresh a Step summary from project history and pasted notes. Notes can include `goal:`, `outcome:`, or `retro:` text and work to sort into the Done subsections. For example:

  ```text
  /write-step-summary 4 goal: Make logging feel calmer. outcome: partly met because the save flow still needs work. Figma: explored stamp references for the Log screen. retro: paper prototypes helped; test the press animation with reduced motion next.
  ```

## Records

| Type | Record | Written by |
| --- | --- | --- |
| Epic | Epic doc in `docs/epics/` | Dia |
| Story, Task, Bug | Build log entry | Copilot in `/start-task` |
| Spike | Build log entry and ADR | Copilot for code spikes, Dia for research spikes |
| Design | Build log entry and Figma frame | Dia |
| Step | Step summary with retro | Dia with `/write-step-summary` |

## Issues

### Types

- Epic: work with sub-issues that spans more than one Step.
- Story: a change people using the app would notice.
- Task: a change only the code, docs, or tools would notice.
- Bug: something that worked, or should have worked, and doesn't.
- Spike: a question to answer before deciding. It ends in an ADR.
- Design: work in Figma. It ends in a frame and a build-log entry.

### Titles

- Use `Area: Thing`, for example `Log: Bottom sheet`.
- Use `and` instead of `+` or `&`.
- Start documentation Task titles with `Docs:`.
- Name Epics by an outcome, without an area, for example `Logging walks`.

### Epics

- Only Epics have sub-issues.
- Put an issue under an Epic when it belongs to a bigger outcome. Leave one-off work without a parent.
- Don't create an Epic with only one issue or a catch-all Epic.
- Epics have no Step because they span Steps.
- An Epic issue starts a STAR story: Context is the Situation, and Goals are the Task. Action and Result go in the Epic doc when it closes.

### User stories

- Start Stories with `As a walker, I want …, so that …`.
- Name a need, not a screen or design.
- Add a reason the need doesn't already give.
- A walker would say it in those words. If a walker wouldn't notice the change, use Task instead.

## Before merging

- Confirm the pull request checks pass.
- Verify that the change follows the product and privacy rules in the [Copilot instructions](.github/copilot-instructions.md).
- Get approval before changing the database schema, row-level security, auth settings, or migrating or deleting user data.

## Related

- [Documentation index](docs/README.md)
- [Manual testing](docs/testing.md)
