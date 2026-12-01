# Step 1: Wireframes

**Dates:** 19.08.2026–01.09.2026

## Goal

Define what Walk, Log is and how it should feel, then get a working React project running so building can start.

Outcome: a clear set of product values, wireframes for every main screen, a list of Stats ideas based on what a walk actually records, and a Vite + React app running locally.

## Done

### For walkers

Nothing shipped yet. The wireframes designed these flows:

- **Log a walk:** answer four optional questions (where, when, how long, who) by tapping pills and a duration stepper.
- **Walk home:** a weekly quote, the latest walk, totals, and a short summary of your usual walk.
- **Stats:** calm patterns instead of scores: time of day, type of place, and friendly totals.
- **Edit and delete:** the same form pre-filled, with a confirmation before a walk is deleted forever.

### Design and research

- Set the product values: walks are contemplative, so there are no streaks, gamification, or guilt, and the journal is private by default.
- Designed Stats ideas that fit those values and only use data the form collects:
  - friendly distance totals ("~38 km"), estimated from duration
  - a time-of-day color palette (morning, noon, evening, night)
  - an environmental landscape word column based on place types
  - a one-sentence "postcard" portrait of your walking
  - "your natural walk": your most common place, time, and company
- Shared the roadmap and wireframes and gathered feedback.
- Collected the Stats ideas and the reasoning and data behind each in an HTML keepsake page.

### Behind the scenes

#### Code and data

- Created the app with Vite and React and chose a linter.
- Replaced the starter page with "Walk, Log!", the first edit to the code.
- Learned how the dev server works: `npm run dev`, localhost, and live reload.

#### Tooling and workflow

- Chose free tools: VS Code, GitHub, and Copilot.
- Installed git through the Xcode command-line tools.
- Learned basic terminal and Bash commands as part of the project.

## Decisions

- Every field in the Log form is optional; the app never forces an answer.
- Estimate distance from duration at an average walking speed of about 4.5 km/h, instead of tracking location.
- Make privacy the default.
- Use JavaScript rather than TypeScript.
- Keep the repository public and use only free tools.

## Not done

- No screens were built yet; the wireframes moved into Step 2 as the build plan.

## Retro

### Worked

- Taking small steps with the "why" explained built real understanding of the code, not just copying.
- Questioning suggestions and making deliberate product choices kept the app true to its values.
- Basing every Stats idea on data the form collects kept the MVP realistic.

### Didn't work

- Setup took longer than expected: git wasn't installed at first, and losing the terminal interrupted the work.

### Change next step

- Build the Log form first, since every other screen depends on saved walks.
- Write down project context (brief, roadmap, design system) so new chats and Copilot don't need it re-explained.
- Commit small, working changes often.

## Related

- [Step summary template](template.md)
- [Documentation index](../README.md)