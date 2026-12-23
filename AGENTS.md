# Agent instructions

Canonical for this repository. Follow the latest explicit owner instruction; read only task-relevant docs/code.

## Execution
- Check branch, git status, and target files first; preserve unrelated work.
- Make the smallest reversible change. No broad rewrites, speculative features, unrelated cleanup, or duplicate tooling.
- Conserve tokens/tool calls: narrow searches and reads; no whole-repo tours, repeated searches, subagents, web research, dependency installs, or broad suites unless required.
- Test changed behavior first. Never claim a check that did not run.
- Public repo: use a branch and PR; never push directly to the default branch. No force-push/history rewrite.
- No merge, release, signing, or publication without explicit owner authorization.
- Never print/commit secrets, signing keys, personal identity/location/contact data, or client data. Use synthetic fixtures.
- Preserve user data. Failed imports/writes/migrations must leave recoverable state; never silently discard data.
- Report exact commit/branch, commands/results, skipped checks, blockers, and artifact status.

## App invariants
- Timetable is offline/local-first: no network, location, calendar, contacts, or cloud backup. Do not add permissions/network behavior without explicit owner approval.
- Client identifiers are aliases. Location is a user-entered label; never resolve, geocode, or transmit it.
- Scheduling/money logic in core/ stays pure, deterministic, and unit-testable; inject time rather than reading the clock inside core.
- Earned (COMPLETED) and projected (INQUIRY/CONFIRMED) amounts remain separate.
- Room migrations are append-only against app/schemas/; schema changes require a migration and test. Validate backups/imports before replacing live data.
- Keep reusable backup, app-lock, and database-encryption packages independent of Timetable types.
- Never publish debug builds as operational releases. Update CHANGELOG.md for user-visible changes and increment versionCode for phone-bound builds.
- Keep booking drafts until saved or explicitly discarded. Never silently drop typed input.

## Validation
- Primary verification: scripts/verify.sh; use --handoff for handoffs.
- Release path: scripts/release.sh; an unsigned artifact is not a release.
- Screenshot recording is CI-only and requires the documented [record-screenshots] marker; do not record locally.
- A build is not device acceptance. Report device/instrumented tests as NOT_RUN until performed.
- Read SECURITY.md before security-sensitive work; read execution/license protocols only when relevant.
