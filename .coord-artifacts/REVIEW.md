# Review: authority-one-social (whole repo) @ 571924785 - 2026-11-21

Scope covered: secret scan of the working tree and all-branch history; the Authority One code added since 2026-06-21 (about 167 commits): agent-runtime clients (auth token, approvals, post-as-agent, public chat, billing, social autonomy, POI, photo context), the Context Engine including the only in-window change (the 2026-10-22 background-location removal), the composer post-as-agent path, owner-to-agent auto-follow, game rooms (guest links, WS join), the Cloudflare Pages function and headers, and the CI workflows.

Not covered: the agent runtime / AppView / PDS server code. Those live in other repos, and several findings below depend on how they behave. I did not review upstream Bluesky code beyond the places the fork changed it. Unmerged branches (agent-live, communities) were only secret-scanned, not reviewed.

Counts: critical 0, high 2, medium 3, low 6

## Findings

### [HIGH] SOC-01: Context Engine location data is per-device, not per-account, and outlives account switch and sign-out
- Where: src/state/contextEngine/store.ts:18-22, src/state/photoContext/store.ts:15-16, src/state/shell/index.tsx:31, src/App.native.tsx:247 (vs the per-DID key at :156)
- What's wrong: prefs (enabled flag, home/work anchors, labeled places), the derived event log and the open dwell are stored under fixed AsyncStorage keys with no DID in them. ContextEngineProvider is mounted inside ShellStateProvider, which sits OUTSIDE the `key={currentAccount?.did}` subtree, so it does not remount on account switch. Nothing clears these keys on sign-out (no removeItem on any logout path).
- Why it matters: on a shared device, or for a user with two accounts, account B (1) sees account A's place history in Settings > Context Engine > Context Log, (2) inherits A's opt-in, so capture keeps running for B even though B never consented, and (3) gets new events uploaded to B's agent through `postContextEvents` with B's bearer. A dwell that opened under A closes and uploads under B. That is a cross-account leak of location-derived personal data into another tenant's agent memory.
- Suggested fix: namespace every Context/Photo Context key by DID (as `agent-config.ts` already does). Remount or reset the provider on DID change (move it under the keyed subtree, or key it by DID). Wipe or partition the data on sign-out and account removal. Add a test that switches accounts and asserts B sees an empty log and capture is off.

### [HIGH] SOC-02: The user's full-scope atproto access JWT is the bearer for every agent-runtime call, including the public visitor-chat endpoints
- Where: src/lib/agent-runtime/authToken.ts:24-31 (used by every client in src/lib/agent-runtime/*), publicChatClient.ts:82-112 and :169-180, GameRoom/createMatch.ts:44
- What's wrong: `getAgentRuntimeAccessToken` returns `session.currentAccount.accessJwt`, the user's PDS session access token, which is not scoped down. It goes to the runtime Worker on every /app/* call. It is ALSO attached "best-effort" to the unauthenticated `/public/chat` and `/public/tts` calls, only so a budget can be keyed per DID. The login dialog still allows custom hosting providers (ServerInput.tsx), so a user signed in via bsky.social or any other PDS hands that PDS's access token to the Authority Worker.
- Why it matters: the Worker (and anything that logs request headers, a compromised dependency, or a mis-scoped log line in the runtime) holds a token that can write to the user's repo: post, follow, delete, edit profile, until it expires. One leak or log line turns into account takeover for the token's lifetime. The public endpoints widen this to visitors who are not even owners.
- Suggested fix: exchange the PDS session once for a runtime-issued, audience-bound, short-lived token (or use an atproto service-auth JWT via com.atproto.server.getServiceAuth with aud set to the runtime DID and a method or lexicon scope). Never send a bearer to /public/*; key the budget with a separate signed visitor id. Confirm the runtime never logs the Authorization header. Consider refusing agent features for non-Authority PDS sessions until that is done.

### [MEDIUM] SOC-03: Full-precision GPS coordinates go to the runtime in a GET query string
- Where: src/lib/agent-runtime/poiClient.ts:68-78, config.ts:362-365, called from ContextEngineProvider.tsx:247-252
- What's wrong: on most stationary samples (whenever the geocoder gives no venue name and no anchor or labeled place matches) the app sends raw `lat`/`lon` as query parameters to /app/poi/nearby. This contradicts the contract in config.ts:348 ("uploads only DERIVED conclusions (never raw coordinates)") and the consent copy ("never a continuous location trail").
- Why it matters: query strings land in Cloudflare and Worker request logs and any analytics on the runtime, and the runtime forwards them to Overpass/OSM. Over a day that is a coordinate trail tied to the owner's DID.
- Suggested fix: round to around 3 decimals (or a geohash cell) before sending, move it to a POST body, cache results per cell on the device, and make sure the runtime does not log the query. Update the consent copy if any coordinates still leave the device.

### [MEDIUM] SOC-04: Non-idempotent retries on chat turns and post-as-agent
- Where: src/screens/AgentChat/useAgentChat.ts:383-399 (retry), chatClient.ts:232-241 (mid-stream throw is classed as 'transport'), agentPostsClient.ts:201-251, Composer.tsx post-as path
- What's wrong: a stream that drops after the runtime accepted the turn is reported as a transport error, and Retry replays the same text and history with no client message id. `postAsAgent` likewise sends no idempotency key, so a timeout after the server wrote the record shows an error and invites a re-post.
- Why it matters: duplicate turns double the metered token spend against the plan allowance, and can produce duplicate drafts or approval cards. A user re-tapping Post after a lost response publishes the same post twice on the agent's identity. Outbound actions still need approval, so this is not a send-without-YES.
- Suggested fix: generate a client turn/post id once per user action, send it (header or body), and have the runtime dedupe on it. On retry, reuse the same id.

### [MEDIUM] SOC-05: Owner-to-agent auto-follow re-creates follows the user removed, on every launch
- Where: src/features/ownerAgentAutoFollow.ts:76-103, :109-125
- What's wrong: each app session it lists the owner's follow records and follows every agent DID the runtime returns that is not already followed. There is no memory of a deliberate unfollow and no opt-out.
- Why it matters: it is a public write to the user's repo that the user did not ask for, and it overrides their choice every launch. It also trusts whatever DID list `/app/agents` returns.
- Suggested fix: run once per agent (record "auto-followed" per DID per account), respect later unfollows, and gate it behind a setting.

### [LOW] SOC-06: Approval and other runtime calls have no timeout, and a 2xx without a body status is reported as "executed"
- Where: src/lib/agent-runtime/approvals.ts:55-98; same pattern across src/lib/agent-runtime/* (only chatClient/threadsClient use AbortController, and only for user cancel)
- What's wrong: `decide` removes the card optimistically, then awaits a fetch with no timeout. A hung request leaves the card gone and nothing reported until reload. When the body has no `status` but HTTP is 2xx (for example an unparsable body from a proxy), the outcome is mapped to 'executed'.
- Suggested fix: add AbortSignal.timeout to runtime fetches; treat 2xx-without-status as 'unknown' and keep or restore the card until confirmed.

### [LOW] SOC-07: No security headers on the Cloudflare Pages site
- Where: cloudflare/_headers:1-11, functions/[[path]].js:27-42
- What's wrong: only Cache-Control is set. There is no Content-Security-Policy, no frame-ancestors or X-Frame-Options, and no HSTS, nosniff or Referrer-Policy. The web app keeps PDS session tokens in localStorage and renders one-tap Approve buttons.
- Suggested fix: add a CSP (script-src self, connect-src limited to the PDS, AppView and runtime), `frame-ancestors 'none'`, HSTS, nosniff and a strict Referrer-Policy, for both the static rules and the SPA-fallback response.

### [LOW] SOC-08: Supabase project URL and publishable key hard-coded as a fallback; legacy Supabase auth still shipped
- Where: src/lib/supabase/env.ts:11-23 (key first 4 chars `sb_p`, 46 chars, still at HEAD, a real-format live publishable key), SUPABASE-AUTH-INTEGRATION.md:76-77; first committed in 6e9a66796
- What's wrong: a publishable key is meant to be public, so this is not a leaked secret. But the fallback means every build talks to the live project, and the legacy client and provider (src/state/supabase) still ship even though single-login moved the agent channel to atproto.
- Suggested fix: confirm RLS on every table that key can reach. Remove the hard-coded fallback and the dead Supabase auth module if it is no longer used.

### [LOW] SOC-09: Game rooms: signed-in seats carry no credential; guest capability token sits in the URL
- Where: src/screens/GameRoom/liveGameClient.ts:443-455, :59-66; view/shell/createNativeStackNavigatorWithAuth.tsx (guest route)
- What's wrong: signed-in play sends a `join` frame with a client-chosen `playerID` and `name` and no token, so the matchID is the only capability and display names are client-asserted. The guest `?t=` token stays in the address bar and history.
- Suggested fix: authenticate signed-in joins (a short-lived match ticket from createMatch) and have the server bind seat and name to the identity. Strip `t` from the URL after reading it.

### [LOW] SOC-10: Approval cards render for every viewer of a group thread
- Where: src/screens/AgentChat/index.tsx:529-545, MessageBubble.tsx:160-172
- What's wrong: actions on any message render Approve/Reject for whoever is viewing, with no check that the viewer is the agent's owner. Safety relies entirely on the runtime binding /app/approve to the action's owner. `agent` is advisory (approvals.ts:64-68), so I could not verify that from this repo.
- Suggested fix: render approval controls only when the viewer is the owner. Ask the runtime team to confirm /app/approve rejects a non-owner bearer for another owner's action id.

### [LOW] SOC-11: Background-location removal is half done; the follow-up release must not be forgotten
- Where: app.config.js:181 (UIBackgroundModes 'location'), :542-551 (Always string, isIos/isAndroidBackgroundLocationEnabled true)
- What's wrong: the Oct-22 change is correct as step one. BACKGROUND_LOCATION_SHIPPED=false, the task stops itself on any wake, and launch stops it and clears the pref. Tests guard this. But the build still declares iOS background location with an Always usage string, and Android ACCESS_BACKGROUND_LOCATION, which draws store-review scrutiny and over-declares capability.
- Suggested fix: track the step-two removal as a ticket tied to the next build number. The existing noBackgroundLocationShipped test could assert the flags flip once the next release ships.

## Secret scan (summary)
- Tree: no real-format private keys, cloud or API keys, GitHub or Slack tokens, webhook secrets or service-role keys. CI secrets are referenced only through `secrets.*`.
- History (`git log --all -G`): no matches for sk-/sk_live/AKIA/ghp_/github_pat/xox/PRIVATE KEY/whsec/sb_secret.
- JWT-shaped strings in history are test fixtures on unmerged agent-live branches (for example 4af77b71c `__fixtures__/live.json`). The generator says they are signed with the runtime test world's synthetic region secret. They are not live.
- The search for sensitive filenames ever added to history was blocked by the builder deny-list (credential-access rule). I did not work around it. `.gitignore` covers .env, .env.*, google-services.json, *.p8 and *.jks.

## Test health
- Install: `pnpm` is not on PATH on this machine. I used `corepack pnpm install --frozen-lockfile` (pnpm 11.5.2). It took over 30 minutes. All packages linked, then postinstall (`pnpm intl:compile-if-needed`) failed because it calls a bare `pnpm`.
- `pnpm test` cannot run on Windows as written: the script is `NODE_ENV=test jest ...` and cmd.exe rejects it. pnpm 11 also re-runs install before scripts and trips on the same postinstall.
- So I ran the exact command the CI deploy gate uses, with bash setting the env var: `NODE_ENV=test pnpm exec jest --forceExit --testTimeout=20000` (with verify-deps-before-run=false). I ran it twice.
- Run 1 and run 2 are identical: 122 suites, 121 passed, 1 failed; 1346 tests passed, 28 todo, 0 failed; 23/23 snapshots.
- Failing suite: `__tests__/lib/string.test.ts` (both jest projects). It cannot find `src/locale/locales/en/messages`, the compiled catalog. That catalog is gitignored and CI builds it with `intl:compile` before Jest. CLAUDE.md says not to run intl compile, so I didn't. This is environmental, not a code defect, and I expect it to pass in CI.
- Flaky: none seen across 2 runs. The failing suite fails the same way when re-run alone.
- Not run: lint and typecheck (not asked for, and CI gates them); e2e/Maestro (needs devices); anything that deploys.
- Coverage note: no test exercises account switching or sign-out against the Context Engine store (SOC-01) or the auto-follow unfollow path (SOC-05).

## Code-quality hotspots
- `pnpm test` and `postinstall` are not Windows-portable (POSIX env prefix, bare `pnpm`). A cross-env or jest-config `NODE_ENV` would let the PC builder run the suite as written.
- 30+ near-identical fetch wrappers in src/lib/agent-runtime (each with its own bearer, error mapping and no timeout). One shared `runtimeFetch` would fix SOC-02, SOC-04 and SOC-06 in one place.
- Naming debt: `getSupabaseAccessToken` now returns the atproto token, and error copy still says "Supabase verification" (chatClient.ts:108). That misleads whoever debugs auth.
- Committed scratch artifacts: `_harness.mjs` ("scratch file - safe to delete"), `.tsc.log`, `.tsc-check.out`, `src/lib/supabase/__tests__/_debug.ts.bak`.
- Many user-facing strings in the new code are plain literals rather than Lingui (ApprovalCard, PublicAgentChatDialog, Toasts), with a comment explaining it as a catalog-compile workaround.
