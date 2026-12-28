# AO clickthrough - standing QA harness

A Playwright walk through the One web build (development-communities flags)
against the **Dev** runtime, `authority-one-agent-runtime-dev`. It signs in as
the devtest account, leaves `ao-dev-test-2` if it is a member, joins it again
through the app's join screen, and clicks through the community home, agent card, agent grant,
Members tab and composer, checking every screen as it goes.

The target is `ao-dev-test-2` because the dev community key was rotated on
29 Dec 2026, so the old `ao-dev-test` community can no longer be read.

```bash
pnpm e2e:clickthrough
```

On this PC pnpm is not on PATH; `node e2e/clickthrough/run.js` is the same
command.

## Wiring rule - every app fix task

**Any app fix task runs `pnpm e2e:clickthrough` before it goes to review**, and
its report attaches:

- the artifacts folder path, `e2e/clickthrough/artifacts/<runId>/`, and
- the contents of `e2e/clickthrough/artifacts/<runId>/REPORT.md`.

A run that SKIPPED (no devtest credential) is reported as skipped, never as
passed. The same rule is in `docs/REVIEW-CHECKLIST.md`.

## Dev only

`run.js` refuses to start (exit 2, before any network call, before a browser
or the web server is launched) unless:

- the base URL (`CLICKTHROUGH_BASE_URL`, default `http://localhost:19006`) is
  a loopback host - the local web build made with the development-communities
  flags, and
- the runtime (`EXPO_PUBLIC_AGENT_RUNTIME_URL`, default from the
  `development-communities` profile in `eas.json`) is
  `https://authority-one-agent-runtime-dev.e-479.workers.dev`.

The Playwright web server runs `expo start --web` with the
`development-communities` profile env from `eas.json`. It is **never
reused**: if something is already on the port, Playwright fails the run; free
the port first. (`CLICKTHROUGH_NO_SERVER=1` skips starting one, for a server
you started yourself; the two checks below still apply.)

The environment check above says nothing about the bundle actually served, so
the flow also checks the browser side:

- **Runtime guard** (`lib/runtimeGuard.js`): a `context.route()` on every
  browser context aborts any request (and closes any WebSocket) to an
  agent-runtime host that is not `https://authority-one-agent-runtime-dev...`
  before it leaves the machine. The step that made it fails with
  `BLOCKED request: non-Dev agent-runtime request to ...` and the flow stops.
  Service workers are blocked, since their requests would skip the route.
  The route matches hosts with `agent-runtime` in the name, so it would not
  catch a runtime on a custom domain; the preflight is what covers a build
  pointed anywhere other than Dev.
- **`page.request` bypasses the route.** Playwright's `APIRequestContext`
  does not go through `context.route()`. Any harness call made with it (today
  only the leave step's `POST .../leave`) must go through
  `runtimeGuard.guardedPost()`, which refuses a non-Dev runtime URL before
  sending and records it, so the step fails with `BLOCKED api request: ...`.
- **Preflight** (step 00): reads the bundle the base URL serves and refuses to
  sign in unless the exact Dev runtime URL (`https://` plus the Dev host, not
  followed by more host characters) is baked into it. A bare mention of the
  host, or a look-alike such as `<dev host>.evil.example`, does not count
  (Expo inlines `EXPO_PUBLIC_AGENT_RUNTIME_URL` at build time; the prod host
  is in every bundle as the fallback, so only the Dev URL's absence is
  decisive).

## Credentials

Elliott creates the devtest account and puts the credential on the PC, in a
fixed per-user file OUTSIDE any repo. The harness looks in this order
(`lib/creds.js`):

1. `DEVTEST_ENV_FILE`, if set - an absolute path, an override for tests and CI
   only. When set, the per-user file is not consulted.
2. The per-user file, `path.join(os.homedir(), '.ao', 'devtest.env')`:
   `%USERPROFILE%\.ao\devtest.env` on Windows, `~/.ao/devtest.env` on POSIX.
3. The process environment (`DEVTEST_HANDLE`, `DEVTEST_APP_PASSWORD`), key by
   key, for anything the file does not set - so the whole credential when the
   file is absent.

The file is plain `KEY=value` lines:

```
DEVTEST_HANDLE=...
DEVTEST_APP_PASSWORD=...
# optional: the admin step (launch) runs only with these
DEVTEST_ADMIN_HANDLE=...
DEVTEST_ADMIN_APP_PASSWORD=...
```

It is parsed in memory, never written, copied or logged. The repo no longer
reads a credential file of its own; the old in-repo `.gitignore` rules stay as
defence in depth.

No credential: the run **skips cleanly** - exit 0, `SKIPPED: no devtest
credential` in the console and in `REPORT.md`, no browser, no network.

The harness never prints, logs or screenshots the values: only "present" or
"absent" is printed, the login fields are masked in screenshots, Playwright
traces and videos are off (they would capture typing), and every artifact
string passes through a redactor that replaces the handles and passwords.

The devtest account needs a **display name**: the raw-handle check fails a
post author shown by handle.

## Steps

| nn | step | passes when |
|---|---|---|
| 00 | preflight | the served bundle carries the Dev runtime host |
| 01 | signin | the login form closes |
| 02 | leave | `SKIPPED` if not a member; else `POST /app/communities/ao-dev-test-2/leave` succeeds and the member badge is gone |
| 03 | join | joined through the app's join screen (`already-member` only with `CLICKTHROUGH_KEEP_MEMBERSHIP=1`) |
| 04 | home | the community switcher is on Home |
| 05 | community-chip | the `ao-dev-test-2` chip opens `/c/ao-dev-test-2` |
| 06 | community-home | header and member badge |
| 07 | agent-card | the agent card is shown |
| 08 | grant-on | the grant switch turns on, the runtime answers `on: true` |
| 09 | grant-off | the switch turns off, the runtime answers `on: false` |
| 10 | members-tab | the Members section is shown |
| 11 | compose | the composer opens and takes text |
| 12 | post | the runtime accepts `POST /app/communities/ao-dev-test-2/posts` |
| 13 | post-in-feed | the new post is in the community Posts list |
| 14 | door-shapes | at least one timeline and one roster response were seen, all shape-checked |
| 15 | admin-launch | `SKIPPED` without `DEVTEST_ADMIN_*`; else the admin launches the agent (or it already is) |

Leave: so the join flow is exercised on every run, the run leaves first. The
app has no leave UI yet, so this one step calls the door directly
(`POST /app/communities/ao-dev-test-2/leave`) with the Authorization header the
app itself just sent the Dev runtime (held in memory, redacted from every
artifact, never printed). `CLICKTHROUGH_KEEP_MEMBERSHIP=1` skips the leave;
join then reports `already-member` and the join flow is not exercised. The
report's notes say which mode the run used.

Join: the app's own way in is tried first (the Join button on the community
home). While that button still opens the holding sheet (`JoinConsentEntry`),
the harness notes it in the report and joins through the join screen at
`/c/ao-dev-test-2/join` - the real join UI, never an API call.

An action that fails stops the flow (later steps: `not run`). A hard-check
failure fails its step and the flow goes on.

## Hard checks (every step)

- no literal `{` or `}` in visible text (the build 40 placeholder bug);
- no raw handle or DID where a display name is expected: the agent sponsor
  line, post author names, roster names;
- no "isn't available yet" anywhere;
- no red-screen, error boundary or crash text;
- no console errors: any `console.error` or uncaught exception fails the step;
- door shapes: every timeline and roster response from the Dev runtime is
  checked against the shapes inferred from the runtime-generated fixtures,
  `src/lib/communities/__fixtures__/door/door.json` (unknown key, missing
  required key or a type change fails). Regenerate those fixtures with
  `scripts/communities/generateDoorFixtures.mjs` when the door changes.

## Output

`e2e/clickthrough/artifacts/<runId>/` (gitignored):

- `<nn>-<step>.png` - full-page screenshot after each step;
- `summary.json` - step, status, reason, timestamp, screenshot path;
- `REPORT.md` - pass/fail per step, console errors, screenshot list.

## Browser

Bundled Chromium by default (`npx playwright install chromium` once). To use
an installed browser instead: `CLICKTHROUGH_BROWSER_CHANNEL=msedge` (or
`chrome`).

## Tests for the harness

`e2e/clickthrough/__tests__/` (run by jest, so by `pnpm test`):

- `guard.test.js` - the refuse-on-prod guard: a non-Dev base URL or runtime
  exits non-zero, with no fetch/http/https/net call and no child process;
- `creds.test.js` - the per-user path is computed from `os.homedir()` (mocked;
  Windows and POSIX formats asserted, the real file is never read);
  `DEVTEST_ENV_FILE` (a temp file with fake values) is loaded; the process env
  is the fallback when the file is absent; file then env precedence; the
  no-credential path exits 0 with "SKIPPED: no devtest credential", makes no
  network call and starts no browser; no value appears in the output; a bare
  runtime JWT quoted in an error string is redacted, not only the full
  `Bearer <jwt>` header;
- `runtimeGuard.test.js` - the browser-side guard on fake route objects: a
  prod runtime request is aborted and fails the step, a Dev one goes through;
  a `page.request` POST to a non-Dev runtime through `guardedPost` is refused
  before sending and fails the step; the served-bundle preflight refuses a
  prod-only bundle, a bare host mention and look-alike hosts, and passes the
  exact Dev URL;
  the config never reuses a server;
- `checks.test.js` - a literal `{sponsorName}` fails, a raw handle where a
  name is expected fails, a clean fixture passes, and the door shape checks.

`e2e/clickthrough/guard-fixture/` (`pnpm e2e:clickthrough:guard`, needs a
browser, default `msedge`; not in `pnpm test`): the same guard in a real
browser against a local fixture server standing in for a reused server. A
server whose bundle calls the prod runtime: preflight refuses, the request
fails with `ERR_BLOCKED_BY_CLIENT`, the step fails. A Dev-build server:
preflight passes, the request is allowed (fulfilled locally), the step passes.
A `page.request` POST to the prod runtime through `guardedPost`: nothing is
sent, the step fails. No request leaves the machine.

## Files

- `run.js` - entry: guard, credentials, Playwright
- `playwright.config.ts`, `clickthrough.pw.ts` - the flow
- `guard-fixture/` - the runtime guard's browser tests
- `lib/guard.js`, `lib/runtimeGuard.js`, `lib/creds.js`, `lib/checks.js`, `lib/report.js`
- `MAC-IOS-VARIANT.md` - the pre-TestFlight iOS simulator version (Mac lane)
