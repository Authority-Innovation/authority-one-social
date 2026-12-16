# Fixes: authority-one-social @ 571924785 -> coord/fix-high-25-26-authority-one-soc-587f7e8c @ 09fe17522

(Pushed on the loop-assigned branch per orchestrator answer qid 088e128b; `fix/high-soc-2026-11-22` exists locally at the same commit but was not pushed - the allowlist only permits the loop branch.)

| ID | Status | Commits | Test | Risk if deployed | Notes |
|----|--------|---------|------|------------------|-------|
| SOC-01 | fixed | 4f097edad (test), e4fb746a9 (fix) | `src/state/contextEngine/__tests__/SOC-01.accountScope.test.ts`, `SOC-01.accountSwitch.test.tsx`, `SOC-01.providerPlacement.test.ts`, `src/state/photoContext/__tests__/SOC-01.accountScope.test.ts` (13 tests; all failed on base, pass now) | low - single-account users keep their settings (legacy data is adopted by the first account that loads). A multi-account user whose second account loads first after upgrade gets the legacy data on that account, one time only. | AsyncStorage keys are now `<old key>:<did>`. With no account, nothing is read or written. `ContextEngineProvider` moved from `src/state/shell/index.tsx` into the subtree keyed by `currentAccount?.did` in `src/App.native.tsx` / `src/App.web.tsx`, so a switch or sign-out unmounts it and drops events, the capture loop and any open dwell (the dwell is dropped, not closed and uploaded under the next account). The background task (not shipped) reads the DID from the persisted session. Existing `store.test.ts` / `openDwell.test.ts` were updated for the new `did` argument only. Left open: per-account data stays on the device after sign-out (partitioned, not wiped), see decision below. |
| SOC-02 | needs-decision (and needs-coordination with the agent-runtime Worker repo) | 09fe17522 (skipped target-state tests) | `src/lib/agent-runtime/__tests__/SOC-02.publicBearer.test.ts` (2 skipped, 1 todo) | n/a - no behaviour change made | Confirmed real: `src/lib/agent-runtime/authToken.ts:24-31` returns `session.currentAccount.accessJwt`, which 61 non-test call sites use as a bearer. `publicChatClient.ts:82-88` attaches it to `/public/chat` and `/public/tts`. `src/components/dialogs/ServerInput.tsx:21` still allows a custom PDS. The existing `publicChatClient.test.ts:88` asserts the per-DID bearer as intended behaviour. |

## Suite counts

Command (pnpm is not on PATH on this machine, and cmd cannot run the script's `NODE_ENV=test` prefix):
`corepack pnpm --config.verify-deps-before-run=false "--config.script-shell=C:/Program Files/Git/bin/bash.exe" test --bail=0 --silent`

- **Baseline** (origin/main, new tests excluded): 122 suites, 121 passed, 1 failed. Tests: 1346 passed, 28 todo.
  - Pre-existing failure: `__tests__/lib/string.test.ts` cannot find `src/locale/locales/en/messages` because the compiled locales are missing. They come from `pnpm intl:compile`, which CLAUDE.md says not to run. The install's postinstall step (`pnpm intl:compile-if-needed`) also failed because `pnpm` is not on PATH.
- **Final**: 127 suites, 126 passed, 1 failed (the same `string.test.ts`). Tests: 1359 passed (1346 + 13 new SOC-01 tests), 2 skipped (SOC-02), 29 todo (28 + 1 SOC-02).
  - In the first full run, `socialAutonomyClient.test.ts` and `threadsClient.test.ts` failed with a Windows jest transform-cache `EPERM` rename/open race in `%TEMP%\jest`. No test logic failed. Re-run alone, both pass (61/61). The final count above includes that re-run.
- `pnpm typecheck`: the only errors are 82 pre-existing TS2307 "cannot find module locales/*/messages" (same missing compiled locales). Nothing from the changed files.
- `pnpm lint`: no errors in any changed or new file. Pre-existing errors remain in files I did not touch (supabase, AgentChat, i18n.web, shell/color-mode).

## needs-decision

### SOC-02: the PDS access JWT is the bearer for every runtime call, including the public visitor endpoints

**Question:** How should the app authenticate to the agent runtime so that a leaked or logged bearer cannot write to the user's atproto repo? And should signed-in visitors on `/public/*` stop sending any bearer, even though the per-DID visitor budget then has to be keyed some other way?

**Options:**
1. **atproto service-auth (recommended):** for each runtime call (or cached until shortly before `exp`), call `com.atproto.server.getServiceAuth({aud: <runtime service DID>, lxm: <method>, exp: short})` and send that JWT instead of `accessJwt`. The runtime Worker verifies it against the user's DID-doc signing key instead of calling `getSession`. The app already does this for video upload (`src/lib/media/video/upload.shared.ts:25`) and age assurance. This needs a runtime Worker change (another repo) and a runtime service DID, so it needs coordination. For `/public/*`, send no bearer and key the budget on a runtime-signed visitor id, or on a service-auth JWT with an `lxm` scoped to the public chat method.
2. **Runtime-issued session token:** exchange the PDS session once at `/app/session` for a short-lived, audience-bound runtime token, and use that everywhere. This needs a new runtime endpoint and token-signing secret rollout.
3. **Interim client-only step:** stop attaching the bearer to `/public/chat` and `/public/tts` now (the skipped tests in `SOC-02.publicBearer.test.ts` become active). Signed-in non-owners then fall back to the per-session visitor budget, which a visitor can reset by starting a new session. This weakens abuse control until option 1 or 2 lands. It also optionally refuses agent features for sessions whose PDS is not the Authority PDS.

**Recommendation:** Option 1, done together with the runtime repo. Its first step is to confirm the runtime never logs the `Authorization` header. If the public-endpoint exposure must close before that, apply option 3 for `/public/*` only and accept the weaker visitor budget for the interim.

### SOC-01 residual: wipe on sign-out or account removal?

Data is now partitioned per DID, which closes the cross-account leak. A signed-out or removed account's location-derived data still stays in AsyncStorage on the device.

**Question:** Should signing out or removing an account delete that account's Context Engine and Photo Context data?

**Options:**
1. Keep it partitioned (current state). Signing back in restores the settings.
2. Wipe on "remove account" only.
3. Wipe on every sign-out.

**Recommendation:** Option 2. Removing an account signals the user is done with it on this device, and plain sign-out keeps the convenience.

## false-positive

None.
