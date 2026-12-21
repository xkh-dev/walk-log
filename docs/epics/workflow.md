# Project workflow

## Brief

This brief was written after the epic, from the Step summaries.

### Situation

Step 2 began with direct work in the repository and a small set of project rules. By Steps 3 and 4, the app and its documentation had grown enough that repeatable GitHub, review, documentation, and Copilot workflows became part of the product project.

### Task

Create a workflow that keeps work focused and reviewable: short branches, pull requests, protected main, CI checks, issue goals and non-goals, reusable Copilot prompts, and project records tied to shipped work.

## Review

### Action

The project moved to issue-led short branches and squash-merged pull requests. It set up branch and handover conventions, CI checks for build and lint, and pull-request checks for dependencies and documentation.

The repository introduced a docs map, English UI strings, source-folder conventions, architecture and decision records, and step summaries. GitHub issues adopted Context, Goals, and Non-goals, and reusable Copilot skills began a task with a clean main branch and handed work back for review instead of committing or pushing.

The Step records later separated project history into build-log entries and finished epic reviews. They kept issue types, pull requests, and ADRs as links instead of repeating project history in many places.

### Result

The project now has a documented path from issue to branch to pull request and merge. CI runs the production build and lint for pull requests, Markdown guidance is checked, and the repository records why decisions and finished work happened.

The workflow also keeps Copilot work within repository guardrails: clean branch state, focused branches, no direct commits to main, and explicit review, commit, push, and PR handovers.

### What changed from the brief

The workflow grew in response to repeated work. It added passkey and sign-in records, display-only cache and folder ADRs, UI strings, issue-type rules, reusable skills, Step summaries, build-log records, and epic briefs. The project kept those records separate so each document has one clear purpose.

### What I learned

Rules become more reliable when they live beside the code and are checked by the repository. Small, repeatable handovers prevent a chat from becoming the only record of a decision. A Step summary works as the source for an epic, then the build log and epic stay as the durable project record.

## Related

- [Step 2 summary](../steps/02-web-prototype.md)
- [Step 3 summary](../steps/03-sign-in-and-sync.md)
- [Step 4 summary](../steps/04-frontend-and-docs.md)
- [Contributing](../../CONTRIBUTING.md)
- [Documentation index](../README.md)
- [Issue #24 Set up the project board](https://github.com/xkh-dev/walk-log/issues/24)
- [Issue #47 Set up GitHub CLI](https://github.com/xkh-dev/walk-log/issues/47)
- [Issue #59 Add reusable project prompts](https://github.com/xkh-dev/walk-log/issues/59)
- [Issue #69 Adopt issue goals](https://github.com/xkh-dev/walk-log/issues/69)
- [Issue #72 Add start-task handover](https://github.com/xkh-dev/walk-log/issues/72)
- [Issue #88 Draft reusable Step summaries](https://github.com/xkh-dev/walk-log/issues/88)
- [Issue #96 Add project records by issue type](https://github.com/xkh-dev/walk-log/issues/96)
- [Issue #97 Merge small reference docs](https://github.com/xkh-dev/walk-log/issues/97)
- [PR #54 Consolidate project documentation](https://github.com/xkh-dev/walk-log/pull/54)
- [PR #58 Update repository workflow](https://github.com/xkh-dev/walk-log/pull/58)
- [PR #59 Move prompts to skills](https://github.com/xkh-dev/walk-log/pull/59)
- [PR #71 Add goal-based issue format](https://github.com/xkh-dev/walk-log/pull/71)
- [PR #73 Change start-task to a handover](https://github.com/xkh-dev/walk-log/pull/73)
- [PR #74 Fix the start-task docs link](https://github.com/xkh-dev/walk-log/pull/74)
- [PR #88 Draft reusable Step summaries](https://github.com/xkh-dev/walk-log/pull/88)
- ADRs: The workflow epic did not introduce a new architecture decision record. [ADR: Organize source folders by code responsibility](../decisions/005-folders-by-code-responsibility.md) records the source layout that the workflow applies.
