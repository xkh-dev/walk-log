# Step 3: Sign-in and sync

**Dates:** 28.10.2026–10.11.2026

## Goal

Make optional accounts and walk sync available with Supabase.

Outcome: Step 3 finished on 2026-11-08, two days before the deadline. The app gained optional sign-in, Supabase storage for signed-in users, local-walk transfer on sign-in, passkeys, and loading without spinners. The project moved from commits straight to main to short branches, pull requests, CI checks, protected main, docs as code, and agent instructions. #26 closed with all five sub-issues: #25, #27, #42, #43, and #46.

## Done

### For walkers

*Account sign-in, passkeys, and saved walks across devices made it possible to keep a personal walk journal without losing local walks.*

#### Sign in with email or a passkey

Sign in with a magic link sent to your email, use a passkey. ([#42](https://github.com/xkh-dev/walk-log/issues/42), [#46](https://github.com/xkh-dev/walk-log/issues/46))

#### Keep walks in the account

After sign-in, walks move from this browser into your account and remain available on your other devices. ([#43](https://github.com/xkh-dev/walk-log/issues/43), [#51](https://github.com/xkh-dev/walk-log/pull/51))

#### Protect text in CSV exports

Formula-like text in exported walks opens as plain text in spreadsheet apps, and importing your own export restores the original text. ([#56](https://github.com/xkh-dev/walk-log/issues/56), [#57](https://github.com/xkh-dev/walk-log/pull/57))

#### See walks sooner

Signed-in walks appear from a display cache right away while the app checks for newer walks. ([#50](https://github.com/xkh-dev/walk-log/issues/50), [#55](https://github.com/xkh-dev/walk-log/pull/55))

### Design and research

- Chose email magic link for sign-in, with passkeys added as a later optional method. ([#25](https://github.com/xkh-dev/walk-log/issues/25), [#46](https://github.com/xkh-dev/walk-log/issues/46))
- Kept sign-in optional and split accounts and sync into separate parts: auth, schema, magic link, passkeys, and storage. ([#26](https://github.com/xkh-dev/walk-log/issues/26))

### Behind the scenes

- Added the Supabase project and the first walks table schema with row-level security groundwork. ([#27](https://github.com/xkh-dev/walk-log/issues/27), [#52](https://github.com/xkh-dev/walk-log/pull/52))
- Added shared walk state and a display-only signed-in cache, with loading states that keep screens stable. ([#50](https://github.com/xkh-dev/walk-log/issues/50))
- Moved local walks into the account on sign-in and retained failed uploads for the next app session. ([#43](https://github.com/xkh-dev/walk-log/issues/43), [#51](https://github.com/xkh-dev/walk-log/pull/51))
- Moved route screens to `src/pages/`, reusable UI to `src/components/`, and non-UI modules to `src/lib/`. ([#48](https://github.com/xkh-dev/walk-log/issues/48))
- Added GitHub CLI setup for issues and project board work. ([#47](https://github.com/xkh-dev/walk-log/issues/47))
- Protected formula-like walk text in CSV exports and imports. ([#56](https://github.com/xkh-dev/walk-log/issues/56), [#57](https://github.com/xkh-dev/walk-log/pull/57))
- Updated the repository documentation, learning log, setup guides, and pull-request workflow. ([#54](https://github.com/xkh-dev/walk-log/pull/54), [#58](https://github.com/xkh-dev/walk-log/pull/58))
- Added pull-request checks for dependencies, build, lint, and documentation. ([#55](https://github.com/xkh-dev/walk-log/pull/55), [#58](https://github.com/xkh-dev/walk-log/pull/58))

## Decisions

- Optional email sign-in stays the MVP method; passkeys come later with magic link as the fallback. ([#25](https://github.com/xkh-dev/walk-log/issues/25))
- Supabase stores signed-in walks, while signed-out walks stay in local storage. ([#51](https://github.com/xkh-dev/walk-log/pull/51))
- Failed sign-in transfers keep unconfirmed local walks and retry without blocking sign-in. ([#55](https://github.com/xkh-dev/walk-log/pull/55))
- Imported CSV text keeps apostrophes unless the next character is `=`, `+`, `-`, or `@`. ([#57](https://github.com/xkh-dev/walk-log/pull/57))
- The project uses squash merges only, with the pull-request title as the commit title. ([#58](https://github.com/xkh-dev/walk-log/pull/58))
- The decision records added in this step cover Supabase auth and storage, optional sign-in, magic links and passkeys, the display-only cache, and folders by code responsibility. ([#54](https://github.com/xkh-dev/walk-log/pull/54))

## Not done

## Retro

### Worked

- Resuming after a month was easier because the board showed exactly where the work stopped.
- The product brief guided technical choices, including optional sign-in, sync, and avoiding gamification.
- Small steps made it easier to test ideas: build a temporary test, approve the direction, then finish the feature.
- Safety held up through RLS, upserts by walk ID, and checks that caught real problems.
- Copilot became more reliable after it had instructions, a docs map, and clear guardrails.

### Didn't work

- Instructions and command sequences were unclear at first, including a pasted sequence that ran after an interactive prompt failed.
- Process grew faster than content: Copilot made stacked docs branches, and docs on unmerged branches stayed invisible.
- README and roadmap copy became stale until it was consolidated in the docs review.
- Some commit messages and pull-request titles broke the project's own naming rules.
- Long chats became slow and drifted, and the shared-walk-state work took longer than expected.
- Small setup surprises still interrupted work, including a stale Vite module, a paused Supabase project, DNS while pushing, and diverged local and remote main branches.

### Change next step

- Practice one pull request fully by hand, break and fix a check, resolve a merge conflict deliberately, read the CSV tests, and write an ADR myself.
- Run commands one at a time and use `gh pr create` without `--fill` so the pull-request template is used.
- Keep commit and pull-request titles imperative and in the project's own style.
- Use one Copilot chat per task and one assistant chat per step.
- Continue production setup, including the domain, Supabase URLs, passkeys on the real domain, and custom SMTP.
- Decide on photos after using the app for a month and consider backups for the free plan.

## Related

- [Step summary template](template.md)
- [Documentation index](../README.md)
