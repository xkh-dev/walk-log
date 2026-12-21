# Logging walks

## Brief

This brief was written after the epic, from the Step summaries.

### Situation

Step 1 established that every walk field is optional and that walking more should never become a score. The web prototype needed to turn those values into a working journal: people could save walks, return to them, edit or delete them, and see calm patterns without requiring an account.

### Task

Build the first complete walk logging flow in the browser. It needed to cover the Log sheet, saved walk data, the main screens, Stats, All Walks, and CSV import and export. The work also needed stable IDs, local calendar days, UTC save times, and documented data rules that could support a later database.

## Review

### Action

The prototype opened Log as a bottom sheet for creating and editing walks. It added place and companion suggestions, durations, place types, and a calendar that linked saved walks to local dates. The app saved walks in browser storage and moved the data access behind a shared storage module.

Stats showed friendly totals and simple place and time-of-day patterns. CSV import and export backed up walks and restored them safely, with stable IDs preventing duplicate imports. Step 2 also set up the initial design tokens and shared option data.

### Result

The first web prototype could log, revisit, edit, delete, import, and export walks. It used local browser storage and documented the planned Supabase schema. The data model kept stable walk IDs, local `date` values, UTC `createdAt` values, and a separate `schemaVersion`.

The prototype also established reusable UI and data patterns that later work could extend. It set Supabase and optional email sign-in as the next major direction.

### What changed from the brief

The finished app kept the core logging flow and added more detail than the first wireframes: recent places and companions, place-derived place types, consistent durations, the All Walks calendar, and spreadsheet-safe CSV handling. The backend was deferred to the sign-in epic rather than added to the prototype.

### What I learned

Stable IDs and a separate storage boundary made later sync safer. Local calendar days and UTC timestamps preserve different kinds of time correctly, and a calm journal can use real patterns without turning walking into a competition.

## Related

- [Step 1 summary](../steps/01-wireframes.md)
- [Step 2 summary](../steps/02-web-prototype.md)
- [Data model](../data-model.md)
- [Issue #4 Move between screens](https://github.com/xkh-dev/walk-log/issues/4)
- [Issue #5 Save walks in this browser](https://github.com/xkh-dev/walk-log/issues/5)
- [Issue #9 Build the Log sheet](https://github.com/xkh-dev/walk-log/issues/9)
- [Issue #15 Import and export walks](https://github.com/xkh-dev/walk-log/issues/15)
- [Issue #16 Browse walks by date](https://github.com/xkh-dev/walk-log/issues/16)
- [Issue #18 Fill in walk details](https://github.com/xkh-dev/walk-log/issues/18)
- [Issue #20 Build the prototype design system](https://github.com/xkh-dev/walk-log/issues/20)
- Pull requests: Step 2 was recorded as direct implementation work, and no pull requests are named in the Step 2 summary.
- ADRs: None. Step 2 established implementation choices, including local storage and stable IDs, before the later sign-in decisions were recorded.
