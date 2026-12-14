# Rebuild Drop as a native iPhone app on Expo, Vercel and Supabase

> **Status:** In review
> **Tracking issue:** lukelin10/drop-v2#2 · **Created:** 2026-12-12 · **Last amended:** 2026-12-13 (see Amendments)
> **PRD:** [docs/prd/core-product.md](../docs/prd/core-product.md) · version 9ddb261
>
> Markers: `[ ]` idle · `[wip]` in progress · `[x]` done · `[f]` failed/blocked (always with a note)

## Purpose

Drop is a daily journaling app with an AI coach: answer one question a day, talk it through, and get an analysis of patterns after a few entries.
People who want to reflect regularly but face a blank page get one question, a coach that answers back, and a record they can reread.
Drop runs only on Replit and only in a browser, with its limits enforced only on screen.
This plan rebuilds it as an iPhone app on the App Store, backed by a small API on Vercel and Supabase for the database and sign-in, following the approved PRD.
The rules live once, on the server and in shared code, so a later Android app reuses them.

**Implications:** Drop becomes an iPhone app; there is no web version, and the Replit web app stops on the App Store release date.
Sign-in is Sign in with Apple or Google; existing accounts and journal entries are not carried over, the question list is.
New: a one-time agreement to send writing to Anthropic's AI, account deletion in Profile, and a public privacy policy page.
The display name and analysis favorites are removed, and the app gets a new visual design.

## Problem

The product contract is the PRD.
The app as built cannot meet it: it is a browser app tied to Replit, its AI replies depend on a long-lived server, its rules live in the browser, and it has no consent step, account deletion or privacy policy, which the App Store requires.

Verified against the tree on 2026-12-13 (no commit to `server/`, `client/`, `shared/`, `scripts/` or `tests/` since the 2026-12-12 check):

**Web only, no App Store prerequisites**

- The client is a Vite React web app (`client/`, router `wouter` in `package.json`); `package.json` has no React Native or Expo dependency.
- `server/routes.ts` has no account deletion route and no consent step; `client/src` contains no privacy policy.

**Replit lock-in**

- Sign-in is Replit OIDC through Passport with Postgres-backed cookie sessions (`server/replitAuth.ts`); it throws at import without `REPLIT_DOMAINS`.
- Users are keyed by the Replit account id (`users.id` in `shared/schema.ts`, table `sessions_users`).
- The database driver is `@neondatabase/serverless` (`server/db.ts`); the Vite config loads `@replit/*` plugins and a hardcoded `replit.dev` host (`vite.config.ts`).
- The server binds port 5000 and serves the built client itself (`server/index.ts`, `server/vite.ts`).

**Not serverless-safe**

- AI replies are generated in `setTimeout` callbacks after the HTTP response is sent (`POST /api/messages` in `server/routes.ts`; `createDrop` in `server/DatabaseStorage.ts`).
- The client finds the reply by polling every 5 seconds plus a fixed 3 second wait (`client/src/hooks/useMessages.ts`).
- The duplicate-analysis guard and the LLM rate limiter are in-process variables (`ongoingAnalyses` in `server/services/analysisService.ts`; `lastRequestTime` in `server/services/analysisLLM.ts`).

**Rules a second client would have to copy or could bypass**

- The 7-exchange limit is enforced only in the browser and in the prompt (`MESSAGE_LIMIT` in `useMessages.ts`; system prompt in `server/services/anthropic.ts`). The API accepts unlimited messages.
- "Already answered today" is computed in the browser with a fixed UTC-7 offset (`hasAnsweredTodaysQuestion` in `client/src/hooks/useDrops.ts`), while the server picks the question by UTC day (`getDailyQuestion` in `DatabaseStorage.ts`).
- `GET /api/daily-question` writes to the database and only advances on days someone opens the app.
- Clients send `fromUser` in the message body; the API trusts it (`insertMessageSchema`).
- Auth is cookie-only (`credentials: "include"` in `client/src/lib/queryClient.ts`).

**Correctness and safety**

- Only the opening coach call receives the question and drop; later calls send saved messages only (`generateResponse`, `createDrop`).
- A failed coach call saves a stand-in message as the coach (`routes.ts`, `DatabaseStorage.createDrop`).
- Analysis eligibility is "drops created after `lastAnalysisDate`", so a drop written while an analysis is generating is never analyzed (`getUnanalyzedDrops`, `createAnalysis`); there is no cap on drops per analysis.
- `createAnalysis` and `createMessage` do multi-statement writes without a transaction.
- Most storage reads catch errors and return `[]` or `undefined`.
- `SESSION_SECRET` falls back to a hardcoded string (`server/replitAuth.ts`); the request logger prints response bodies (journal text) to logs (`server/index.ts`).
- Both LLM calls pin `claude-3-7-sonnet-20250219`.

**Structure, data and tests**

- The server imports from the client (`getRandomInt` in `DatabaseStorage.ts`, unused); the client imports from root `lib/` and `types/` (`Settings.tsx`).
- `migrations/0000_initial.sql` does not match `shared/schema.ts`; the real schema is applied by `drizzle-kit push`.
- `scripts/reset-questions-simple.js` refers to question ids of 398 and above; the repo holds only lists of 20 (`questionsList`) and 74 (`attached_assets/`), so the live list exists only in the Replit database.
- API tests replace storage, auth and both LLM services with mocks (`tests/setup-server.ts`, `tests/api/*.test.ts`).
- `README.md` holds only a title; `node_modules` is absent, so the existing suite was not run and its pass state is unknown.

## Solution

**The flows, in plain terms**

1. Sign in: a person taps Sign in with Apple or Continue with Google in the iPhone app; the system sheet appears and they return signed in. The same email through either reaches the same account.
2. Agreement: the first time, a screen says their drops and messages go to Anthropic's AI to write replies and analyses. Agree opens Today; decline or leaving signs them out and keeps nothing.
3. Daily drop: the person sees today's question for their local date and writes an answer. One drop per date; a missed day stays missed. Reopening the app, or midnight passing, refreshes Today.
4. Conversation: the coach's opening reply appears as it is written. The person gets 7 messages, each with a reply; the coach warns on the 6th and summarizes on the 7th, then the conversation is closed.
5. A failed reply shows an error and a retry. Nothing fake is saved, and the person cannot send something new until the reply arrives. Closing the app does not stop a reply.
6. Feed: the person rereads past drops and can continue any conversation that has exchanges left.
7. Analysis: with 3 unanalyzed drops the person asks for an analysis of up to the 10 most recent. It finishes even if they close the app, and asking twice gives one.
8. Profile: the person sees their email, opens the privacy policy, signs out, or deletes the account. Deletion erases everything at once, signs out every device, and removes Drop from their Apple ID.
9. Privacy policy: anyone can read it on the web without the app.
10. A later Android app performs the same flows through the same API.

**Shape**

- One repo, pnpm workspaces (Q14): `apps/mobile` (Expo, React Native, TypeScript), `apps/api` (API-only service on Vercel, Q13), `packages/core`, `packages/api-client`.
- The API is the only path to data. It serves `/api/v1` and the static privacy page at `/privacy` from one Vercel project (Q17). There is no web UI.
- Every request carries a Supabase access token as `Authorization: Bearer`, checked by one `requireUser` function (R1).
- Business rules live in `packages/core` (pure TypeScript; no React Native, Expo, Hono or Node APIs): schemas, exchange counting, date and question-of-the-day functions, analysis selection, error codes, stream events.
- `packages/api-client` is a typed client over those schemas that takes a token provider and a `fetch`; the app passes `expo/fetch`, which streams response bodies on iOS.
- Data access is Drizzle against Supabase Postgres, server-only, with every multi-statement write in a transaction. Row Level Security is on for every table with no policies for the public roles.
- Supabase Auth owns identity: Apple and Google through native sign-in and `signInWithIdToken` (R28). An account exists once the person agrees (R20).
- Screens are built new from the design system in `docs/design/` once Luke approves it (Q7).
- Old code is deleted at the end, not kept alongside.

**Alternatives that lost**

- Next.js web app first, native later: the PRD now ships iOS first with no web version (Q8); a web UI would be built and dropped.
- SwiftUI: the Android app would need a second UI codebase and could not import `packages/core`.
- Supabase only, with Edge Functions instead of a Vercel API: the plan's API design, tests and background-completion model already target Vercel functions; moving them buys nothing for the app.
- Clients talk to Supabase directly with RLS policies: rules would move into SQL and each client.
- Browser OAuth for Google (`signInWithOAuth` in an auth session): a browser sheet showing the Supabase host instead of the native Google sheet (Q20).
- An advisory lock as the analysis guard: replaced by a stored generating state, which a second device must be able to read anyway.

**Before**

```mermaid
flowchart TB
  Browser["Browser (Vite React app)"] -->|session cookie| Express["Express server on Replit, port 5000"]
  Express -->|serves static client| Browser
  Express -->|Passport OIDC| ReplitAuth["Replit Auth"]
  Express -->|Neon driver| Neon["Neon Postgres (sessions + data)"]
  Express -->|setTimeout after response| Claude["Anthropic API"]
  Browser -->|polls every 5s| Express
```

**After**

```mermaid
flowchart TB
  App["iPhone app (Expo, apps/mobile)"] -->|native sheet| IdP["Sign in with Apple / Google Sign-In"]
  App -->|signInWithIdToken| SupaAuth["Supabase Auth"]
  App -->|api-client, bearer token, expo/fetch streaming| API["/api/v1 on Vercel (apps/api)"]
  Android["Android app (later)"] -.->|same api-client| API
  Web["Anyone with a browser"] -->|GET /privacy| Static["Static privacy page (same Vercel project)"]
  API -->|requireUser verifies token| SupaAuth
  API -->|Drizzle, transactions| PG["Supabase Postgres (RLS on, no public policies)"]
  API -->|streamed reply, waitUntil| Claude["Anthropic API"]
  API -->|code exchange, revoke| AppleREST["Apple REST API"]
  Cron["Scheduled jobs (Q22)"] -->|sweep, revocation retry| API
  Core["packages/core (schemas + rules)"] --- App
  Core --- API
```

**Sign-in and agreement**

```mermaid
sequenceDiagram
  actor P as Person
  participant App as iPhone app
  participant IdP as Apple or Google sheet
  participant SA as Supabase Auth
  participant API as Drop API
  participant AR as Apple REST API
  P->>App: Tap Sign in with Apple or Google
  App->>IdP: Native sign-in (Apple gets the hashed nonce)
  IdP-->>App: ID token, plus an authorization code for Apple
  App->>SA: signInWithIdToken (raw nonce for Apple)
  SA-->>App: Session (same verified email reaches one user)
  opt Apple
    App->>API: POST /auth/apple with the code
    API->>AR: Exchange the code (client secret signed with the Apple key)
    AR-->>API: Refresh token
    API-->>App: Stored encrypted
  end
  App->>API: GET /me
  API-->>App: agreed false
  App->>P: Agreement step naming Anthropic
  alt Agree
    App->>API: POST /consent
    API-->>App: Account created
    App->>P: Today
  else Decline, or leave the step
    App->>API: POST /consent/decline
    API->>API: Erase path (R29)
    App->>P: Sign-in
  end
```

**Coach reply**

```mermaid
sequenceDiagram
  participant App as iPhone app
  participant API as Drop API
  participant DB as Postgres
  participant M as Anthropic API
  App->>API: POST /drops/:id/messages (bearer, X-Time-Zone)
  API->>DB: Lock drop, check limit and pending, save message, claim reply
  API->>M: Stream request (question, drop, earlier messages)
  loop As text arrives
    M-->>API: Text
    API-->>App: delta event
  end
  Note over App,API: If the app closes, waitUntil keeps reading the model stream
  API->>DB: Save whole reply only if the claim is still its own and under 2 minutes old
  API-->>App: saved event, or error event
```

**Account deletion**

```mermaid
sequenceDiagram
  actor P as Person
  participant App as iPhone app
  participant API as Drop API
  participant DB as Postgres
  participant AR as Apple REST API
  participant O as Other signed-in device
  P->>App: Profile, Delete account, Confirm
  App->>API: DELETE /account
  API->>DB: One transaction: queue Apple tokens, delete the auth user (cascades)
  alt Fails
    DB-->>API: Rolled back, nothing erased
    API-->>App: 5xx deletion_failed
    App->>P: Error and retry, still signed in
  else Succeeds
    API-->>App: 204
    App->>P: Sign-in
    API->>AR: Revoke each queued token
    Note over API,AR: On failure the scheduled job retries until revoked
  end
  O->>API: Next request
  API-->>O: 401
  O->>O: Sign-in
```

**Schema after**

```mermaid
erDiagram
  AUTH_USERS ||--o| ACCOUNTS : "user_id"
  AUTH_USERS ||--o| APPLE_TOKENS : "user_id"
  AUTH_USERS ||--o{ DROPS : "user_id"
  QUESTIONS ||--o{ DROPS : "question_id"
  DROPS ||--o{ MESSAGES : "drop_id"
  AUTH_USERS ||--o{ ANALYSES : "user_id"
  ANALYSES ||--o{ ANALYSIS_DROPS : "analysis_id"
  DROPS ||--o| ANALYSIS_DROPS : "drop_id"
  ACCOUNTS {
    uuid user_id PK
    timestamptz agreed_at
  }
  APPLE_TOKENS {
    uuid user_id PK
    text apple_sub
    bytea refresh_token_enc
    timestamptz updated_at
  }
  APPLE_REVOCATIONS {
    serial id PK
    bytea refresh_token_enc
    int attempts
    timestamptz queued_at
    timestamptz last_attempt_at
  }
  QUESTIONS {
    serial id PK
    int position
    text text
    boolean is_active
  }
  DROPS {
    serial id PK
    uuid user_id FK
    int question_id FK
    text text
    date local_date
    uuid idempotency_key
    uuid reply_claim_token
    timestamptz reply_claimed_at
    boolean reply_failed
    timestamptz created_at
  }
  MESSAGES {
    serial id PK
    int drop_id FK
    text role
    int reply_to FK
    text text
    date local_date
    uuid reply_claim_token
    timestamptz reply_claimed_at
    boolean reply_failed
    timestamptz created_at
  }
  ANALYSES {
    serial id PK
    uuid user_id FK
    text status
    text summary
    text content
    text bullet_points
    date local_date
    timestamptz started_at
    timestamptz saved_at
  }
  ANALYSIS_DROPS {
    int drop_id PK
    int analysis_id FK
  }
  RATE_LIMITS {
    text key PK
    timestamptz window_start PK
    int count
  }
```

`APPLE_REVOCATIONS` has no user key by design: it outlives the erased account until Apple confirms revocation.

**Rules (each stated once; phases point here)**

| # | Rule | PRD |
|---|---|---|
| R1 | Every `/api/v1` route except `GET /health` and the scheduled-job routes requires `Authorization: Bearer` with a Supabase access token, verified with the Supabase Auth server on every request, never by decoding the token locally; otherwise 401. A deleted account's token therefore fails at once. Scheduled-job routes require `Authorization: Bearer <CRON_SECRET>` instead and refuse user tokens. Sign-out revokes the session server-side. | FR-5.a, FR-6.b, FR-6.i, C-6 |
| R2 | A person reads and writes only their own rows; another person's id returns the same 404 as a nonexistent one, before any other check. | C-1 |
| R3 | The routes that derive a date (today, drop create, message create, reply, analysis request) read the device's IANA time zone from an `X-Time-Zone` header and compute the date from the server clock in that zone; a missing or invalid zone is 400. No client-supplied date is read. The app sends the zone from `expo-localization`. | FR-1.b |
| R4 | A drop, a message and an analysis each store the date derived for the request that created them (`local_date`); that stored date is what is shown and measured. | FR-1.b |
| R5 | Question for a date = active questions ordered by `position`, index `(days since RELEASE_DATE) mod n`, counting backwards for earlier dates. Pure function; reading it writes nothing. | FR-1.c |
| R6 | Drop create runs in one transaction holding a per-person advisory transaction lock. It first looks up the required `Idempotency-Key` header value (400 when absent), unique on `(user_id, idempotency_key)`, and returns the existing drop on a hit. It accepts only when the derived date is after the person's latest drop date. Unique index on `(user_id, local_date)`. | FR-1.h, FR-1.i, FR-1.j |
| R7 | Drop create carries the `question_id` the person was shown; if it is not the derived date's question the response is 409 `day_changed` and nothing is saved. | FR-1.k |
| R8 | Message role is set by the server. A coach message stores `reply_to` (the person message it answers; null for the opening reply). Two partial unique indexes: `(reply_to) where reply_to is not null`, and `(drop_id) where role = 'coach' and reply_to is null`. | FR-2.k, FR-2.o |
| R9 | Exchanges used = person messages that have a saved reply. Limit 7; the constant lives in `packages/core`. Message create locks the drop row (`for update`) while it checks the limit and the pending state. | FR-2.e, FR-2.g |
| R10 | A reply attempt claims its target (the person message, or the drop for the opening reply) in one `update ... returning` that sets a fresh `reply_claim_token` and `reply_claimed_at`, only when the target has no saved reply and the claim is empty or older than 2 minutes; otherwise 409 with no model call. The reply is saved only while the token is still the attempt's own and under 2 minutes old. A failed or aborted attempt clears its token and sets `reply_failed`. The pending state a client reads is `none` (reply saved), `not_started`, `in_progress` (live claim) or `failed` (`reply_failed`, or a claim older than 2 minutes). While a target has no saved reply, new messages are refused. | FR-2.k, FR-2.l, FR-2.m |
| R11 | The server streams the reply and keeps reading the model stream to completion if the client disconnects or the app closes, then saves the whole reply. A failed or aborted attempt saves nothing. No database transaction is held across a model call. | FR-2.c, FR-2.l |
| R12 | Every coach request contains the question, the drop and all earlier saved messages. The request for exchange 6 adds the one-message-left instruction; for exchange 7 the close-and-summarize instruction. The old self-tally sentence is removed from the prompt. | FR-2.d, FR-2.h |
| R13 | A drop is unanalyzed when it has no `analysis_drops` row; `drop_id` is that table's primary key, so a drop joins at most one analysis. A request needs 3; it selects the 10 most recent and snapshots their conversations at request start. | FR-4.a to FR-4.c |
| R14 | `analyses.status` is `generating`, `saved` or `failed`. A request, in one transaction, marks the person's generating rows older than 5 minutes as failed, then inserts a generating row; `unique (user_id) where status = 'generating'` refuses a second. Save is one transaction: `update ... where id = ? and status = 'generating'` within 5 minutes, plus the `analysis_drops` rows; zero rows updated means discard. A failure marks the row failed. Only saved rows are listed. `POST /analyses` returns 202 with the generating row at once and generation runs in the background; the status endpoint reports generating, or failed when the latest row is failed or has been generating over 5 minutes. | FR-4.d to FR-4.i |
| R15 | Replies and analyses finish after the client disconnects through `waitUntil` from `@vercel/functions`, with the function maximum duration set in `vercel.json` to the Hobby maximum of 300 s (Q22); an analysis cut off there stays generating and reads as failed at 5 minutes (R14). All background work goes through one `runInBackground` module that wraps `waitUntil` and gives tests a hook to await pending work. The app polls while waiting: the conversation every 2 seconds while `in_progress`, the analysis status every 3 seconds while generating. A conversation screen that finds `not_started` requests the reply itself. | FR-2.b, FR-2.l, FR-4.i |
| R16 | Every time comparison in R3, R10, R14, R18, R20 and R30 uses the application clock, passed into SQL as a bind parameter, never the database's `now()`. | |
| R17 | Caps: drop 5,000 characters, message 2,000; over-cap is 400. | FR-1.e, FR-2.i |
| R18 | Cost limits: per person, 30 coach or analysis attempts per hour, counted in `rate_limits` (key = the person's id) by one upsert before the model call, failed and retried attempts included; beyond is 429. A global daily cap, counted the same way under the key `global` and set by `GLOBAL_DAILY_MODEL_REQUESTS` (default 2,000), returns 503. Each model call sets an output-token limit. A transient model error is retried up to twice, only before any text has been streamed and inside the attempt's time limit. | |
| R19 | Storage errors propagate as 5xx; no read returns an empty result on failure. Logs and error bodies never contain journal, message or analysis text, on success or failure paths. Neither the API nor the app includes an analytics or crash-reporting client. | C-2, C-7 |
| R20 | Agreement gate: an account exists only once the person agrees; `POST /consent` creates the `accounts` row. Every route that reads or writes drops, messages or analyses returns 403 `consent_required` for a signed-in identity with no account. `GET /me` reports `agreed`. Decline (`POST /consent/decline`), leaving the step (the app treats an unagreed session found at launch as declined) and the sweep of identities left unagreed past the Q23 window (run at the R33 triggers) all run the R29 erase path. Decline by an agreed account is 409. The agreement screen names Anthropic. | FR-5.c, FR-5.j, C-4 |
| R21 | Errors are JSON with a `code` from one enum in `packages/core` (`day_changed`, `already_dropped`, `limit_reached`, `reply_pending`, `not_enough_drops`, `analysis_in_progress`, `rate_limited`, `consent_required`, `deletion_failed`, and so on); clients branch on the code, not the status. A stream sends `delta` events, then one `saved` or `error` event. | |
| R22 | Test seams exist only outside production. Server: a model base-URL override and an Apple REST base-URL override pointing at local stubs, and a test clock (injected in-process for integration tests; a settable offset through `POST /api/v1/test/clock` for e2e). All are honored, and the test route registered, only when `NODE_ENV` is not `production` and `VERCEL` is unset. App: the `e2e` EAS build profile sets `EXPO_PUBLIC_E2E=1`, which enables session injection by deep link and points the app at the local API; the production profile leaves it unset and the release bundle contains none of that code. Test sessions come from the local Supabase admin API through a helper under test directories. | |
| R23 | Required environment variables are validated at boot by one schema; a missing one fails loudly. No fallback secrets. Server secrets include the Anthropic key, the Sign in with Apple key, key id, team id and client id (the bundle id), `TOKEN_ENCRYPTION_KEY` and `CRON_SECRET`. The runtime uses the pooled database URL and migrations the direct one. The Supabase service-role key is never in `.env.example` or Vercel. | |
| R24 | Apple and Google are the only sign-ins: the hosted Auth projects have email, phone and anonymous sign-in disabled and email confirmation on, and local `supabase/config.toml` matches. Email confirmation matters because Supabase Auth treats every provider email as verified for linking when confirmation is off ([`linking.go`](https://github.com/supabase/auth/blob/master/internal/models/linking.go)). | FR-5.b, FR-5.g, FR-5.h |
| R25 | Coach and analysis use `claude-sonnet-5-5`, set in one config value. | |
| R26 | Lists are bounded: the feed pages by `local_date` (30 per page; the app loads further pages on scroll) with question text joined in the same query; the analysis list selects date and summary only; the 10 conversations for an analysis load in one query. | FR-3.a, FR-4.j |
| R27 | Schema constraints: `not null` throughout except the columns the rules leave empty; `check` on `role` and `status` values; a person message has no `reply_to`; `unique (position)` on questions; deleting an auth user cascades to their account, Apple token, drops and analyses, and from those to messages and `analysis_drops`. | FR-6.d |
| R28 | Sign-in on iOS: Apple through `expo-apple-authentication` with a fresh random nonce per attempt (its SHA-256 to Apple, the raw value to Supabase, which requires both or neither); Google through the native Google Sign-In library (Q20). Both end in `supabase.auth.signInWithIdToken`. Supabase's automatic linking joins identities with the same verified email; the app and API never create or merge accounts themselves, and all data is keyed by the auth user id. | FR-5.b, FR-5.g, FR-5.h |
| R29 | Erase path: one function erases an identity. In one database transaction it moves the person's Apple refresh token into `apple_revocations` and deletes the `auth.users` row, which cascades to identities, sessions and every row in R27 (Q21). Any failure rolls back everything; `DELETE /account` then answers 5xx `deletion_failed`. A reply or analysis in flight then finds no claim or row and saves nothing. | FR-5.j, FR-6.d, FR-6.h |
| R30 | Apple tokens: after every Apple sign-in the app posts the authorization code to `POST /auth/apple`; the server exchanges it at Apple's token endpoint with a client secret JWT signed by the Sign in with Apple key, checks the returned subject equals the caller's Apple identity, and stores the refresh token encrypted with `TOKEN_ENCRYPTION_KEY`. If this fails, the app signs out and shows the did-not-complete message (Q25). After the erase commits, the deletion request itself, through `waitUntil`, calls Apple's revoke endpoint for each queued token, retrying up to 3 times with backoff inside the function limit, and deletes the row on 200. Rows still queued are retried at every R33 trigger, so revocation completes within 24 hours unless Apple refuses every attempt in that time (Q22). | FR-5.d, FR-6.j |
| R31 | Session on the device: the Supabase session is stored in the iOS Keychain through `expo-secure-store`. A first-launch marker in app storage, which iOS deletes with the app, clears any Keychain session a previous install left behind. At launch, a session reached with Apple checks the Apple credential state and signs out when it is revoked or not found; the revoke listener does the same while the app runs. Any 401 clears the session and shows sign-in. | FR-5.f, FR-5.k, FR-6.i |
| R32 | Day state on the device: Today refetches when the app returns to the foreground and when `seconds_until_next_date` from `GET /today` elapses. Unsent text stays, with the day-changed message, when the new state can write; it is discarded when the new state is done. | FR-1.l |
| R33 | Job triggers on Hobby (Q22): the revocation retry and the unagreed sweep run (1) on two Vercel cron jobs, each daily and 12 hours apart, so with Hobby's ±59 min precision consecutive runs are at most 12 h 59 min apart; and (2) opportunistically: any authenticated request schedules them through `runInBackground` when it wins a 10-minute lease, taken by the R18 `rate_limits` upsert under the key `job:due`, so at most one opportunistic run starts per 10 minutes. Both triggers call the same job functions. | FR-5.j, FR-6.j |

**Read paths and their indexes**

| Query | Index |
|---|---|
| Today, latest drop date, feed page | unique `drops (user_id, local_date)` |
| Idempotency lookup | unique `drops (user_id, idempotency_key)` |
| Conversation, exchanges used, pending check | `messages (drop_id, id)` and the two partial unique indexes in R8 |
| Unanalyzed drops | `analysis_drops` primary key `(drop_id)` |
| Drops of an analysis | `analysis_drops (analysis_id)` |
| Analysis list | `analyses (user_id, saved_at desc) where status = 'saved'` |
| Latest request for the status endpoint | `analyses (user_id, id desc)` |
| Generating row | unique `analyses (user_id) where status = 'generating'` |
| Rate limit | `rate_limits` primary key `(key, window_start)` |
| Agreement check on every data route | `accounts` primary key `(user_id)` |

The two metric queries, the unagreed-identity sweep and the revocation retry are batch jobs and are not index-gated.

**API surface (`/api/v1`)**

| Method and path | Purpose |
|---|---|
| `GET /health` | Liveness, no auth, no data, no time zone |
| `GET /me` | Signed-in email and `agreed` |
| `POST /consent`, `POST /consent/decline` | Agree (creates the account); decline (erases the identity) |
| `POST /auth/apple` | Exchange and store the Apple authorization code |
| `POST /session/sign-out` | Revoke the session |
| `DELETE /account` | Erase the account (R29) |
| `GET /today` | Today's date, question, `seconds_until_next_date`, and whether the person can write or is done (with the latest drop id) |
| `GET /drops`, `POST /drops`, `GET /drops/:id` | Feed page; create (body: text, question id; header: `Idempotency-Key`); read with messages, exchanges used and pending state |
| `POST /drops/:id/reply` | Stream the opening reply, or retry the pending reply |
| `POST /drops/:id/messages` | Save a message and stream its reply |
| `GET /analyses`, `POST /analyses`, `GET /analyses/:id` | List saved, request, read |
| `GET /analyses/status` | Unanalyzed count, threshold, any generating request, and whether the latest request failed |
| `POST /jobs/sweep-unagreed`, `POST /jobs/retry-revocations` | Scheduled jobs (`CRON_SECRET`) |

`GET /privacy` (outside `/api/v1`) is the static privacy policy page.

**Reference facts (checked 2026-12-13)**

| Fact | Source |
|---|---|
| Latest Expo SDK is 58: React Native 0.88, minimum iOS 16.4, Xcode 26.4 or later | [Expo SDK versions](https://docs.expo.dev/versions/latest/) |
| `expo/fetch` streams response bodies (`resp.body.getReader()`) and is the global `fetch` on iOS | [expo package](https://docs.expo.dev/versions/latest/sdk/expo/) |
| `expo-apple-authentication`: `signInAsync({ nonce })` returns `user`, `identityToken`, `authorizationCode`; `getCredentialStateAsync` returns REVOKED, AUTHORIZED, NOT_FOUND or TRANSFERRED and always throws on the simulator; `addRevokeListener` exists | [Expo Apple Authentication](https://docs.expo.dev/versions/latest/sdk/apple-authentication/) |
| Supabase native Apple sign-in uses `signInWithIdToken`; native-only needs no Apple secret in Supabase; every bundle id goes in Client IDs | [Supabase: Login with Apple](https://supabase.com/docs/guides/auth/social-login/auth-apple) |
| Supabase checks the nonce as: both present or both absent; the token's nonce must equal the SHA-256 of the raw nonce | [`token_oidc.go`](https://github.com/supabase/auth/blob/master/internal/api/token_oidc.go) |
| Supabase recommends `@react-native-google-signin/google-signin` plus `signInWithIdToken` for Expo; it needs a development build, not Expo Go; the free Original module offers no nonce on iOS | [Supabase: Login with Google](https://supabase.com/docs/guides/auth/social-login/auth-google), [Google Sign-In API](https://react-native-google-signin.github.io/docs/api), [Expo setup](https://react-native-google-signin.github.io/docs/setting-up/expo) |
| Automatic linking uses only verified emails, unless email autoconfirm is on, which counts every email as verified; the ID-token grant accepts extra issuers via `allowed_id_token_issuers` and Keycloak via a configured URL | [`linking.go`](https://github.com/supabase/auth/blob/master/internal/models/linking.go), [`configuration.go`](https://github.com/supabase/auth/blob/master/internal/conf/configuration.go) |
| Deleting a user removes the `auth.users` row and its sessions; an access token already issued stays valid until expiry unless checked against the Auth server | [Supabase: managing user data](https://supabase.com/docs/guides/auth/managing-user-data), [`deleteUser`](https://supabase.com/docs/reference/javascript/auth-admin-deleteuser) |
| Apple revocation: `POST https://appleid.apple.com/auth/revoke` with `client_id`, `client_secret`, `token`, `token_type_hint`; needs a refresh or access token, obtained by validating the authorization code at `/auth/token`; returns 200 also for an already-invalid token | [Token revocation](https://developer.apple.com/documentation/signinwithapplerestapi/revoke-tokens), [TN3194](https://developer.apple.com/documentation/technotes/tn3194-handling-account-deletions-and-revoking-tokens-for-sign-in-with-apple) |
| Hono deploys to Vercel with zero config as Vercel Functions; files in `public/` are served from the CDN; Hono's streaming helper works | [Hono on Vercel](https://vercel.com/docs/frameworks/backend/hono) |
| `waitUntil` shares the function's time limit; maximum duration: Hobby 300 s, Pro 800 s | [`@vercel/functions`](https://vercel.com/docs/functions/functions-api-reference/vercel-functions-package), [Duration](https://vercel.com/docs/functions/configuring-functions/duration) |
| Cron: Hobby once per day with ±59 min precision; Pro once per minute | [Cron usage](https://vercel.com/docs/cron-jobs/usage-and-pricing) |
| Hobby allows 100 cron jobs per project, each at most once a day; whether several daily jobs may call the job routes at different hours is not documented and is proven by P7 | [Cron usage](https://vercel.com/docs/cron-jobs/usage-and-pricing) |
| Organization enrolment needs a D-U-N-S number registered to the legal entity: allow up to 5 business days from D&B, then up to 2 business days for Apple to receive it; DBAs and trade names are not accepted | [Apple: D-U-N-S](https://developer.apple.com/help/account/membership/D-U-N-S/) |
| EAS: `eas build --platform ios --profile production`, `eas submit --platform ios` (needs `ascAppId`); the build appears in TestFlight after processing | [EAS Submit for iOS](https://docs.expo.dev/submit/ios/) |
| Expo documents Maestro for e2e; an iOS simulator build uses `"ios": { "simulator": true }` | [E2E tests with EAS](https://docs.expo.dev/eas/workflows/examples/e2e-tests/) |
| Expo supports pnpm workspaces with isolated installs from SDK 54; fall back to `nodeLinker: hoisted` if a library fails | [Expo monorepos](https://docs.expo.dev/guides/monorepos/) |
| App Store privacy details: Email Address, Other User Content, User ID; a privacy policy URL is required | [App privacy details](https://developer.apple.com/app-store/app-privacy-details/) |
| Guidelines 4.8 (an equivalent private login option beside Google), 5.1.1(i) (privacy policy contents), 5.1.1(v) (in-app account deletion), 5.1.2(i) (explicit permission before sharing with third-party AI) | [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) |
| iOS 27 shipped 2026-09-14, so today's two newest majors are iOS 27 and iOS 26 (secondary source) | [MacRumors](https://macrumors.com/2026/09/13/ios-27-release-date-new-features/) |

## Relevant files

### Existing (verified 2026-12-13)

- `docs/prd/core-product.md` - the product contract; every live FR and C id is covered below.
- `shared/schema.ts` - current Drizzle schema; source for the new schema.
- `server/routes.ts` - current endpoints and ownership checks.
- `server/DatabaseStorage.ts` - current queries, daily-question and eligibility logic replaced by R5, R6, R13.
- `server/services/anthropic.ts` - coach system prompt to port per R12.
- `server/services/analysisLLM.ts`, `server/services/analysisService.ts` - analysis prompt and parsing to port; guards and retries replaced by R14, R18.
- `server/replitAuth.ts`, `server/db.ts`, `server/index.ts`, `server/vite.ts` - deleted, replaced by Supabase Auth and the Vercel API.
- `client/src/pages/*.tsx`, `client/src/components/*.tsx`, `client/src/hooks/*.ts` - today's web screens and hooks; reference for behavior only, not ported.
- `docs/design/prototypes/core-product.html`, `core-product-brief.md` - today's design, kept as reference.
- `docs/design/prototypes/direction-b-clearing.html` and `assets/clearing/` - the Clearing direction, the candidate for Q7 (in the working tree, not yet committed or approved).
- `tests/`, `jest.config*.ts`, `tsconfig.test.json`, `lib/`, `types/`, `migrations/`, `scripts/`, `.replit`, `replit.md`, `.cursor/`, `attached_assets/`, `generated-icon.png`, `vite.config.ts`, `drizzle.config.ts` - deleted in Phase 12.
- `.github/workflows/integration-tests.yml` - replaced by the new CI workflow.
- `tasks/*.md` - historical; keep `prd-eval-system.md`, delete the rest once the PRD supersedes them.

### New

- `apps/mobile/` - the Expo app: `app.config.ts`, `eas.json` (development, e2e, production profiles), screens, session handling, Maestro flows under `apps/mobile/e2e/`.
- `apps/api/` - the Hono API: `/api/v1` handlers, server-only data layer, model and Apple services, scheduled-job routes, `public/privacy/index.html`, `vercel.json`.
- `packages/core/` - shared schemas and rules; must exist so the Android app does not copy them.
- `packages/api-client/` - typed client and TanStack Query hooks; the one way the app calls the API.
- `supabase/` - `config.toml`, SQL migrations (schema, RLS), the exported question seed, and `queries/` holding the two metric queries.
- `apps/api/test/stubs/` - the stub model server, stub Apple REST server and stub ID-token issuers (R22, Q24).
- `README.md`, `AGENTS.md` - setup, commands, environment variables, deploy and release notes.
- `.env.example` - every variable R23 validates, including `RELEASE_DATE`.

## Questionables

- **Q0:** Existing data, sign-in, mobile route, backend shape?
  **Decision (2026-12-12, Luke):** fresh start with no data migration; Expo later; Next.js rewrite; Google-only sign-in on Supabase Auth.
  Superseded on 2026-12-13 by Q8 to Q11 (native first, Expo now, API-only server, Apple and Google). The no-migration decision stands.
- **Q1:** How does the coach's reply reach the client?
  **Decision (2026-12-12, Luke):** streamed in the response to the request (PRD Q9).
- **Q2:** What is "today's question"?
  **Decision (2026-12-12, Luke):** deterministic per local date from the active list, same for everyone on that date (PRD Q8, FR-1.c).
- **Q3:** Which Claude model?
  **Decision (2026-12-12, Luke):** `claude-sonnet-5-5` for chat and analysis.
- **Q4:** What happens to the Jest tests?
  **Decision (2026-12-12, Luke):** deleted; replaced by Vitest integration tests against local Supabase and an e2e suite.
  The e2e tool is now Q15.
- **Q5:** Custom domain and email sender?
  **Decision (2026-12-12, Luke):** no custom domain; the API and privacy page run on the Vercel default URL. No email is sent, so Resend is not used.
- **Q6:** Archive the Replit database before shutdown?
  **Decision (2026-12-12, Luke):** yes, one private `pg_dump`; the same access produces the question export (PRD Q5).
- **Q7:** Port today's screens, or design new ones?
  **Decision (2026-12-12, Luke):** design new ones from the PRD: a visual direction, a prototype iterated with Luke, then a design system in `docs/design/`. The screens phase builds from that and starts only after Luke approves it.
  **Decision (2026-12-13, Luke):** unchanged for the iPhone app; the Clearing direction (`direction-b-clearing.html`) is the current candidate, not yet approved.
- **Q8:** Web first or native first, and which platforms?
  **Decision (2026-12-13, Luke):** native first, skipping mobile web; iOS first, Android later from the same code (PRD Q11).
- **Q9:** App technology?
  **Decision (2026-12-13, Luke):** Expo / React Native in TypeScript, reusing `packages/core` and `packages/api-client`.
- **Q10:** Server shape?
  **Decision (2026-12-13, Luke):** a small API-only service on Vercel, keeping the API design (routes, streamed coach, bearer tokens), plus Supabase for Postgres and Auth. No Next.js web UI; the only web surface is the static privacy page, which the same Vercel project may serve.
- **Q11:** Sign-in on iOS?
  **Decision (2026-12-13, Luke):** Sign in with Apple and Google through Supabase Auth; the same verified email is one account (PRD Q12, Q15).
- **Q12:** How does the screens phase get its design?
  **Decision (2026-12-13, Luke):** from the design system written in `docs/design/` after Luke approves the prototype; see Q7.
- **Q13:** Which framework runs the API on Vercel? Options: (a) Hono: Web-standard handlers, one router, zero-config on Vercel, streaming helper, testable in-process with `app.request()` / (b) plain Vercel functions, one file per route / (c) Next.js with route handlers only. Recommendation: (a), because the route table and auth middleware live in one place and tests need no server; (c) carries a UI framework the plan no longer has.
  **Decision (2026-12-13, Luke):** (a) Hono, as recommended.
- **Q14:** Repo layout and package manager? Options: (a) one repo, pnpm workspaces, `apps/mobile`, `apps/api`, `packages/core`, `packages/api-client` / (b) separate app and API repos with a published `core` package / (c) npm workspaces. Recommendation: (a), because `core` changes land with both consumers in one PR, and Expo supports pnpm isolated installs from SDK 54 with a documented hoisted fallback.
  **Decision (2026-12-13, Luke):** (a) one repo, pnpm workspaces, as recommended.
- **Q15:** Which iOS e2e tool? Options: (a) Maestro: YAML flows against a simulator build, documented by Expo, no native test code / (b) Detox: gray-box synchronization, but native build changes and more setup per Expo SDK upgrade. Recommendation: (a), because Expo documents it, flows stay readable, and its view hierarchy output carries element frames that E1 checks.
  **Decision (2026-12-13, Luke):** (a) Maestro, as recommended.
- **Q16:** Where does the iOS e2e suite run? Local Supabase needs Docker, and GitHub-hosted macOS runners are not known to provide it (unverified). Options: (a) on the builder's Mac, required before every PR, with the Maestro report and recording attached; CI runs everything else / (b) a GitHub macOS runner against a dedicated hosted e2e Supabase project, with the API running locally on the runner / (c) a self-hosted macOS runner. Recommendation: (a) now, because it needs no third Supabase project or runner; revisit (b) or (c) once the suite is stable.
  **Decision (2026-12-13, Luke):** (a) on the build Mac before every PR, as recommended.
- **Q17:** How is the privacy page hosted? Options: (a) a static file in the API's Vercel project at `/privacy` / (b) GitHub Pages / (c) a separate Vercel project. Recommendation: (a), because it adds no service and the URL shares the project's lifetime.
  **Decision (2026-12-13, Luke):** (a) a static file in the API's Vercel project, as recommended.
- **Q18:** Which Expo SDK? Options: (a) pin SDK 58 (latest on 2026-12-13); upgrades go through a plan amendment / (b) take the latest SDK when each phase starts. Recommendation: (a), because the e2e matrix and native config are proven against one version.
  **Decision (2026-12-13, Luke):** (a) pin SDK 58, as recommended.
- **Q19 (product, for Luke as PRD answerer):** Which oldest iOS may install the app? C-8 requires the two newest majors; Expo SDK 58 allows down to 16.4. Options: (a) deployment target 26.0, so only tested versions install / (b) Expo's 16.4, so older iPhones install untested builds. Recommendation: (a), and raise it when a newer major ships before release.
  **Decision (2026-12-13, Luke):** (a) iOS 26.0 minimum deployment target.
- **Q20:** Which Google sign-in path? Options: (a) `@react-native-google-signin/google-signin` Original module (free) with `signInWithIdToken`; its iOS sign-in sends no nonce, which Supabase accepts / (b) the same library's Universal module (paid licence) with a nonce / (c) browser OAuth with `signInWithOAuth`. Recommendation: (a), because Supabase recommends the native library and the missing nonce only matters to someone already holding a fresh Google ID token from the device (recorded under Accepted risk).
  **Decision (2026-12-13, Luke):** (a) the free Original module, as recommended.
- **Q21:** How is the account row deleted? Options: (a) SQL `delete from auth.users` inside the R29 transaction, so queueing the Apple token and erasing are one commit / (b) `auth.admin.deleteUser`, with the queue row marked and revoked only once the user no longer exists. Recommendation: (a), because it is one atomic step; Supabase documents deletion through the admin API and dashboard and does not document SQL deletion, so Phase 3 proves (a) with D0, and the plan is amended to (b) if it fails.
  **Decision (2026-12-13, Luke):** (a) SQL deletion inside the R29 transaction, as recommended.
- **Q22 (Luke):** Which Vercel plan, and what schedules the jobs? Hobby allows one cron run a day within ±59 minutes and 300 s functions. Options: (a) Vercel Pro, jobs hourly by Vercel cron / (b) Hobby, with Supabase Cron calling the job routes hourly / (c) Hobby with a daily Vercel cron, which cannot guarantee FR-6.j's 24 hours after a failed first attempt. Recommendation: (a), because it keeps one scheduler and longer function limits, at Pro's monthly cost.
  **Decision (2026-12-13, Luke):** stay on Hobby while the app is not distributed. FR-6.j is kept, not weakened: R33 gives revocation retries that do not wait for cron where possible, and Phase 10 cannot start until gate S0b passes: either the 24-hour bound is proven on Hobby (D6, P7), or the project moves to Pro with an hourly job.
- **Q23:** How long may an unagreed identity exist before the sweep erases it? Options: (a) 1 hour / (b) 24 hours / (c) 10 minutes. Recommendation: (a), because it bounds what is kept for someone who left while leaving time to read the agreement; an Agree sent after the sweep gets 401 and returns to sign-in.
  **Decision (2026-12-13, Luke):** (a) 1 hour, as recommended. On Hobby the sweep runs at R33's triggers, so an unagreed identity can outlive the window by up to the gap between runs (residual risk in Notes).
- **Q24:** How is FR-5.h proven automatically, given real Apple and Google tokens cannot be minted in tests? Options: (a) run the test Auth server with two stub ID-token issuers (Supabase Auth accepts extra issuers and a Keycloak URL), proving the linking rule and the email-confirmation setting it depends on; real providers are exercised in P1 and P1a / (b) ask Luke to amend the PRD so FR-5.h is proven by a manual check. Recommendation: (a); if Phase 4 finds the Supabase CLI cannot configure the issuers, run the Supabase Auth image directly for A11 before falling back to (b).
  **Decision (2026-12-13, Luke):** (a) stub issuers on a test Auth server, as recommended.
- **Q25 (product, for Luke as PRD answerer):** If the Apple code exchange fails at sign-in, does sign-in fail? Options: (a) yes: sign out and show the did-not-complete message, so every Apple-reached account can be revoked on deletion / (b) no: sign in anyway, and on deletion tell the person to remove Drop from their Apple ID themselves. Recommendation: (a), because (b) cannot meet FR-6.j.
  **Decision (2026-12-13, Luke):** (a) yes: a failed exchange fails sign-in with the FR-5.d message, and the person can retry.
- **Q26 (product, for Luke as PRD answerer):** App Store Connect requires a Support URL and the privacy policy needs a contact; the PRD names neither. Options: (a) a contact section on the privacy page with an email address Luke provides, used as the Support URL / (b) the GitHub repository's issues page. Recommendation: (a), because it adds no surface beyond FR-6.g.
  Deferred by Luke (2026-12-13): "do this later". Open and non-blocking for plan approval; a required input before Phase 10 (gate S0a). The public contact is supplied then and stays out of the repo until then.
- **Q27 (Luke):** Apple Developer Program enrolment as an individual or an organization? The seller name on the App Store follows it, and an organization needs a D-U-N-S number. No recommendation: it is a business decision with no engineering consequence beyond Phase 0 timing.
  **Decision (2026-12-13, Luke):** enrol as an Organization; the App Store seller name is the organization's legal entity name. D-U-N-S and legal-entity verification are Phase 0 tasks.

## Phases

Phases 2 to 6 need only local Supabase and run beside the old code.
Phase 1 is independent of Phase 0.
Phase 6 is independent of Phases 4 and 5 and could run in parallel once Phase 2 exists.
Phase 7 waits for Luke's design approval (Q7) and Phase 5's API; its screens are independent of each other and could run in parallel.
Phase 12 removes the old code after release.

### Phase 0 - Accounts and credentials (human)

- [ ] Obtain a D-U-N-S number registered to the organization's legal entity (lead time: up to 5 business days from D&B, then up to 2 business days before Apple sees it; start first).
- [ ] Enrol in the Apple Developer Program as an Organization under the legal entity name and complete Apple's legal-entity verification (Q27); the App Store seller name will be the organization's.
- [ ] Register the bundle id with the Sign in with Apple capability; create the App Store Connect app record; put its Apple ID in `eas.json` as `ascAppId`.
- [ ] Create a Sign in with Apple key; record the key id, team id and `.p8` contents as server secrets (R23).
- [ ] In Google Cloud: an OAuth client of type iOS for the bundle id, plus a web client if the library is configured with one; publish the OAuth consent screen.
- [ ] Create two Supabase projects (production and preview). In both: Apple enabled with the bundle id as Client ID; Google enabled with every client id used as a token audience; email, phone and anonymous sign-in disabled; email confirmation on (R24).
- [ ] Create the Vercel project on the Hobby plan (Q22); link the repo.
- [ ] Provide an Anthropic API key for Preview and Production.
- [ ] Create the Expo account and EAS project; let EAS manage the distribution certificate and provisioning profile.
- [ ] On the build Mac: install the Xcode release current on the build date (at least 26.4, per Expo SDK 58), the iOS 27 and iOS 26 simulator runtimes, Docker and Maestro.
- [ ] Put all values in Vercel environment variables, EAS environment variables and a local `.env.local`; never in the repo.

**Validation gate**

- [ ] `vercel env ls` shows every server variable in `.env.example` set for Preview and Production.
- [ ] `eas whoami` succeeds, `eas.json` holds a numeric `ascAppId`, and the Apple Developer account shows an active Organization membership.
- [ ] Both Auth projects' settings, read through the Supabase Management API, show Apple and Google enabled with the expected client ids, email, phone and anonymous sign-in disabled, and email confirmation on.
- [ ] `xcodebuild -version` reports 26.4 or later; `xcrun simctl list runtimes` lists iOS 27 and iOS 26; `docker info` and `maestro --version` succeed.

### Phase 1 - Replit question export and archive (human)

Independent of Phase 0.

- [ ] From Replit: take one private `pg_dump` and store it outside the repo.
- [ ] Export the active questions in id order to `supabase/seed/questions.sql`.

**Validation gate**

- [ ] `supabase/seed/questions.sql` exists, its row count matches the count of active questions the export reported, and it writes only the `questions` table.

Phase 9 cannot start before this gate passes. Until then, tests use a fixture list.

### Phase 2 - Workspace and skeleton

- [ ] Create the pnpm workspace (Q14) with `apps/mobile` (Expo SDK 58, Q18; Expo Router; iOS deployment target 26.0, Q19), `apps/api` (Hono, Q13), `packages/core`, `packages/api-client`; strict TypeScript, ESLint, Vitest for core and API, Jest with `jest-expo` for the app.
- [ ] Add `supabase/` with local config matching R24; `pnpm db:start` runs local Supabase.
- [ ] Add env validation (R23), `GET /api/v1/health`, and a local Node entry for tests and e2e; set the function maximum duration in `vercel.json`.
- [ ] `packages/api-client`: the stream parser for `delta`, `saved` and `error` events, taking an injected `fetch`.
- [ ] Add `eas.json` profiles: development, e2e (simulator, `EXPO_PUBLIC_E2E=1`), production.
- [ ] Add the CI workflow: install, typecheck, lint, unit, API integration against local Supabase, API build, iOS bundle export.
- [ ] Lint rule: `packages/core` and `packages/api-client` may not import `react-native`, `expo*`, `hono`, `node:*` or `apps/*`.

**Validation gate**

- [ ] **G1** `pnpm typecheck && pnpm lint && pnpm build` pass, and `pnpm --filter mobile exec expo-doctor` reports no problems.
- [ ] **G2** `pnpm test:integration` shows `GET /api/v1/health` returns 200.
- [ ] **G3** Boot with a required variable unset fails with a message naming it. Mutant: make the variable optional in the schema; the test must fail.
- [ ] **G4** Mutants for the lint rule: add `import "react-native"`, then `import "hono"`, to `packages/core`; `pnpm lint` must fail under each.
- [ ] **G5** The development build installs on the iOS simulator and its launch screen shows the local API's health status.
- [ ] **G6** The stream parser, fed a body split mid-event and mid multi-byte character, yields the deltas in order and exactly one terminal event; a body that ends without a terminal event yields an error.

### Phase 3 - Schema and data layer

- [ ] Write SQL migrations for the "Schema after" diagram with every index in the read-path table and every constraint in R27.
- [ ] Enable RLS on every table with no policies for `anon` or `authenticated`.
- [ ] Seed `questions` with `position` from the export (fixture list until it lands).
- [ ] Define the Drizzle schema to match and the server-only repository functions, each scoped by user id.
- [ ] The R29 erase function, per Q21.

**Validation gate**

- [ ] **G7** `pnpm db:reset` applies all migrations and seed from empty with no error.
- [ ] **G8** With a row seeded in every public table, a Supabase client using the anon key, and one using a signed-in person's key, read zero rows and fail to insert, update and delete in each; a catalog query shows row security enabled on every public table. Mutant: disable RLS on `drops`; the test must fail.
- [ ] **G9** Generating migrations from the Drizzle schema against the migrated database emits nothing.
- [ ] **D0** The erase function on a person with an account, an Apple token, drops, messages, analyses and `analysis_drops` leaves no row for that user id in any public table or in `auth.users`, `auth.identities` and `auth.sessions`; `apple_revocations` gains their token; a second person's rows are untouched. Mutant: remove `on delete cascade` from `messages.drop_id`; the test must fail.

### Phase 4 - Sign-in, agreement and account deletion (API)

- [ ] `requireUser` (R1); `GET /me`; `POST /session/sign-out`.
- [ ] The agreement gate and routes (R20); the unagreed-identity sweep job function.
- [ ] `DELETE /account` on the R29 erase path.
- [ ] `POST /auth/apple`, the client secret JWT, token encryption, in-request revocation with retries, and the retry job function (R30).
- [ ] Scheduled-job routes behind `CRON_SECRET`; the two daily cron entries in `vercel.json` and the opportunistic trigger with its lease (R33).
- [ ] Test seams and the test session helper (R22); stub Apple REST server; stub ID-token issuers on a test Auth server (Q24).

**Validation gate**

- [ ] **K1** A brand-new identity's `GET /me` reports `agreed` false; after `POST /consent` its first data request succeeds with an empty feed, with no other step.
- [ ] **A6** One table-driven test: every `/api/v1` route in the route table except health returns 401 with no credentials, an expired token and a malformed token, and the scheduled-job routes also return 401 to a valid user token; re-run at the end of Phase 5 over the full table. Mutant: remove `requireUser` from one handler; the test must fail.
- [ ] **A8** After sign-out the old bearer token gets 401. Mutants: skip session revocation; verify the token locally instead of with the Auth server; the test must fail under each.
- [ ] **A10** `POST /auth/apple` with a stub-valid code stores one token row whose stored bytes do not contain the plain token; a code whose subject differs from the caller's Apple identity, and any call from a Google-only identity, return 403 and store nothing. Mutant: remove the subject comparison; the test must fail.
- [ ] **A11** On the test Auth server: ID tokens from two stub issuers with the same verified email reach one user id and one account; a token with that email and `email_verified` false gets a new user id; a token with a relay-style address reaches its own user id. Mutant: turn email confirmation off in the test Auth config; the unverified case must then link and the test fail.
- [ ] **K2** `POST /consent/decline` by an unagreed identity leaves no row for it in `auth.users` or `auth.identities` and queues its Apple token; its next sign-in gets a new user id with `agreed` false; decline by an agreed account returns 409 and changes nothing. Mutant: skip the agreed check; the 409 case must fail.
- [ ] **K3** For an identity that has not agreed, every data route in the route table (today, drops, drop create, reply, message create, analyses, analysis request, analysis status) returns 403 `consent_required`, stores nothing and makes no model call. Mutant, applied per route: remove the agreement check from that route; its case must fail.
- [ ] **K4** With the clock advanced past the Q23 window, the sweep erases unagreed identities older than it and leaves agreed accounts and younger unagreed identities; without `CRON_SECRET` it returns 401. Mutant: drop the unagreed filter from the sweep; the test must fail.
- [ ] **D1** `DELETE /account` on an account with drops, messages, analyses and an Apple token returns 204 and leaves no row for that user id in any public table or in `auth.users`, `auth.identities` and `auth.sessions`; a later sign-in with either identity that reached it gets a new user id, `agreed` false and, after agreeing, an empty feed. Mutant: remove `on delete cascade` from `analyses.user_id`; the test must fail.
- [ ] **D2** Deleting the account while a reply stream and an analysis generation are in flight: after both scripted streams finish, no row exists for that user id in any table, and captured logs contain no seeded journal text. Mutant: make the reply save an insert without the claim check and drop the `messages.drop_id` foreign key; the test must fail.
- [ ] **D3** With a fault injected after the Apple token is queued and before commit, `DELETE /account` returns 5xx `deletion_failed`, every row is unchanged, the queue holds nothing new, and the session still works; a retry then succeeds. Mutant: delete the person's rows in a transaction committed before the auth user is deleted; the test must fail.
- [ ] **D4** After deletion from one session, a second session of the same account gets 401 on every route in the route table. Mutant: verify the token locally (signature and expiry only); the test must fail.
- [ ] **D5** After deleting an Apple-reached account, the stub Apple revoke endpoint receives the stored refresh token with a client secret signed by the configured key; with the stub failing every attempt, the account is still erased, the deletion request made 4 attempts in total, and the queue row stays; the retry job then revokes it and deletes the row. Mutant: call revoke inside the erase transaction and fail it; the erasure case must fail.
- [ ] **D6** With a revocation and an expired unagreed identity pending: an authenticated request by another person more than 10 minutes after the last run triggers one run that revokes the row and sweeps the identity; 20 simultaneous requests start exactly one run; a request within 10 minutes of a run starts none. Mutant: remove the lease; the simultaneous case must fail.
- [ ] **A9** The API build output contains no test-session helper and no test route. Mutant: import the helper from a handler; the check must fail.

### Phase 5 - Rules, coach and analysis (API)

- [ ] `packages/core`: zod schemas for every request and response, R3 to R5 date and question functions, `seconds_until_next_date`, R9 exchange counting, R13 selection, the R21 error codes and stream events.
- [ ] Implement the remaining API surface over the Phase 3 repositories, with the application clock injected everywhere (R16).
- [ ] Coach service: port the system prompt per R12, claim and save per R10, stream and finish per R11 and R15.
- [ ] Analysis service: port the prompt and parsing; implement R13 to R15.
- [ ] Caps, cost limits, error handling and logging (R17 to R19).
- [ ] `packages/api-client`: typed functions and Query hooks for every endpoint, including streamed sends; it attaches the bearer token and the time zone header.
- [ ] The `runInBackground` module (R15).
- [ ] Model client behind one module: integration tests inject a scripted stream in-process; e2e points it at the stub server (R22).
- [ ] Check in the two metric queries and the `pnpm metric:return` script.

**Validation gate** (integration tests run handlers against local Supabase with a scripted model stream)

- [ ] **B0** Every Phase 5 integration test authenticates with a bearer token of an agreed account, and together they complete drop, conversation, feed, analysis, the Profile email, sign-out and account deletion through `packages/api-client` in Node, outside the iPhone app.
- [ ] **B1** A person with no drops, and a person whose latest drop date is before the current date, each get today's question, today's date and can-write true; a person whose current date is the same as, or before, their latest drop's date gets the done state with that drop's id.
- [ ] **B2** With the clock fixed, `Pacific/Auckland` and `America/Los_Angeles` each resolve to their own calendar date; two people on the same date get the same question; a drop, a message and an analysis each keep the date of the request that created them when later read from another zone.
- [ ] **B3** With release date R and a list of n questions: R shows question 1, R+1 question 2, R+n question 1, R-1 question n; none of these reads changes any row.
- [ ] **B4** Drop text: empty and whitespace-only return 400 and store nothing; 5,001 characters returns 400 naming the limit; 5,000 is accepted. Mutant for each: remove the check; its case must fail.
- [ ] **B5** A second drop for the same date returns 409, two simultaneous creates yield one drop, and a duplicate row inserted directly, bypassing the API, is refused by the database. Mutant: drop the unique index; the direct-insert case must fail.
- [ ] **B6** A date supplied in the request body is ignored; a create whose zone-derived date is the same as, or earlier than, the latest drop's date returns 409; two simultaneous creates from different zones yield one drop. Mutants: remove the latest-date comparison; remove the per-person lock; the matching case must fail.
- [ ] **B6b** A create carrying the question shown before midnight, sent after the derived date has moved on, returns 409 `day_changed` and stores nothing. Mutant: remove the question precondition; the test must fail.
- [ ] **B6c** A create repeated with the same `Idempotency-Key` returns the same drop and leaves one row, including when the first response was never delivered; person B sending person A's key gets their own result, never A's drop.
- [ ] **B6d** `GET /today` returns `seconds_until_next_date` equal to the seconds from the application clock to the next local midnight in the request's zone, including across a daylight-saving change in `America/Los_Angeles`.
- [ ] **B7** For the opening reply and each later reply, the scripted model receives the question, the drop and every earlier saved message of that conversation in order, and no text from a second seeded conversation. Mutant: leave the drop out of the context; the test must fail.
- [ ] **B8** After the opening reply exchanges used is 0; it equals the count of person messages with a saved reply; the 7th exchange succeeds; an 8th message returns 409 and stores nothing. Mutant: remove the limit check; the test must fail.
- [ ] **B9** The model request for exchange 6 contains the one-message-left instruction, for exchange 7 the close-and-summarize instruction, and for exchanges 1 to 5 neither.
- [ ] **B10** Message text: empty, whitespace-only and 2,001 characters return 400; 2,000 is accepted. Mutant: remove the check; the test must fail.
- [ ] **B11** A scripted model error ends the stream with an `error` event (or an error status when nothing was sent), leaves the person's message saved once and no coach message; three retries still leave one person message and each asks for a reply to it; exchanges used is unchanged until a reply is saved; a transient model error before any text is sent is retried without duplicated text, and one after text has been sent is not retried.
- [ ] **B12** Two overlapping reply attempts for one message, and for one drop's opening reply, save exactly one coach reply with exactly one model call; a duplicate coach reply inserted directly is refused by the database; a reply request for a target that already has a saved reply returns 409 with no model call. Mutants: remove the reply claim (the one-model-call case must fail); drop each partial unique index in R8 (the direct-insert case must fail).
- [ ] **B13** A stream aborted midway saves no coach message; a client disconnect mid-stream still ends with the whole reply saved; with the clock advanced past 2 minutes the attempt reads as failed, its late completion is discarded, and a retry is accepted at once after any failure.
- [ ] **B14** While a message or the drop has no saved reply, a new message returns 409, including from a second session; two simultaneous messages on one conversation save one. Mutants: remove the pending check; remove the row lock; the matching case must fail.
- [ ] **B15** With the clock advanced 3 days, a conversation with exchanges left accepts a message and gets a reply.
- [ ] **B16** A message body carrying a role or from-user field is still saved as the person's message. Mutant: read the role from the body; the test must fail.
- [ ] **B17** One table-driven test: for every route in the route table that takes an id, person B gets a 404 identical to a nonexistent id, B's feed, today, analysis list and analysis status contain nothing of A's, and B's writes to A's drop store nothing and make no model call even when A's own request would get 409. Mutant, applied per route: drop the user filter from that route's query; its case must fail.
- [ ] **B18** With 2 unanalyzed drops the count reads 2 of 3 and a request returns 409; with 3 it is accepted; across two successive analyses no drop appears in both. Mutant: remove the threshold check; the test must fail.
- [ ] **B19** With 12 unanalyzed drops the model request holds the 10 most recent, each with its question and conversation as at request start; a message and a drop added during generation are absent; afterwards the unanalyzed count is 3 (2 beyond the 10 plus the 1 created during generation).
- [ ] **B20** Scripted outputs with no summary, no body, 2 key points and 6 key points each save nothing, leave the status reading failed and the unanalyzed count unchanged; 3 and 5 key points are saved.
- [ ] **B21** Two simultaneous analysis requests by one person yield one analysis and one 409. Mutant: drop the one-generating-per-person constraint; the test must fail.
- [ ] **B22** A client disconnect during generation still ends with the analysis saved; a second session reads it as generating, then saved; with the clock advanced past 5 minutes it reads as failed, its late completion is discarded, a new request is accepted, and the status then shows the request control.
- [ ] **B23** Captured logs for a full drop, conversation and analysis flow and for a forced database failure and a forced model error, contain none of the seeded drop, message or analysis strings, as do the 5xx bodies. Mutants: log one response body; log a caught error object; the test must fail under each.
- [ ] **B24** Gates B4, B5, B6, B6b, B8, B10, B14, B16, B18, B21 and K3 call the API directly with no app in the loop.
- [ ] **B25** Request 31 to a coach or analysis endpoint within an hour by one person returns 429, counting failed and retried attempts; a request past the global daily cap returns 503; each model call carries the configured output-token limit. Mutants: remove the limiter; keep the counter in module memory with modules reset between requests; the test must fail under each.
- [ ] **B26** With 50 people, 5,000 drops, 40,000 messages, 500 analyses and their `analysis_drops` seeded and `ANALYZE` run, `EXPLAIN (FORMAT JSON)` for each query in the read-path table names its index and shows no sequential scan on drops, messages or analyses. Mutant, per query: drop its index; the check must fail.
- [ ] **B27** A fixed seeded cohort gives the hand-computed 7-day return and return-after-first-analysis values exactly, grouped by week, including these boundary people: no message; first message on date 8; second drop on date 7 and on date 8; a drop on the analysis date and on date 8 after it; a person erased by the R29 path, who is absent from every count.
- [ ] **B28** With `NODE_ENV=production`, and separately with `VERCEL` set, the model and Apple base-URL overrides are ignored and `POST /api/v1/test/clock` returns 404. Mutants: honor each override in production; register the test route in production; the test must fail under each.
- [ ] **B29** Today, drop create, message create, reply and analysis request each return 400 and store nothing when `X-Time-Zone` is missing or not a valid zone; drop create returns 400 without an `Idempotency-Key`.
- [ ] **B30** Gate A6 passes again over the complete route table.

### Phase 6 - Privacy policy page

Independent of Phases 4 and 5; could run in parallel once Phase 2 exists.

- [ ] Write the data inventory: what is collected (email, Apple or Google account identifier, drops, messages, analyses and their dates), how, every use, and each third party that receives it: Anthropic (AI replies and analyses), Supabase (database and sign-in), Vercel (API hosting), Apple and Google (sign-in).
- [ ] Draft the policy from the inventory: retention (kept until the account is deleted; each provider's retention as its current terms state, checked when writing), and how to delete the account and withdraw the agreement (Profile, Delete account). The contact section is added in Phase 10 (Q26).
- [ ] Luke approves the wording.
- [ ] Serve it as `apps/api/public/privacy/index.html`.

**Validation gate**

- [ ] **V1** On a Preview deployment, `GET /privacy` with no credentials returns 200 with an HTML content type, and an automated check finds a section for each of: what is collected and how, uses, third parties naming Anthropic, Supabase, Vercel, Apple and Google, retention, account deletion.
- [ ] **V2** Luke's approval of the wording is recorded in the PR.

### Phase 7 - iPhone app screens

Starts only when Luke has approved the prototype and the design system in `docs/design/` (Q7, Q12).

- [ ] Build the design tokens, components, tab bar (Today, Feed, Insights, Profile) and Expo Router stacks from `docs/design/`; portrait only; English only.
- [ ] Sign-in screen: Sign in with Apple and Continue with Google (R28), the did-not-complete message, the privacy link; the Apple code post (R30).
- [ ] Agreement screen naming Anthropic (R20); an unagreed session found at launch is declined.
- [ ] Session handling (R31): Keychain storage through `expo-secure-store` (split per Supabase's React Native guidance if the session exceeds the Keychain value limit), first-launch clear, Apple credential check and revoke listener, sign-in on any 401.
- [ ] Today with the done state and the R32 refresh; conversation with streamed replies; Feed with paging; Insights list and detail; Profile with email, sign out, privacy link and account deletion with its confirmation; not-found.
- [ ] Loading, empty, error and not-found states for every screen (C-7).
- [ ] Maestro flows under `apps/mobile/e2e/`, the e2e helpers that inject sessions, script the stub model and set the test clock, and `pnpm test:e2e:ios`.

**Validation gate** (Maestro flows run the e2e build on the iOS 27 simulator against the local API, local Supabase and the stub model; component tests run under `jest-expo`)

- [ ] **A1** e2e: a signed-out app opening at Today, Feed, Insights, Profile, a conversation link and an analysis link shows sign-in each time, with only the privacy link reachable from it, and no seeded journal text. Mutant: remove the signed-in guard from one screen; the test must fail.
- [ ] **A2** e2e: an app launched with an injected session of an agreed account lands on Today.
- [ ] **A4** Component test: with the Apple module and the Google module each made to report a cancel and then an error, the sign-in screen shows the did-not-complete message, stores no session and calls `signInWithIdToken` never; a failed Apple code post signs out and shows the same message. Mutant: ignore the cancel result and continue sign-in; the test must fail.
- [ ] **A5** e2e: an app relaunched after being stopped is still signed in; after uninstalling and reinstalling the app it shows sign-in, and signing in again as the same identity shows the earlier drops. Mutant: remove the first-launch Keychain clear; the reinstall case must fail.
- [ ] **A7** e2e: Profile shows the signed-in account's email, including a seeded relay address for an Apple hidden-email identity, and contains no editable field. Mutant: add a text field to Profile; the test must fail.
- [ ] **A12** e2e: tapping the privacy link on sign-in, and on Profile, opens the privacy page and returning shows the screen it came from.
- [ ] **A13** Component test: at launch with an Apple-reached session, a credential state of REVOKED or NOT_FOUND signs out and shows sign-in, AUTHORIZED keeps the session, and the revoke listener firing signs out. Mutant: skip the launch check; the test must fail.
- [ ] **K5** e2e: a new identity sees the agreement screen naming Anthropic and cannot reach Today; Agree lands on Today; for a second new identity, Decline lands on sign-in and the API then holds no auth user for it; for a third, stopping the app on the agreement screen and relaunching shows sign-in and the API holds no auth user for it. Mutant: route an unagreed session to Today; the test must fail.
- [ ] **U1** e2e, fresh person and a returning person whose latest drop is on an earlier date: Today shows the question, the date and a place to write; submitting lands in the conversation with the question and drop above the messages; the opening reply appears with no input from the person, part of it is visible before it completes, and the final text equals the saved reply.
- [ ] **U2** e2e: the counter reads n of 7 and rises only when a reply is saved; a conversation seeded at 7 shows the complete state and no place to write.
- [ ] **U3** e2e: a person with a drop for the current date, and one whose zone puts them on a date before their latest drop, each see the done message, a control that opens their latest drop's conversation, a control to the Feed, and no place to write.
- [ ] **U4** e2e: with the create request forced to fail, the text stays on screen and retrying creates exactly one drop; the same holds when the server saved the drop but the response was dropped.
- [ ] **U5** e2e: with the clock moved past midnight while writing, submitting saves nothing, the text stays, the day-changed message shows and the new date's question is displayed.
- [ ] **U5b** e2e: submitting an empty drop keeps the question and the writing area on screen; a drop over 5,000 characters shows a message stating the limit; a message over 2,000 characters cannot be sent and the limit is shown.
- [ ] **U6** e2e: a failed opening reply and a failed later reply each show an error and a retry control, and retry succeeds; reopening a conversation whose reply is in progress shows a waiting indicator and no place to write, then the reply when it lands; a drop whose opening reply never started gets it on opening the conversation; stopping the app mid-reply and relaunching shows the whole reply saved.
- [ ] **U7** e2e: a conversation offers a way to Today and to the Feed, and the tab bar is visible while the keyboard is closed.
- [ ] **U8** e2e: the Feed lists the person's drops newest first, each with date, question and text; with 31 drops seeded, scrolling reaches all 31.
- [ ] **U9** e2e: opening a drop from the Feed shows its conversation with the seeded messages in the order they were sent, and one with exchanges left accepts a message.
- [ ] **U10** e2e: a person with no drops sees the Feed's empty-state message and a control to Today.
- [ ] **U11** e2e: a nonexistent conversation link and another person's conversation link show not-found with a control to the Feed; the same for an analysis link with a control to the analysis list.
- [ ] **U12** e2e: requesting an analysis shows a generating indicator and a disabled request control until it is saved, then the full analysis is displayed with no further action; a forced failure shows an error and a retry; a second session shows it generating; returning after a timed-out request shows the request control; stopping the app during generation and relaunching shows it generating or saved.
- [ ] **U13** e2e: Insights lists analyses newest first, each with its saved date and summary; one opens in full and offers a way back to the list.
- [ ] **U14** e2e: with no analyses, Insights shows the empty-state message with progress n of 3 and no request control under 3 drops, and the request control at 3.
- [ ] **U15** e2e: with the data request forced to fail, Today, a conversation, the Feed, Insights, an analysis and Profile each show an error with a retry, not an empty, done or not-found state. Mutant: return an empty list on error; the test must fail.
- [ ] **U17** The built app declares English as its only localization and no screen contains a language control. Mutant: add a second localization; the check must fail.
- [ ] **U18** e2e: signing out from Profile shows sign-in, and opening Today, Feed, Insights, Profile, a conversation link and an analysis link afterwards each show sign-in.
- [ ] **U19** e2e: with unsent text on Today, the clock moved past midnight while the app is open keeps the text, shows the day-changed message and the new question; the same after the app is sent to the background and brought back; with a drop for the new date created by another session while the app is in the background, returning shows the done state and the text is gone. Mutant: remove the foreground refresh; the background case must fail.
- [ ] **U20** e2e: Profile's delete control shows a confirmation saying every drop, conversation and analysis is erased permanently and cannot be recovered; cancelling leaves the feed and analyses unchanged; confirming shows sign-in and the API holds no rows for the user; with deletion forced to fail, an error and a retry show, the person stays signed in, and retry succeeds. Mutant: send the delete request before the confirmation; the cancel case must fail.
- [ ] **U22** e2e: with the account deleted through a second session, the app's next request shows sign-in.
- [ ] **U23** The app's resolved dependency tree contains no analytics or crash-reporting SDK from a checked-in deny list, and the release iOS bundle exported with the production profile contains no e2e session-injection code. Mutants: add an analytics package; import the e2e module unconditionally; the check must fail under each.
- [ ] **M1** `pnpm metric:return` runs both checked-in queries against the database the e2e suite just wrote to and prints a number for each (the exact values are proven by B27).

### Phase 8 - End-to-end matrix on iOS simulators

- [ ] Pick the narrowest (375 pt) and widest (440 pt) iPhone simulator device types available for each runtime; record them in `AGENTS.md`.
- [ ] A hierarchy check script: for each screen, and for writing screens with the keyboard up, read the Maestro view hierarchy and compare every visible element's frame with the device's screen width, safe-area insets and keyboard frame.
- [ ] Wire `pnpm test:e2e:ios` to the matrix and run it where Q16 decides.
- [ ] Record the U1 flow from the simulator and convert it to a GIF for the PR.

**Validation gate**

- [ ] **E1** On the 375 pt and 440 pt simulators, every screen's visible elements lie within the screen width and the safe area, and on Today and the conversation with the keyboard up, the text field and its submit or send control lie above the keyboard. Mutant: remove the safe-area padding from the shared screen container; the check must fail.
- [ ] **E2** The full Maestro suite passes on the iOS 27 and iOS 26 runtimes.
- [ ] **E3** The U1 GIF is hosted on the `qa-assets` branch and its raw URL returns 200 with an image content type.

### Phase 9 - Hosted deploy and TestFlight

- [ ] Apply migrations and the exported question seed to both hosted Supabase projects; set a provisional `RELEASE_DATE`.
- [ ] Deploy the API to Preview, then Production, on Hobby with the two daily cron jobs (R33).
- [ ] Build with the production profile, pointing at the production API, and submit to TestFlight (`eas build --platform ios --profile production`, `eas submit --platform ios`); install on a physical iPhone.
- [ ] Add `pnpm smoke:disconnect` and `pnpm smoke:prod`; they create sessions through the target project's admin API from the operator's machine only.

**Validation gate**

- [ ] **P1** On the TestFlight build, signing in with a real Google account completes, shows the agreement screen, and after Agree lands on Today (manual).
- [ ] **P1a** On the TestFlight build, Sign in with Apple completes once sharing the email and once hiding it; the hidden-email account's Profile shows the relay address (manual).
- [ ] **P1b** On the TestFlight build, deleting an account reached with Apple removes Drop from that Apple ID's Sign in with Apple list within 24 hours (manual, in the Apple ID's Sign in with Apple settings).
- [ ] **P1c** `pnpm smoke:disconnect` against the Preview deployment disconnects after the first reply delta and after an analysis request, then polls until the whole reply and the analysis are saved.
- [ ] **P1d** On both hosted Auth projects, a sign-up request with the public key by email, phone or anonymously is refused.
- [ ] **P3** `pnpm smoke:prod` on production agrees, creates a drop, receives a real streamed coach reply, with 3 drops creates a real analysis, then deletes the account and confirms its token gets 401.
- [ ] **P4** `GET /api/v1/health` returns 200 on production, and the Vercel logs for the smoke contain no journal text.
- [ ] **P5** `pnpm metric:return` runs against production and prints a number or 'no cohort yet'.
- [ ] **V3** The production `/privacy` URL returns 200 without credentials.
- [ ] **P7** The production deployment on Hobby lists both daily cron jobs 12 hours apart, and on two consecutive days the Vercel logs show each job route answering 200 within its scheduled hour.

### Phase 10 - App Store submission

Starts only when gates S0a and S0b pass.

- [ ] Luke supplies the public support contact (Q26); add the contact section to the privacy page and set the agreed Support URL. The contact enters the repo only in this phase.
- [ ] Settle the FR-6.j path: keep Hobby if D6 and P7 have passed; otherwise move the Vercel project to Pro and replace the two daily jobs with one hourly job.
- [ ] Listing: name, description, keywords, app icon, screenshots for the sizes App Store Connect requires, the privacy policy URL (production `/privacy`), the Support URL (Q26), age rating.
- [ ] App Privacy answers from the Phase 6 inventory: Email Address, User ID and Other User Content, linked to the user, not used for tracking, purpose App Functionality.
- [ ] Export compliance: the app uses only standard HTTPS; set `ITSAppUsesNonExemptEncryption` to false.
- [ ] Review notes: sign in with Apple or Google, the agreement screen, and where deletion lives.
- [ ] Choose manual release, then submit the TestFlight build for review.

**Validation gate**

- [ ] **S0a** Before submission: the production `/privacy` page has a contact section with the contact Luke supplied (Q26), and the App Store Connect Support URL returns 200.
- [ ] **S0b** Before submission: either D6 and P7 have passed on Hobby, so revocation retries are never more than 12 h 59 min apart, or `vercel inspect --json` and the Vercel dashboard show the project on Pro with an hourly revocation job.
- [ ] **S1** App Store Connect shows the build approved by App Review (Pending Developer Release), with the date recorded in the PR.
- [ ] **S2** A table in the PR pairs each App Privacy answer with the privacy page sentence that states it; no answer lacks a sentence and no collected item on the page lacks an answer; the listing's privacy policy URL is the production `/privacy`.

### Phase 11 - Release and Replit shutdown

- [ ] Set `RELEASE_DATE` in production to the release day and redeploy before releasing.
- [ ] Release on that day.
- [ ] Human: confirm the archive from Phase 1 exists, then stop the Replit deployment the same day and delete its secrets.

**Validation gate**

- [ ] **P2** The hosted questions table matches the Replit export row for row, in export order.
- [ ] **P6** On the release date, `GET /today` on production returns question 1 of the export, the App Store listing is live, and the Replit URL no longer serves the app (human-confirmed).
- [ ] **E2r** Gate E2 passes again on the two newest major iOS versions as of the release date.

### Phase 12 - Remove the old app and document

- [ ] Delete everything from the old app: `server/`, `client/`, `shared/`, `lib/`, `types/`, `tests/`, `migrations/`, `scripts/`, `attached_assets/`, `.cursor/`, `.replit`, `replit.md`, `generated-icon.png`, `vite.config.ts`, `drizzle.config.ts`, `jest.config*.ts`, `jest.config.simple.js`, `tsconfig.test.json`, `postcss.config.js`, `components.json`, `tailwind.config.ts`, the root `tsconfig.json`, `package.json` and `package-lock.json` where the workspace replaced them, and the completed files under `tasks/`.
- [ ] Write `README.md` and `AGENTS.md`: setup, commands, env vars, test strategy, e2e location (Q16), deploy, TestFlight and release steps, and the `packages/core` import rule.

**Validation gate**

- [ ] **G10** `git grep -il replit -- . ':!plans' ':!docs/prd'` returns nothing. Mutant: re-add `.replit`; the check must fail.
- [ ] **G11** `pnpm install --frozen-lockfile && pnpm typecheck && pnpm lint && pnpm test && pnpm test:integration && pnpm build` pass on a clean checkout and in CI, and `pnpm test:e2e:ios` passes where Q16 decides.
- [ ] **G12** A clean clone following only `README.md` reaches the app running on the simulator against a local API.

## Proof of work

- **Idioms.** This is a rebuild, so behavior gets plain assertions on observable results. Every negative, security or absence claim carries its named mutant in the gate line, and the test must be watched failing under it. No failing-test-first claims: no bug is fixed against the base branch.
- **Suites that must be green:** `pnpm typecheck`, `pnpm lint`, `pnpm test` (core unit tests and app component tests), `pnpm test:integration` (API handlers against local Supabase), `pnpm test:e2e:ios` (Maestro on the iOS simulator, Q15, Q16), `pnpm build`.
- **Real dependencies.** Supabase is real in every integration and e2e test (local stack). The model and Apple's REST API are stubbed in CI because they are nondeterministic, billed or need real accounts; P1c and P3 exercise the real model on Vercel, and one opt-in local test runs when `ANTHROPIC_API_KEY` is set. Real Apple and Google sign-in run only on an installed build (P1, P1a), as the PRD requires.
- **Old suite.** The Jest suite is deleted, not kept green.
- **PR evidence.** Example JSON for every `/api/v1` endpoint from the running API with one-line field semantics; the U1 GIF on the `qa-assets` branch (the repo is public); the Maestro report; the mutant list with the observed failure for each.

## Requirements coverage

PRD version 9ddb261.
73 live ids (FR-1.a to FR-1.l, FR-2.a to FR-2.p, FR-3.a to FR-3.d, FR-4.a to FR-4.k, FR-5.a to FR-5.k, FR-6.a to FR-6.j, C-1 to C-9), all covered.
Gate text is copied verbatim from the phases.

| PRD id | Requirement (short) | Phase | Gate line that proves it | Proof idiom |
|---|---|---|---|---|
| FR-1.a | Today shows question, date, place to write | 5, 7 | **B1** A person with no drops, and a person whose latest drop date is before the current date, each get today's question, today's date and can-write true; a person whose current date is the same as, or before, their latest drop's date gets the done state with that drop's id.<br>**U1** e2e, fresh person and a returning person whose latest drop is on an earlier date: Today shows the question, the date and a place to write; submitting lands in the conversation with the question and drop above the messages; the opening reply appears with no input from the person, part of it is visible before it completes, and the final text equals the saved reply. | plain assertion |
| FR-1.b | Today is the device zone's date; dates are kept | 5 | **B2** With the clock fixed, `Pacific/Auckland` and `America/Los_Angeles` each resolve to their own calendar date; two people on the same date get the same question; a drop, a message and an analysis each keep the date of the request that created them when later read from another zone. | plain assertion |
| FR-1.c | Exported questions, fixed order from release date | 5, 11 | **B3** With release date R and a list of n questions: R shows question 1, R+1 question 2, R+n question 1, R-1 question n; none of these reads changes any row.<br>**P2** The hosted questions table matches the Replit export row for row, in export order.<br>**P6** On the release date, `GET /today` on production returns question 1 of the export, the App Store listing is live, and the Replit URL no longer serves the app (human-confirmed). | plain assertion |
| FR-1.d | Empty drop refused | 5, 7 | **B4** Drop text: empty and whitespace-only return 400 and store nothing; 5,001 characters returns 400 naming the limit; 5,000 is accepted. Mutant for each: remove the check; its case must fail.<br>**U5b** e2e: submitting an empty drop keeps the question and the writing area on screen; a drop over 5,000 characters shows a message stating the limit; a message over 2,000 characters cannot be sent and the limit is shown. | mutation: remove each check; plain assertion |
| FR-1.e | 5,000 character limit | 5, 7 | **B4** Drop text: empty and whitespace-only return 400 and store nothing; 5,001 characters returns 400 naming the limit; 5,000 is accepted. Mutant for each: remove the check; its case must fail.<br>**U5b** e2e: submitting an empty drop keeps the question and the writing area on screen; a drop over 5,000 characters shows a message stating the limit; a message over 2,000 characters cannot be sent and the limit is shown. | mutation: remove each check; plain assertion |
| FR-1.f | Submit lands in the conversation | 7 | **U1** e2e, fresh person and a returning person whose latest drop is on an earlier date: Today shows the question, the date and a place to write; submitting lands in the conversation with the question and drop above the messages; the opening reply appears with no input from the person, part of it is visible before it completes, and the final text equals the saved reply. | plain assertion |
| FR-1.g | Done state | 5, 7 | **B1** A person with no drops, and a person whose latest drop date is before the current date, each get today's question, today's date and can-write true; a person whose current date is the same as, or before, their latest drop's date gets the done state with that drop's id.<br>**U3** e2e: a person with a drop for the current date, and one whose zone puts them on a date before their latest drop, each see the done message, a control that opens their latest drop's conversation, a control to the Feed, and no place to write. | plain assertion |
| FR-1.h | One drop per date | 5 | **B5** A second drop for the same date returns 409, two simultaneous creates yield one drop, and a duplicate row inserted directly, bypassing the API, is refused by the database. Mutant: drop the unique index; the direct-insert case must fail. | mutation: drop the unique index |
| FR-1.i | Failed submit keeps text, no duplicate | 5, 7 | **B6c** A create repeated with the same `Idempotency-Key` returns the same drop and leaves one row, including when the first response was never delivered; person B sending person A's key gets their own result, never A's drop.<br>**U4** e2e: with the create request forced to fail, the text stays on screen and retrying creates exactly one drop; the same holds when the server saved the drop but the response was dropped. | plain assertion |
| FR-1.j | Only the current date, never on or before the latest | 5 | **B6** A date supplied in the request body is ignored; a create whose zone-derived date is the same as, or earlier than, the latest drop's date returns 409; two simultaneous creates from different zones yield one drop. Mutants: remove the latest-date comparison; remove the per-person lock; the matching case must fail. | mutation: remove the date comparison; remove the lock |
| FR-1.k | Date change while writing saves nothing | 5, 7 | **B6b** A create carrying the question shown before midnight, sent after the derived date has moved on, returns 409 `day_changed` and stores nothing. Mutant: remove the question precondition; the test must fail.<br>**U5** e2e: with the clock moved past midnight while writing, submitting saves nothing, the text stays, the day-changed message shows and the new date's question is displayed. | mutation: remove the question precondition; plain assertion |
| FR-1.l | Foreground and date change refresh Today | 5, 7 | **B6d** `GET /today` returns `seconds_until_next_date` equal to the seconds from the application clock to the next local midnight in the request's zone, including across a daylight-saving change in `America/Los_Angeles`.<br>**U19** e2e: with unsent text on Today, the clock moved past midnight while the app is open keeps the text, shows the day-changed message and the new question; the same after the app is sent to the background and brought back; with a drop for the new date created by another session while the app is in the background, returning shows the done state and the text is gone. Mutant: remove the foreground refresh; the background case must fail. | plain assertion; mutation: remove the foreground refresh |
| FR-2.a | Question, drop and messages in order | 7 | **U1** e2e, fresh person and a returning person whose latest drop is on an earlier date: Today shows the question, the date and a place to write; submitting lands in the conversation with the question and drop above the messages; the opening reply appears with no input from the person, part of it is visible before it completes, and the final text equals the saved reply.<br>**U9** e2e: opening a drop from the Feed shows its conversation with the seeded messages in the order they were sent, and one with exchanges left accepts a message. | plain assertion |
| FR-2.b | Opening reply appears unprompted | 7 | **U1** e2e, fresh person and a returning person whose latest drop is on an earlier date: Today shows the question, the date and a place to write; submitting lands in the conversation with the question and drop above the messages; the opening reply appears with no input from the person, part of it is visible before it completes, and the final text equals the saved reply. | plain assertion |
| FR-2.c | Reply visible before complete; saved equals shown | 2, 7 | **G6** The stream parser, fed a body split mid-event and mid multi-byte character, yields the deltas in order and exactly one terminal event; a body that ends without a terminal event yields an error.<br>**U1** e2e, fresh person and a returning person whose latest drop is on an earlier date: Today shows the question, the date and a place to write; submitting lands in the conversation with the question and drop above the messages; the opening reply appears with no input from the person, part of it is visible before it completes, and the final text equals the saved reply. | plain assertion |
| FR-2.d | Reply built from question, drop, earlier messages | 5 | **B7** For the opening reply and each later reply, the scripted model receives the question, the drop and every earlier saved message of that conversation in order, and no text from a second seeded conversation. Mutant: leave the drop out of the context; the test must fail. | mutation: omit the drop from context |
| FR-2.e | 7 exchanges; opening reply is not one | 5 | **B8** After the opening reply exchanges used is 0; it equals the count of person messages with a saved reply; the 7th exchange succeeds; an 8th message returns 409 and stores nothing. Mutant: remove the limit check; the test must fail. | mutation: remove the limit check |
| FR-2.f | Counter of exchanges used | 7 | **U2** e2e: the counter reads n of 7 and rises only when a reply is saved; a conversation seeded at 7 shows the complete state and no place to write. | plain assertion |
| FR-2.g | Complete after 7; further message refused | 5, 7 | **B8** After the opening reply exchanges used is 0; it equals the count of person messages with a saved reply; the 7th exchange succeeds; an 8th message returns 409 and stores nothing. Mutant: remove the limit check; the test must fail.<br>**U2** e2e: the counter reads n of 7 and rises only when a reply is saved; a conversation seeded at 7 shows the complete state and no place to write. | mutation: remove the limit check; plain assertion |
| FR-2.h | Warn on 6th, close on 7th | 5 | **B9** The model request for exchange 6 contains the one-message-left instruction, for exchange 7 the close-and-summarize instruction, and for exchanges 1 to 5 neither. | plain assertion |
| FR-2.i | Message empty or over 2,000 refused | 5, 7 | **B10** Message text: empty, whitespace-only and 2,001 characters return 400; 2,000 is accepted. Mutant: remove the check; the test must fail.<br>**U5b** e2e: submitting an empty drop keeps the question and the writing area on screen; a drop over 5,000 characters shows a message stating the limit; a message over 2,000 characters cannot be sent and the limit is shown. | mutation: remove the check; plain assertion |
| FR-2.j | Failed reply shows error and retry | 7 | **U6** e2e: a failed opening reply and a failed later reply each show an error and a retry control, and retry succeeds; reopening a conversation whose reply is in progress shows a waiting indicator and no place to write, then the reply when it lands; a drop whose opening reply never started gets it on opening the conversation; stopping the app mid-reply and relaunching shows the whole reply saved. | plain assertion |
| FR-2.k | Message saved once; one reply per message | 5 | **B11** A scripted model error ends the stream with an `error` event (or an error status when nothing was sent), leaves the person's message saved once and no coach message; three retries still leave one person message and each asks for a reply to it; exchanges used is unchanged until a reply is saved; a transient model error before any text is sent is retried without duplicated text, and one after text has been sent is not retried.<br>**B12** Two overlapping reply attempts for one message, and for one drop's opening reply, save exactly one coach reply with exactly one model call; a duplicate coach reply inserted directly is refused by the database; a reply request for a target that already has a saved reply returns 409 with no model call. Mutants: remove the reply claim (the one-model-call case must fail); drop each partial unique index in R8 (the direct-insert case must fail). | plain assertion; mutation: remove the reply claim; drop each index |
| FR-2.l | Reply whole or nothing; finishes after close; 2 minute limit | 5, 7, 9 | **B13** A stream aborted midway saves no coach message; a client disconnect mid-stream still ends with the whole reply saved; with the clock advanced past 2 minutes the attempt reads as failed, its late completion is discarded, and a retry is accepted at once after any failure.<br>**U6** e2e: a failed opening reply and a failed later reply each show an error and a retry control, and retry succeeds; reopening a conversation whose reply is in progress shows a waiting indicator and no place to write, then the reply when it lands; a drop whose opening reply never started gets it on opening the conversation; stopping the app mid-reply and relaunching shows the whole reply saved.<br>**P1c** `pnpm smoke:disconnect` against the Preview deployment disconnects after the first reply delta and after an analysis request, then polls until the whole reply and the analysis are saved. | plain assertion |
| FR-2.m | No new message while a reply is pending | 5 | **B14** While a message or the drop has no saved reply, a new message returns 409, including from a second session; two simultaneous messages on one conversation save one. Mutants: remove the pending check; remove the row lock; the matching case must fail. | mutation: remove the pending check; remove the row lock |
| FR-2.n | Continue on a later day | 5 | **B15** With the clock advanced 3 days, a conversation with exchanges left accepts a message and gets a reply. | plain assertion |
| FR-2.o | Person cannot save a coach message | 5 | **B16** A message body carrying a role or from-user field is still saved as the person's message. Mutant: read the role from the body; the test must fail. | mutation: read role from the body |
| FR-2.p | Ways back; tab bar visible | 7 | **U7** e2e: a conversation offers a way to Today and to the Feed, and the tab bar is visible while the keyboard is closed. | plain assertion |
| FR-3.a | Feed newest first | 7 | **U8** e2e: the Feed lists the person's drops newest first, each with date, question and text; with 31 drops seeded, scrolling reaches all 31. | plain assertion |
| FR-3.b | Open and continue from the Feed | 7 | **U9** e2e: opening a drop from the Feed shows its conversation with the seeded messages in the order they were sent, and one with exchanges left accepts a message. | plain assertion |
| FR-3.c | Feed empty state | 7 | **U10** e2e: a person with no drops sees the Feed's empty-state message and a control to Today. | plain assertion |
| FR-3.d | Not-found state, including another person's item | 5, 7 | **B17** One table-driven test: for every route in the route table that takes an id, person B gets a 404 identical to a nonexistent id, B's feed, today, analysis list and analysis status contain nothing of A's, and B's writes to A's drop store nothing and make no model call even when A's own request would get 409. Mutant, applied per route: drop the user filter from that route's query; its case must fail.<br>**U11** e2e: a nonexistent conversation link and another person's conversation link show not-found with a control to the Feed; the same for an analysis link with a control to the analysis list. | mutation: drop the user filter; plain assertion |
| FR-4.a | A drop is in at most one analysis | 5 | **B18** With 2 unanalyzed drops the count reads 2 of 3 and a request returns 409; with 3 it is accepted; across two successive analyses no drop appears in both. Mutant: remove the threshold check; the test must fail. | mutation: remove the threshold check |
| FR-4.b | Under 3: progress, no request | 5, 7 | **B18** With 2 unanalyzed drops the count reads 2 of 3 and a request returns 409; with 3 it is accepted; across two successive analyses no drop appears in both. Mutant: remove the threshold check; the test must fail.<br>**U14** e2e: with no analyses, Insights shows the empty-state message with progress n of 3 and no request control under 3 drops, and the request control at 3. | mutation: remove the threshold check; plain assertion |
| FR-4.c | Covers the 10 most recent, as at request start | 5 | **B19** With 12 unanalyzed drops the model request holds the 10 most recent, each with its question and conversation as at request start; a message and a drop added during generation are absent; afterwards the unanalyzed count is 3 (2 beyond the 10 plus the 1 created during generation). | plain assertion |
| FR-4.d | Generating indicator; opens when saved | 7 | **U12** e2e: requesting an analysis shows a generating indicator and a disabled request control until it is saved, then the full analysis is displayed with no further action; a forced failure shows an error and a retry; a second session shows it generating; returning after a timed-out request shows the request control; stopping the app during generation and relaunching shows it generating or saved. | plain assertion |
| FR-4.e | Saved only with summary, body, 3 to 5 points | 5 | **B20** Scripted outputs with no summary, no body, 2 key points and 6 key points each save nothing, leave the status reading failed and the unanalyzed count unchanged; 3 and 5 key points are saved. | plain assertion |
| FR-4.f | Failure saves nothing; 5 minute limit | 5, 7 | **B20** Scripted outputs with no summary, no body, 2 key points and 6 key points each save nothing, leave the status reading failed and the unanalyzed count unchanged; 3 and 5 key points are saved.<br>**B22** A client disconnect during generation still ends with the analysis saved; a second session reads it as generating, then saved; with the clock advanced past 5 minutes it reads as failed, its late completion is discarded, a new request is accepted, and the status then shows the request control.<br>**U12** e2e: requesting an analysis shows a generating indicator and a disabled request control until it is saved, then the full analysis is displayed with no further action; a forced failure shows an error and a retry; a second session shows it generating; returning after a timed-out request shows the request control; stopping the app during generation and relaunching shows it generating or saved. | plain assertion |
| FR-4.g | Unanalyzed count after saving | 5 | **B19** With 12 unanalyzed drops the model request holds the 10 most recent, each with its question and conversation as at request start; a message and a drop added during generation are absent; afterwards the unanalyzed count is 3 (2 beyond the 10 plus the 1 created during generation). | plain assertion |
| FR-4.h | Simultaneous requests give one analysis | 5 | **B21** Two simultaneous analysis requests by one person yield one analysis and one 409. Mutant: drop the one-generating-per-person constraint; the test must fail. | mutation: drop the one-generating constraint |
| FR-4.i | Finishes if the person leaves or closes the app | 5, 7, 9 | **B22** A client disconnect during generation still ends with the analysis saved; a second session reads it as generating, then saved; with the clock advanced past 5 minutes it reads as failed, its late completion is discarded, a new request is accepted, and the status then shows the request control.<br>**U12** e2e: requesting an analysis shows a generating indicator and a disabled request control until it is saved, then the full analysis is displayed with no further action; a forced failure shows an error and a retry; a second session shows it generating; returning after a timed-out request shows the request control; stopping the app during generation and relaunching shows it generating or saved.<br>**P1c** `pnpm smoke:disconnect` against the Preview deployment disconnects after the first reply delta and after an analysis request, then polls until the whole reply and the analysis are saved. | plain assertion |
| FR-4.j | List and open analyses | 7 | **U13** e2e: Insights lists analyses newest first, each with its saved date and summary; one opens in full and offers a way back to the list. | plain assertion |
| FR-4.k | Analysis empty state | 7 | **U14** e2e: with no analyses, Insights shows the empty-state message with progress n of 3 and no request control under 3 drops, and the request control at 3. | plain assertion |
| FR-5.a | Signed-out sees only sign-in, privacy, agreement | 4, 7 | **A6** One table-driven test: every `/api/v1` route in the route table except health returns 401 with no credentials, an expired token and a malformed token, and the scheduled-job routes also return 401 to a valid user token; re-run at the end of Phase 5 over the full table. Mutant: remove `requireUser` from one handler; the test must fail.<br>**A1** e2e: a signed-out app opening at Today, Feed, Insights, Profile, a conversation link and an analysis link shows sign-in each time, with only the privacy link reachable from it, and no seeded journal text. Mutant: remove the signed-in guard from one screen; the test must fail. | mutation: remove requireUser; remove the signed-in guard |
| FR-5.b | Sign in with Google | 9 | **P1** On the TestFlight build, signing in with a real Google account completes, shows the agreement screen, and after Agree lands on Today (manual). | manual check on an installed build (PRD) |
| FR-5.c | First agreed sign-in creates the account | 4 | **K1** A brand-new identity's `GET /me` reports `agreed` false; after `POST /consent` its first data request succeeds with an empty feed, with no other step. | plain assertion |
| FR-5.d | Cancelled or failed Apple or Google step | 7 | **A4** Component test: with the Apple module and the Google module each made to report a cancel and then an error, the sign-in screen shows the did-not-complete message, stores no session and calls `signInWithIdToken` never; a failed Apple code post signs out and shows the same message. Mutant: ignore the cancel result and continue sign-in; the test must fail. | mutation: ignore the cancel result |
| FR-5.e | Lands on Today after sign-in and after agreeing | 7, 9 | **A2** e2e: an app launched with an injected session of an agreed account lands on Today.<br>**K5** e2e: a new identity sees the agreement screen naming Anthropic and cannot reach Today; Agree lands on Today; for a second new identity, Decline lands on sign-in and the API then holds no auth user for it; for a third, stopping the app on the agreement screen and relaunching shows sign-in and the API holds no auth user for it. Mutant: route an unagreed session to Today; the test must fail.<br>**P1** On the TestFlight build, signing in with a real Google account completes, shows the agreement screen, and after Agree lands on Today (manual). | plain assertion |
| FR-5.f | Stays signed in; reinstall signs in again; account kept | 7 | **A5** e2e: an app relaunched after being stopped is still signed in; after uninstalling and reinstalling the app it shows sign-in, and signing in again as the same identity shows the earlier drops. Mutant: remove the first-launch Keychain clear; the reinstall case must fail. | mutation: remove the first-launch Keychain clear |
| FR-5.g | Sign in with Apple, including hidden email | 9 | **P1a** On the TestFlight build, Sign in with Apple completes once sharing the email and once hiding it; the hidden-email account's Profile shows the relay address (manual). | manual check on an installed build (PRD) |
| FR-5.h | Same verified email is one account; hidden email is its own | 4 | **A11** On the test Auth server: ID tokens from two stub issuers with the same verified email reach one user id and one account; a token with that email and `email_verified` false gets a new user id; a token with a relay-style address reaches its own user id. Mutant: turn email confirmation off in the test Auth config; the unverified case must then link and the test fail. | mutation: turn email confirmation off |
| FR-5.i | Sign-in links to the privacy policy | 7 | **A12** e2e: tapping the privacy link on sign-in, and on Profile, opens the privacy page and returning shows the screen it came from. | plain assertion |
| FR-5.j | Agreement before Today; decline keeps nothing; server refuses unagreed | 4, 7 | **K2** `POST /consent/decline` by an unagreed identity leaves no row for it in `auth.users` or `auth.identities` and queues its Apple token; its next sign-in gets a new user id with `agreed` false; decline by an agreed account returns 409 and changes nothing. Mutant: skip the agreed check; the 409 case must fail.<br>**K3** For an identity that has not agreed, every data route in the route table (today, drops, drop create, reply, message create, analyses, analysis request, analysis status) returns 403 `consent_required`, stores nothing and makes no model call. Mutant, applied per route: remove the agreement check from that route; its case must fail.<br>**K4** With the clock advanced past the Q23 window, the sweep erases unagreed identities older than it and leaves agreed accounts and younger unagreed identities; without `CRON_SECRET` it returns 401. Mutant: drop the unagreed filter from the sweep; the test must fail.<br>**K5** e2e: a new identity sees the agreement screen naming Anthropic and cannot reach Today; Agree lands on Today; for a second new identity, Decline lands on sign-in and the API then holds no auth user for it; for a third, stopping the app on the agreement screen and relaunching shows sign-in and the API holds no auth user for it. Mutant: route an unagreed session to Today; the test must fail.<br>**D6** With a revocation and an expired unagreed identity pending: an authenticated request by another person more than 10 minutes after the last run triggers one run that revokes the row and sweeps the identity; 20 simultaneous requests start exactly one run; a request within 10 minutes of a run starts none. Mutant: remove the lease; the simultaneous case must fail. | mutation: skip the agreed check; remove the agreement check per route; drop the unagreed filter; route an unagreed session to Today; mutation: remove the lease |
| FR-5.k | Apple revoked in settings signs out by next launch | 7 | **A13** Component test: at launch with an Apple-reached session, a credential state of REVOKED or NOT_FOUND signs out and shows sign-in, AUTHORIZED keeps the session, and the revoke listener firing signs out. Mutant: skip the launch check; the test must fail. | mutation: skip the launch check |
| FR-6.a | Profile shows the email, relay address for hidden email | 7 | **A7** e2e: Profile shows the signed-in account's email, including a seeded relay address for an Apple hidden-email identity, and contains no editable field. Mutant: add a text field to Profile; the test must fail. | plain assertion |
| FR-6.b | Sign out | 4, 7 | **A8** After sign-out the old bearer token gets 401. Mutants: skip session revocation; verify the token locally instead of with the Auth server; the test must fail under each.<br>**U18** e2e: signing out from Profile shows sign-in, and opening Today, Feed, Insights, Profile, a conversation link and an analysis link afterwards each show sign-in. | mutation: skip revocation; verify locally; plain assertion |
| FR-6.c | No editable fields | 7 | **A7** e2e: Profile shows the signed-in account's email, including a seeded relay address for an Apple hidden-email identity, and contains no editable field. Mutant: add a text field to Profile; the test must fail. | mutation: add a text field to Profile |
| FR-6.d | Deletion with confirmation erases everything; new sign-in is new | 3, 4, 7 | **D0** The erase function on a person with an account, an Apple token, drops, messages, analyses and `analysis_drops` leaves no row for that user id in any public table or in `auth.users`, `auth.identities` and `auth.sessions`; `apple_revocations` gains their token; a second person's rows are untouched. Mutant: remove `on delete cascade` from `messages.drop_id`; the test must fail.<br>**D1** `DELETE /account` on an account with drops, messages, analyses and an Apple token returns 204 and leaves no row for that user id in any public table or in `auth.users`, `auth.identities` and `auth.sessions`; a later sign-in with either identity that reached it gets a new user id, `agreed` false and, after agreeing, an empty feed. Mutant: remove `on delete cascade` from `analyses.user_id`; the test must fail.<br>**U20** e2e: Profile's delete control shows a confirmation saying every drop, conversation and analysis is erased permanently and cannot be recovered; cancelling leaves the feed and analyses unchanged; confirming shows sign-in and the API holds no rows for the user; with deletion forced to fail, an error and a retry show, the person stays signed in, and retry succeeds. Mutant: send the delete request before the confirmation; the cancel case must fail. | mutation: remove a cascade; plain assertion |
| FR-6.e | Not confirming keeps everything | 7 | **U20** e2e: Profile's delete control shows a confirmation saying every drop, conversation and analysis is erased permanently and cannot be recovered; cancelling leaves the feed and analyses unchanged; confirming shows sign-in and the API holds no rows for the user; with deletion forced to fail, an error and a retry show, the person stays signed in, and retry succeeds. Mutant: send the delete request before the confirmation; the cancel case must fail. | mutation: send the delete before confirmation |
| FR-6.f | Profile links to the privacy policy | 7 | **A12** e2e: tapping the privacy link on sign-in, and on Profile, opens the privacy page and returning shows the screen it came from. | plain assertion |
| FR-6.g | Public privacy policy page with required contents | 6, 9 | **V1** On a Preview deployment, `GET /privacy` with no credentials returns 200 with an HTML content type, and an automated check finds a section for each of: what is collected and how, uses, third parties naming Anthropic, Supabase, Vercel, Apple and Google, retention, account deletion.<br>**V3** The production `/privacy` URL returns 200 without credentials. | plain assertion |
| FR-6.h | In-flight work discarded; deletion all or nothing | 4, 7 | **D2** Deleting the account while a reply stream and an analysis generation are in flight: after both scripted streams finish, no row exists for that user id in any table, and captured logs contain no seeded journal text. Mutant: make the reply save an insert without the claim check and drop the `messages.drop_id` foreign key; the test must fail.<br>**D3** With a fault injected after the Apple token is queued and before commit, `DELETE /account` returns 5xx `deletion_failed`, every row is unchanged, the queue holds nothing new, and the session still works; a retry then succeeds. Mutant: delete the person's rows in a transaction committed before the auth user is deleted; the test must fail.<br>**U20** e2e: Profile's delete control shows a confirmation saying every drop, conversation and analysis is erased permanently and cannot be recovered; cancelling leaves the feed and analyses unchanged; confirming shows sign-in and the API holds no rows for the user; with deletion forced to fail, an error and a retry show, the person stays signed in, and retry succeeds. Mutant: send the delete request before the confirmation; the cancel case must fail. | mutation: save without the claim check and foreign key; split the transaction |
| FR-6.i | Other devices return to sign-in | 4, 7 | **D4** After deletion from one session, a second session of the same account gets 401 on every route in the route table. Mutant: verify the token locally (signature and expiry only); the test must fail.<br>**U22** e2e: with the account deleted through a second session, the app's next request shows sign-in. | mutation: verify the token locally; plain assertion |
| FR-6.j | Apple ID no longer lists Drop; erasure independent; within 24 hours | 4, 9, 10 | **D5** After deleting an Apple-reached account, the stub Apple revoke endpoint receives the stored refresh token with a client secret signed by the configured key; with the stub failing every attempt, the account is still erased, the deletion request made 4 attempts in total, and the queue row stays; the retry job then revokes it and deletes the row. Mutant: call revoke inside the erase transaction and fail it; the erasure case must fail.<br>**P1b** On the TestFlight build, deleting an account reached with Apple removes Drop from that Apple ID's Sign in with Apple list within 24 hours (manual, in the Apple ID's Sign in with Apple settings).<br>**D6** With a revocation and an expired unagreed identity pending: an authenticated request by another person more than 10 minutes after the last run triggers one run that revokes the row and sweeps the identity; 20 simultaneous requests start exactly one run; a request within 10 minutes of a run starts none. Mutant: remove the lease; the simultaneous case must fail.<br>**S0b** Before submission: either D6 and P7 have passed on Hobby, so revocation retries are never more than 12 h 59 min apart, or `vercel inspect --json` and the Vercel dashboard show the project on Pro with an hourly revocation job. | mutation: revoke inside the erase transaction; manual check on an installed build (PRD); mutation: remove the lease; precondition check |
| C-1 | Private to the person; other's item equals nonexistent | 5 | **B17** One table-driven test: for every route in the route table that takes an id, person B gets a 404 identical to a nonexistent id, B's feed, today, analysis list and analysis status contain nothing of A's, and B's writes to A's drop store nothing and make no model call even when A's own request would get 409. Mutant, applied per route: drop the user filter from that route's query; its case must fail. | mutation: drop the user filter |
| C-2 | No journal text in logs or analytics | 5, 7 | **B23** Captured logs for a full drop, conversation and analysis flow and for a forced database failure and a forced model error, contain none of the seeded drop, message or analysis strings, as do the 5xx bodies. Mutants: log one response body; log a caught error object; the test must fail under each.<br>**U23** The app's resolved dependency tree contains no analytics or crash-reporting SDK from a checked-in deny list, and the release iOS bundle exported with the production profile contains no e2e session-injection code. Mutants: add an analytics package; import the e2e module unconditionally; the check must fail under each. | mutation: log a response body; add an analytics package |
| C-3 | Fits 375 to 440 pt, safe areas, controls above keyboard | 8 | **E1** On the 375 pt and 440 pt simulators, every screen's visible elements lie within the screen width and the safe area, and on Today and the conversation with the keyboard up, the text field and its submit or send control lie above the keyboard. Mutant: remove the safe-area padding from the shared screen container; the check must fail. | mutation: remove the safe-area padding |
| C-4 | Limits hold for any client | 5 | **B24** Gates B4, B5, B6, B6b, B8, B10, B14, B16, B18, B21 and K3 call the API directly with no app in the loop.<br>**K3** For an identity that has not agreed, every data route in the route table (today, drops, drop create, reply, message create, analyses, analysis request, analysis status) returns 403 `consent_required`, stores nothing and makes no model call. Mutant, applied per route: remove the agreement check from that route; its case must fail. | plain assertion; mutation: remove the agreement check per route |
| C-5 | English only | 7 | **U17** The built app declares English as its only localization and no screen contains a language control. Mutant: add a second localization; the check must fail. | mutation: add a second localization |
| C-6 | Flows completable by a client other than the iPhone app | 5 | **B0** Every Phase 5 integration test authenticates with a bearer token of an agreed account, and together they complete drop, conversation, feed, analysis, the Profile email, sign-out and account deletion through `packages/api-client` in Node, outside the iPhone app. | plain assertion |
| C-7 | Load failure shows error with retry | 7 | **U15** e2e: with the data request forced to fail, Today, a conversation, the Feed, Insights, an analysis and Profile each show an error with a retry, not an empty, done or not-found state. Mutant: return an empty list on error; the test must fail. | mutation: return empty on error |
| C-8 | Every flow on the two newest major iOS versions | 8, 9, 11 | **E2** The full Maestro suite passes on the iOS 27 and iOS 26 runtimes.<br>**E2r** Gate E2 passes again on the two newest major iOS versions as of the release date.<br>**P1** On the TestFlight build, signing in with a real Google account completes, shows the agreement screen, and after Agree lands on Today (manual). | plain assertion |
| C-9 | Accepted by App Review; listing privacy matches the page | 10 | **S1** App Store Connect shows the build approved by App Review (Pending Developer Release), with the date recorded in the PR.<br>**S2** A table in the PR pairs each App Privacy answer with the privacy page sentence that states it; no answer lacks a sentence and no collected item on the page lacks an answer; the listing's privacy policy URL is the production `/privacy`. | external result (App Review) and side-by-side check |
| Metric | 7-day return, and return after a first analysis, excluding deleted accounts | 5, 7 | **B27** A fixed seeded cohort gives the hand-computed 7-day return and return-after-first-analysis values exactly, grouped by week, including these boundary people: no message; first message on date 8; second drop on date 7 and on date 8; a drop on the analysis date and on date 8 after it; a person erased by the R29 path, who is absent from every count.<br>**M1** `pnpm metric:return` runs both checked-in queries against the database the e2e suite just wrote to and prints a number for each (the exact values are proven by B27). | plain assertion |

## Lane map (only if fanned out)

| Lane | Phases | One-line scope | Depends on / lands after | Dispatch issue (if any) | Status |
|---|---|---|---|---|---|
| - | - | - | - | - | - |

## Amendments

- **2026-12-13** (Claude, session 01KUT551Vqhevc1ar6jzpKaw): retargeted from a Next.js web app to a native iPhone app against PRD 9ddb261 (amending ed29ce0), per Luke's decisions Q8 to Q12. Added Sign in with Apple, the agreement gate, account deletion with Apple revocation, the privacy page, foreground and day-change refresh, the iOS e2e matrix, TestFlight, App Store submission and release-day Replit shutdown; removed the web UI and cookie sessions. Opened Q13 to Q27.
- **2026-12-13** (Claude, session 01KUT551Vqhevc1ar6jzpKaw): recorded Luke's decisions on Q13 to Q25 and Q27; Q26 deferred as a non-blocking input to Phase 10. Q22 (Hobby) added R33, D6, P7 and the Phase 10 preconditions S0a and S0b; Q27 added the D-U-N-S and Organization tasks to Phase 0; the privacy page's contact moved to Phase 10.

## Notes

**Design check:** pending against version 9ddb261.
It must be run by the PRD's approver (Luke) or a delegate who did not write this plan; its verdict is recorded here before the approval merge.

**Non-goals (PRD Out of scope, verbatim)**

**Not planned:**

- Carrying over existing accounts, drops, conversations or analyses.
- Editing or deleting a drop or a message.
- Answering a past date's question, skipping a question, or choosing a different one.
- People writing their own questions.
- Sharing or exporting drops, conversations or analyses.
- Working offline.
- A web version of Drop (decided 2026-12-13, Q11).
- An iPad layout; on iPad the iPhone app runs as is.
- A landscape layout; the app runs in portrait only.

**Later:**

- ~~The native iOS and Android app (why it waits: the web rebuild comes first; it is the next plan).~~ Struck 2026-12-13: iOS is now v1 (Q11).
- The Android app (why it waits: iOS first keeps store setup and device testing to one platform).
- Reminders by email or push (why it waits: first measure return without them; push needs the native app this version ships).
- Telling the person inside a conversation that an analysis is ready (why it waits: the Insights tab already shows progress; add it if analyses go unrequested).
- ~~Deleting an account and its data from inside the product.~~ Struck 2026-12-13: now FR-6.d, required for the App Store.
- A way to add or edit questions inside the product (why it waits: the list changes rarely; it is maintained as content for now).
- A display name, and the coach using it (why it waits: nothing uses a name today).
- Marking an analysis as a favorite (why it waits: nothing lists or filters by the mark; it returns with a favorites view).
- Sign-in by a code sent to email (why it waits: Drop has no domain to send email from).
- ~~Sign in with Apple.~~ Struck 2026-12-13: now FR-5.g (Q12).
- The evaluation system for coach quality in `tasks/prd-eval-system.md` (why it waits: separate initiative).

(The Q numbers inside these lines are the PRD's, not this plan's.)

**Enabling work beyond the PRD**

- Cost limits (R18, B25): failed replies do not count toward the 7, and sign-up is open, so retries would otherwise be an unbounded cost.
- Row Level Security with no public policies, environment validation, `GET /health`, the index checks (B26) and the CI workflow.
- Apple token storage, the revocation queue and its retry job (R30), and the unagreed-identity sweep (R20): the mechanisms FR-6.j and FR-5.j need.
- The model change to `claude-sonnet-5-5` (Q3) and the private database archive (Q6).
- App Store listing items the PRD does not name: Support URL (Q26), screenshots, age rating, export compliance.

**Accepted risk**

- A person who changes the reported time zone can create up to three consecutively dated drops within minutes and so unlock an analysis early. R6 still prevents two drops on one date and any backfill. This slightly inflates the return metric and is accepted.
- Google ID tokens carry no nonce (Q20), so a fresh token taken from the device could be replayed to sign in until it expires.
- Hobby scheduling (Q22): cron runs land anywhere in their hour, and the opportunistic trigger needs API traffic. Revocation misses 24 hours only if Apple refuses the 4 in-request attempts and every R33 run that day; an unagreed identity can outlive the 1-hour window by up to 12 h 59 min when there is no traffic. S0b keeps FR-6.j honest before submission.

**For the Android follow-on**

- Android reuses `apps/mobile`, `packages/core` and `packages/api-client`; Sign in with Apple is not native on Android and needs Supabase's browser OAuth flow there.

**Constraints**

- The repo is public; no secrets, emails or journal content in commits, fixtures or PR evidence.
- Not verified while writing: whether GitHub-hosted macOS runners can run Docker (Q16); whether the Supabase CLI can configure extra ID-token issuers (Q24); whether SQL deletion of `auth.users` behaves like the admin API (Q21, proven by D0); whether the Supabase session fits one Keychain value (Phase 7 task); whether Hobby accepts two daily cron jobs on the job routes (P7). No Xcode is installed on the planning machine, so no simulator command here has been run.
- The plan was written without running the existing test suite (dependencies not installed); nothing here depends on its state.
