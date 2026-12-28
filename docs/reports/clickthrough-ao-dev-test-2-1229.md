# Click-through on ao-dev-test-2 - 29 Dec 2026 (task 0b6db08a, rc_eaff62f505a743b0)

Branch `test/clickthrough-ao-dev-test-2-1229`, based on
`origin/communities/integration` (1cc4c02e1).

## Result: SKIPPED - no devtest credential

The run was **skipped, not passed**. The PC has no devtest credential where
the harness reads it (`DEVTEST_ENV_FILE`, the per-user `~/.ao/devtest.env`, or
`DEVTEST_HANDLE` / `DEVTEST_APP_PASSWORD` in the environment), so the harness
exited 0 before opening a browser or making any network call. None of the
required steps (03 join, 05/06 community chip + home, 10 members, 12 post,
13 post-in-feed) ran, and the member list ("my communities") was not
exercised. Nothing was posted to any community.

To unblock: put the devtest credential in `%USERPROFILE%\.ao\devtest.env`
(see `e2e/clickthrough/README.md`, "Credentials") and re-run
`node e2e/clickthrough/run.js`.

## What changed

- `e2e/clickthrough/clickthrough.pw.ts`: `COMMUNITY_ID = 'ao-dev-test-2'`;
  the three report strings that hard-coded `ao-dev-test` (leave-then-join
  note, leave reason, join holding-sheet note) now use the constant. Every
  step (leave, join, chip `communityChip-<id>`, `/c/<id>`, posts, agent
  grant) already used `COMMUNITY_ID`.
- `e2e/clickthrough/README.md`, `e2e/clickthrough/MAC-IOS-VARIANT.md`: the id
  is `ao-dev-test-2` (`one://c/ao-dev-test-2`,
  `communityChip-ao-dev-test-2`), plus one line on why (dev community key
  rotated 29 Dec, the old community can't be read).
- Not changed: `e2e/clickthrough/guard-fixture/guard.pw.ts:178` (PROD-URL
  guard string) and `e2e/clickthrough/__tests__/checks.test.js` (unit-test
  URLs for the door-route parser, not a dev target).

## Run

Command: `node e2e/clickthrough/run.js` (Dev runtime, full leave/join mode,
`CLICKTHROUGH_KEEP_MEMBERSHIP` not set).

Console:

```
[clickthrough] run 2026-12-28T23-04-20-421Z
[clickthrough] base http://localhost:19006, runtime https://authority-one-agent-runtime-dev.e-479.workers.dev
[clickthrough] devtest credential: absent; admin: absent
[clickthrough] SKIPPED: no devtest credential
[clickthrough] report: e2e\clickthrough\artifacts\2026-12-28T23-04-20-421Z\REPORT.md
```

Artifacts path (gitignored, on the PC):
`e2e/clickthrough/artifacts/2026-12-28T23-04-20-421Z/`

### REPORT.md (full contents)

```markdown
# Clickthrough report - 2026-12-28T23-04-20-421Z

**Result:** SKIPPED: no devtest credential

- No DEVTEST_HANDLE / DEVTEST_APP_PASSWORD in the DEVTEST_ENV_FILE file, the per-user ~/.ao/devtest.env file or the process environment.
- Nothing was opened and no network call was made.

## Steps

No steps ran.

## Console errors

None.

## Screenshots

None.
```

## Setup note

`pnpm` is not on PATH here, and `npx pnpm` inside the repo fails the
`devEngines` check (node v24.14.0 vs `^24.15.0`). Dependencies were installed
with `npx pnpm@11.5.2 --dir <worktree> install --frozen-lockfile` run from
outside the repo, as in the earlier clickthrough reports.
