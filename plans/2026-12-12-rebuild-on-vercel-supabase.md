# Rebuild Drop as a native iPhone app on Expo, Vercel and Supabase

> **Status:** In review
> **Tracking issue:** lukelin10/drop-v2#2 · **Created:** 2026-12-12 · **Last amended:** 2026-12-13 (see Amendments)
> **PRD:** [docs/prd/core-product.md](../docs/prd/core-product.md) · version 9ddb261
> **Home:** this plan and its PR (drop-v2 #3) are the source of truth until approved. A seed PR in `lukelin10/dropapp` (Q29) carries a copy before approval, at Luke's request; when Phase 2 starts, that copy is replaced with the approved version and later amendments happen in `dropapp`.
>
> Markers: `[ ]` idle · `[wip]` in progress · `[x]` done · `[f]` failed/blocked (always with a note)
>
> Question numbers (Q0, Q1, ...) are this plan's. The PRD's own questions are written "PRD Q11".
> Gate prefixes: G workspace, schema and repo · A sign-in and session · K agreement · D deletion · J scheduled jobs · B API rules · H hosted spike · V privacy page · U app behavior · E layout and iOS matrix · P hosted and TestFlight · S App Store · M metric.

## Purpose

Drop is a daily journaling app with an AI coach: answer one question a day, talk it through, and get an analysis of patterns after a few entries.
People who want to reflect regularly but face a blank page get one question, a coach that answers back, and a record they can reread.
Drop runs only on Replit and only in a browser, with its limits enforced only on screen.

This plan rebuilds it as an iPhone app on the App Store, backed by a small API on Vercel and Supabase for the database and sign-in, following the approved PRD.
The rules live once, on the server and in shared code, so a later Android app reuses them.

**Implications:** Drop becomes an iPhone app built in a new repository, `dropapp`; there is no web version, and the Replit web app stops on the App Store release date, after which drop-v2 is archived.
Sign-in is Sign in with Apple or Google; existing accounts and journal entries are not carried over, the question list is.
New: a one-time agreement to send writing to Anthropic's AI, account deletion in Profile, and a public privacy policy page.
The display name and analysis favorites are removed, and the app gets a new visual design.

## Problem

The product contract is the PRD.
The app as built cannot meet it: it is a browser app tied to Replit, its AI replies depend on a long-lived server, its rules live in the browser, and it has no consent step, account deletion or privacy policy, which the App Store requires.

Verified against drop-v2's tree on 2026-12-13 (no commit to `server/`, `client/`, `shared/`, `scripts/`, `tests/` or `package.json` since the plan's first commit):

**Web only, no App Store prerequisites**

- The client is a Vite React web app (`client/`, router `wouter` in `package.json`); `package.json` has no React Native or Expo dependency.
- `server/routes.ts` has no account deletion route and no consent step; `client/src` contains no privacy policy.

**Replit lock-in**

- Sign-in is Replit OIDC through Passport with Postgres-backed cookie sessions (`server/replitAuth.ts`); it throws at import without `REPLIT_DOMAINS`.
- Users are keyed by the Replit account id (`users.id` in `shared/schema.ts`, table `sessions_users`).
- The database driver is `@neondatabase/serverless` (`server/db.ts`); the Vite config loads `@replit/*` plugins and a hardcoded `replit.dev` host (`vite.config.ts`).
- The server binds port 5000 and serves the built client itself (`server/index.ts`, `server/vite.ts`); `.replit` deploys with `npm run build` and `npm run start` from the repo root.

**Not serverless-safe**

- AI replies are generated in `setTimeout` callbacks after the HTTP response is sent (`POST /api/messages` in `server/routes.ts`; `createDrop` in `server/DatabaseStorage.ts`).
- The client finds the reply by polling every 5 seconds plus a fixed 3 second wait (`client/src/hooks/useMessages.ts`).
- The duplicate-analysis guard and the LLM rate limiter are in-process variables (`ongoingAnalyses` in `server/services/analysisService.ts`; `lastRequestTime` in `server/services/analysisLLM.ts`).

**Rules a second client would have to copy or could bypass**

- The 7-exchange limit is enforced only in the browser and in the prompt (`MESSAGE_LIMIT` in `useMessages.ts`; system prompt in `server/services/anthropic.ts`). The API accepts unlimited messages.
- "Already answered today" is computed in the browser with a fixed UTC-7 offset (`hasAnsweredTodaysQuestion` in `client/src/hooks/useDrops.ts`), while the server picks the question by UTC day (`getDailyQuestion` in `DatabaseStorage.ts`).
- `GET /api/daily-question` writes to the database and only advances on days someone opens the app; it serves unused questions in id order, then the least recently used.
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
- API tests replace storage, auth and both LLM services with mocks (`tests/setup-server.ts`, `tests/api/*.test.ts`); `.github/workflows/integration-tests.yml` runs them.
- `README.md` holds only a title; `node_modules` is absent, so the existing suite was not run and its pass state is unknown.

## Solution

**The flows, in plain terms**

1. Sign in: a person taps Sign in with Apple or Continue with Google in the iPhone app; the system sheet appears and they return signed in. The same email through either reaches the same account.
2. Agreement: the first time, a screen says their drops and messages go to Anthropic's AI to write replies and analyses. Agree opens Today; decline or leaving signs them out and keeps nothing.
3. Daily drop: the person sees today's question for their local date and writes an answer. One drop per date; a missed day stays missed. Reopening the app, or midnight passing, refreshes Today.
4. Conversation: the coach's opening reply appears as it is written. The person gets 7 messages, each with a reply; the coach warns on the 6th and summarizes on the 7th, then the conversation is closed.
5. A failed reply shows an error and a retry. Nothing fake is saved, and the person cannot send something new until the reply arrives. Closing the app or losing the connection does not stop a reply; the app shows it when it lands. AI use is capped per person and per day to keep costs fixed; past a cap the reply fails the same way and works again the next day.
6. Feed: the person rereads past drops and can continue any conversation that has exchanges left.
7. Analysis: with 3 unanalyzed drops the person asks for an analysis of up to the 10 most recent. It finishes even if they close the app, and asking twice gives one.
8. Profile: the person sees their email, opens the privacy policy, signs out, or deletes the account. Deletion erases everything at once, signs out every device, and removes Drop from their Apple ID.
9. Privacy policy: anyone can read it on the web without the app.
10. Behind the scenes, twice a day and whenever the app is in use, the server finishes removing Drop from deleted Apple IDs and clears sign-ins that never agreed.
11. A later Android app performs the same flows through the same API.

**Shape**

- A new repository, `dropapp` (Q29), with pnpm workspaces (Q14): `apps/mobile` (Expo, React Native, TypeScript), `apps/api` (Hono on Vercel, Q13), `packages/core`, `packages/api-client`. It holds no Replit code from its first commit.
- The API is the only path to data. It serves `/api/v1` and the static privacy page at `/privacy` from one Vercel project (Q17). There is no web UI, and the Supabase Data API is off (R35).
- Every request carries a Supabase access token as `Authorization: Bearer`, checked by one `requireUser` function (R1).
- Business rules live in `packages/core` (pure TypeScript; no React Native, Expo, Hono or Node APIs): schemas, exchange counting, date and question-of-the-day functions, analysis selection, error codes, stream events.
- `packages/api-client` is a typed client over those schemas that takes a token provider and a `fetch`; the app passes `expo/fetch`, which streams response bodies on iOS.
- Data access is Drizzle against Supabase Postgres, server-only, through the transaction-mode pooler. SQL migrations are the schema's source of truth; Drizzle mirrors them (G9). Every multi-statement write is one transaction under the person's lock (R34).
- Supabase Auth owns identity: Apple and Google through native sign-in and `signInWithIdToken` (R28). An account exists once the person agrees (R20).
- The app's behavior is built and tested on plain screens first (Phase 7); the design system styles them once Luke approves it (Phase 8, Q7).
- drop-v2 is not changed: it keeps running as the Replit app until release day, then is archived read-only on GitHub (Phase 12).

**Alternatives that lost**

- Next.js web app first, native later: the PRD ships iOS first with no web version (PRD Q11); a web UI would be built and dropped.
- SwiftUI: the Android app would need a second UI codebase and could not import `packages/core`.
- Supabase only, with Edge Functions instead of a Vercel API: the API design, tests and background-completion model already target Vercel functions; moving them buys nothing for the app.
- Clients talk to Supabase directly with RLS policies: rules would move into SQL and each client.
- Browser OAuth for Google (`signInWithOAuth` in an auth session): a browser sheet showing the Supabase host instead of the native Google sheet (Q20).
- A join table linking drops to analyses: a nullable `drops.analysis_id` gives "at most one analysis per drop" by shape and one partial index for the unanalyzed read.
- An advisory lock as the analysis guard: replaced by a stored generating state, which a second device must be able to read anyway.
- Rebuilding inside drop-v2 beside the old app: Luke chose a fresh repository (Q29), so the two never share a root `package.json`.
- Vercel Pro for hourly jobs: Luke chose Hobby (Q22); R33 retries without waiting for cron where it can.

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
  App -->|api-client, bearer token, expo/fetch streaming| API["/api/v1 on Vercel Hobby (apps/api)"]
  Android["Android app (later)"] -.->|same api-client| API
  Web["Anyone with a browser"] -->|GET /privacy| Static["Static privacy page (same Vercel project)"]
  API -->|requireUser verifies token| SupaAuth
  API -->|Drizzle, pooler, per-person lock| PG["Supabase Postgres (RLS on, Data API off)"]
  API -->|streamed reply, waitUntil| Claude["Anthropic API"]
  API -->|code exchange, revoke| AppleREST["Apple REST API"]
  Cron["Vercel cron, 2 daily GETs"] -->|CRON_SECRET| API
  API -->|any signed-in request, 10-minute lease| API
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
    API-->>App: Stored encrypted, or failure: app signs out (Q25)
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
  App->>API: POST /drops/:id/messages (bearer, X-Time-Zone, Idempotency-Key)
  API->>DB: Person lock, check limit and pending, save message, claim reply
  API->>M: Stream request (question, drop, earlier messages)
  loop As text arrives
    M-->>API: Text
    API-->>App: delta event
  end
  Note over App,API: If the app closes or the connection drops, waitUntil keeps reading, and the app polls the pending state
  API->>DB: Person lock, save whole reply only if the claim is still its own and under 2 minutes old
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
  API->>DB: One transaction under the person lock: queue Apple token, delete the auth user (cascades)
  alt Fails
    DB-->>API: Rolled back, nothing erased
    API-->>App: 5xx deletion_failed
    App->>P: Error and retry, still signed in
  else Succeeds
    API-->>App: 204
    App->>P: Sign-in
    API->>AR: Revoke, up to 4 attempts in this request
    Note over API,AR: Still queued: retried at every R33 trigger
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
  ANALYSES ||--o{ DROPS : "analysis_id"
  ACCOUNTS {
    uuid user_id PK
    timestamptz agreed_at
    text agreement_version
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
    uuid claim_token
    timestamptz claimed_at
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
    int analysis_id FK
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
    uuid idempotency_key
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
    jsonb key_points
    date local_date
    date saved_local_date
    timestamptz started_at
    timestamptz saved_at
  }
  RATE_LIMITS {
    text key PK
    timestamptz window_start PK
    uuid user_id
    bigint amount
    bigint reserved
  }
  JOB_RUNS {
    serial id PK
    text job
    text trigger
    timestamptz started_at
    timestamptz finished_at
    text outcome
    text error_code
    int rows_done
    int oldest_pending_seconds
  }
  JOB_LEASE {
    text name PK
    timestamptz expires_at
  }
```

`APPLE_REVOCATIONS`, `JOB_RUNS` and `JOB_LEASE` have no user key by design: a queued token outlives the erased account until Apple confirms revocation, and job records hold no personal data.
`RATE_LIMITS.user_id` is null for global counters, so the erase path deletes a person's counters by `user_id`; there is no foreign key, because a counter written by a request still in flight during erasure may land after it and is pruned when its window expires.
`drops.analysis_id` references `analyses` with `on delete no action`: erasure removes both in one cascade, and nothing else deletes a saved analysis.

**Rules (each stated once; phases point here)**

| # | Rule | PRD |
|---|---|---|
| R1 | Every `/api/v1` route except `GET /health` and the job route requires `Authorization: Bearer` with a Supabase access token, verified with the Supabase Auth server on every request, never by decoding it locally; otherwise 401. A deleted account's token therefore fails at once. The job route requires `Authorization: Bearer <CRON_SECRET>` and refuses user tokens. Sign-out revokes the session server-side. | FR-5.a, FR-6.b, FR-6.i, C-6 |
| R2 | A person reads and writes only their own rows; another person's id returns the same 404 as a nonexistent one, before any other check. | C-1 |
| R3 | The routes that derive a date (today, drop create, message create, reply, analysis request) read the device's IANA time zone from an `X-Time-Zone` header and compute the date from the server clock in that zone; a missing or invalid zone is 400. No client-supplied date is read. The app sends the zone from `expo-localization`. | FR-1.b |
| R4 | A drop, a message and an analysis each store the date derived for the request that created them (`local_date`); that stored date is what is shown and measured. A saved analysis also stores `saved_local_date`, its save time's date in the request's zone, for the metric. | FR-1.b |
| R5 | Question for a date = active questions ordered by `position`, index `(days since RELEASE_DATE) mod n`, counting backwards for earlier dates. Pure function; reading it writes nothing. | FR-1.c |
| R6 | Drop create requires an `Idempotency-Key` header (400 when absent), unique on `(user_id, idempotency_key)`. Under the person lock (R34) it answers in this order: an idempotency hit returns the existing drop; a derived date on or before the latest drop's date is 409 `already_dropped`; a `question_id` that is not the derived date's question is 409 `day_changed` (R7); otherwise it saves. Unique index on `(user_id, local_date)`. | FR-1.h, FR-1.i, FR-1.j |
| R7 | Drop create carries the `question_id` the person was shown; if it is not the derived date's question nothing is saved. | FR-1.k |
| R8 | Message role is set by the server. Message create requires an `Idempotency-Key`, unique on `(drop_id, idempotency_key)` for person messages; a repeat returns the saved message. A coach message stores `reply_to` (the person message it answers; null for the opening reply). Two partial unique indexes: `(reply_to) where reply_to is not null`, and `(drop_id) where role = 'coach' and reply_to is null`. | FR-2.k, FR-2.o |
| R9 | Exchanges used = person messages that have a saved reply. Limit 7; the constant lives in `packages/core`. Message create checks the limit and the pending state under the person lock. | FR-2.e, FR-2.g |
| R10 | Reply claim: one `update ... returning` on the target (the person message, or the drop for the opening reply) sets a fresh `reply_claim_token` and `reply_claimed_at`, and clears `reply_failed`, only when the target has no saved reply and the claim is empty or older than 2 minutes; otherwise 409 `reply_pending` with no model call.<br>Save: under the person lock, only while the token is still the attempt's own and under 2 minutes old. A unique violation on save means the reply is already saved and is treated as success. A failed or aborted attempt clears its token and sets `reply_failed`.<br>Pending state a client reads: `none` (reply saved), `not_started`, `in_progress` (live claim) or `failed` (`reply_failed`, or a claim older than 2 minutes). While a target has no saved reply, new messages are refused. | FR-2.k, FR-2.l, FR-2.m |
| R11 | The server streams the reply and keeps reading the model stream to completion if the client disconnects or the app closes, then saves the whole reply. A failed or aborted attempt saves nothing. Every streamed response goes through one wrapper over Hono's `stream` helper that passes the R19 error boundary as its `onError` (without it, Hono's helper calls `console.error` on the error); a lint rule forbids importing `hono/streaming` elsewhere. No database transaction is ever held across a model call or an Apple call: claims are short committed statements, the external call runs outside any transaction, and its result is written by a separate statement. | FR-2.c, FR-2.l |
| R12 | Every coach request contains the question, the drop and all earlier saved messages. The request for exchange 6 adds the one-message-left instruction; for exchange 7 the close-and-summarize instruction. The old self-tally sentence is removed from the prompt. | FR-2.d, FR-2.h |
| R13 | A drop is unanalyzed while `drops.analysis_id` is null, so a drop joins at most one analysis. A request needs 3; it selects the 10 most recent and snapshots their conversations at request start. Save sets `analysis_id` on exactly those drops. | FR-4.a to FR-4.c |
| R14 | `analyses.status` is `generating`, `saved` or `failed`; `key_points` is a JSON array of 3 to 5 strings (`check`).<br>Request, in one transaction under the person lock: mark the person's generating rows older than 5 minutes as failed, then insert a generating row; `unique (user_id) where status = 'generating'` refuses a second. `POST /analyses` returns 202 at once and generation runs in the background.<br>Save, in one transaction under the person lock: `update ... where id = ? and status = 'generating'` within 5 minutes, plus the drops' `analysis_id`; zero rows updated means discard. A failure marks the row failed.<br>Only saved rows are listed. The status endpoint reports generating, or failed when the latest row is failed or has been generating over 5 minutes, and never reads analysis text. | FR-4.d to FR-4.i |
| R15 | Background completion: replies and analyses finish after the client disconnects through `waitUntil` from `@vercel/functions`, with the maximum duration in `vercel.json` at Hobby's 300 s (Q22); an analysis cut off there stays generating and reads as failed at 5 minutes. All background work goes through one `runInBackground` module, which tests can await.<br>Opening reply: the app calls `POST /drops/:id/reply` right after a drop is created, and whenever a conversation shows `not_started`; `POST /drops` never starts a reply.<br>Recovery: a stream that ends without a terminal event, or a 409 `reply_pending`, makes the app poll `GET /drops/:id/state` every 2 seconds and show the waiting indicator; only `failed` shows the retry. The analysis status is polled every 3 seconds while generating. | FR-2.b, FR-2.j, FR-2.l, FR-4.i |
| R16 | Every time comparison in R3, R10, R14, R18, R20, R30 and R33 uses the application clock, passed into SQL as a bind parameter, never the database's `now()`. | |
| R17 | Caps: drop 5,000 characters, message 2,000; over-cap is 400. | FR-1.e, FR-2.i |
| R18 | Cost limits, counted in `rate_limits` outside any long transaction, failed and retried attempts included. They are checked before the R10 claim and the R14 generating insert, so a refusal leaves no claim and no failed state.<br>Per person (Q30): 20 coach or analysis attempts per hour and 5 analysis attempts per day (429 `rate_limited`). Windows are clock hours and days of the application clock in UTC.<br>Daily model budget (Q30, Luke): a call's cost in microdollars is `2 × input + 2.5 × cache-write + 0.1 × cache-read + 10 × output` tokens (Sonnet 5.5 prices). The budget day is the UTC date of the application clock; the day's limit is `monthly spend limit / 31`: 806,000 in Production and 322,000 in Preview (about 268,000 and 107,000 tokens a day at 7 input tokens per output token).<br>Reservation: before each call, one short transaction reserves its worst case (input estimated at one token per 3 characters, plus the call's output-token limit at the output price) against three totals: the day's budget, the 25% share for accounts whose `accounts.agreed_at` is under 24 hours old (Q31), and the person's daily cost cap of 35% (Q33: 282,100 in Production, 112,700 in Preview). It locks the three counter rows in a fixed order (global, new-account, person), checks all three, and writes all three or none; a refusal returns 503 `model_budget_exhausted` and changes no total. A call that then loses its claim (409 `reply_pending`, or the generating insert conflicts) releases its reservation. After the call, the reservation is replaced by the actual cost on the reservation's own budget day; a reservation never reconciled (the function was cut off) stays charged.<br>Worst case: a maximum-length analysis (10 conversations, each a 5,000-character drop, 7 messages of 2,000 characters and 8 coach replies of at most 2,400 characters, an inference from the 600-token output limit) reserves about 278,000 microdollars, which fits under the Production cap for a person who has spent nothing that day. On Preview, which is test-only, such an analysis is refused; smokes use short drops.<br>Output-token limits: coach 600, analysis 2,000. Preview and Production use separate Anthropic workspaces and keys with the Q30 spend limits. A transient model error is retried up to twice, only before any text has been streamed and inside the attempt's time limit; a provider refusal for a spend or credit limit is never retried and maps to 503 `model_budget_exhausted`. |
| R19 | Storage errors propagate as 5xx; no read returns an empty result on failure. Logs and error bodies never contain journal, message or analysis text, on success or failure paths. The API validates every value before writing, and the runtime database role logs errors without `DETAIL` or the failing statement (`log_error_verbosity = terse`, `log_min_error_statement = panic`), so a constraint violation cannot print a row. One error boundary serves Hono's `onError`, the stream wrapper (R11), `runInBackground`, the job route and the process-level `unhandledRejection` and `uncaughtException` handlers: it logs only the error class, the R21 code, the Postgres SQLSTATE and constraint name, never an error's message, query, parameters or cause (a Drizzle `DrizzleQueryError` message contains the query and its parameters; Hono's default handler logs the whole error). `job_runs.outcome` is `ok`, `partial` or `failed` with an `error_code`, never free text. Neither the API nor the app includes an analytics or crash-reporting client. | C-2, C-7 |
| R20 | Agreement gate: an account exists only once the person agrees; `POST /consent` creates the `accounts` row with the agreed text's version. Every route that reads or writes drops, messages or analyses returns 403 `consent_required` for a signed-in identity with no account. `GET /me` reports `agreed`.<br>Decline (`POST /consent/decline`), leaving the step (the app treats an unagreed session found at launch as declined) and the sweep of identities unagreed for over 1 hour (Q23, run at the R33 triggers) all run the R29 erase path. Decline by an agreed account is 409; the sweep re-checks "no account" under the person lock. The agreement screen names Anthropic. | FR-5.c, FR-5.j, C-4 |
| R21 | Errors are JSON with a `code` from one enum in `packages/core` (`day_changed`, `already_dropped`, `limit_reached`, `reply_pending`, `not_enough_drops`, `analysis_in_progress`, `rate_limited`, `model_budget_exhausted`, `apple_not_configured`, `busy`, `consent_required`, `deletion_failed`, and so on); clients branch on the code, not the status. A 429 without a JSON body (the Vercel firewall's) is treated as `rate_limited`, and the app retries after 60 seconds. A stream sends JSON-encoded `delta` events, then one `saved` or `error` event. | |
| R22 | Test seams exist only outside production; each is honored, and the test route registered, only when `NODE_ENV` is not `production` and `VERCEL` is unset.<br>Server: model and Apple REST base-URL overrides pointing at local stubs; a test clock (injected in-process for integration tests, a settable offset through `POST /api/v1/test/clock` for e2e, which also accepts only loopback requests); the opportunistic job trigger off unless a test turns it on; the stub Apple issuer's provider name counted as Apple.<br>Identities: every test identity is minted by `signInWithIdToken` with a token from one of two stub issuers on the test Auth server (Q24), one standing in for Apple and one for Google. The stub issuers exist only in the test Auth configuration, never in `supabase/config.toml`.<br>App: the `e2e` EAS profile sets `EXPO_PUBLIC_E2E=1`, which enables session injection by deep link, stubs the Apple credential check as authorized, and points the app at the local API; the release bundle contains none of that code. | |
| R23 | Environment variables are the ones in the environment table, validated at boot by one schema; a missing one fails loudly, and there are no fallback secrets. Until Phase 0b, the Apple variables hold the literal `pending`, which the schema accepts only for them; while any is `pending`, `POST /auth/apple` and Apple revocation return 503 `apple_not_configured` and leave queued rows queued. The Phase 9 re-run of G0a fails on any `pending` value. Real secret values live in one operator-held source written when each is generated: an untracked file per environment outside the repository (`~/.dropapp/secrets.preview.env`, `~/.dropapp/secrets.production.env`, mode 600), mirrored in the operator's password manager; Vercel stores them as write-only Secrets, so value checks read this source, never `vercel env pull`. The runtime connects as `postgres` (Accepted risk) through the Supavisor transaction-mode pooler with prepared statements off, with `lock_timeout` 5 s and `statement_timeout` 30 s set on the role; a lock timeout returns 503 `busy`, which clients retry. Migrations run only through `pnpm db:migrate:hosted` with the direct URL, which sets its own session `lock_timeout` and `statement_timeout`. Every migration is backward-compatible with the code already deployed: columns and tables are added first (a column added under live code is nullable or has a default) and removed in a later release. Server secrets are marked sensitive in Vercel and differ between Preview and Production; the cron secret is compared in constant time. Every EAS profile's environment holds only public values; no server secret reaches any app bundle. The Supabase service-role key is never in the repo, Vercel or EAS. | |
| R24 | Apple and Google are the only sign-ins people can use: the production Auth project enables exactly those two providers with no extra ID-token issuer and has email, phone and anonymous sign-in disabled. The Preview project matches, except that it also allows password sign-in for test users the operator creates, with public email sign-up refused (Q28). Both have email confirmation on, Auth audit logs not written to the database, and Google's "Skip nonce check" on (its native iOS sign-in carries a nonce the app cannot read). Local `supabase/config.toml` matches where the CLI exposes the setting. Email confirmation matters because Supabase Auth treats every provider email as verified for linking when confirmation is off ([`linking.go`](https://github.com/supabase/auth/blob/master/internal/models/linking.go)). | FR-5.b, FR-5.g, FR-5.h |
| R25 | Coach and analysis use `claude-sonnet-5-5`, set in one config value. | |
| R26 | Lists are bounded: the feed pages by a `(local_date)` cursor, 30 per page, with question text joined in the same query; the analysis list selects date and summary only; the 10 conversations for an analysis load in one query; the conversation poll reads only the pending state, exchanges used and the latest message id. | FR-3.a, FR-4.j |
| R27 | Schema constraints: `not null` throughout except the columns the rules leave empty; `check` on `role`, `status` and `key_points` length; a person message has no `reply_to`; `unique (position)` on questions. Deleting an auth user cascades to their account, Apple token, drops and analyses, and from drops to messages; `messages.reply_to` cascades too. | FR-6.d |
| R28 | Sign-in on iOS: Apple through `expo-apple-authentication` with a fresh random nonce per attempt (its SHA-256 to Apple, the raw value to Supabase, which requires both or neither); Google through the native Google Sign-In library's Original module (Q20) with Supabase's nonce check skipped (R24). Both end in `supabase.auth.signInWithIdToken`. Supabase's automatic linking joins identities with the same verified email; the app and API never create or merge accounts themselves, and all data is keyed by the auth user id. | FR-5.b, FR-5.g, FR-5.h |
| R29 | Erase path: one TypeScript repository function in `apps/api` erases an identity (no SQL function in an exposed schema, R35). In one transaction under the person lock it moves the person's Apple refresh token into `apple_revocations`, deletes their `rate_limits` rows by `user_id`, and deletes the `auth.users` row, which cascades to identities, sessions and every row in R27 (Q21). Any failure, including a deadlock with a concurrent prune, rolls back everything; `DELETE /account` then answers 5xx `deletion_failed`, which the app offers to retry. A reply or analysis in flight then finds no claim or row and saves nothing. | FR-5.j, FR-6.d, FR-6.h |
| R30 | Apple tokens: after every Apple sign-in the app posts the authorization code to `POST /auth/apple`; the server exchanges it at Apple's token endpoint with a client secret JWT signed by the Sign in with Apple key, checks the returned subject equals the caller's Apple identity, and stores the refresh token encrypted with AES-256-GCM under `TOKEN_ENCRYPTION_KEY` (ciphertext prefixed with the key id, so the key can rotate). If the exchange fails, or the app finds an Apple session with no stored token at launch, the app signs out and shows the did-not-complete message (Q25). A token whose user was erased meanwhile is queued for revocation at once.<br>Revocation: after the erase commits, the deletion request, through `waitUntil`, makes up to 4 attempts with backoff inside the function limit; rows still queued are retried at every R33 trigger. A retry sequence (the deletion request's, or one job run's) first claims the row once with one committed `update apple_revocations set claim_token = ?, claimed_at = now where id = ? and (claimed_at is null or claimed_at < now - 2 min) returning`; each attempt in the sequence then increments `attempts` and sets `last_attempt_at` where `claim_token` is still its own, calls Apple outside any transaction with a 10 s timeout, and on 200 deletes the row in a separate statement. The 4 attempts with backoff of 2, 4 and 8 s plus their timeouts fit inside the 2-minute claim; a sequence that ends without a 200 clears its claim. The deletion request and the job use the same claim. | FR-5.d, FR-6.j |
| R31 | Session on the device: the Supabase session is stored in the iOS Keychain through `expo-secure-store`; Supabase's client refreshes it before expiry and when the app returns to the foreground. A first-launch marker in app storage, which iOS deletes with the app, clears any Keychain session a previous install left behind.<br>A 401 gets one refresh and retry, with one refresh in flight shared by every request that needs it; a second 401 clears the session and shows sign-in.<br>At launch, a session reached with Apple checks the Apple credential state: REVOKED or NOT_FOUND signs out; an error keeps the session and checks again at the next launch. The revoke listener signs out while the app runs. | FR-5.f, FR-5.k, FR-6.i |
| R32 | Day state on the device: Today refetches when the app returns to the foreground and when `seconds_until_next_date` from `GET /today` elapses. Unsent text stays, with the day-changed message, when the new state can write; it is discarded when the new state is done. | FR-1.l |
| R33 | Job triggers (Q22, Hobby): one job route, `GET /api/v1/jobs/run`, runs three idempotent jobs: Apple revocation retry (R30's claim), the unagreed sweep, and pruning (expired `rate_limits` windows; `job_runs` older than 30 days; a failed analysis only when a newer analysis row exists for that person). The sweep reads candidates with a plain query, then erases each in its own transaction under that person's lock after re-checking "no account"; it never locks `auth.users` rows first. The candidate read scans `auth.users` joined to `accounts` and is bounded by the 100-row cap. Each job handles at most 100 rows per run and claims no new row once less than 60 s of the 300 s limit remain, finishing its `job_runs` row as `partial`. Each run inserts one `job_runs` row per job at start and updates it at finish, recording the age of the oldest pending revocation or unagreed identity it found.<br>Triggers: two Vercel cron entries on that route, each daily and 12 hours apart, which Vercel calls with GET, user agent `vercel-cron/1.0` and the `CRON_SECRET` bearer; and opportunistically any signed-in request, through `runInBackground`, when it takes the lease: `update job_lease set expires_at = now + 10 min where name = 'jobs' and expires_at < now returning`. A migration seeds the lease row (`'jobs'`, `-infinity`). Every run, cron or opportunistic, refreshes the lease. | FR-5.j, FR-6.j |
| R34 | Person lock: every write transaction for one person (drop create, message create, reply claim and save, analysis request and save, consent, decline, erase, sweep of that identity, Apple token store) first takes `pg_advisory_xact_lock(hashtextextended(user_id::text, 0))`, then re-checks that the auth user still exists (401 if not, so a write queued behind an erasure never hits a foreign-key error), then works. The Apple token store is the exception: if the user is gone it queues the token for revocation instead (R30, A10). No transaction takes another person's lock. Pruning is single statements on rows no person write is waiting for, so it takes no person lock. | FR-1.h, FR-2.m, FR-6.h |
| R35 | No Data API: the hosted projects have the Supabase Data API disabled. No database function or view exists in an exposed schema, and default privileges revoke `execute` from `public` and, for role `postgres` in schema `public`, all function privileges from `anon`, `authenticated` and `service_role`, so `anon` and `authenticated` can call nothing. | C-1, C-4 |

**Read paths and their indexes**

| Query | Index |
|---|---|
| Today, latest drop date, feed page | unique `drops (user_id, local_date)` |
| Idempotency lookup | unique `drops (user_id, idempotency_key)`; unique `messages (drop_id, idempotency_key)` |
| Conversation, exchanges used, pending check | `messages (drop_id, id)` and the two partial unique indexes in R8 |
| Unanalyzed drops | `drops (user_id, local_date desc) where analysis_id is null` |
| Drops of an analysis | `drops (analysis_id)` |
| Analysis list | `analyses (user_id, saved_at desc) where status = 'saved'` |
| Latest request for the status endpoint | `analyses (user_id, id desc)` |
| Generating row | unique `analyses (user_id) where status = 'generating'` |
| Failed rows to prune | `analyses (user_id, id) where status = 'failed'` |
| Latest job runs (S0b, P7) | `job_runs (job, trigger, started_at)` |
| A person's counters (erase) | `rate_limits (user_id)` |
| Expired counters (prune) | `rate_limits (window_start)` |

Primary-key reads (`accounts`, `rate_limits`, `job_lease`) need no gate.
The metric queries are batch work and are not index-gated.

**Route table (`/api/v1`)**

| Method and path | Purpose |
|---|---|
| `GET /health` | Liveness, no auth, no data, no time zone |
| `GET /me` | Signed-in email, `agreed`, and whether an Apple identity lacks its stored token |
| `POST /consent`, `POST /consent/decline` | Agree (creates the account); decline (erases the identity) |
| `POST /auth/apple` | Exchange and store the Apple authorization code |
| `POST /session/sign-out` | Revoke the session |
| `DELETE /account` | Erase the account (R29) |
| `GET /today` | Today's date, question, `seconds_until_next_date`, and whether the person can write or is done (with the latest drop id) |
| `GET /drops`, `POST /drops`, `GET /drops/:id` | Feed page (cursor); create (body: text, question id; header: `Idempotency-Key`); read with messages, exchanges used and pending state |
| `GET /drops/:id/state` | Pending state, exchanges used, latest message id (the poll) |
| `POST /drops/:id/reply` | Stream the opening reply, or retry the pending reply |
| `POST /drops/:id/messages` | Save a message (header: `Idempotency-Key`) and stream its reply |
| `GET /analyses`, `POST /analyses`, `GET /analyses/:id` | List saved, request, read |
| `GET /analyses/status` | Unanalyzed count, threshold, any generating request, and whether the latest request failed |
| `GET /jobs/run` | The R33 jobs (`CRON_SECRET`) |

`GET /privacy` (outside `/api/v1`) is the static privacy policy page.

**Environment**

| Variable | Used by | Source | In Vercel | Notes |
|---|---|---|---|---|
| `SUPABASE_URL`, `SUPABASE_ANON_KEY` | API | Supabase project settings | yes | Also given to the app as `EXPO_PUBLIC_SUPABASE_URL`, `EXPO_PUBLIC_SUPABASE_ANON_KEY` |
| `DATABASE_URL` | API runtime | Supabase transaction-mode pooler (port 6543), role `postgres` | yes | Prepared statements off |
| `DIRECT_DATABASE_URL` | `pnpm db:migrate:hosted`, `pnpm db:seed:hosted`, `pnpm spike:hosted` and P4's check, operator's machine | Supabase direct connection | no | |
| `ANTHROPIC_API_KEY` | API | One Anthropic workspace per environment | yes | Workspace spend limit set in the Console |
| `MODEL_ID` | API | `claude-sonnet-5-5` | yes | R25 |
| `APPLE_TEAM_ID`, `APPLE_KEY_ID`, `APPLE_PRIVATE_KEY`, `APPLE_CLIENT_ID` | API | Apple Developer (Sign in with Apple key `.p8`; client id is the bundle id) | yes; `pending` until Phase 0b (R23) | |
| `TOKEN_ENCRYPTION_KEY` | API | Operator: key id plus `openssl rand -base64 32`, one per environment | yes | R30 |
| `CRON_SECRET` | API, Vercel cron | Operator: `openssl rand -hex 32` (header-safe), one per environment | yes | R33 |
| `RELEASE_DATE` | API | Operator, `YYYY-MM-DD` | yes | Placeholder `2099-01-01` from Phase 0a; provisional in Phase 9; final in Phase 11 |
| `HOURLY_MODEL_ATTEMPTS`, `DAILY_ANALYSIS_ATTEMPTS`, `DAILY_MODEL_BUDGET_MICRODOLLARS`, `NEW_ACCOUNT_BUDGET_SHARE`, `PERSON_DAILY_BUDGET_SHARE` | API | Q30, Q31, Q33 | yes | R18 |
| `MODEL_BASE_URL_OVERRIDE`, `APPLE_BASE_URL_OVERRIDE` | API, local tests and e2e only | Stub servers (R22) | no | Ignored in production |
| `EXPO_PUBLIC_API_URL`, `EXPO_PUBLIC_SUPABASE_URL`, `EXPO_PUBLIC_SUPABASE_ANON_KEY`, `EXPO_PUBLIC_GOOGLE_IOS_CLIENT_ID`, `EXPO_PUBLIC_GOOGLE_IOS_URL_SCHEME` | App, per EAS profile | development: the API on the build Mac's LAN address (plain HTTP, allowed only in this profile) with the Preview project; Google values `pending` until Phase 0b; e2e: the local API and local Supabase, with stub Google values; production: the production API and project | no | Public values only |
| `EXPO_PUBLIC_E2E` | App, `e2e` profile only | Fixed `1` | no | Never in another profile |
| `VERCEL_AUTOMATION_BYPASS_SECRET` | Smoke scripts on the operator's machine | Vercel Deployment Protection | no | Sent as `x-vercel-protection-bypass` to Preview; never in an app build |
| `SUPABASE_SERVICE_ROLE_KEY` | Local tests (from `supabase status`); hosted smokes per Q28, operator's shell only | Supabase | no | Never in the repo, Vercel or EAS |
| `SUPABASE_ACCESS_TOKEN` | Management API reads in G0e, operator's shell only | Supabase account | no | Never in the repo |

**Reference facts (checked 2026-12-13)**

| Fact | Source |
|---|---|
| Latest Expo SDK is 58: React Native 0.88, minimum iOS 16.4, Xcode 26.4 or later; EAS's `sdk-58` iOS image uses Xcode 27.1 | [Expo SDK versions](https://docs.expo.dev/versions/latest/), [Upgrading to SDK 58](https://expo.dev/blog/how-to-upgrade-to-sdk-58) |
| The iOS 27 SDK and simulator ship with Xcode 27 | [iOS & iPadOS 27 release notes](https://developer.apple.com/documentation/ios-ipados-release-notes/ios-ipados-27-release-notes) |
| `expo/fetch` streams response bodies (`resp.body.getReader()`) and is the global `fetch` on iOS | [expo package](https://docs.expo.dev/versions/latest/sdk/expo/) |
| `expo-apple-authentication`: `signInAsync({ nonce })` returns `user`, `identityToken`, `authorizationCode`; `getCredentialStateAsync` returns REVOKED, AUTHORIZED, NOT_FOUND or TRANSFERRED and always throws on the simulator; `addRevokeListener` exists | [Expo Apple Authentication](https://docs.expo.dev/versions/latest/sdk/apple-authentication/) |
| Supabase native Apple sign-in uses `signInWithIdToken`; native-only needs no Apple secret in Supabase; every bundle id goes in Client IDs | [Supabase: Login with Apple](https://supabase.com/docs/guides/auth/social-login/auth-apple) |
| Supabase checks the nonce as: both present or both absent; the token's nonce must equal the SHA-256 of the raw nonce | [`token_oidc.go`](https://github.com/supabase/auth/blob/master/internal/api/token_oidc.go) |
| Supabase recommends `@react-native-google-signin/google-signin` plus `signInWithIdToken`; it needs a development build; its iOS guide says to enable "Skip nonce check" for Google | [Supabase: Login with Google (Swift)](https://supabase.com/docs/guides/auth/social-login/auth-google?platform=swift), [Google Sign-In Expo setup](https://react-native-google-signin.github.io/docs/setting-up/expo) |
| Automatic linking uses only verified emails, unless email autoconfirm is on; the ID-token grant accepts extra issuers via `allowed_id_token_issuers` and Keycloak via a configured URL | [`linking.go`](https://github.com/supabase/auth/blob/master/internal/models/linking.go), [`configuration.go`](https://github.com/supabase/auth/blob/master/internal/conf/configuration.go) |
| Deleting a user removes the `auth.users` row and its sessions; an access token already issued stays valid until expiry unless checked against the Auth server | [Supabase: managing user data](https://supabase.com/docs/guides/auth/managing-user-data) |
| With the Data API disabled, no generated REST endpoint responds; new functions are executable by every role unless default privileges revoke it | [Supabase: securing your API](https://supabase.com/docs/guides/api/securing-your-api) |
| `log_error_verbosity = terse` drops `DETAIL`, `HINT`, `QUERY` and `CONTEXT`; the failing statement is logged by default unless `log_min_error_statement` is `panic`; both need superuser or `SET` privilege | [PostgreSQL: logging](https://www.postgresql.org/docs/current/runtime-config-logging.html) |
| Apple revocation: `POST https://appleid.apple.com/auth/revoke` needs a refresh or access token, obtained by validating the authorization code at `/auth/token`; it returns 200 also for an already-invalid token | [Token revocation](https://developer.apple.com/documentation/signinwithapplerestapi/revoke-tokens), [TN3194](https://developer.apple.com/documentation/technotes/tn3194-handling-account-deletions-and-revoking-tokens-for-sign-in-with-apple) |
| Hono deploys to Vercel with zero config as Vercel Functions; files in `public/` are served from the CDN | [Hono on Vercel](https://vercel.com/docs/frameworks/backend/hono) |
| `waitUntil` shares the function's time limit; Hobby maximum duration is 300 s | [`@vercel/functions`](https://vercel.com/docs/functions/functions-api-reference/vercel-functions-package), [Duration](https://vercel.com/docs/functions/configuring-functions/duration) |
| Cron: GET to the production deployment, user agent `vercel-cron/1.0`, `Authorization: Bearer <CRON_SECRET>`; several entries may share a path; delivery is best effort (missed or repeated runs); no runs on previews; Hobby once a day per job, run anywhere within the scheduled hour | [Cron jobs](https://vercel.com/docs/cron-jobs), [Managing cron jobs](https://vercel.com/docs/cron-jobs/manage-cron-jobs), [Cron usage](https://vercel.com/docs/cron-jobs/usage-and-pricing) |
| Vercel Secret environment variables are write-only after saving; `vercel env pull` writes a placeholder for a Secret with no local value, and pulls Development unless told otherwise | [Secret variables](https://vercel.com/docs/environment-variables/sensitive-environment-variables), [vercel env](https://vercel.com/docs/cli/env) |
| Hono's `stream` helper catches an error thrown in its callback and calls `console.error` unless an `onError` is passed | `hono` `dist/helper/streaming/stream.js` (package read 2026-12-13) |
| Vercel's terms: "You shall only use the Services under a Hobby plan for your personal or non-commercial use" (not defined further) | [Terms, section 4](https://vercel.com/legal/terms) |
| Hobby runtime logs are kept 1 hour | [Runtime logs](https://vercel.com/docs/logs/runtime) |
| WAF rate limiting is on all plans; Hobby: 1 rule per project, keys IP or JA4, fixed window of 10 s to 10 min, 1,000,000 allowed requests included | [WAF rate limiting](https://vercel.com/docs/vercel-firewall/vercel-waf/rate-limiting) |
| Claude Sonnet 5.5: $2 per million input tokens, $10 per million output, $2.50 per million 5-minute cache writes, $0.10 per million cache reads | [Pricing](https://platform.claude.com/docs/en/about-claude/pricing) |
| Drizzle's `DrizzleQueryError` message is `Failed query: <sql>` plus `params: <values>`; Hono's default error handler calls `console.error(err)` | `drizzle-orm` `errors.js`, `hono` `dist/hono-base.js` (packages read 2026-12-13) |
| Supabase Auth can stop writing audit logs to the project database ("Disable writing auth audit logs to project database"); they stay in the Auth logs | [Auth audit logs](https://supabase.com/docs/guides/auth/audit-logs) |
| Supabase Realtime's "Allow public access to channels" setting, turned off, restricts a project to private channels, which need policies on `realtime.messages` | [Realtime authorization](https://supabase.com/docs/guides/realtime/authorization) |
| Supabase Free projects pause after a week of low activity and have no automated backups; Pro has no pausing and daily backups | [Project pausing](https://supabase.com/docs/guides/platform/free-project-pausing), [Pricing](https://supabase.com/pricing) |
| Vercel can pause a Hobby team that exceeds its included usage; it usually waits 30 days and does not resume on its own | [Fair use guidelines](https://vercel.com/docs/limits/fair-use-guidelines) |
| Anthropic workspaces take a monthly spend limit, lower than the organization's; keys belong to one workspace | [Workspaces](https://platform.claude.com/docs/en/manage-claude/workspaces) |
| `claude-sonnet-5-5` is a current Claude API model id | [Models overview](https://platform.claude.com/docs/en/about-claude/models/overview) |
| EAS: `eas build --platform ios --profile production`, `eas submit --platform ios` (needs `ascAppId`); the build appears in TestFlight after processing | [EAS Submit for iOS](https://docs.expo.dev/submit/ios/) |
| Expo documents Maestro for e2e; an iOS simulator build uses `"ios": { "simulator": true }` | [E2E tests with EAS](https://docs.expo.dev/eas/workflows/examples/e2e-tests/) |
| Expo supports pnpm workspaces with isolated installs from SDK 54; fall back to `nodeLinker: hoisted` if a library fails | [Expo monorepos](https://docs.expo.dev/guides/monorepos/) |
| App Store privacy details: Email Address, Other User Content, User ID; a privacy policy URL is required | [App privacy details](https://developer.apple.com/app-store/app-privacy-details/) |
| Guidelines 4.8 (an equivalent private login option beside Google), 5.1.1(i) (privacy policy contents), 5.1.1(v) (in-app account deletion), 5.1.2(i) (explicit permission before sharing with third-party AI) | [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) |
| Organization enrolment needs a D-U-N-S number registered to the legal entity: up to 5 business days from D&B, then up to 2 for Apple; DBAs and trade names are not accepted | [Apple: D-U-N-S](https://developer.apple.com/help/account/membership/D-U-N-S/) |
| iOS 27 shipped 2026-09-14, so today's two newest majors are iOS 27 and iOS 26 (secondary source) | [MacRumors](https://macrumors.com/2026/09/13/ios-27-release-date-new-features/) |

## Relevant files

### Existing in drop-v2 (verified 2026-12-13)

- `docs/prd/core-product.md` - the product contract; every live FR and C id is covered below.
- `shared/schema.ts` - current Drizzle schema; source for the new schema.
- `server/routes.ts` - current endpoints and ownership checks.
- `server/DatabaseStorage.ts` - current queries, daily-question and eligibility logic replaced by R5, R6, R13.
- `server/services/anthropic.ts` - coach system prompt to port per R12.
- `server/services/analysisLLM.ts`, `server/services/analysisService.ts` - analysis prompt and parsing to port; guards and retries replaced by R14, R18.
- `client/src/pages/*.tsx`, `client/src/components/*.tsx`, `client/src/hooks/*.ts` - today's web screens and hooks; reference for behavior only, not ported.
- `docs/design/` - today's design (`prototypes/core-product.html`, `core-product-brief.md`, committed) and the uncommitted design inputs (the three direction prototypes with `assets/`, `directions-brief.md`, `ios-design-principles.md`); the Clearing direction (`direction-b-clearing.html`) is the Q7 candidate. All of it starts in `dropapp` with the seed PR, without drop-v2 provenance (Luke, 2026-12-13).
- Everything else in drop-v2 (the Replit app, its tests, `tasks/`, `.github/workflows/`) - stays as is and is archived with the repository in Phase 12; nothing of it is copied to `dropapp`.

### Carried from drop-v2 into dropapp (Phase 2)

- `docs/prd/core-product.md` and this plan, each recorded with the drop-v2 commit it came from. `docs/design/` is not carried with provenance; it starts in `dropapp` as new files in the seed PR.

### New in dropapp

- `apps/mobile/` - the Expo app: `app.config.ts`, `eas.json` (development, e2e, production profiles), screens, session handling, Maestro flows under `apps/mobile/e2e/`.
- `apps/api/` - the Hono API: `/api/v1` handlers, server-only data layer, model and Apple services, the job route, `public/privacy/index.html`, `vercel.json`.
- `packages/core/` - shared schemas and rules; must exist so the Android app does not copy them.
- `packages/api-client/` - typed client and TanStack Query hooks; the one way the app calls the API.
- `supabase/` - `config.toml`, SQL migrations (schema, RLS, grants, the lease row), the exported question seed, and `queries/` holding the two metric queries.
- `scripts/` - `db-migrate-hosted.ts` (the one way hosted databases are migrated), `check-no-replit.sh`, `check-bundle.ts`, the smoke scripts.
- `apps/api/test/stubs/` - the stub model server, stub Apple REST server, stub ID-token issuers and the test Auth configuration (R22, Q24).
- `docs/design/` - added by the seed PR (prototypes, assets, the directions brief and the principles doc); design work continues here in `dropapp`; the design system file carries a `Status: Approved` line, and the commit that set it is recorded in the plan's Notes before Phase 8 (Q7).
- `README.md`, `AGENTS.md` - created in Phase 2 and finished in Phase 12: setup, commands, the environment table, deploy and release notes, and where the carried files came from.
- `.env.example` - every variable in the environment table, without values.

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
  The e2e tool is Q15.
- **Q5:** Custom domain and email sender?
  **Decision (2026-12-12, Luke):** no custom domain; the API and privacy page run on the Vercel default URL. No email is sent, so Resend is not used.
- **Q6:** Archive the Replit database before shutdown?
  **Decision (2026-12-12, Luke):** yes, one private `pg_dump`; the same access produces the question export (PRD Q5).
- **Q7:** Port today's screens, or design new ones?
  **Decision (2026-12-12, Luke):** design new ones from the PRD: a visual direction, a prototype iterated with Luke, then a design system in `docs/design/`. Styled screens start only after Luke approves it.
  **Decision (2026-12-13, Luke):** unchanged for the iPhone app; the Clearing direction (`direction-b-clearing.html`) is the current candidate, not yet approved.
- **Q8:** Web first or native first, and which platforms?
  **Decision (2026-12-13, Luke):** native first, skipping mobile web; iOS first, Android later from the same code (PRD Q11).
- **Q9:** App technology?
  **Decision (2026-12-13, Luke):** Expo / React Native in TypeScript, reusing `packages/core` and `packages/api-client`.
- **Q10:** Server shape?
  **Decision (2026-12-13, Luke):** a small API-only service on Vercel, keeping the API design (routes, streamed coach, bearer tokens), plus Supabase for Postgres and Auth. No Next.js web UI; the only web surface is the static privacy page.
- **Q11:** Sign-in on iOS?
  **Decision (2026-12-13, Luke):** Sign in with Apple and Google through Supabase Auth; the same verified email is one account (PRD Q12, PRD Q15).
- **Q12:** How does the styled-screens phase get its design?
  **Decision (2026-12-13, Luke):** from the design system written in `docs/design/` after Luke approves the prototype; see Q7.
- **Q13:** Which framework runs the API on Vercel? Options: (a) Hono / (b) plain Vercel functions, one file per route / (c) Next.js with route handlers only. Recommendation: (a), because the route table and auth middleware live in one place and tests need no server.
  **Decision (2026-12-13, Luke):** (a) Hono, as recommended.
- **Q14:** Repo layout and package manager? Options: (a) one repo, pnpm workspaces / (b) separate app and API repos with a published `core` package / (c) npm workspaces. Recommendation: (a), because `core` changes land with both consumers in one PR.
  **Decision (2026-12-13, Luke):** (a), as recommended.
- **Q15:** Which iOS e2e tool? Options: (a) Maestro / (b) Detox. Recommendation: (a), because Expo documents it, flows stay readable, and its view hierarchy carries the element frames E1 checks.
  **Decision (2026-12-13, Luke):** (a) Maestro, as recommended.
- **Q16:** Where does the iOS e2e suite run? Options: (a) on the build Mac before every PR, with the Maestro report and recording attached; CI runs everything else / (b) a GitHub macOS runner against a hosted e2e Supabase project / (c) a self-hosted macOS runner. Recommendation: (a), because local Supabase needs Docker and GitHub-hosted macOS runners are not known to provide it (unverified).
  **Decision (2026-12-13, Luke):** (a), as recommended.
- **Q17:** How is the privacy page hosted? Options: (a) a static file in the API's Vercel project / (b) GitHub Pages / (c) a separate Vercel project. Recommendation: (a), because it adds no service.
  **Decision (2026-12-13, Luke):** (a), as recommended.
- **Q18:** Which Expo SDK? Options: (a) pin SDK 58; upgrades go through a plan amendment / (b) the latest SDK when each phase starts. Recommendation: (a), because the e2e matrix is proven against one version.
  **Decision (2026-12-13, Luke):** (a) pin SDK 58, as recommended.
- **Q19 (product, Luke as PRD answerer):** Which oldest iOS may install the app? Options: (a) 26.0 / (b) Expo's 16.4. Recommendation: (a), so only tested versions install.
  **Decision (2026-12-13, Luke):** iOS 26.0 minimum deployment target.
- **Q20:** Which Google sign-in path? Options: (a) the free Original module of `@react-native-google-signin/google-signin` with `signInWithIdToken` / (b) its paid Universal module with a nonce / (c) browser OAuth. Recommendation: (a), because Supabase recommends the native library.
  **Decision (2026-12-13, Luke):** (a), as recommended. Supabase's nonce check is skipped for Google (R24); see Accepted risk.
- **Q21:** How is the account row deleted? Options: (a) SQL `delete from auth.users` inside the R29 transaction / (b) `auth.admin.deleteUser`, revoking queued tokens only once the user no longer exists. Recommendation: (a), because it is one atomic step; Supabase does not document SQL deletion, so D0 proves it locally and H1 on the hosted Preview project, and the plan is amended to (b) if either fails. The cost of (b): the service-role key would have to live in Vercel Production as a sensitive variable, amending R23.
  **Decision (2026-12-13, Luke):** (a), as recommended.
- **Q22 (Luke):** Which Vercel plan, and what schedules the jobs? Options: (a) Pro, jobs hourly / (b) Hobby with Supabase Cron / (c) Hobby with daily Vercel cron. Recommendation: (a), for one scheduler and longer function limits.
  **Decision (2026-12-13, Luke):** stay on Hobby while the app is not distributed, keeping FR-6.j through retries that do not wait for cron (R33).
  **Decision (2026-12-13, Luke):** stay on Hobby at App Store release too, accepting the pause risk (Accepted risk); S0b is satisfied on Hobby by job-run evidence. Moving to Pro is the remedy if Vercel pauses the team.
- **Q23:** How long may an unagreed identity exist before the sweep erases it? Options: (a) 1 hour / (b) 24 hours / (c) 10 minutes. Recommendation: (a); an Agree sent after the sweep gets 401 and returns to sign-in.
  **Decision (2026-12-13, Luke):** (a) 1 hour, as recommended. Runs are at the R33 triggers, so the identity can outlive the window by up to the gap between runs (Accepted risk).
- **Q24:** How is FR-5.h proven automatically? Options: (a) a test Auth server with two stub ID-token issuers / (b) a PRD amendment to a manual check. Recommendation: (a); if the Supabase CLI cannot configure the issuers, run the Supabase Auth image directly.
  **Decision (2026-12-13, Luke):** (a), as recommended. The same stub issuers mint every local test identity (R22).
- **Q25 (product, Luke as PRD answerer):** If the Apple code exchange fails at sign-in, does sign-in fail? Options: (a) yes / (b) no, and on deletion tell the person to remove Drop from their Apple ID. Recommendation: (a), because (b) cannot meet FR-6.j.
  **Decision (2026-12-13, Luke):** (a) yes: a failed exchange fails sign-in with the FR-5.d message, and the person can retry.
- **Q26 (product, Luke as PRD answerer):** App Store Connect requires a Support URL and the privacy policy needs a contact; the PRD names neither. Options: (a) a contact section on the privacy page, used as the Support URL / (b) the GitHub repository's issues page. Recommendation: (a), because it adds no surface beyond FR-6.g.
  **Decision (2026-12-13, Luke):** deferred ("do this later"); Luke supplies the contact during Phase 10, before the submit task (gate S0a); it stays out of the repo until then. Non-blocking for plan approval.
- **Q27 (Luke):** Apple Developer Program enrolment as an individual or an organization?
  **Decision (2026-12-13, Luke):** an Organization; the App Store seller name is the organization's legal entity name. D-U-N-S and legal-entity verification are Phase 0b tasks.
- **Q28:** How do automated smokes get a session on the hosted projects, where email sign-in is off and real Apple and Google tokens cannot be scripted? Options: (a) the Preview project alone allows password sign-in for users the operator creates with the service-role key (public sign-up stays off); P1c and P3 run on Preview; Production is proven by the TestFlight checks (P1, P1a, P1b) / (b) Production also allows password sign-in for one operator-created smoke user / (c) mint access tokens with the project's JWT signing key. Recommendation: (a), because Production keeps exactly two sign-in methods (R24) and no hand-minted tokens exist.
  **Decision (2026-12-13, Luke):** (a): password sign-in on the Preview project only, for operator-created test users; Production stays Apple and Google only, proven by G0e and P1d.
- **Q29 (Luke):** Where is the rebuild built? Options: (a) inside drop-v2 beside the old app / (b) a new repository.
  **Decision (2026-12-13, Luke):** (b) a new repository named `dropapp`, starting from scratch. Phase 0a creates it, Phase 2 seeds it with the PRD, this plan and `docs/design/` from drop-v2, and drop-v2 is archived read-only after the Replit shutdown (Phase 12).
- **Q30 (Luke):** Cost-limit values (R18)? Recommendation: 30 coach or analysis attempts per person per hour (unchanged), 10 analysis attempts per person per day, and a global daily budget of 5,000,000 tokens with an Anthropic workspace spend limit of $100 a month in Production and $20 in Preview. These bound a runaway or abusive account at roughly a day's budget; the numbers are a cost choice only Luke can make.
  **Decision (2026-12-13, Luke):** tighter limits: per person 20 coach or analysis attempts per hour and 5 analysis attempts per day; overall 1,000,000 model tokens per day; Anthropic workspace spend limits of $25 a month in Production and $10 a month in Preview.
  **Decision (2026-12-13, Luke, review round 2):** keep the $25 a month Production spend limit and derive the daily budget so 30 days at real prices stay under it; this replaces the 1,000,000-token figure (R18: 806,000 microdollars a day in Production, 322,000 in Preview). Accounts younger than 24 hours draw from a smaller capped share (Q31). A provider spend-limit refusal is named, never retried, and returns 503.
- **Q31 (Luke):** What share of the daily model budget may accounts younger than 24 hours use in total? Options: (a) 25% / (b) 10% / (c) 50%. Recommendation: (a): about 67,000 tokens a day in Production, enough for roughly 15 new people's first drop and conversation (inference from about 4,000 tokens per conversation), while 75% stays for established people.
  **Decision (2026-12-13, Luke):** (a) 25%: accounts younger than 24 hours together may use a quarter of the daily budget (about 67,000 tokens a day in Production).
- **Q32 (Luke):** Which Supabase plan for each project? Free projects pause after a week of low activity and have no automated backups. Options: (a) Production on Pro, Preview on Free / (b) both Free / (c) both Pro. Recommendation: (a), because Production must not pause and needs backups the privacy page can describe, while a paused Preview only delays a smoke run. Pro's per-project compute charges are not verified here.
  **Decision (2026-12-13, Luke):** both projects on Free until launch; Production moves to Pro before App Store submission (gate S0c); Preview stays Free. Until then, Production can pause and has no automated backups (Accepted risk).
- **Q33 (Luke):** What daily cost cap per person (R18)? Estimate (inference, assuming about 1,000 prompt tokens, 400 for question and drop, and 300 per message pair): a full 7-exchange conversation costs about 63,000 microdollars and an analysis of 10 conversations about 67,000. Options: (a) 20% of the daily budget (161,000 in Production): a full conversation plus one analysis in a day, and five people at their cap spend the day's budget / (b) 10% (80,600): a full conversation, but an analysis on the same day may be refused / (c) no per-person cap beyond the attempt limits. Recommendation: (a), because (b) blocks the core loop's analysis day and (c) lets one account spend most of the budget.
  **Decision (2026-12-13, Luke):** (a) 20% of the daily budget per person: 161,200 microdollars a day in Production and 64,400 in Preview.
  **Decision (2026-12-13, Luke, review round 4):** raise the cap to 35% (282,100 microdollars a day in Production, 112,700 in Preview) so a maximum-length analysis fits for a person who has spent nothing that day; analyses use the full text, untrimmed. Three people at the cap can spend the day's budget (Accepted risk).
- **Q34 (Luke):** Vercel's terms limit Hobby to "personal or non-commercial use" and do not define it; the App Store seller is an organization (Q27). Options: (a) move the Vercel project to Pro before submission (with S0c) / (b) stay on Hobby, recording Luke's judgment that a free app with no revenue is non-commercial / (c) ask Vercel. Recommendation: (a) or (c); this is a legal reading only Luke can make, and it changes the Q22 risk he accepted, which was about usage pauses.
  **Decision (2026-12-13, Luke):** (b) stay on Vercel Hobby at release, accepting the terms risk in addition to the usage-pause risk (Accepted risk); no Pro gate.

## Phases

- Phase 1 is independent of Phases 0a and 0b.
- Phase 0a blocks Phase 2 (needs the `dropapp` repository), G5 (needs the Xcode install), G2b and V1 (need the Vercel project) and H1 (needs the Preview project).
- Phase 0b (Apple and Google, with the D-U-N-S lead time) blocks only A3 and Phases 9 to 11; code work does not wait for it. Phase 7 closes without A3; A3 runs once Phase 0b is done, and Phase 9 cannot start until it passes.
- Phases 2 to 7 need only local Supabase, apart from G2b, G7b, H1 and V1.
- Phase 6 is independent of Phases 4 and 5 and could run in parallel once Phase 2 exists.
- Phase 7 needs Phases 4 and 5. Its screens are plain and independent of each other, so they could run in parallel.
- Phase 8 waits for Luke's approval of the design system (Q7); it can start any time after Phase 7.
- Phase 9 needs Phase 8, so every TestFlight and manual check runs on the styled build.
- Phase 12 archives drop-v2 after release.

### Phase 0a - Repository, services and build Mac (human)

- [ ] Luke: decide whether to upgrade to GitHub Pro (or make `dropapp` public) so `main` can be protected by a ruleset; until then `main` is unprotected (Notes).
- [ ] Create the `dropapp` repository on GitHub; Luke chooses its visibility. If it is private, PR captures are attached by browser upload, because the `qa-assets` raw-URL strategy renders only for public repositories.
- [ ] Create two Supabase projects (production and preview) in one region, both on Free (Q32), each in its own Supabase organization, because a Pro plan applies to a whole organization and only Production moves to Pro. In both: Data API disabled (R35), Realtime's "Allow public access to channels" off, Auth audit logs not written to the database, email, phone and anonymous sign-in disabled except Preview's password sign-in for operator-created test users with public sign-up refused (Q28).
- [ ] Create the Vercel project on Hobby (Q22), with its function region next to the Supabase region; link the `dropapp` repository with Root Directory `apps/api` and source files outside it included in the build; keep Deployment Protection on for Preview, Git fork protection on, and create a Protection Bypass for Automation secret. Add the one WAF rate-limit rule Hobby allows: every path, key IP, 120 requests per 60 s fixed window, action 429.
- [ ] Create one Anthropic workspace and key for Preview and one for Production, with monthly spend limits of $10 and $25 (Q30).
- [ ] Create the Expo account and EAS project; record the EAS project id in the plan's Notes (Phase 2 puts it in `app.config.ts`).
- [ ] On the build Mac: Xcode 27.1 or later (ships the iOS 27 SDK; EAS's SDK 58 image uses 27.1), the iOS 27 and iOS 26 simulator runtimes, Docker, a Java runtime and Maestro.
- [ ] Create the operator secret source (R23) and write every generated or issued secret value into it as it is created.
- [ ] Generate `TOKEN_ENCRYPTION_KEY` and `CRON_SECRET` separately for Preview and Production; set the Apple variables to `pending`; put every variable marked "In Vercel: yes" in Vercel as a sensitive variable, with `RELEASE_DATE` at its placeholder, and the public app values in each EAS profile; never in the repo.

**Validation gate**

- [ ] **G0a** `vercel env ls` shows, for Preview and Production, exactly the variables the environment table marks "In Vercel: yes"; each EAS profile's environment holds only `EXPO_PUBLIC_*` variables; the operator secret source exists for both environments.
- [ ] **G0b** `xcodebuild -version` reports 27.1 or later; `xcrun simctl list runtimes` lists iOS 27 and iOS 26; `docker info` and `maestro --version` succeed.
- [ ] **G0c** `gh repo view <owner>/dropapp` succeeds, and its visibility is recorded in the plan's Notes.

### Phase 0b - Apple and Google (human)

Runs beside Phases 2 to 8; only A3 and Phases 9 to 11 wait for it.
The development, e2e and production builds share one bundle id, so one set of Apple and Google client ids covers them.

- [ ] Obtain a D-U-N-S number registered to the organization's legal entity (lead time: up to 5 business days from D&B, then up to 2 business days before Apple sees it; start first, before Phase 0a if possible).
- [ ] Enrol in the Apple Developer Program as an Organization under the legal entity name and complete Apple's legal-entity verification (Q27); the App Store seller name will be the organization's.
- [ ] Register the bundle id with the Sign in with Apple capability; create the App Store Connect app record and record its Apple ID in the plan's Notes (Phase 2 or later puts it in `eas.json` as `ascAppId`); let EAS manage the distribution certificate and provisioning profile.
- [ ] Create a Sign in with Apple key; write the key id, team id and `.p8` contents to the operator secret source and replace the `pending` Apple values in Vercel; set the real Google values in the development and production EAS profiles.
- [ ] In Google Cloud: an OAuth client of type iOS for the bundle id, plus a web client if the library is configured with one; publish the OAuth consent screen.
- [ ] In both Supabase projects: Apple and Google configured per R24.

**Validation gate**

- [ ] **G0d** `eas whoami` succeeds, the App Store Connect app record and the EAS project ids are recorded in Notes, and the Apple Developer account shows an active Organization membership.
- [ ] **G0e** The production Auth project's settings, read through the Supabase Management API, show exactly Apple and Google enabled with the expected client ids, no extra ID-token issuer and no Keycloak URL, Google's nonce check skipped, email, phone and anonymous sign-in disabled, email confirmation on, Auth audit logs not written to the database, Realtime public channel access off, and the Data API disabled; the Preview project's show the same except password sign-in enabled with public sign-up refused.

### Phase 1 - Replit question export and archive (human)

- [ ] From Replit: take one private `pg_dump` and store it outside the repo.
- [ ] Export the active questions in id order (the order today's app serves unused questions) to a `questions.sql` file kept outside both repositories until Phase 2 commits it.

**Validation gate**

- [ ] **G0f** The `questions.sql` export exists, its row count matches the count of active questions the export reported, and it writes only the `questions` table.

Phase 9 cannot start before this gate passes. Until then, tests use a fixture list.

### Phase 2 - Workspace and skeleton

- [ ] The seed PR (opened before plan approval, at Luke's request) adds `docs/prd/core-product.md` and this plan from named drop-v2 commits, and `docs/design/` as new files; its commit message names the drop-v2 commit for each carried file. When Phase 2 starts, the plan copy is replaced with the approved version from drop-v2 #3; from then on, plan amendments are made in `dropapp`.
- [ ] Open a tracking issue in `dropapp`, point the plan header at it, and link it from drop-v2#2, then close drop-v2#2.
- [ ] Put the recorded EAS project id in `app.config.ts`, and the App Store Connect Apple ID in `eas.json` as `ascAppId` once Phase 0b has recorded it.
- [ ] Create `README.md` and `AGENTS.md` with setup and commands.
- [ ] `pnpm check:secrets` reads the operator secret source and the EAS profiles' values.
- [ ] Commit the question export as `supabase/seed/questions.sql` once Phase 1 has produced it.
- [ ] Create the pnpm workspace with `apps/mobile` (Expo SDK 58, Expo Router, iOS deployment target 26.0), `apps/api` (Hono), `packages/core`, `packages/api-client`; strict TypeScript, ESLint, Vitest for core and API, Jest with `jest-expo` for the app.
- [ ] Add `supabase/` with local config matching R24 and the pooler on in transaction mode; `pnpm db:start` runs local Supabase.
- [ ] Add env validation (R23), `GET /api/v1/health` (returning the `packages/core` version constant), a local Node entry for tests and e2e, and `vercel.json` with the 300 s maximum duration. `packages/core` and `packages/api-client` build to `dist/` with `tsc -b` as part of the API's build, so the Vercel function imports compiled code.
- [ ] `pnpm db:migrate:hosted --project preview|production` applies pending SQL migrations over the direct URL; it is the only way a hosted schema changes. `pnpm db:seed:hosted --project preview|production` loads a question list: the fixture list into Preview, which keeps it, and the export into Production, refusing if Production already has questions.
- [ ] `packages/api-client`: the stream parser for `delta`, `saved` and `error` events, taking an injected `fetch`.
- [ ] Add `eas.json` profiles: development (the API on the build Mac, the Preview project), e2e (simulator, `EXPO_PUBLIC_E2E=1`, local API), production; the launch-screen health display exists only in development and e2e.
- [ ] Add the CI workflow: install, typecheck, lint, unit, API integration against local Supabase (once through the transaction-mode pooler), API build, iOS bundle export.
- [ ] CI check `pnpm check:no-replit` (`scripts/check-no-replit.sh`): fails if `git ls-files` lists a path named `.replit` or `replit.md` or containing `replitAuth`, or if `git grep -nE '@replit/|REPLIT_|replit\.dev'` matches any tracked file outside `plans/`, `docs/` and the script itself.
- [ ] Lint rules: only the stream wrapper may import `hono/streaming` (R11); `packages/core` and `packages/api-client` may not import `react-native`, `expo*`, `hono`, `node:*` or `apps/*`.

**Validation gate**

- [ ] **G1** `pnpm typecheck && pnpm lint && pnpm build` pass, and `pnpm --filter mobile exec expo-doctor` reports no problems.
- [ ] **G2** `pnpm test:integration` shows `GET /api/v1/health` returns 200.
- [ ] **G2b** A Vercel Preview deployment of the API, reached with the bypass header, returns 200 from `GET /api/v1/health` with the `packages/core` version constant, and 200 with an HTML content type from `/privacy`.
- [ ] **G3** Boot with a required variable unset fails with a message naming it; boot with `pending` in a non-Apple variable fails; with the Apple variables `pending`, `POST /auth/apple` returns 503 `apple_not_configured` and a job run leaves every queued revocation in place. Mutants: make the variable optional in the schema; accept `pending` for `CRON_SECRET`; the test must fail under each.
- [ ] **G4** Mutants for the lint rule: add `import "react-native"`, then `import "hono"`, to `packages/core`; then import `hono/streaming` in a route file; `pnpm lint` must fail under each.
- [ ] **G5** `pnpm --filter mobile ios:dev` builds and installs the development build on the iOS 27 simulator, and `maestro test apps/mobile/e2e/smoke-health.yaml` sees the local API's health status on the launch screen.
- [ ] **G6** The stream parser, fed a body split mid-event and mid multi-byte character, yields the deltas in order and exactly one terminal event; a body that ends without a terminal event yields an incomplete-stream result.
- [ ] **G6b** `docs/prd/core-product.md` and the plan in `dropapp` are byte-identical to drop-v2 at the commits the seed commit names (the plan at its approved version, not drop-v2's later state), and `pnpm check:no-replit` passes in CI. Mutants: add a `.replit` file; add a line importing `@replit/vite-plugin-cartographer` to an `apps/api` file; the CI check must fail under each.
- [ ] **G6c** `app.config.ts` holds the EAS project id recorded in Phase 0a, and once Phase 0b is done, `eas.json` holds the recorded numeric `ascAppId`.
- [ ] **G6d** `pnpm check:secrets` finds no empty value in the operator secret source, no `pending` value except the Apple variables before Phase 0b, no value equal to any EAS value other than the Supabase URL and anon key, and different Preview and Production `TOKEN_ENCRYPTION_KEY` and `CRON_SECRET`; it is re-run in Phase 9. Mutants: make the two `CRON_SECRET` values equal; set `CRON_SECRET` to `pending`; the check must fail under each.

### Phase 3 - Schema and data layer

- [ ] Write SQL migrations for the "Schema after" diagram with every index in the read-path table and every constraint in R27; revoke default `execute` from `public` (R35).
- [ ] Enable RLS on every table with no policies for `anon` or `authenticated`.
- [ ] Set the runtime role's `log_error_verbosity` and `log_min_error_statement` per R19 in a migration.
- [ ] Seed `questions` with `position` from the export (fixture list until it lands); a migration seeds the `job_lease` row.
- [ ] Apply the migrations to both hosted projects with `pnpm db:migrate:hosted`. From here on, whoever merges a migration runs it on Preview and Production before that merge deploys, so no deployment or cron run meets a missing table; the fixture question list goes to Preview with `pnpm db:seed:hosted`, and Production gets the export in Phase 9.
- [ ] Define the Drizzle schema to mirror the migrations, the person lock helper (R34) and the server-only repository functions, each scoped by user id.
- [ ] The R29 erase function in `apps/api`, per Q21.

**Validation gate**

- [ ] **G7** `pnpm db:reset` applies all migrations and seed from empty with no error, and the `job_lease` row (`jobs`, `-infinity`) exists afterwards.
- [ ] **G7b** `pnpm db:migrate:hosted --status` for Preview and Production lists every migration in `supabase/migrations/` as applied.
- [ ] **G8** With a row seeded in every public table, a Supabase client using the anon key, and one using a signed-in person's key, read zero rows and fail to insert, update and delete in each; a catalog query shows row security enabled on every public table, and `anon` and `authenticated` hold `execute` on no function and `select` on no view in any exposed schema. Mutants: disable RLS on `drops`; grant `execute` on one function to `anon`; create a function in `public` without the default-privilege revoke; the test must fail under each.
- [ ] **G9** `pnpm test:schema` compares every Drizzle table's columns, types, nullability and defaults with `information_schema` on the migrated database and reports no difference. Mutant: add a column to the Drizzle schema only; the test must fail.
- [ ] **D0** The erase function on a person with an account, an Apple token, drops linked to a saved analysis, messages, failed analyses and `rate_limits` rows leaves no row for that user id in any public table, in `rate_limits`, or in `auth.users`, `auth.identities` and `auth.sessions`; `auth.audit_log_entries` gained no row during the test (if the local stack cannot turn audit logs off, this clause runs in H1 instead and Constraints records it); `apple_revocations` gains their token; a second person's rows are untouched. Mutant: remove `on delete cascade` from `messages.drop_id`; the test must fail.

### Phase 4 - Sign-in, agreement, deletion and jobs (API)

- [ ] `requireUser` (R1); `GET /me`; `POST /session/sign-out`.
- [ ] The agreement gate and routes (R20).
- [ ] `DELETE /account` on the R29 erase path.
- [ ] `POST /auth/apple`, the client secret JWT, token encryption, in-request revocation with retries (R30).
- [ ] The job route, its three jobs, `job_runs`, the lease, the opportunistic trigger and the two cron entries in `vercel.json` (R33).
- [ ] Test seams and the test Auth server with stub issuers (R22, Q24); stub Apple REST server.
- [ ] The error boundary (R19) on Hono's `onError`, `runInBackground` and the job route.

**Validation gate** (K1, K3, D2 and D4 run in Phase 5, once the routes they use exist)

- [ ] **A6** One table-driven test: every route in the route table except health returns 401 with no credentials, an expired token and a malformed token, and the job route also returns 401 to a valid user token; re-run at the end of Phase 5 over the full table. Mutant: remove `requireUser` from one handler; the test must fail.
- [ ] **A8** After sign-out the old bearer token gets 401. Mutants: skip session revocation; verify the token locally instead of with the Auth server; the test must fail under each.
- [ ] **A10** `POST /auth/apple` with a stub-valid code stores one token row whose stored bytes do not contain the plain token and start with the key id; a code whose subject differs from the caller's Apple identity, and any call from a Google-only identity, return 403 and store nothing; a code exchanged while the same person is being erased ends queued in `apple_revocations`, never in `apple_tokens`. Mutant: remove the subject comparison; the test must fail.
- [ ] **A11** On the test Auth server: ID tokens from the two stub issuers with the same verified email reach one user id and one account; a token with that email and `email_verified` false gets a new user id; a token with a relay-style address reaches its own user id. Mutant: turn email confirmation off in the test Auth config; the unverified case must then link and the test fail.
- [ ] **K2** `POST /consent/decline` by an unagreed identity leaves no row for it in `auth.users` or `auth.identities` and queues its Apple token; its next sign-in gets a new user id with `agreed` false; decline by an agreed account returns 409 and changes nothing. Mutant: skip the agreed check; the 409 case must fail.
- [ ] **K4** With the clock advanced past 1 hour, a job run erases unagreed identities older than that and leaves agreed accounts and younger unagreed identities; `POST /consent` and the sweep started together on an identity at the 1-hour edge end with either an account or no identity, never an erased agreed account, and neither fails. Mutants: drop the unagreed filter from the sweep; drop the person lock from the sweep; claim the `auth.users` row with `for update` before the person lock; the matching case must fail.
- [ ] **D1** `DELETE /account` on an account with drops linked to a saved analysis, messages, analyses and an Apple token returns 204 and leaves no row for that user id in any public table or in `auth.users`, `auth.identities` and `auth.sessions`; a later sign-in with either identity that reached it gets a new user id, `agreed` false and, after agreeing, `GET /me` reports `agreed` true with a new account. Mutant: remove `on delete cascade` from `analyses.user_id`; the test must fail.
- [ ] **D3** With a fault injected after the Apple token is queued and before commit, `DELETE /account` returns 5xx `deletion_failed`, every row is unchanged, the queue holds nothing new, and the session still works; a retry then succeeds. Mutant: delete the person's rows in a transaction committed before the auth user is deleted; the test must fail.
- [ ] **D5** After deleting an Apple-reached account, the stub Apple revoke endpoint receives the stored refresh token with a client secret signed by the configured key; with the stub failing every attempt, the account is still erased, the deletion request made 4 attempts in total (its backoff waits on the application clock, which the test advances), and the queue row stays; a job run then revokes it and deletes the row; a job run started during the in-request sequence sends no call while that claim is live; a stub that never answers is abandoned after 10 s; no transaction is open during any stub call. Mutants: call revoke inside the erase transaction and fail it (the erasure case must fail); remove the claim condition (the overlapping-run case must fail).
- [ ] **D6** With the opportunistic trigger on and a revocation and an expired unagreed identity pending: a signed-in request by another person after the lease has expired starts one run that revokes the row and sweeps the identity; 20 simultaneous requests start exactly one run; a request one second before the lease expires starts none and writes nothing, and one a second after starts one. Mutant: remove the lease; the simultaneous case must fail.
- [ ] **J1** `GET /api/v1/jobs/run` with the `CRON_SECRET` bearer and user agent `vercel-cron/1.0` runs the three jobs and writes one `job_runs` row per job with trigger `cron`, an outcome from the enum and the oldest pending age; a repeated run does no further work; it prunes expired `rate_limits` windows, `job_runs` older than 30 days, and a failed analysis only when a newer analysis exists; a bearer that differs in its last character returns 401 and writes nothing. Mutant: skip the secret check; the 401 case must fail.
- [ ] **A9** The API build output contains no test-session helper, no test route and no stub issuer. Mutant: import the helper from a handler; the check must fail.

### Phase 5 - Rules, coach and analysis (API)

- [ ] `packages/core`: zod schemas for every request and response, R3 to R5 date and question functions, `seconds_until_next_date`, R9 exchange counting, R13 selection, the R21 error codes and stream events.
- [ ] Implement the rest of the route table over the Phase 3 repositories, with the application clock injected everywhere (R16).
- [ ] Coach service: port the system prompt per R12, claim and save per R10, stream and finish per R11 and R15.
- [ ] Analysis service: port the prompt and parsing; implement R13 to R15.
- [ ] Caps, cost limits, error handling and logging (R17 to R19).
- [ ] Before H1: `pnpm db:migrate:hosted` has applied every migration to both hosted projects (G7b).
- [ ] `packages/api-client`: typed functions and Query hooks for every endpoint, including streamed sends, the recovery in R15 and the single-flight token refresh in R31; it attaches the bearer token, the time zone header and idempotency keys.
- [ ] The `runInBackground` module (R15).
- [ ] Model client behind one module: integration tests inject a scripted stream in-process; e2e points it at the stub server (R22).
- [ ] Check in the two metric queries (parameters: `release_date`, `as_of`) and the `pnpm metric:return` script.

**Validation gate** (integration tests run handlers against local Supabase with a scripted model stream, awaiting `runInBackground` before asserting)

- [ ] **B0** Every Phase 5 integration test authenticates with a bearer token of an agreed account, and together they complete drop, conversation, feed, analysis, the Profile email, sign-out and account deletion through `packages/api-client` in Node, outside the iPhone app.
- [ ] **B1** A person with no drops, and a person whose latest drop date is before the current date, each get today's question, today's date and can-write true; a person whose current date is the same as, or before, their latest drop's date gets the done state with that drop's id.
- [ ] **B2** With the clock fixed, `Pacific/Auckland` and `America/Los_Angeles` each resolve to their own calendar date; two people on the same date get the same question; a drop, a message and an analysis each keep the date of the request that created them when later read from another zone.
- [ ] **B3** With release date R and a list of n questions: R shows question 1, R+1 question 2, R+n question 1, R-1 question n; none of these reads changes any row.
- [ ] **B4** Drop text: empty and whitespace-only return 400 and store nothing; 5,001 characters returns 400 naming the limit; 5,000 is accepted. Mutant for each: remove the check; its case must fail.
- [ ] **B5** A second drop for the same date returns 409 `already_dropped`, two simultaneous creates yield one drop, and a duplicate row inserted directly, bypassing the API, is refused by the database. Mutant: drop the unique index; the direct-insert case must fail.
- [ ] **B6** A date supplied in the request body is ignored; a create whose zone-derived date is the same as, or earlier than, the latest drop's date returns 409; two simultaneous creates from different zones yield one drop. Mutants: remove the latest-date comparison; remove the person lock; the matching case must fail.
- [ ] **B6b** A create carrying the question shown before midnight, sent after the derived date has moved on, returns 409 `day_changed` and stores nothing. Mutant: remove the question precondition; the test must fail.
- [ ] **B6c** A create repeated with the same `Idempotency-Key` returns the same drop and leaves one row, including when the first response was never delivered and when the repeat arrives after midnight; person B sending person A's key gets their own result, never A's drop; a create that is both already dropped and day-changed returns `already_dropped`.
- [ ] **B6d** `GET /today` returns `seconds_until_next_date` equal to the seconds from the application clock to the next local midnight in the request's zone, including across a daylight-saving change in `America/Los_Angeles`.
- [ ] **B7** For the opening reply and each later reply, the scripted model receives the question, the drop and every earlier saved message of that conversation in order, and no text from a second seeded conversation. Mutant: leave the drop out of the context; the test must fail.
- [ ] **B8** After the opening reply exchanges used is 0; it equals the count of person messages with a saved reply; the 7th exchange succeeds; an 8th message returns 409 and stores nothing. Mutant: remove the limit check; the test must fail.
- [ ] **B9** The model request for exchange 6 contains the one-message-left instruction, for exchange 7 the close-and-summarize instruction, and for exchanges 1 to 5 neither.
- [ ] **B10** Message text: empty, whitespace-only and 2,001 characters return 400; 2,000 is accepted. Mutant: remove the check; the test must fail.
- [ ] **B10b** A message create repeated with the same `Idempotency-Key`, including after a dropped response, returns the saved message, leaves one person message and starts no second reply; a message create without the key returns 400. Mutant: ignore the key; the test must fail.
- [ ] **B11** A scripted model error ends the stream with an `error` event (or an error status when nothing was sent), leaves the person's message saved once and no coach message; three retries still leave one person message and each asks for a reply to it; exchanges used is unchanged until a reply is saved; a transient model error before any text is sent is retried without duplicated text, and one after text has been sent is not retried. During a retry the pending state reads `in_progress`, not `failed`.
- [ ] **B12** Two overlapping reply attempts for one message, and for one drop's opening reply, save exactly one coach reply with exactly one model call; a duplicate coach reply inserted directly is refused by the database; a reply request for a target that already has a saved reply returns 409 with no model call; a late save that hits the unique index reports success and leaves one reply. Mutants: remove the reply claim (the one-model-call case must fail); drop each partial unique index in R8 (the direct-insert case must fail).
- [ ] **B13** A stream aborted midway saves no coach message; a client disconnect mid-stream still ends with the whole reply saved; with the clock advanced past 2 minutes the attempt reads as failed, its late completion is discarded, and a retry is accepted at once after any failure.
- [ ] **B14** While a message or the drop has no saved reply, a new message returns 409, including from a second session; two simultaneous messages on one conversation save one. Mutants: remove the pending check; remove the person lock; the matching case must fail.
- [ ] **B15** With the clock advanced 3 days, a conversation with exchanges left accepts a message and gets a reply.
- [ ] **B16** A message body carrying a role or from-user field is still saved as the person's message. Mutant: read the role from the body; the test must fail.
- [ ] **B17** One table-driven test: for every route in the route table that takes an id, person B gets a 404 identical to a nonexistent id, B's feed, today, analysis list and analysis status contain nothing of A's, and B's writes to A's drop store nothing and make no model call even when A's own request would get 409. Mutant, applied per route: drop the user filter from that route's query; its case must fail.
- [ ] **B18** With 2 unanalyzed drops the count reads 2 of 3 and a request returns 409; with 3 it is accepted; across two successive analyses no drop appears in both. Mutant: remove the threshold check; the test must fail.
- [ ] **B19** With 12 unanalyzed drops the model request holds the 10 most recent, each with its question and conversation as at request start; a message and a drop added during generation are absent; afterwards the unanalyzed count is 3 (2 beyond the 10 plus the 1 created during generation).
- [ ] **B20** Scripted outputs with no summary, no body, 2 key points and 6 key points each save nothing, leave the status reading failed and the unanalyzed count unchanged; 3 and 5 key points are saved.
- [ ] **B21** Two simultaneous analysis requests by one person yield one analysis and one 409. Mutant: drop the one-generating-per-person constraint; the test must fail.
- [ ] **B22** A client disconnect during generation still ends with the analysis saved; a second session reads it as generating, then saved; with the clock advanced past 5 minutes it reads as failed, its late completion is discarded, a new request is accepted, and the status then shows the request control.
- [ ] **B23** Captured API logs and Postgres logs, for a full drop, conversation and analysis flow; for forced database failures that are a constraint violation on a drop and on a message, inside a reply save with the client still connected, inside a background reply save and inside an analysis save; and for a forced model error, contain none of the seeded drop, message or analysis strings, as do the 5xx bodies and `job_runs`. Mutants: log one response body; log a caught error object; use Hono's default error handler; call Hono's `stream` helper without `onError`; leave a save unawaited and make it reject; reset the runtime role's log settings to default; the test must fail under each.
- [ ] **B24** `pnpm check:direct-api` confirms the test files of gates B4, B5, B6, B6b, B8, B10, B14, B16, B18, B21 and K3 import no module from `apps/mobile`. Mutant: import an `apps/mobile` module in one; the check must fail.
- [ ] **B25** With the limits set low for the test: the attempt past the hourly limit returns 429, counting failed and retried attempts; the analysis attempt past the daily limit returns 429; a refused call leaves no reply claim and no failed state; once the daily budget is reserved the next call returns 503 `model_budget_exhausted` and is not sent; 10 concurrent calls at the budget edge never take any total past its limit; a refusal on one total leaves the other two unchanged; the loser of two simultaneous reply or analysis attempts, refused with 409, leaves no reservation; an attempt killed before reconciliation stays charged on its own budget day; with the new-account share spent, an account agreed under 24 hours ago gets 503 while an older account still gets a reply; an older account at its per-person cap gets 503 while another person still gets a reply; with the Production values, a maximum-length 10-conversation analysis by a person who has spent nothing that day is accepted; repeated forced analysis failures stop at the per-person cap; after 10 rounds of delete, sign in again and spend, an established account still gets a reply; a stub spend-limit refusal returns 503 with one stub call; each model call carries its output-token limit; budget days and windows turn over at UTC midnight of the application clock. Mutants: remove each limiter; charge after the call instead of reserving before it; write the three totals in separate statements; keep the counters in module memory with modules reset between requests; retry the spend-limit refusal; the matching case must fail.
- [ ] **B26** With 50 people, 5,000 drops, 40,000 messages and 500 analyses seeded and `ANALYZE` run, `EXPLAIN (FORMAT JSON)`, with planner settings at their defaults, of the SQL captured from each repository function behind the read-path table, with real parameters, names its index and shows no sequential scan on drops, messages or analyses. Mutants, each failing the check: drop each secondary index in the table; rewrite the unanalyzed predicate as `coalesce(analysis_id, 0) = 0`.
- [ ] **B27** With `release_date` and `as_of` given, a fixed seeded cohort gives the hand-computed 7-day return and return-after-first-analysis values exactly, by week counted from the release date, including these boundary people: only the coach's opening reply and no person message (excluded); first person message on date 8 (excluded); second drop on date 7 and on date 8; a drop on the analysis's saved date and on date 8 after it; first drop before the release date (excluded); a cohort whose last first-drop date plus 7 is not before `as_of` minus 1 (not reported), for both metrics; first drops on the first and last day of a week; a person erased by the R29 path (absent from every count). Return after a first analysis groups people by the week of their first analysis's `saved_local_date`.
- [ ] **B28** With `NODE_ENV=production`, and separately with `VERCEL` set, the model and Apple base-URL overrides and the stub Apple issuer are ignored, the opportunistic-trigger switch has no effect, and `POST /api/v1/test/clock` returns 404; outside production it refuses a non-loopback request. Mutants: honor each seam in production; register the test route in production; the test must fail under each.
- [ ] **B29** Today, drop create, message create, reply and analysis request each return 400 and store nothing when `X-Time-Zone` is missing or not a valid zone; drop create returns 400 without an `Idempotency-Key`.
- [ ] **B30** Gate A6 passes again over the complete route table.
- [ ] **K1** A brand-new identity's `GET /me` reports `agreed` false; after `POST /consent` its first data request succeeds with an empty feed, with no other step, and its account records the agreement version.
- [ ] **K3** For an identity that has not agreed, every data route in the route table (today, drops, drop create, drop state, reply, message create, analyses, analysis request, analysis status) returns 403 `consent_required`, stores nothing and makes no model call. Mutant, applied per route: remove the agreement check from that route; its case must fail.
- [ ] **D2** Deleting the account while a reply stream and an analysis generation are in flight, and again while an analysis save is midway: afterwards no row exists for that user id in any table other than `rate_limits` counters written after the erase (which hold no text and are pruned with their window), and captured logs contain no seeded journal text. Mutants: make the reply save an insert without the claim check and drop the `messages.drop_id` foreign key; drop the person lock from the analysis save; the matching case must fail.
- [ ] **D4** After deletion from one session, a second session of the same account gets 401 on every route in the route table. Mutant: verify the token locally (signature and expiry only); the test must fail.
- [ ] **H1** With the Preview project woken first if it has paused (Q32), `pnpm spike:hosted`, run on the operator's machine, calls a Vercel Preview deployment with the bypass header; that deployment uses the Preview Supabase project through its transaction-mode pooler and the Preview Anthropic key. The script creates a person per Q28 who agrees at once, runs a reply that it disconnects after the first delta and then finds saved whole, then erases the person through `DELETE /account` (Q21 (a)) and, reading over `DIRECT_DATABASE_URL`, finds no row for them in any public table, `auth.users`, `auth.identities` or `auth.audit_log_entries`.

### Phase 6 - Privacy policy page

- [ ] Write the data inventory: what is collected (email, Apple or Google account identifier, drops, messages, analyses and their dates), how, every use, and each third party that receives it: Anthropic (AI replies and analyses), Supabase (database and sign-in), Vercel (API hosting), Apple and Google (sign-in).
- [ ] Draft the policy from the inventory: retention (kept until the account is deleted; each provider's retention, including Anthropic's API retention and Supabase's backup retention on the Pro plan Production uses at launch (Q32), as their current terms state, checked when writing), and how to delete the account and withdraw the agreement (Profile, Delete account). The contact section is added in Phase 10 (Q26).
- [ ] Luke approves the wording.
- [ ] Serve it as `apps/api/public/privacy/index.html`.

**Validation gate**

- [ ] **V1** `pnpm check:privacy` against a Preview deployment, sending the protection bypass header and no credentials, gets 200 with an HTML content type for `/privacy` and finds a section for each of: what is collected and how, uses, third parties naming Anthropic, Supabase, Vercel, Apple and Google, retention, account deletion.
- [ ] **V2** Luke's approval of the wording is recorded in the PR.

### Phase 7 - App behavior on plain screens

Not gated on design: screens use plain system components and are restyled in Phase 8.

- [ ] Expo Router stacks and the tab bar (Today, Feed, Insights, Profile); portrait only; English only.
- [ ] Sign-in: Sign in with Apple and Continue with Google (R28), the did-not-complete message, the privacy link; the Apple code post (R30).
- [ ] Agreement screen naming Anthropic (R20); an unagreed session found at launch is declined.
- [ ] Session handling (R31), splitting the stored session per Supabase's React Native guidance if it exceeds the Keychain value limit.
- [ ] Today with the done state and the R32 refresh; conversation with streamed replies and R15 recovery; Feed with paging; Insights list and detail; Profile with email, sign out, privacy link and account deletion with its confirmation; not-found.
- [ ] Loading, empty, error and not-found states for every screen (C-7).
- [ ] Maestro flows under `apps/mobile/e2e/`, e2e helpers that mint stub-issuer sessions, script the stub model and set the test clock, and `pnpm test:e2e:ios`.

**Validation gate** (Maestro flows run the e2e build on the iOS 27 simulator against the local API, local Supabase and the stub model; component tests run under `jest-expo`)

- [ ] **A1** e2e: a signed-out app opening at Today, Feed, Insights, Profile, a conversation link and an analysis link shows sign-in each time, with only the privacy link reachable from it, and no seeded journal text. Mutant: remove the signed-in guard from one screen; the test must fail.
- [ ] **A2** e2e: an app launched with an injected session of an agreed account lands on Today.
- [ ] **A3** Deferred until Phase 0b is done (Phase 7 closes without it; Phase 9 waits for it): on a physical iPhone, the development build pointed at the API running on the build Mac with `NODE_ENV=production` (so no test seam is active), configured from the operator secret source for the Preview project and reached over the LAN, so no bypass secret is in the build, completes Continue with Google with a real Google account and reaches the agreement screen (manual).
- [ ] **A4** Component test: with the Apple module and the Google module each made to report a cancel and then an error, the sign-in screen shows the did-not-complete message, stores no session and calls `signInWithIdToken` never; a failed Apple code post, and an Apple session whose token `GET /me` reports missing, each sign out and show the same message, and tapping sign-in again starts a new attempt. Mutant: ignore the cancel result and continue sign-in; the test must fail.
- [ ] **A5** e2e, with the local access-token lifetime set to 60 seconds: an app stopped and relaunched is still signed in; an app left in the background past expiry and brought back makes its next requests successfully, with three requests getting 401 at once causing one refresh; after uninstalling and reinstalling the app it shows sign-in, and signing in again as the same identity shows the earlier drops. Mutants: remove the first-launch Keychain clear (the reinstall case must fail); clear the session on the first 401 without refreshing (the expiry case must fail).
- [ ] **A7** e2e: Profile shows the signed-in account's email, including a seeded relay address for an Apple hidden-email identity, and contains no editable field. Mutant: add a text field to Profile; the test must fail.
- [ ] **A12** e2e: tapping the privacy link on sign-in, and on Profile, opens the privacy page and returning shows the screen it came from.
- [ ] **A13** Component test: at launch with an Apple-reached session, a credential state of REVOKED or NOT_FOUND signs out and shows sign-in, AUTHORIZED keeps the session, an error keeps the session and checks again at the next launch, and the revoke listener firing signs out. Mutant: skip the launch check; the test must fail.
- [ ] **K5** e2e: a new identity sees the agreement screen naming Anthropic and cannot reach Today; Agree lands on Today; for a second new identity, Decline lands on sign-in and the API then holds no auth user for it; for a third, stopping the app on the agreement screen and relaunching shows sign-in and the API holds no auth user for it. Mutant: route an unagreed session to Today; the test must fail.
- [ ] **U1** e2e, fresh person and a returning person whose latest drop is on an earlier date: Today shows the question, the date and a place to write; submitting lands in the conversation with the question and drop above the messages; the opening reply appears with no input from the person, part of it is visible before it completes, and the final text equals the saved reply.
- [ ] **U2** e2e: the counter reads n of 7 and rises only when a reply is saved; a conversation seeded at 7 shows the complete state and no place to write.
- [ ] **U3** e2e: a person with a drop for the current date, and one whose zone puts them on a date before their latest drop, each see the done message, a control that opens their latest drop's conversation, a control to the Feed, and no place to write.
- [ ] **U4** e2e: with the create request forced to fail, the text stays on screen and retrying creates exactly one drop; the same holds when the server saved the drop but the response was dropped.
- [ ] **U5** e2e: with the clock moved past midnight while writing, submitting saves nothing, the text stays, the day-changed message shows and the new date's question is displayed.
- [ ] **U5b** e2e: submitting an empty drop keeps the question and the writing area on screen; a drop over 5,000 characters shows a message stating the limit; a message over 2,000 characters cannot be sent and the limit is shown.
- [ ] **U6** e2e: a failed opening reply and a failed later reply each show an error and a retry control, and retry succeeds; reopening a conversation whose reply is in progress shows a waiting indicator and no place to write, then the reply when it lands; a drop whose opening reply never started gets it on opening the conversation; with the stub cutting the connection mid-stream, and with the app sent to the background mid-stream, the waiting indicator shows and then the whole saved reply, with no retry control; stopping the app mid-reply and relaunching shows the whole reply saved.
- [ ] **U7** e2e: a conversation offers a way to Today and to the Feed, and the tab bar is visible while the keyboard is closed.
- [ ] **U8** e2e: the Feed lists the person's drops newest first, each with date, question and text; with 31 drops seeded, scrolling reaches all 31.
- [ ] **U9** e2e: opening a drop from the Feed shows its conversation with the seeded messages in the order they were sent, and one with exchanges left accepts a message.
- [ ] **U10** e2e: a person with no drops sees the Feed's empty-state message and a control to Today.
- [ ] **U11** e2e: a nonexistent conversation link and another person's conversation link show not-found with a control to the Feed; the same for an analysis link with a control to the analysis list.
- [ ] **U12** e2e: requesting an analysis shows a generating indicator and a disabled request control until it is saved, then the full analysis is displayed with no further action; a forced failure shows an error and a retry; a second session shows it generating; returning after a timed-out request shows the request control; stopping the app during generation and relaunching shows it generating or saved.
- [ ] **U13** e2e: Insights lists analyses newest first, each with its saved date and summary; one opens in full and offers a way back to the list.
- [ ] **U14** e2e: with no analyses, Insights shows the empty-state message with progress n of 3 and no request control under 3 drops, and the request control at 3.
- [ ] **U15** e2e: with the data request forced to fail, Today, a conversation, the Feed, Insights, an analysis and Profile each show an error with a retry, not an empty, done or not-found state. Mutant: return an empty list on error; the test must fail.
- [ ] **U16** `pnpm check:locale` reads the built app's `Info.plist` and finds English as the only localization, and a Maestro flow over every screen finds no language control. Mutant: add a second localization; the check must fail.
- [ ] **U17** e2e: signing out from Profile shows sign-in, and opening Today, Feed, Insights, Profile, a conversation link and an analysis link afterwards each show sign-in.
- [ ] **U18** e2e: with the server clock set 10 seconds before local midnight before Today loads and unsent text typed, the app's own timer refreshes Today: the text stays, the day-changed message and the new question show; with the clock moved past midnight while the app is in the background, returning does the same; with a drop for the new date created by another session while the app is in the background, returning shows the done state and the text is gone. Mutant: remove the foreground refresh; the background case must fail.
- [ ] **U19** e2e: Profile's delete control shows a confirmation saying every drop, conversation and analysis is erased permanently and cannot be recovered; cancelling leaves the feed and analyses unchanged; confirming shows sign-in and the API holds no rows for the user; with deletion forced to fail, an error and a retry show, the person stays signed in, and retry succeeds. Mutant: send the delete request before the confirmation; the cancel case must fail.
- [ ] **U20** e2e: with the account deleted through a second session, the app's next request shows sign-in.
- [ ] **U21** `pnpm check:bundle` exports the iOS bundle for every EAS profile and finds, in the development and production bundles, no e2e session-injection code; in every bundle, no private-key, Anthropic-key or bypass-secret pattern (in CI) and, on the operator's machine, no value from the operator secret source other than the Supabase URL and anon key (the check fails if that source is missing or holds an empty value); the production build's `Info.plist` has no App Transport Security exception for plain HTTP; the app's resolved dependency tree contains no analytics or crash-reporting SDK from a checked-in deny list. Mutants: add an analytics package; import the e2e module unconditionally; put a server secret in an `EXPO_PUBLIC_` variable; the check must fail under each.
- [ ] **M1** `pnpm metric:return` runs both checked-in queries against the database the e2e suite just wrote to and prints a number for each (the exact values are proven by B27).

### Phase 8 - Design system, styled screens and the iOS matrix

Starts when the design system in `dropapp`'s `docs/design/` has a `Status: Approved` line and the commit that set it is recorded in Notes (Q7, Q12); the prototype and design system are written and iterated with Luke outside this plan's phases.

- [ ] Build the design tokens and components from `docs/design/` and restyle every Phase 7 screen with them; behavior does not change.
- [ ] Pick the narrowest (375 pt) and widest (440 pt) iPhone simulator device types available for each runtime; if a runtime lacks a 375 pt device, use its narrowest and record that in `AGENTS.md`.
- [ ] `pnpm e2e:layout`: for each screen, and for writing screens with the keyboard up, read the Maestro view hierarchy and compare every visible element's frame with the device's screen width, safe-area insets and keyboard frame.
- [ ] Wire `pnpm test:e2e:ios` to the matrix; record the U1 flow and convert it to a GIF.

**Validation gate**

- [ ] **E1** `pnpm e2e:layout` on the 375 pt and 440 pt simulators finds every visible element within the screen width and the safe area, and on Today and the conversation with the keyboard up, the text field and its submit or send control above the keyboard. Mutant: remove the safe-area padding from the shared screen container; the check must fail.
- [ ] **E2** `pnpm test:e2e:ios` passes the full Phase 7 suite on the styled screens on the iOS 27 and iOS 26 runtimes.
- [ ] **E3** If `dropapp` is public, the U1 GIF is on its `qa-assets` branch and the raw URL returns 200 with an image content type; if private, the GIF is attached to the PR by browser upload; screenshots of every screen at both sizes match the approved design system in Luke's review.

### Phase 9 - Hosted deploy and TestFlight

- [ ] Re-run G0a, G6c, G6d (no `pending` value may remain) and G7b; load the export into Production with `pnpm db:seed:hosted --project production`; set a provisional `RELEASE_DATE`.
- [ ] Deploy the API to Preview, then Production, on Hobby with the two daily cron entries (R33).
- [ ] Build with the production profile, pointing at the production API, and submit to TestFlight (`eas build --platform ios --profile production`, `eas submit --platform ios`); install on a physical iPhone on iOS 27 and one on iOS 26 (an internal TestFlight tester's device if needed).
- [ ] Add `pnpm smoke:disconnect` and `pnpm smoke:hosted`; the operator wakes the Preview project first if it has paused (Q32); each run creates its own Preview user per Q28, agrees at once so the sweep leaves it, deletes it at the end, and sends the protection bypass header.
- [ ] Estimate Hobby headroom from the smoke runs: invocations, Active CPU and WAF-allowed requests per active person-day, recorded in Notes with the number of daily active people at which half of Hobby's monthly allowance is used.

**Validation gate**

- [ ] **P1** On the TestFlight build, on an iOS 27 and an iOS 26 iPhone, signing in with a real Google account completes, shows the agreement screen, and after Agree lands on Today (manual).
- [ ] **P1a** On the TestFlight build, on an iOS 27 and an iOS 26 iPhone, Sign in with Apple completes once sharing the email and once hiding it; the hidden-email account's Profile shows the relay address (manual).
- [ ] **P1b** On the TestFlight build, deleting an account reached with Apple removes Drop from that Apple ID's Sign in with Apple list within 24 hours (manual, in the Apple ID's Sign in with Apple settings).
- [ ] **P1c** `pnpm smoke:disconnect` against the Preview deployment disconnects after the first reply delta and after an analysis request, then polls until the whole reply and the analysis are saved.
- [ ] **P1d** On both hosted Auth projects, a sign-up request with the public key by email, phone or anonymously is refused, and requests to the project's REST and GraphQL endpoints with the anon key get no data, Storage lists no bucket, and a Realtime broadcast on a public channel with the anon key is refused; on Production, a password sign-in for an existing user is refused. Mutant: point the password case at Preview, where it is allowed; the check must fail.
- [ ] **P3** `pnpm smoke:hosted` against Preview agrees, creates a drop, receives a real streamed coach reply, with 3 drops creates a real analysis, then deletes the account and confirms its token gets 401.
- [ ] **P4** `GET /api/v1/health` returns 200 on production; the Vercel logs read within the hour of the smoke contain no journal text; after `pnpm check:pg-logs` inserts, over the Preview `DIRECT_DATABASE_URL` as the runtime role, a drop that violates a constraint and carries a marker string, the Preview project's Postgres logs contain neither the marker nor `Failed query` text.
- [ ] **P5** `pnpm metric:return` runs against production and prints a number or 'no cohort yet'.
- [ ] **P7** On two consecutive days, production's `job_runs` shows each of the three jobs with trigger `cron` at least once a day with outcome `ok`.
- [ ] **P8** Production's firewall configuration shows one rate-limit rule covering every path; from one address, sending all requests within 5 seconds of one 60 s window, requests beyond the 120th to `/api/v1/health`, to an unmatched path and to `/privacy` each get 429.
- [ ] **P9** Production's job route returns 401 to Preview's `CRON_SECRET` and 200 to Production's, both read from the operator secret source.
- [ ] **V3** The production `/privacy` URL returns 200 without credentials.

### Phase 10 - App Store submission

The submit task waits for gates S0a, S0b and S0c; the tasks before it make them pass.

- [ ] Luke supplies the public support contact (Q26); add the contact section to the privacy page and set the agreed Support URL. The contact enters the repo only in this phase.
- [ ] Listing: name, description, keywords, app icon, screenshots for the sizes App Store Connect requires, the privacy policy URL (production `/privacy`), the Support URL, age rating.
- [ ] App Privacy answers from the Phase 6 inventory: Email Address, User ID and Other User Content, linked to the user, not used for tracking, purpose App Functionality.
- [ ] Export compliance: the app uses only standard HTTPS; set `ITSAppUsesNonExemptEncryption` to false.
- [ ] Review notes: sign in with Apple or Google, the agreement screen, and where deletion lives.
- [ ] Move the Production Supabase project to Pro (Q32).
- [ ] Once S0a, S0b and S0c pass: choose manual release, then submit the TestFlight build for review.

**Validation gate**

- [ ] **S0a** Before submission: the production `/privacy` page has a contact section with the contact Luke supplied (Q26), and the App Store Connect Support URL returns 200.
- [ ] **S0b** Before submission, on Hobby: D6, P7 and P8 have passed; over the last 7 days of production `job_runs`, every day has at least one cron run, no run recorded a pending revocation older than 24 hours or an unagreed identity older than 26 hours (one missed cron run tolerated), and the Vercel usage page shows month-to-date invocations and Active CPU under half of Hobby's included amounts.
- [ ] **S0c** Before submission: the Production Supabase project's organization reads as plan Pro, from the Management API (`GET /v1/organizations/{slug}`) or a dashboard screenshot attached to the PR, and the Preview project is unchanged on Free.
- [ ] **S1** App Store Connect shows the build approved by App Review (Pending Developer Release), with the date recorded in the PR.
- [ ] **S2** A table in the PR pairs each App Privacy answer with the privacy page sentence that states it; no answer lacks a sentence and no collected item on the page lacks an answer; the listing's privacy policy URL is the production `/privacy`.

### Phase 11 - Release and Replit shutdown

- [ ] Set `RELEASE_DATE` in production to the release day and redeploy before releasing.
- [ ] Release on that day.
- [ ] If a new iOS major ships before release, amend the plan first (SDK, Xcode, deployment target, test devices).
- [ ] Human: confirm the archive from Phase 1 exists, then stop the Replit deployment the same day and delete its secrets.

**Validation gate**

- [ ] **P2** The hosted questions table matches the Replit export row for row, in export order.
- [ ] **P6** On the release date, the TestFlight app on an iPhone set to `America/Los_Angeles`, signed in with an agreed account, shows question 1 of the export on Today; the App Store listing is live; and the Replit URL no longer serves the app (human-confirmed).
- [ ] **E2r** Gate E2 passes again on the two newest major iOS versions as of the release date.

### Phase 12 - Archive drop-v2 and document

- [ ] Human: once the Replit deployment is stopped (P6) and the question export is confirmed (G0f, P2), archive drop-v2 on GitHub (read-only). Its code, history and `tasks/` stay readable there.
- [ ] Finish `README.md` and `AGENTS.md`: setup, commands, the environment table, test strategy, e2e location (Q16), deploy, TestFlight and release steps, and the `packages/core` import rule.

**Validation gate**

- [ ] **G10** `gh repo view <owner>/drop-v2 --json isArchived` reports true, dated after P6.
- [ ] **G11** `pnpm install --frozen-lockfile && pnpm typecheck && pnpm lint && pnpm test && pnpm test:integration && pnpm build` pass on a clean checkout and in CI, and `pnpm test:e2e:ios` passes on the build Mac (Q16).
- [ ] **G12** A clean clone of `dropapp` following only `README.md` reaches the app running on the simulator against a local API.

## Proof of work

- **Idioms.** This is a rebuild, so behavior gets plain assertions on observable results. Every negative, security or absence claim carries its named mutant in the gate line, and the test must be watched failing under it. No failing-test-first claims: no bug is fixed against the base branch.
- **Suites that must be green:** `pnpm typecheck`, `pnpm lint`, `pnpm test` (core unit tests and app component tests), `pnpm test:integration` (API handlers against local Supabase), `pnpm test:e2e:ios` (Maestro on the iOS simulator, Q15, Q16), `pnpm build`.
- **Real dependencies.** Supabase is real in every integration and e2e test (local stack). The model and Apple's REST API are stubbed locally because they are nondeterministic, billed or need real accounts; H1, P1c and P3 exercise the hosted database and the real model on Vercel, and one opt-in local test runs when `ANTHROPIC_API_KEY` is set. Real Apple and Google sign-in run only on installed builds (A3, P1, P1a), as the PRD requires.
- **Old suite.** drop-v2's Jest suite is not carried over; it stays in the archived repository.
- **PR evidence.** Example JSON for every `/api/v1` endpoint from the running API with one-line field semantics; the U1 GIF (on `qa-assets` if `dropapp` is public, otherwise by browser upload, per E3); the Maestro report; the mutant list with the observed failure for each.

## Requirements coverage

PRD version 9ddb261.
73 live ids (FR-1.a to FR-1.l, FR-2.a to FR-2.p, FR-3.a to FR-3.d, FR-4.a to FR-4.k, FR-5.a to FR-5.k, FR-6.a to FR-6.j, C-1 to C-9), all covered.
Gate text is copied verbatim from the phases.

| PRD id | Requirement (short) | Phase | Gate line that proves it | Proof idiom |
|---|---|---|---|---|
| FR-1.a | Today shows question, date, place to write | 5, 7 | **B1** A person with no drops, and a person whose latest drop date is before the current date, each get today's question, today's date and can-write true; a person whose current date is the same as, or before, their latest drop's date gets the done state with that drop's id.<br>**U1** e2e, fresh person and a returning person whose latest drop is on an earlier date: Today shows the question, the date and a place to write; submitting lands in the conversation with the question and drop above the messages; the opening reply appears with no input from the person, part of it is visible before it completes, and the final text equals the saved reply. | plain assertion |
| FR-1.b | Today is the device zone's date; dates are kept | 5 | **B2** With the clock fixed, `Pacific/Auckland` and `America/Los_Angeles` each resolve to their own calendar date; two people on the same date get the same question; a drop, a message and an analysis each keep the date of the request that created them when later read from another zone. | plain assertion |
| FR-1.c | Exported questions, fixed order from release date | 5, 11 | **B3** With release date R and a list of n questions: R shows question 1, R+1 question 2, R+n question 1, R-1 question n; none of these reads changes any row.<br>**P2** The hosted questions table matches the Replit export row for row, in export order.<br>**P6** On the release date, the TestFlight app on an iPhone set to `America/Los_Angeles`, signed in with an agreed account, shows question 1 of the export on Today; the App Store listing is live; and the Replit URL no longer serves the app (human-confirmed). | plain assertion |
| FR-1.d | Empty drop refused | 5, 7 | **B4** Drop text: empty and whitespace-only return 400 and store nothing; 5,001 characters returns 400 naming the limit; 5,000 is accepted. Mutant for each: remove the check; its case must fail.<br>**U5b** e2e: submitting an empty drop keeps the question and the writing area on screen; a drop over 5,000 characters shows a message stating the limit; a message over 2,000 characters cannot be sent and the limit is shown. | mutation: remove each check; plain assertion |
| FR-1.e | 5,000 character limit | 5, 7 | **B4** Drop text: empty and whitespace-only return 400 and store nothing; 5,001 characters returns 400 naming the limit; 5,000 is accepted. Mutant for each: remove the check; its case must fail.<br>**U5b** e2e: submitting an empty drop keeps the question and the writing area on screen; a drop over 5,000 characters shows a message stating the limit; a message over 2,000 characters cannot be sent and the limit is shown. | mutation: remove each check; plain assertion |
| FR-1.f | Submit lands in the conversation | 7 | **U1** e2e, fresh person and a returning person whose latest drop is on an earlier date: Today shows the question, the date and a place to write; submitting lands in the conversation with the question and drop above the messages; the opening reply appears with no input from the person, part of it is visible before it completes, and the final text equals the saved reply. | plain assertion |
| FR-1.g | Done state | 5, 7 | **B1** A person with no drops, and a person whose latest drop date is before the current date, each get today's question, today's date and can-write true; a person whose current date is the same as, or before, their latest drop's date gets the done state with that drop's id.<br>**U3** e2e: a person with a drop for the current date, and one whose zone puts them on a date before their latest drop, each see the done message, a control that opens their latest drop's conversation, a control to the Feed, and no place to write. | plain assertion |
| FR-1.h | One drop per date | 5 | **B5** A second drop for the same date returns 409 `already_dropped`, two simultaneous creates yield one drop, and a duplicate row inserted directly, bypassing the API, is refused by the database. Mutant: drop the unique index; the direct-insert case must fail. | mutation: drop the unique index |
| FR-1.i | Failed submit keeps text, no duplicate | 5, 7 | **B6c** A create repeated with the same `Idempotency-Key` returns the same drop and leaves one row, including when the first response was never delivered and when the repeat arrives after midnight; person B sending person A's key gets their own result, never A's drop; a create that is both already dropped and day-changed returns `already_dropped`.<br>**U4** e2e: with the create request forced to fail, the text stays on screen and retrying creates exactly one drop; the same holds when the server saved the drop but the response was dropped. | plain assertion |
| FR-1.j | Only the current date, never on or before the latest | 5 | **B6** A date supplied in the request body is ignored; a create whose zone-derived date is the same as, or earlier than, the latest drop's date returns 409; two simultaneous creates from different zones yield one drop. Mutants: remove the latest-date comparison; remove the person lock; the matching case must fail. | mutation: remove the date comparison; remove the lock |
| FR-1.k | Date change while writing saves nothing | 5, 7 | **B6b** A create carrying the question shown before midnight, sent after the derived date has moved on, returns 409 `day_changed` and stores nothing. Mutant: remove the question precondition; the test must fail.<br>**U5** e2e: with the clock moved past midnight while writing, submitting saves nothing, the text stays, the day-changed message shows and the new date's question is displayed. | mutation: remove the question precondition; plain assertion |
| FR-1.l | Foreground and date change refresh Today | 5, 7 | **B6d** `GET /today` returns `seconds_until_next_date` equal to the seconds from the application clock to the next local midnight in the request's zone, including across a daylight-saving change in `America/Los_Angeles`.<br>**U18** e2e: with the server clock set 10 seconds before local midnight before Today loads and unsent text typed, the app's own timer refreshes Today: the text stays, the day-changed message and the new question show; with the clock moved past midnight while the app is in the background, returning does the same; with a drop for the new date created by another session while the app is in the background, returning shows the done state and the text is gone. Mutant: remove the foreground refresh; the background case must fail. | plain assertion; mutation: remove the foreground refresh |
| FR-2.a | Question, drop and messages in order | 7 | **U1** e2e, fresh person and a returning person whose latest drop is on an earlier date: Today shows the question, the date and a place to write; submitting lands in the conversation with the question and drop above the messages; the opening reply appears with no input from the person, part of it is visible before it completes, and the final text equals the saved reply.<br>**U9** e2e: opening a drop from the Feed shows its conversation with the seeded messages in the order they were sent, and one with exchanges left accepts a message. | plain assertion |
| FR-2.b | Opening reply appears unprompted | 7 | **U1** e2e, fresh person and a returning person whose latest drop is on an earlier date: Today shows the question, the date and a place to write; submitting lands in the conversation with the question and drop above the messages; the opening reply appears with no input from the person, part of it is visible before it completes, and the final text equals the saved reply. | plain assertion |
| FR-2.c | Reply visible before complete; saved equals shown | 2, 7 | **G6** The stream parser, fed a body split mid-event and mid multi-byte character, yields the deltas in order and exactly one terminal event; a body that ends without a terminal event yields an incomplete-stream result.<br>**U1** e2e, fresh person and a returning person whose latest drop is on an earlier date: Today shows the question, the date and a place to write; submitting lands in the conversation with the question and drop above the messages; the opening reply appears with no input from the person, part of it is visible before it completes, and the final text equals the saved reply. | plain assertion |
| FR-2.d | Reply built from question, drop, earlier messages | 5 | **B7** For the opening reply and each later reply, the scripted model receives the question, the drop and every earlier saved message of that conversation in order, and no text from a second seeded conversation. Mutant: leave the drop out of the context; the test must fail. | mutation: omit the drop from context |
| FR-2.e | 7 exchanges; opening reply is not one | 5 | **B8** After the opening reply exchanges used is 0; it equals the count of person messages with a saved reply; the 7th exchange succeeds; an 8th message returns 409 and stores nothing. Mutant: remove the limit check; the test must fail. | mutation: remove the limit check |
| FR-2.f | Counter of exchanges used | 7 | **U2** e2e: the counter reads n of 7 and rises only when a reply is saved; a conversation seeded at 7 shows the complete state and no place to write. | plain assertion |
| FR-2.g | Complete after 7; further message refused | 5, 7 | **B8** After the opening reply exchanges used is 0; it equals the count of person messages with a saved reply; the 7th exchange succeeds; an 8th message returns 409 and stores nothing. Mutant: remove the limit check; the test must fail.<br>**U2** e2e: the counter reads n of 7 and rises only when a reply is saved; a conversation seeded at 7 shows the complete state and no place to write. | mutation: remove the limit check; plain assertion |
| FR-2.h | Warn on 6th, close on 7th | 5 | **B9** The model request for exchange 6 contains the one-message-left instruction, for exchange 7 the close-and-summarize instruction, and for exchanges 1 to 5 neither. | plain assertion |
| FR-2.i | Message empty or over 2,000 refused | 5, 7 | **B10** Message text: empty, whitespace-only and 2,001 characters return 400; 2,000 is accepted. Mutant: remove the check; the test must fail.<br>**U5b** e2e: submitting an empty drop keeps the question and the writing area on screen; a drop over 5,000 characters shows a message stating the limit; a message over 2,000 characters cannot be sent and the limit is shown. | mutation: remove the check; plain assertion |
| FR-2.j | Failed reply shows error and retry | 7 | **U6** e2e: a failed opening reply and a failed later reply each show an error and a retry control, and retry succeeds; reopening a conversation whose reply is in progress shows a waiting indicator and no place to write, then the reply when it lands; a drop whose opening reply never started gets it on opening the conversation; with the stub cutting the connection mid-stream, and with the app sent to the background mid-stream, the waiting indicator shows and then the whole saved reply, with no retry control; stopping the app mid-reply and relaunching shows the whole reply saved. | plain assertion |
| FR-2.k | Message saved once; one reply per message | 5 | **B10b** A message create repeated with the same `Idempotency-Key`, including after a dropped response, returns the saved message, leaves one person message and starts no second reply; a message create without the key returns 400. Mutant: ignore the key; the test must fail.<br>**B11** A scripted model error ends the stream with an `error` event (or an error status when nothing was sent), leaves the person's message saved once and no coach message; three retries still leave one person message and each asks for a reply to it; exchanges used is unchanged until a reply is saved; a transient model error before any text is sent is retried without duplicated text, and one after text has been sent is not retried. During a retry the pending state reads `in_progress`, not `failed`.<br>**B12** Two overlapping reply attempts for one message, and for one drop's opening reply, save exactly one coach reply with exactly one model call; a duplicate coach reply inserted directly is refused by the database; a reply request for a target that already has a saved reply returns 409 with no model call; a late save that hits the unique index reports success and leaves one reply. Mutants: remove the reply claim (the one-model-call case must fail); drop each partial unique index in R8 (the direct-insert case must fail). | mutation: ignore the key; plain assertion; mutation: remove the reply claim; drop each index |
| FR-2.l | Reply whole or nothing; finishes after close; 2 minute limit | 5, 7, 9 | **B13** A stream aborted midway saves no coach message; a client disconnect mid-stream still ends with the whole reply saved; with the clock advanced past 2 minutes the attempt reads as failed, its late completion is discarded, and a retry is accepted at once after any failure.<br>**U6** e2e: a failed opening reply and a failed later reply each show an error and a retry control, and retry succeeds; reopening a conversation whose reply is in progress shows a waiting indicator and no place to write, then the reply when it lands; a drop whose opening reply never started gets it on opening the conversation; with the stub cutting the connection mid-stream, and with the app sent to the background mid-stream, the waiting indicator shows and then the whole saved reply, with no retry control; stopping the app mid-reply and relaunching shows the whole reply saved.<br>**P1c** `pnpm smoke:disconnect` against the Preview deployment disconnects after the first reply delta and after an analysis request, then polls until the whole reply and the analysis are saved. | plain assertion |
| FR-2.m | No new message while a reply is pending | 5 | **B14** While a message or the drop has no saved reply, a new message returns 409, including from a second session; two simultaneous messages on one conversation save one. Mutants: remove the pending check; remove the person lock; the matching case must fail. | mutation: remove the pending check; remove the person lock |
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
| FR-5.a | Signed-out sees only sign-in, privacy, agreement | 4, 7 | **A6** One table-driven test: every route in the route table except health returns 401 with no credentials, an expired token and a malformed token, and the job route also returns 401 to a valid user token; re-run at the end of Phase 5 over the full table. Mutant: remove `requireUser` from one handler; the test must fail.<br>**A1** e2e: a signed-out app opening at Today, Feed, Insights, Profile, a conversation link and an analysis link shows sign-in each time, with only the privacy link reachable from it, and no seeded journal text. Mutant: remove the signed-in guard from one screen; the test must fail. | mutation: remove requireUser; remove the signed-in guard |
| FR-5.b | Sign in with Google | 7, 9 | **A3** Deferred until Phase 0b is done (Phase 7 closes without it; Phase 9 waits for it): on a physical iPhone, the development build pointed at the API running on the build Mac with `NODE_ENV=production` (so no test seam is active), configured from the operator secret source for the Preview project and reached over the LAN, so no bypass secret is in the build, completes Continue with Google with a real Google account and reaches the agreement screen (manual).<br>**P1** On the TestFlight build, on an iOS 27 and an iOS 26 iPhone, signing in with a real Google account completes, shows the agreement screen, and after Agree lands on Today (manual). | manual check on an installed build (PRD) |
| FR-5.c | First agreed sign-in creates the account | 5 | **K1** A brand-new identity's `GET /me` reports `agreed` false; after `POST /consent` its first data request succeeds with an empty feed, with no other step, and its account records the agreement version. | plain assertion |
| FR-5.d | Cancelled or failed Apple or Google step | 7 | **A4** Component test: with the Apple module and the Google module each made to report a cancel and then an error, the sign-in screen shows the did-not-complete message, stores no session and calls `signInWithIdToken` never; a failed Apple code post, and an Apple session whose token `GET /me` reports missing, each sign out and show the same message, and tapping sign-in again starts a new attempt. Mutant: ignore the cancel result and continue sign-in; the test must fail. | mutation: ignore the cancel result |
| FR-5.e | Lands on Today after sign-in and after agreeing | 7, 9 | **A2** e2e: an app launched with an injected session of an agreed account lands on Today.<br>**K5** e2e: a new identity sees the agreement screen naming Anthropic and cannot reach Today; Agree lands on Today; for a second new identity, Decline lands on sign-in and the API then holds no auth user for it; for a third, stopping the app on the agreement screen and relaunching shows sign-in and the API holds no auth user for it. Mutant: route an unagreed session to Today; the test must fail.<br>**P1** On the TestFlight build, on an iOS 27 and an iOS 26 iPhone, signing in with a real Google account completes, shows the agreement screen, and after Agree lands on Today (manual). | plain assertion |
| FR-5.f | Stays signed in; reinstall signs in again; account kept | 7 | **A5** e2e, with the local access-token lifetime set to 60 seconds: an app stopped and relaunched is still signed in; an app left in the background past expiry and brought back makes its next requests successfully, with three requests getting 401 at once causing one refresh; after uninstalling and reinstalling the app it shows sign-in, and signing in again as the same identity shows the earlier drops. Mutants: remove the first-launch Keychain clear (the reinstall case must fail); clear the session on the first 401 without refreshing (the expiry case must fail). | mutation: remove the first-launch Keychain clear; clear on the first 401 |
| FR-5.g | Sign in with Apple, including hidden email | 9 | **P1a** On the TestFlight build, on an iOS 27 and an iOS 26 iPhone, Sign in with Apple completes once sharing the email and once hiding it; the hidden-email account's Profile shows the relay address (manual). | manual check on an installed build (PRD) |
| FR-5.h | Same verified email is one account; hidden email is its own | 4 | **A11** On the test Auth server: ID tokens from the two stub issuers with the same verified email reach one user id and one account; a token with that email and `email_verified` false gets a new user id; a token with a relay-style address reaches its own user id. Mutant: turn email confirmation off in the test Auth config; the unverified case must then link and the test fail. | mutation: turn email confirmation off |
| FR-5.i | Sign-in links to the privacy policy | 7 | **A12** e2e: tapping the privacy link on sign-in, and on Profile, opens the privacy page and returning shows the screen it came from. | plain assertion |
| FR-5.j | Agreement before Today; decline keeps nothing; server refuses unagreed | 4, 5, 7 | **K2** `POST /consent/decline` by an unagreed identity leaves no row for it in `auth.users` or `auth.identities` and queues its Apple token; its next sign-in gets a new user id with `agreed` false; decline by an agreed account returns 409 and changes nothing. Mutant: skip the agreed check; the 409 case must fail.<br>**K3** For an identity that has not agreed, every data route in the route table (today, drops, drop create, drop state, reply, message create, analyses, analysis request, analysis status) returns 403 `consent_required`, stores nothing and makes no model call. Mutant, applied per route: remove the agreement check from that route; its case must fail.<br>**K4** With the clock advanced past 1 hour, a job run erases unagreed identities older than that and leaves agreed accounts and younger unagreed identities; `POST /consent` and the sweep started together on an identity at the 1-hour edge end with either an account or no identity, never an erased agreed account, and neither fails. Mutants: drop the unagreed filter from the sweep; drop the person lock from the sweep; claim the `auth.users` row with `for update` before the person lock; the matching case must fail.<br>**D6** With the opportunistic trigger on and a revocation and an expired unagreed identity pending: a signed-in request by another person after the lease has expired starts one run that revokes the row and sweeps the identity; 20 simultaneous requests start exactly one run; a request one second before the lease expires starts none and writes nothing, and one a second after starts one. Mutant: remove the lease; the simultaneous case must fail.<br>**J1** `GET /api/v1/jobs/run` with the `CRON_SECRET` bearer and user agent `vercel-cron/1.0` runs the three jobs and writes one `job_runs` row per job with trigger `cron`, an outcome from the enum and the oldest pending age; a repeated run does no further work; it prunes expired `rate_limits` windows, `job_runs` older than 30 days, and a failed analysis only when a newer analysis exists; a bearer that differs in its last character returns 401 and writes nothing. Mutant: skip the secret check; the 401 case must fail.<br>**K5** e2e: a new identity sees the agreement screen naming Anthropic and cannot reach Today; Agree lands on Today; for a second new identity, Decline lands on sign-in and the API then holds no auth user for it; for a third, stopping the app on the agreement screen and relaunching shows sign-in and the API holds no auth user for it. Mutant: route an unagreed session to Today; the test must fail. | mutation: skip the agreed check; remove the agreement check per route; drop the unagreed filter or the lock; lock auth.users first; remove the lease; skip the secret check; route an unagreed session to Today |
| FR-5.k | Apple revoked in settings signs out by next launch | 7 | **A13** Component test: at launch with an Apple-reached session, a credential state of REVOKED or NOT_FOUND signs out and shows sign-in, AUTHORIZED keeps the session, an error keeps the session and checks again at the next launch, and the revoke listener firing signs out. Mutant: skip the launch check; the test must fail. | mutation: skip the launch check |
| FR-6.a | Profile shows the email, relay address for hidden email | 7 | **A7** e2e: Profile shows the signed-in account's email, including a seeded relay address for an Apple hidden-email identity, and contains no editable field. Mutant: add a text field to Profile; the test must fail. | plain assertion |
| FR-6.b | Sign out | 4, 7 | **A8** After sign-out the old bearer token gets 401. Mutants: skip session revocation; verify the token locally instead of with the Auth server; the test must fail under each.<br>**U17** e2e: signing out from Profile shows sign-in, and opening Today, Feed, Insights, Profile, a conversation link and an analysis link afterwards each show sign-in. | mutation: skip revocation; verify locally; plain assertion |
| FR-6.c | No editable fields | 7 | **A7** e2e: Profile shows the signed-in account's email, including a seeded relay address for an Apple hidden-email identity, and contains no editable field. Mutant: add a text field to Profile; the test must fail. | mutation: add a text field to Profile |
| FR-6.d | Deletion with confirmation erases everything; new sign-in is new | 3, 4, 7 | **D0** The erase function on a person with an account, an Apple token, drops linked to a saved analysis, messages, failed analyses and `rate_limits` rows leaves no row for that user id in any public table, in `rate_limits`, or in `auth.users`, `auth.identities` and `auth.sessions`; `auth.audit_log_entries` gained no row during the test (if the local stack cannot turn audit logs off, this clause runs in H1 instead and Constraints records it); `apple_revocations` gains their token; a second person's rows are untouched. Mutant: remove `on delete cascade` from `messages.drop_id`; the test must fail.<br>**D1** `DELETE /account` on an account with drops linked to a saved analysis, messages, analyses and an Apple token returns 204 and leaves no row for that user id in any public table or in `auth.users`, `auth.identities` and `auth.sessions`; a later sign-in with either identity that reached it gets a new user id, `agreed` false and, after agreeing, `GET /me` reports `agreed` true with a new account. Mutant: remove `on delete cascade` from `analyses.user_id`; the test must fail.<br>**U19** e2e: Profile's delete control shows a confirmation saying every drop, conversation and analysis is erased permanently and cannot be recovered; cancelling leaves the feed and analyses unchanged; confirming shows sign-in and the API holds no rows for the user; with deletion forced to fail, an error and a retry show, the person stays signed in, and retry succeeds. Mutant: send the delete request before the confirmation; the cancel case must fail. | mutation: remove a cascade; plain assertion |
| FR-6.e | Not confirming keeps everything | 7 | **U19** e2e: Profile's delete control shows a confirmation saying every drop, conversation and analysis is erased permanently and cannot be recovered; cancelling leaves the feed and analyses unchanged; confirming shows sign-in and the API holds no rows for the user; with deletion forced to fail, an error and a retry show, the person stays signed in, and retry succeeds. Mutant: send the delete request before the confirmation; the cancel case must fail. | mutation: send the delete before confirmation |
| FR-6.f | Profile links to the privacy policy | 7 | **A12** e2e: tapping the privacy link on sign-in, and on Profile, opens the privacy page and returning shows the screen it came from. | plain assertion |
| FR-6.g | Public privacy policy page with required contents | 6, 9 | **V1** `pnpm check:privacy` against a Preview deployment, sending the protection bypass header and no credentials, gets 200 with an HTML content type for `/privacy` and finds a section for each of: what is collected and how, uses, third parties naming Anthropic, Supabase, Vercel, Apple and Google, retention, account deletion.<br>**V3** The production `/privacy` URL returns 200 without credentials. | plain assertion |
| FR-6.h | In-flight work discarded; deletion all or nothing | 4, 5, 7 | **D2** Deleting the account while a reply stream and an analysis generation are in flight, and again while an analysis save is midway: afterwards no row exists for that user id in any table other than `rate_limits` counters written after the erase (which hold no text and are pruned with their window), and captured logs contain no seeded journal text. Mutants: make the reply save an insert without the claim check and drop the `messages.drop_id` foreign key; drop the person lock from the analysis save; the matching case must fail.<br>**D3** With a fault injected after the Apple token is queued and before commit, `DELETE /account` returns 5xx `deletion_failed`, every row is unchanged, the queue holds nothing new, and the session still works; a retry then succeeds. Mutant: delete the person's rows in a transaction committed before the auth user is deleted; the test must fail.<br>**U19** e2e: Profile's delete control shows a confirmation saying every drop, conversation and analysis is erased permanently and cannot be recovered; cancelling leaves the feed and analyses unchanged; confirming shows sign-in and the API holds no rows for the user; with deletion forced to fail, an error and a retry show, the person stays signed in, and retry succeeds. Mutant: send the delete request before the confirmation; the cancel case must fail. | mutation: save without the claim check and foreign key; drop the lock from the analysis save; split the transaction |
| FR-6.i | Other devices return to sign-in | 5, 7 | **D4** After deletion from one session, a second session of the same account gets 401 on every route in the route table. Mutant: verify the token locally (signature and expiry only); the test must fail.<br>**U20** e2e: with the account deleted through a second session, the app's next request shows sign-in. | mutation: verify the token locally; plain assertion |
| FR-6.j | Apple ID no longer lists Drop; erasure independent; within 24 hours | 4, 9, 10 | **D5** After deleting an Apple-reached account, the stub Apple revoke endpoint receives the stored refresh token with a client secret signed by the configured key; with the stub failing every attempt, the account is still erased, the deletion request made 4 attempts in total (its backoff waits on the application clock, which the test advances), and the queue row stays; a job run then revokes it and deletes the row; a job run started during the in-request sequence sends no call while that claim is live; a stub that never answers is abandoned after 10 s; no transaction is open during any stub call. Mutants: call revoke inside the erase transaction and fail it (the erasure case must fail); remove the claim condition (the overlapping-run case must fail).<br>**D6** With the opportunistic trigger on and a revocation and an expired unagreed identity pending: a signed-in request by another person after the lease has expired starts one run that revokes the row and sweeps the identity; 20 simultaneous requests start exactly one run; a request one second before the lease expires starts none and writes nothing, and one a second after starts one. Mutant: remove the lease; the simultaneous case must fail.<br>**J1** `GET /api/v1/jobs/run` with the `CRON_SECRET` bearer and user agent `vercel-cron/1.0` runs the three jobs and writes one `job_runs` row per job with trigger `cron`, an outcome from the enum and the oldest pending age; a repeated run does no further work; it prunes expired `rate_limits` windows, `job_runs` older than 30 days, and a failed analysis only when a newer analysis exists; a bearer that differs in its last character returns 401 and writes nothing. Mutant: skip the secret check; the 401 case must fail.<br>**P1b** On the TestFlight build, deleting an account reached with Apple removes Drop from that Apple ID's Sign in with Apple list within 24 hours (manual, in the Apple ID's Sign in with Apple settings).<br>**P7** On two consecutive days, production's `job_runs` shows each of the three jobs with trigger `cron` at least once a day with outcome `ok`.<br>**S0b** Before submission, on Hobby: D6, P7 and P8 have passed; over the last 7 days of production `job_runs`, every day has at least one cron run, no run recorded a pending revocation older than 24 hours or an unagreed identity older than 26 hours (one missed cron run tolerated), and the Vercel usage page shows month-to-date invocations and Active CPU under half of Hobby's included amounts. | mutation: revoke inside the erase transaction; remove the claim condition; remove the lease; skip the secret check; manual check on an installed build (PRD); run record |
| C-1 | Private to the person; other's item equals nonexistent | 5 | **B17** One table-driven test: for every route in the route table that takes an id, person B gets a 404 identical to a nonexistent id, B's feed, today, analysis list and analysis status contain nothing of A's, and B's writes to A's drop store nothing and make no model call even when A's own request would get 409. Mutant, applied per route: drop the user filter from that route's query; its case must fail. | mutation: drop the user filter |
| C-2 | No journal text in logs or analytics | 5, 7 | **B23** Captured API logs and Postgres logs, for a full drop, conversation and analysis flow; for forced database failures that are a constraint violation on a drop and on a message, inside a reply save with the client still connected, inside a background reply save and inside an analysis save; and for a forced model error, contain none of the seeded drop, message or analysis strings, as do the 5xx bodies and `job_runs`. Mutants: log one response body; log a caught error object; use Hono's default error handler; call Hono's `stream` helper without `onError`; leave a save unawaited and make it reject; reset the runtime role's log settings to default; the test must fail under each.<br>**U21** `pnpm check:bundle` exports the iOS bundle for every EAS profile and finds, in the development and production bundles, no e2e session-injection code; in every bundle, no private-key, Anthropic-key or bypass-secret pattern (in CI) and, on the operator's machine, no value from the operator secret source other than the Supabase URL and anon key (the check fails if that source is missing or holds an empty value); the production build's `Info.plist` has no App Transport Security exception for plain HTTP; the app's resolved dependency tree contains no analytics or crash-reporting SDK from a checked-in deny list. Mutants: add an analytics package; import the e2e module unconditionally; put a server secret in an `EXPO_PUBLIC_` variable; the check must fail under each. | mutation: log a response body or error; use the default error handler or a stream without onError; reset the log settings; add an analytics package |
| C-3 | Fits 375 to 440 pt, safe areas, controls above keyboard | 8 | **E1** `pnpm e2e:layout` on the 375 pt and 440 pt simulators finds every visible element within the screen width and the safe area, and on Today and the conversation with the keyboard up, the text field and its submit or send control above the keyboard. Mutant: remove the safe-area padding from the shared screen container; the check must fail. | mutation: remove the safe-area padding |
| C-4 | Limits hold for any client | 5 | **B24** `pnpm check:direct-api` confirms the test files of gates B4, B5, B6, B6b, B8, B10, B14, B16, B18, B21 and K3 import no module from `apps/mobile`. Mutant: import an `apps/mobile` module in one; the check must fail.<br>**K3** For an identity that has not agreed, every data route in the route table (today, drops, drop create, drop state, reply, message create, analyses, analysis request, analysis status) returns 403 `consent_required`, stores nothing and makes no model call. Mutant, applied per route: remove the agreement check from that route; its case must fail. | mutation: import an app module; remove the agreement check per route |
| C-5 | English only | 7 | **U16** `pnpm check:locale` reads the built app's `Info.plist` and finds English as the only localization, and a Maestro flow over every screen finds no language control. Mutant: add a second localization; the check must fail. | mutation: add a second localization |
| C-6 | Flows completable by a client other than the iPhone app | 5 | **B0** Every Phase 5 integration test authenticates with a bearer token of an agreed account, and together they complete drop, conversation, feed, analysis, the Profile email, sign-out and account deletion through `packages/api-client` in Node, outside the iPhone app. | plain assertion |
| C-7 | Load failure shows error with retry | 7 | **U15** e2e: with the data request forced to fail, Today, a conversation, the Feed, Insights, an analysis and Profile each show an error with a retry, not an empty, done or not-found state. Mutant: return an empty list on error; the test must fail. | mutation: return empty on error |
| C-8 | Every flow on the two newest major iOS versions | 8, 9, 11 | **E2** `pnpm test:e2e:ios` passes the full Phase 7 suite on the styled screens on the iOS 27 and iOS 26 runtimes.<br>**E2r** Gate E2 passes again on the two newest major iOS versions as of the release date.<br>**P1** On the TestFlight build, on an iOS 27 and an iOS 26 iPhone, signing in with a real Google account completes, shows the agreement screen, and after Agree lands on Today (manual). | plain assertion |
| C-9 | Accepted by App Review; listing privacy matches the page | 10 | **S1** App Store Connect shows the build approved by App Review (Pending Developer Release), with the date recorded in the PR.<br>**S2** A table in the PR pairs each App Privacy answer with the privacy page sentence that states it; no answer lacks a sentence and no collected item on the page lacks an answer; the listing's privacy policy URL is the production `/privacy`. | external result (App Review) and side-by-side check |
| Metric | 7-day return, and return after a first analysis, excluding deleted accounts | 5, 7 | **B27** With `release_date` and `as_of` given, a fixed seeded cohort gives the hand-computed 7-day return and return-after-first-analysis values exactly, by week counted from the release date, including these boundary people: only the coach's opening reply and no person message (excluded); first person message on date 8 (excluded); second drop on date 7 and on date 8; a drop on the analysis's saved date and on date 8 after it; first drop before the release date (excluded); a cohort whose last first-drop date plus 7 is not before `as_of` minus 1 (not reported), for both metrics; first drops on the first and last day of a week; a person erased by the R29 path (absent from every count). Return after a first analysis groups people by the week of their first analysis's `saved_local_date`.<br>**M1** `pnpm metric:return` runs both checked-in queries against the database the e2e suite just wrote to and prints a number for each (the exact values are proven by B27). | plain assertion |

## Lane map (only if fanned out)

| Lane | Phases | One-line scope | Depends on / lands after | Dispatch issue (if any) | Status |
|---|---|---|---|---|---|
| - | - | - | - | - | - |

## Amendments

- **2026-12-13** (Claude, session 01KUT551Vqhevc1ar6jzpKaw): retargeted from a Next.js web app to a native iPhone app against PRD 9ddb261 (amending ed29ce0), per Luke's decisions Q8 to Q12.
- **2026-12-13** (Claude, same session): recorded Luke's decisions on Q13 to Q27 (Q26 deferred to Phase 10).
- **2026-12-13** (Claude, same session): folded adversarial review round 1. Main changes: job route on GET with durable `job_runs` and a lease; person lock on every write; Data API off; `drops.analysis_id` replaces the join table; token-budget cost limits and per-environment Anthropic workspaces; stream recovery and message idempotency; token refresh; hosted spike H1; app behavior split from styling (Phases 7 and 8); environment table; Luke's decision to stay on Hobby at release. Opened Q28 to Q30.
- **2026-12-13** (Claude, same session): recorded Luke's decisions on Q28 to Q30. The rebuild moves to a new `dropapp` repository (Phase 0 creates it, Phase 2 seeds it, Phase 12 archives drop-v2); Preview-only password sign-in for smoke tests; tighter cost limits.
- **2026-12-13** (Claude, same session): folded adversarial review round 2 and Luke's cost follow-up. Main changes: Phase 0 split into 0a and 0b; hosted migrations from Phase 3; a cost-derived daily budget with a new-account share; one error boundary; no transaction across Apple calls; the sweep never locks `auth.users` first; audit logs off; Vercel monorepo build and a WAF rule; outcome-based S0b; K1, K3, D2 and D4 moved to Phase 5; U and Phase 0 gate renumbering. Opened Q31 and Q32.
- **2026-12-13** (Claude, same session): recorded Luke's decisions on Q31 (25% new-account share) and Q32 (Free until launch, Production to Pro before submission, gate S0c).
- **2026-12-13** (Claude, same session): folded adversarial review round 3. Main changes: `pending` Apple values so deployments run before Phase 0b; an operator secret source for value checks; every stream through the error boundary; budget reservations with UTC days and a per-person cap; one WAF rule on every path; a single revocation claim per retry sequence; Phase 10 submit-task gating; A3 deferred to Phase 0b; hosted checks over the direct URL. Opened Q33 and Q34.
- **2026-12-13** (Claude, same session): recorded Luke's decisions on Q33 (20% per-person daily cost cap) and Q34 (stay on Hobby at release, accepting the terms risk).
- **2026-12-13** (Claude, same session): folded review round 4 and Luke's raise of the per-person cap to 35%: all-or-none reservations released on a lost claim; process-level error handlers; Apple token store exempt from the 401 re-check; `pnpm check:secrets` moved to Phase 2 (G6d) and a cross-environment `CRON_SECRET` check (P9); Realtime public channels off; job time budget; final readability pass.
- **2026-12-13** (Claude, same session): recorded `dropapp`'s creation (private, `main` unprotected pending Luke) and Luke's decision that `docs/design/` starts in `dropapp` without drop-v2 provenance; the seed PR precedes approval.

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

(The Q numbers inside these lines are the PRD's.)

**Metric definition as computed** (PRD definition unchanged): the denominator counts people with a person message (not the coach's opening reply) in their first drop's conversation dated on or before the 7th date after it; cohorts are weeks counted from `RELEASE_DATE`; people whose first drop is before the release date and cohorts whose window has not closed by `as_of` are not reported; return after a first analysis uses the analysis's `saved_local_date`; erased people have no rows, so they are not counted.

**Enabling work beyond the PRD**

- Cost limits (R18, B25): failed replies do not count toward the 7, and sign-up is open, so retries would otherwise be an unbounded cost.
- Row Level Security with no public policies, the Data API off, environment validation, `GET /health`, the index checks (B26) and the CI workflow.
- Apple token storage, the revocation queue, the job route, its lease and `job_runs` (R30, R33): the mechanisms FR-6.j and FR-5.j need on Hobby.
- The model change to `claude-sonnet-5-5` (Q3) and the private database archive (Q6).
- App Store listing items the PRD does not name: Support URL (Q26), screenshots, age rating, export compliance.

**Recorded ids:** EAS project id, App Store Connect Apple ID and the design approval commit are recorded here as Phases 0a, 0b and 8 produce them.
`dropapp` (2026-12-13): created as `lukelin10/dropapp`, private (Luke's choice), default branch `main`, squash merges only, branches deleted on merge. PR captures are therefore attached by browser upload (E3).
A ruleset protecting `main` could not be created: GitHub answered 403 "Upgrade to GitHub Pro or make this repository public" for a private personal repository, so `main` is unprotected until Luke decides (Phase 0a).

**Accepted risk**

- A person who changes the reported time zone can create up to three consecutively dated drops within minutes and so unlock an analysis early. R6 still prevents two drops on one date and any backfill. This slightly inflates the return metric and is accepted.
- Supabase skips the nonce check for Google (R24, Q20), so a fresh Google ID token for Drop's client taken from a device could be replayed to sign in until it expires.
- Hobby scheduling (Q22): cron delivery is best effort, can skip or repeat a run, and lands anywhere in its hour; the opportunistic trigger needs app traffic. One missed cron run is tolerated (S0b allows the sweep 26 hours) because the other daily entry and the opportunistic trigger remain. Apple removal misses 24 hours only if Apple refuses the 4 in-request attempts and every run that day; with both cron runs delivered and no traffic, an unagreed identity outlives the 1-hour window by up to about 13 hours, and with one cron run missed, by up to about 26 hours, which is S0b's bound. S0b checks recorded backlog ages, not exact run times.
- Hobby at release (Q22, Luke): Vercel can pause a Hobby team that exceeds its included usage; a paused team usually waits 30 days and does not resume on its own, so the API, the privacy page and the jobs stop until then. Usage can also be exhausted on purpose; the WAF rule (P8) limits one address, not a distributed flood, and it can throttle people sharing one carrier-NAT address. The remedy is moving the project to Pro, and the Phase 9 headroom estimate says at what daily-active count to do it.
- Hobby terms at release (Q34, Luke): Vercel's Terms, section 4, say "You shall only use the Services under a Hobby plan for your personal or non-commercial use", without defining it, and the App Store seller is an organization. Vercel may require an upgrade to Pro or restrict the account; a restriction stops the API, the privacy page and the jobs like a usage pause. The remedy is the same: move the project to Pro.
- Per-person cap (Q33, Luke): at 35% each, three people at their cap spend the whole day's model budget, and everyone else gets 503 until the next UTC day.
- Supabase Free until launch (Q32, Luke): Production can pause after a week of low activity and has no automated backups; the operator wakes it, and no real person uses it before release. S0c moves it to Pro before submission. Preview stays Free and is woken before each hosted smoke.
- The runtime connects as `postgres`, which can do more than the API needs; a narrower role would also need `delete` on `auth.users` and role-level log settings, which Supabase may not allow (Constraints). Revisit after H1.

**Review findings not taken** (rounds 1 to 3)

- Rate limits keyed on a hash of the provider subject so they survive account deletion: a hash kept after erasure conflicts with FR-5.j ("no account or identity is kept") and FR-6.d; the daily model budget, workspace spend limits and per-person daily analysis cap bound the cost instead. The delete-and-sign-in-again case in B25 goes with it.
- A manual device check that revoking Apple access in Settings signs out: manual checks are limited to FR-5.b, FR-5.g, FR-6.j and C-9; A13 proves the sign-out logic, and `getCredentialStateAsync` cannot run on the simulator.
- Round 2, a delete-and-sign-in-again guard keyed on something kept after erasure: still rejected for the round 1 reason; the new-account budget share (Q31) and B25's churn case bound it instead.
- Rounds 3 and 4: no finding rejected.
- Raise the question export order with Luke: id order is the order today's app serves unused questions (`getDailyQuestion`), and FR-1.c restarts the sequence at the release date, so the difference is not material.

**For the Android follow-on**

- Android reuses `apps/mobile`, `packages/core` and `packages/api-client`; Sign in with Apple is not native on Android and needs Supabase's browser OAuth flow there.

**Constraints**

- drop-v2 is public and `dropapp` is private; neither holds secrets, emails or journal content in commits, fixtures or PR evidence.
- Not verified while writing: whether GitHub-hosted macOS runners can run Docker (Q16); whether the Supabase CLI can configure extra ID-token issuers (Q24); whether SQL deletion of `auth.users` behaves like the admin API (Q21, proven by D0 and H1); whether Supabase lets the runtime role set `log_error_verbosity` and `log_min_error_statement` (B23, P4; if not, the plan is amended); whether the Supabase session fits one Keychain value (Phase 7 task); whether Supabase can refuse public email sign-up on Preview while still accepting new Apple and Google users there (Q28, G0e; if not, the plan is amended); whether the audit-log setting is exposed to the Management API and the local CLI (G0e, D0); whether the Management API's organization endpoint reports the plan (S0c falls back to dashboard evidence); the exact error Anthropic returns when a workspace spend limit is reached (R18; the stub copies it once observed); whether Vercel's Active CPU excludes time spent waiting on the model stream (Phase 9 estimate); whether WAF rules apply to static `/privacy` requests (P8); the 3-characters-per-token input estimate as an upper bound (R18). No Xcode is installed on the planning machine, so no simulator command here has been run.
- The plan was written without running the existing test suite (dependencies not installed); nothing here depends on its state.
