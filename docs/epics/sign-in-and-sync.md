# Sign-in and sync

## Brief

This brief was written after the epic, from the Step summaries.

### Situation

The web prototype kept walks in browser storage. People needed an optional way to keep walks when changing devices without making an account necessary for logging.

### Task

Add optional Supabase accounts and signed-in walk storage behind the finished browser journal. Signing out had to keep browser storage usable, signing in had to move local walks into the account, and failed transfers had to remain retryable. Signed-in users also needed to read and write only their own walks.

## Review

### Action

Supabase provides authentication and Postgres storage for signed-in walks. The app kept email magic links and added passkeys as an optional sign-in method. A shared provider and session-aware storage adapter now separate signed-out and signed-in behavior.

When someone signs in, local walks are upserted into the account with their existing IDs. The app removes only walks confirmed by the account and keeps unconfirmed local walks for a later retry.

Signed-in walks have a per-user display cache that loads known data while Supabase refreshes. The cache is not a storage source and is not uploaded. Row-level security restricts database access to the authenticated owner.

### Result

The app now supports email-link and passkey sign-in, signed-in walk storage across devices, safe local-to-account transfer, and a display-only cache that keeps screens stable. Formula-like CSV text is protected during export and restored during import.

The project also moved from direct work on main to branches, pull requests, protected main, CI checks, and recorded repository instructions.

### What changed from the brief

The epic started with magic-link sign-in and later added passkeys. It also kept the cache, loading behavior, CSV safety, source-folder organization, and pull-request workflow inside Step 3 when each became necessary to ship the account flow reliably.

### What I learned

Optional sign-in changes storage and loading behavior across the whole app. Keeping the signed-in cache separate, confirming account writes before removing local walks, and making the provider responsible for data access are clearer boundaries than adding sync logic to individual screens.

## Related

- [Step 3 summary](../steps/03-sign-in-and-sync.md)
- [Architecture and data flow](../architecture.md)
- [Issue #26 Sign-in and sync](https://github.com/xkh-dev/walk-log/issues/26)
- [Issue #25 Supabase auth and storage choice](https://github.com/xkh-dev/walk-log/issues/25)
- [Issue #27 Supabase setup](https://github.com/xkh-dev/walk-log/issues/27)
- [Issue #42 Magic-link sign-in](https://github.com/xkh-dev/walk-log/issues/42)
- [Issue #43 Move local walks to Supabase](https://github.com/xkh-dev/walk-log/issues/43)
- [Issue #46 Passkeys](https://github.com/xkh-dev/walk-log/issues/46)
- [Issue #50 Shared walk state and display cache](https://github.com/xkh-dev/walk-log/issues/50)
- [Issue #56 Spreadsheet-safe CSV text](https://github.com/xkh-dev/walk-log/issues/56)
- [PR #51 Signed-in walk transfer](https://github.com/xkh-dev/walk-log/pull/51)
- [PR #52 Supabase schema and remote storage](https://github.com/xkh-dev/walk-log/pull/52)
- [PR #55 Pull request checks and display-only cache](https://github.com/xkh-dev/walk-log/pull/55)
- [PR #57 Spreadsheet-safe CSV round trips](https://github.com/xkh-dev/walk-log/pull/57)
- [ADR: Supabase for authentication and walk storage](../decisions/001-supabase-for-auth-and-storage.md)
- [ADR: Optional sign-in and storage by session](../decisions/002-optional-sign-in-and-storage.md)
- [ADR: Email links and passkeys](../decisions/003-magic-link-and-passkeys.md)
- [ADR: A display-only cache for signed-in walks](../decisions/004-display-only-cache.md)
- [ADR: Organize source folders by code responsibility](../decisions/005-folders-by-code-responsibility.md)
