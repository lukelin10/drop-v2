# Rebuild Drop as a native iPhone app on Expo, Vercel and Supabase

> **Status:** In review
> **Tracking issue:** lukelin10/drop-v2#2 · **Created:** 2026-12-12 · **Last amended:** 2026-12-14 (see Amendments)
> **PRD:** [docs/prd/core-product.md](../docs/prd/core-product.md) · version 9ddb261
> **Home:** this plan and its PR (drop-v2 #3) are the source of truth until approved. A copy sits in `lukelin10/dropapp` PR #1 (Q29); when Phase 1 starts it is replaced with the approved version, and later amendments happen in `dropapp`.
>
> Markers: `[ ]` idle · `[wip]` in progress · `[x]` done · `[f]` failed/blocked (always with a note)
>
> Question numbers (Q0, Q1, ...) are this plan's. The PRD's own questions are written "PRD Q11".
> Rules are R1 to R20. Gate ids are `G<phase>.<n>`.

## Purpose

Drop is a daily journaling app with an AI coach: answer one question a day, talk it through, and get an analysis of patterns after a few entries.
People who want to reflect regularly but face a blank page get one question, a coach that answers back, and a record they can reread.
Drop runs only on Replit and only in a browser, with its limits enforced only on screen.

This plan rebuilds it as an iPhone app on the App Store, backed by a small API on Vercel and Supabase for the database and sign-in, following the approved PRD.
The rules live once, on the server and in shared code, so a later Android app reuses them.
It is built for 1 to 2 users: the simplest mechanism that meets each requirement, in six slices that each ship and are tried by Luke before the next starts (Q35).

**Implications:** Drop becomes an iPhone app built in a new repository, `dropapp`; there is no web version, and the Replit web app stops on the App Store release date, after which drop-v2 is archived.
Sign-in is Sign in with Apple or Google; existing accounts and journal entries are not carried over, the question list is.
New: a one-time agreement to send writing to Anthropic's AI, account deletion in Profile, and a public privacy policy page.
The display name and analysis favorites are removed, and the app gets a new visual design.

## Problem

The product contract is the PRD.
The app as built cannot meet it: it is a browser app tied to Replit, its AI replies depend on a long-lived server, its rules live in the browser, and it has no consent step, account deletion or privacy policy, which the App Store requires.

Verified against drop-v2's tree on 2026-12-13; the last commit to `server/`, `client/`, `shared/`, `scripts/`, `tests/` or `package.json` is from 2025-07-07 (checked 2026-12-14).

- **Web only.** The client is a Vite React web app (`client/`, router `wouter`); `package.json` has no React Native or Expo dependency.
- **No App Store prerequisites.** `server/routes.ts` has no account deletion route and no consent step; `client/src` holds no privacy policy.
- **Replit sign-in.** Sign-in is Replit OIDC through Passport with Postgres cookie sessions (`server/replitAuth.ts`), which throws at import without `REPLIT_DOMAINS`; users are keyed by the Replit account id (`users.id` in `shared/schema.ts`); auth is cookie-only (`client/src/lib/queryClient.ts`).
- **Replit hosting.** The driver is `@neondatabase/serverless` (`server/db.ts`); `vite.config.ts` loads `@replit/*` plugins and a hardcoded `replit.dev` host; the server binds port 5000 and serves the client itself (`server/index.ts`, `.replit`).
- **Not serverless-safe.** AI replies are generated in `setTimeout` callbacks after the response is sent (`POST /api/messages` in `server/routes.ts`; `createDrop` in `server/DatabaseStorage.ts`); the client polls every 5 seconds plus a fixed 3 second wait (`client/src/hooks/useMessages.ts`).
- **In-process guards.** The duplicate-analysis guard and the LLM rate limiter are module variables (`ongoingAnalyses` in `server/services/analysisService.ts`; `lastRequestTime` in `server/services/analysisLLM.ts`).
- **Limits only on screen.** The 7-exchange limit lives in the browser and the prompt (`MESSAGE_LIMIT` in `useMessages.ts`; system prompt in `server/services/anthropic.ts`); the API accepts unlimited messages and trusts a client-sent `fromUser` (`insertMessageSchema`).
- **Dates.** "Already answered today" is computed in the browser with a fixed UTC-7 offset (`hasAnsweredTodaysQuestion` in `client/src/hooks/useDrops.ts`), while the server picks the question by UTC day (`getDailyQuestion` in `DatabaseStorage.ts`).
- **Question order.** `GET /api/daily-question` writes to the database and advances only on days someone opens the app; it serves unused questions in id order, then the least recently used.
- **Coach context.** Only the opening coach call receives the question and drop (`generateResponse`, `createDrop`); a failed coach call saves a stand-in message as the coach.
- **Analysis.** Eligibility is "drops created after `lastAnalysisDate`", so a drop written during generation is never analyzed (`getUnanalyzedDrops`, `createAnalysis`); there is no cap on drops per analysis.
- **Storage.** `createAnalysis` and `createMessage` write several statements without a transaction; most storage reads catch errors and return `[]` or `undefined`.
- **Secrets and logs.** `SESSION_SECRET` falls back to a hardcoded string (`server/replitAuth.ts`); the request logger prints response bodies, which hold journal text (`server/index.ts`).
- **Model.** Both LLM calls pin `claude-3-7-sonnet-20250219`.
- **Structure.** The server imports from the client (`getRandomInt` in `DatabaseStorage.ts`, unused); `migrations/0000_initial.sql` does not match `shared/schema.ts`, and the real schema is applied by `drizzle-kit push`.
- **Question list.** `scripts/reset-questions-simple.js` refers to question ids of 398 and above; the repo holds only lists of 20 (`questionsList`) and 74 (`attached_assets/`), so the live list exists only in the Replit database.
- **Tests.** API tests replace storage, auth and both LLM services with mocks (`tests/setup-server.ts`, `tests/api/*.test.ts`); `node_modules` is absent, so the suite was not run and its state is unknown.

## Solution

**The flows, in plain terms**

1. Sign in: a person taps Sign in with Apple or Continue with Google in the iPhone app; the system sheet appears and they return signed in. The same email through either reaches the same account.
2. Agreement: the first time, a screen says their drops and messages go to Anthropic's AI to write replies and analyses. Agree opens Today; decline or leaving signs them out and keeps nothing.
3. Daily drop: the person sees today's question for their local date and writes an answer. One drop per date; a missed day stays missed. Reopening the app, or midnight passing, refreshes Today.
4. Conversation: the coach's opening reply appears as it is written. The person gets 7 messages, each with a reply; the coach warns on the 6th and summarizes on the 7th, then the conversation is closed.
5. A failed reply shows an error and a retry. Nothing fake is saved, and the person cannot send something new until the reply arrives. Closing the app or losing the connection does not stop a reply; the app shows it when it lands.
6. Feed: the person rereads past drops and can continue any conversation that has exchanges left.
7. Analysis: with 3 unanalyzed drops the person asks for an analysis of up to the 10 most recent. It finishes even if they close the app, and asking twice gives one.
8. Profile: the person sees their email, opens the privacy policy, signs out, or deletes the account. Deletion erases everything at once, signs out every device, and removes Drop from their Apple ID.
9. Privacy policy: anyone can read it on the web without the app.
10. Behind the scenes, twice a day, the server finishes removing Drop from deleted Apple IDs and clears sign-ins that never agreed.
11. AI cost has one cap: the $25 monthly limit on Drop's Anthropic account. If it is reached, replies and analyses fail like any other error until the limit is raised or the month ends.
12. A later Android app performs the same flows through the same API.

**Shape**

- A new repository, `dropapp` (Q29), with pnpm workspaces (Q14): `apps/mobile` (Expo SDK 58, React Native, TypeScript), `apps/api` (Hono on Vercel Hobby, Q13) and `packages/shared`.
- `packages/shared` holds what both sides need: zod schemas for every request and response, error codes, constants (exchange limit, caps, thresholds) and pure date and question functions. It imports nothing from React Native, Expo, Hono or Node.
- Response schemas are named by audience from the start: `OwnDrop` and `OwnAnalysis` are the owner's full views. A drop's reply state and its conversation are owner-only fields (Q39).
- The API is the only path to data: `/api/v1` with id-addressed resources, plus the static privacy page at `/privacy` in the same Vercel project (Q17). There is no web UI.
- Supabase Auth owns identity; Supabase Postgres holds the data, reached only through the database access layer below.
- One hosted environment (Q37): one Supabase project and one Vercel project that builds `main` only. Local Supabase (CLI, Docker) is the dev and test stack.
- Screens are built styled from the design system in the phase that adds them (Q38). The app is portrait only and English only, with no localization config.
- Six build phases, each a vertical slice that deploys, is validated and leaves `main` releasable.
- drop-v2 is not changed: it keeps running as the Replit app until release day, then is archived read-only (Phase 6).

**Database access layer**

- `apps/api/src/db/` is closed by ESLint `no-restricted-imports`: outside it, nothing may import `drizzle-orm`, the Postgres driver, or anything under `db/` except the repository entry, `db/index.ts`. The lint config is the proof; no gate mutates it.
  - `schema.ts`: the schema, the single source of truth. `drizzle-kit generate` produces the checked-in SQL migrations from it, RLS statements included; `pnpm db:migrate` applies them.
  - `client.ts`: the one connection, through the transaction-mode pooler with prepared statements off.
  - `repo/`: repository functions. Every query lives here.
  - `index.ts`: the repository entry, the only file the rest of the API imports.
- Handlers never see the raw client. `requireUser` sets `c.var.repo = forUser(userId)`, a repository bound to the caller.
- Access is two repository conditions (Q39, R2); routes and services never write `user_id = ?` themselves.
  - Owner filter: used by every "mine" read (the Feed, Today's latest drop, the unanalyzed selection, the exchange and pending checks, the analysis list) and by every write.
  - Visibility filter: a SQL predicate, not a check after fetching, used only to fetch one item by id. Today it equals the owner filter; sharing would widen only this one.
- `repo.tx(fn)` is the only write path, single statements such as the reply claim included: one transaction that first takes the per-person advisory lock, so a person's writes are serialized and no handler reasons about races. Unique indexes remain the backstop.
- System work (the erase, the cron's sweep, ownerless Apple tokens) lives in `repo/system`, which lint allows only in the consent, account and job route files. Its writes use the same helper, keyed by the person they touch.
- No transaction is held across a model or Apple call.
- Storage errors propagate to the one error handler; no read returns empty on failure (R14).
- RLS is enabled on every table with no policies, and the Supabase Data API is off, because the app ships the anon key.

**Shared patterns, each defined once**

| Pattern | Where it lives | Used by |
|---|---|---|
| Request context | `apps/api/src/middleware.ts`: `requireUser`, `requireAccount`, `withLocalDate` | Route groups, as the route table's Caller and Zone columns say; handlers read `c.var.user`, `c.var.repo`, `c.var.localDate` |
| Validation | zod schemas from `packages/shared` through one validator helper | Every route with input |
| Errors | `throw new AppError(code)`; one `onError`; one code enum in `packages/shared` | Everything that can fail (R14) |
| Logging | One log function that writes the error class and code only | `onError`, the stream helper, `runInBackground` (R14) |
| Clock | `clock.now()`, set by tests and passed into SQL as a parameter | Every time comparison; no SQL `now()` in a rule |
| Model | `llm.ts`: model id, output limits, the streaming call, an in-process fake | Replies, analyses |
| Apple | `apple.ts`: code exchange, revoke, token encryption, an in-process fake | Apple sign-in, deletion, the cron (Phase 5) |
| Background work | `runInBackground` over `waitUntil`, awaitable in tests, errors to the error handler | Replies, analyses, revocation |
| Claim, call, save | One helper: a short claim write, the model call outside any transaction, a save only if the claim is still ours; a stale claim reads as failed | Replies (R9), analyses (R13) |
| Conversation state | One function: needs a reply, exchanges used, pending state, the 2-minute stale rule | The SQL conditions of R8 and R9, and the `GET /drops/:id` response |
| Analysis state | One function: generating, saved, failed, the 5-minute stale rule | The SQL conditions of R13, and the `GET /analyses` response |
| Streaming | One helper: `delta` events, then one `saved` or `error`; it catches every error | Both reply routes |
| API access (app) | `apps/mobile/src/api/client.ts` on Hono's `hc<AppType>`: adds the bearer token, `X-Time-Zone`, error decoding and the stream reader; TanStack Query holds all server state | Every screen |
| Session (app) | One module: Supabase client, Keychain storage, sign-in, sign-out, 401 to sign-in (R18) | App root, sign-in, Profile |
| `<Screen>` (app) | Loading, error with retry, empty and not-found states; safe-area and keyboard insets | Every screen (C-3, C-7) |
| Theme (app) | Tokens (Day and Night) and base components (button, card, text roles, composer) from the design system | Every screen |
| Stream hook (app) | One hook over the stream reader | Opening reply, later replies, retry |
| Refetch while pending (app) | One hook: refetch every 2 seconds while the server reports work in progress | The conversation (reply in progress), Insights (generating) |

`hc` takes its request and response types from a type-only import of the API's route type, so routes are chained and both `tsconfig.json` files are strict.
The streamed routes return a plain `Response`, whose body the same module reads with `expo/fetch`.

**Alternatives that lost**

- Next.js web app first, native later: the PRD ships iOS first with no web version (PRD Q11); a web UI would be built and dropped.
- SwiftUI: the Android app would need a second UI codebase and could not import `packages/shared`.
- Supabase only, with Edge Functions instead of a Vercel API: the API design and background-completion model target Vercel functions; moving them buys nothing for the app.
- Clients talk to Supabase directly with RLS policies: rules would move into SQL and each client.
- Browser OAuth for Google: a browser sheet showing the Supabase host instead of the native Google sheet (Q20).
- A join table linking drops to analyses: a nullable `drops.analysis_id` gives "at most one analysis per drop" by shape.
- An advisory lock as the analysis guard: a second device must read the generating state anyway, so it is stored.
- Rebuilding inside drop-v2 beside the old app: Luke chose a fresh repository (Q29).
- Vercel Pro for hourly jobs: Luke chose Hobby (Q22).
- Hand-written SQL migrations mirrored by a Drizzle schema: two sources of truth to keep equal.
- A separate typed client package: Hono's `hc` reads the route types directly.
- App-level AI budgets, a Preview environment, a job ledger, idempotency keys and stub sign-in issuers: more than 1 to 2 users need (Q35; listed in Notes for when Drop grows).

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
  App -->|signInWithIdToken, sign-out| SupaAuth["Supabase Auth"]
  App -->|api/client.ts: bearer token, X-Time-Zone, streamed replies| API["Hono API, /api/v1 on Vercel Hobby (apps/api)"]
  Android["Android app (later)"] -.->|same API| API
  Web["Anyone with a browser"] -->|GET /privacy| Static["Static privacy page (same Vercel project)"]
  API -->|getUser on every request| SupaAuth
  API -->|db layer: Drizzle, pooler, per-person lock| PG["Supabase Postgres (RLS on, Data API off)"]
  API -->|streamed call, waitUntil| Claude["Anthropic API"]
  API -->|code exchange, revoke| AppleREST["Apple REST API"]
  Cron["Vercel cron, 2 daily GETs"] -->|CRON_SECRET| API
  Shared["packages/shared (schemas, codes, date rules)"] --- App
  Shared --- API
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
  opt Apple (Phase 5)
    App->>API: POST /auth/apple with the code
    API->>AR: Exchange the code
    AR-->>API: Refresh token
    API-->>App: Stored encrypted, or failure and the app signs out (Q25)
  end
  App->>API: GET /me
  API-->>App: agreed false
  App->>P: Agreement screen naming Anthropic
  alt Agree
    App->>API: POST /consent
    API-->>App: Account created
    App->>P: Today
  else Decline, or an unagreed session found at launch
    App->>API: POST /consent/decline
    API->>API: Erase path (R15)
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
  App->>API: POST /drops/:id/messages, or POST /drops/:id/reply
  API->>DB: One transaction - check limit and pending, save the message, claim the reply
  API->>M: Streamed request (question, drop, earlier messages)
  loop As text arrives
    M-->>API: Text
    API-->>App: delta event
  end
  Note over App,API: If the app closes, waitUntil keeps reading and the app refetches the drop every 2 s
  API->>DB: One transaction - save the whole reply only if the claim is still its own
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
  API->>DB: One transaction - delete the auth user (cascades, the Apple token row is left ownerless)
  alt Fails
    DB-->>API: Rolled back, nothing erased
    API-->>App: 5xx deletion_failed
    App->>P: Error and retry, still signed in
  else Succeeds
    API-->>App: 204
    App->>P: Sign-in
    API->>AR: Revoke, up to 3 attempts in the background
    Note over API,AR: A token row still there is retried by the daily cron
  end
  O->>API: Next request
  API-->>O: 401
  O->>O: Sign-in
```

**Schema after**

```mermaid
erDiagram
  AUTH_USERS ||--o| ACCOUNTS : "user_id"
  AUTH_USERS |o--o| APPLE_TOKENS : "user_id, set null"
  AUTH_USERS ||--o{ DROPS : "user_id"
  QUESTIONS ||--o{ DROPS : "question_id"
  DROPS ||--o{ MESSAGES : "drop_id"
  AUTH_USERS ||--o{ ANALYSES : "user_id"
  ANALYSES ||--o{ DROPS : "analysis_id"
  ACCOUNTS {
    uuid user_id PK
    timestamptz agreed_at
  }
  APPLE_TOKENS {
    bigint id PK
    uuid user_id FK
    bytea refresh_token_enc
  }
  QUESTIONS {
    serial id PK
    int position
    text text
  }
  DROPS {
    uuid id PK
    uuid user_id FK
    int question_id FK
    uuid analysis_id FK
    text text
    date local_date
    timestamptz reply_claimed_at
    boolean reply_failed
    timestamptz created_at
  }
  MESSAGES {
    bigint id PK
    uuid drop_id FK
    text role
    text text
    date local_date
    timestamptz created_at
  }
  ANALYSES {
    uuid id PK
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
```

- Every foreign key to `auth.users`, and `messages.drop_id`, is `on delete cascade`, so deleting the auth user removes everything; `drops.analysis_id` is nullable with `on delete no action`.
- The one exception to "everything cascades": `apple_tokens.user_id` is nullable, unique and `on delete set null`. A row with no owner is a pending revocation, which outlives the erased account until Apple confirms (R16).
- Ids (Q39): `drops.id` and `analyses.id` are uuid (default `gen_random_uuid()`), because they appear in routes; `messages.id` is a bigint identity that orders a conversation and is never addressed from outside.
- `accounts` is the app's person table. It has no profile fields, because the PRD has none.
- Indexes: unique `drops (user_id, local_date)`, unique `questions (position)`, unique `analyses (user_id) where status = 'generating'`, `messages (drop_id, id)`, `analyses (user_id, saved_at)`.
- Tables arrive with the phase that needs them: `accounts` and `questions` (1), `drops` (2), `messages` and the reply columns (3), `analyses` and `drops.analysis_id` (4), `apple_tokens` (5).

**Rules (each stated once; phases point here)**

| # | Rule | PRD |
|---|---|---|
| R1 | Auth: every `/api/v1` route except `GET /health` and the cron route needs a Supabase access token as `Authorization: Bearer`, checked with `supabase.auth.getUser(token)` on every request; otherwise 401. The cron route needs `Bearer <CRON_SECRET>`. Sign-out is Supabase Auth's sign-out of that session. | FR-5.a, FR-6.b, FR-6.i, C-6 |
| R2 | Access: every "mine" read and every write uses the repository's owner filter; fetching one item by id uses its visibility filter, which today equals the owner filter. An item the caller may not read is the same 404 as a nonexistent one. | C-1 |
| R3 | Consent: `POST /consent` creates the `accounts` row; without one, data routes (the route table's `user + account` rows) return 403 `consent_required`. `POST /consent/decline`, which the app also calls for an unagreed session found at launch, runs the erase path (409 for an agreed account). The daily cron erases sign-ins unagreed for over 1 hour (Q23). The agreement screen names Anthropic. | FR-5.c, FR-5.j, C-4 |
| R4 | Dates: on the routes the route table marks, the device's IANA zone arrives in `X-Time-Zone` (400 if missing or invalid) and the date comes from the server clock in that zone; no client date is read. A drop, a message and an analysis store that `local_date`; a saved analysis also stores `saved_local_date`, its save time's date in the request's zone. | FR-1.b |
| R5 | Question for a date: the questions by `position`, index `(days since RELEASE_DATE) mod n`, counting backwards before it. A pure function that writes nothing. | FR-1.c |
| R6 | Drop create, one `repo.tx`, in order: blank or over 5,000 characters is 400; a date on or before the latest drop's is 409 `already_dropped`; a `question_id` that is not the date's is 409 `day_changed`; else save. After a failed create the app refetches Today and opens the saved drop if there is one. | FR-1.d, FR-1.e, FR-1.h to FR-1.k |
| R7 | Messages: the server sets the role, and messages strictly alternate. A conversation needs a reply when it has no messages or its last is the person's. Exchanges used = person messages followed by a coach message; the limit is 7. | FR-2.e, FR-2.f, FR-2.o |
| R8 | Message create, one `repo.tx`: blank or over 2,000 characters is 400; 7 exchanges used is 409 `limit_reached`; a conversation that needs a reply is 409 `reply_pending`; else save and claim the reply. After a failed send the app refetches the conversation and never resends on its own. | FR-2.g, FR-2.i, FR-2.k, FR-2.m |
| R9 | Reply claim, on the `drops` row: one conditional update sets `reply_claimed_at` and clears `reply_failed` when a reply is needed and no claim under 2 minutes old exists; else 409 `reply_pending` and no model call. Save: insert the coach message only while the claim is the attempt's own, under 2 minutes old, and a reply is still needed; then clear it. A failed attempt clears its claim and sets `reply_failed`. Pending state: `none`, `not_started`, `in_progress` (live claim), `failed` (`reply_failed`, or a claim over 2 minutes old). | FR-2.k, FR-2.l |
| R10 | Replies: `POST /drops` starts none; the app calls `POST /drops/:id/reply` after creating a drop, on `not_started`, and on retry. The server streams the reply, keeps reading the model after a disconnect (`waitUntil`, 300 s) and saves it whole or not at all. While `in_progress` the app refetches `GET /drops/:id` every 2 seconds. | FR-2.b, FR-2.c, FR-2.j, FR-2.l |
| R11 | Model: a coach request holds the question, the drop and all earlier saved messages; exchange 6 adds the one-message-left instruction, exchange 7 the close-and-summarize instruction. Both uses run `claude-sonnet-5-5` (Q3), capped at 600 output tokens for a reply and 2,000 for an analysis. Any model error, a provider refusal included, is a failed reply or analysis (Q35). | FR-2.d, FR-2.h, FR-4.f |
| R12 | Analysis selection: a drop is unanalyzed while `analysis_id` is null. A request needs 3, takes the 10 most recent and snapshots their conversations at request start; the save sets `analysis_id` on exactly those. | FR-4.a to FR-4.c, FR-4.g |
| R13 | Analysis state: `generating`, `saved`, `failed`. Request, one `repo.tx`: delete the person's failed rows and any generating row over 5 minutes old, insert a generating row (the one-generating index makes a second 409 `analysis_in_progress`), return 202 and generate in the background. Save, one `repo.tx`: only while the row is generating and under 5 minutes old, with a non-empty summary and body and 3 to 5 key points; else mark it failed. `GET /analyses` lists saved rows and reports the unanalyzed count, the threshold, generating and last-request-failed; the app refetches it every 2 seconds while generating. | FR-4.d to FR-4.i |
| R14 | Errors and logs: storage errors propagate as 5xx; no read returns empty on failure. Errors are JSON `{ code }`. One log function behind Hono's `onError`, the stream helper and `runInBackground` writes the error class and code only, never a message, query, parameters or body. Neither the API nor the app has an analytics or crash-reporting SDK. | C-2, C-7 |
| R15 | Erase: one function, one `repo.tx`: delete the `auth.users` row. Cascades remove the rest (Q21); every table a person owns, now or later, cascades from `auth.users`, with `apple_tokens` the one exception (its row is left ownerless, R16). A failure rolls back everything (5xx `deletion_failed`). A reply or analysis in flight then finds no row and saves nothing. | FR-5.j, FR-6.d, FR-6.h |
| R16 | Apple tokens: after an Apple sign-in the app posts the authorization code to `POST /auth/apple`; the server exchanges it and stores the refresh token under AES-256-GCM in the person's `apple_tokens` row. A failed exchange fails sign-in (Q25). An erase leaves that row ownerless; once it commits, `runInBackground` tries Apple's revoke on ownerless rows up to 3 times (10 s timeout) and deletes each on 200, and the cron retries the rest. Apple answers 200 for an already-invalid token, so overlap is harmless. | FR-5.d, FR-6.j |
| R17 | Sign-in: Apple through `expo-apple-authentication` with a fresh nonce per attempt (SHA-256 to Apple, raw to Supabase); Google through the Google Sign-In library's Original module (Q20); both end in `signInWithIdToken`. Hosted Auth enables only Apple and Google, with email confirmation on (so only verified emails link) and Google's "Skip nonce check" on. Supabase links identities; the app and API never merge accounts. Email and password sign-in exists only in the local config. | FR-5.b, FR-5.g, FR-5.h |
| R18 | Session: stored in the Keychain through `expo-secure-store` and refreshed by Supabase's client. A first-launch marker in app storage clears a Keychain session left by a previous install. A 401 from the API signs out. At launch an Apple-reached session checks the Apple credential state: REVOKED or NOT_FOUND signs out. | FR-5.f, FR-5.k, FR-6.i |
| R19 | Today on the device: refetched on return to the foreground and when `seconds_until_next_date` elapses. Unsent text stays, with the day-changed message, if the new state can write; it is discarded if the new state is done. | FR-1.l |
| R20 | Daily cron: `GET /api/v1/jobs/daily`, called by two daily Vercel cron entries 12 hours apart, revokes ownerless Apple tokens and erases sign-ins unagreed for over 1 hour. Both steps are idempotent; it logs counts only. | FR-5.j, FR-6.j |

**Route table (`/api/v1`)**

Caller is the middleware a route runs: `none`, `user` (`requireUser`), `user + account` (plus `requireAccount`) or the cron secret.
Zone says whether it reads `X-Time-Zone` (`withLocalDate`).
"Data routes" are the `user + account` rows.

| Method and path | Purpose | Caller | Zone | Phase |
|---|---|---|---|---|
| `GET /health` | Liveness; no data | none | no | 1 |
| `GET /me` | Signed-in email and `agreed` | user | no | 1 |
| `POST /consent`, `POST /consent/decline` | Agree (creates the account); decline (erases the identity) | user | no | 1 |
| `GET /today` | Date, question, `seconds_until_next_date`; from Phase 2, can-write or done with the latest drop id | user + account | yes | 1 |
| `GET /drops`, `POST /drops` | All my drops, newest first, with question text; create (body: text, question id) | user + account | yes | 2 |
| `GET /drops/:id` | The drop and its question; from Phase 3, messages, exchanges used and pending state | user + account | yes | 2 |
| `POST /drops/:id/reply` | Stream the opening reply, or retry the pending reply | user + account | yes | 3 |
| `POST /drops/:id/messages` | Save a message and stream its reply | user + account | yes | 3 |
| `GET /analyses`, `POST /analyses`, `GET /analyses/:id` | List (date and summary only) with the R13 status fields; request; read | user + account | yes | 4 |
| `POST /auth/apple` | Exchange and store the Apple authorization code | user | no | 5 |
| `DELETE /account` | Erase the account (R15) | user + account | no | 5 |
| `GET /jobs/daily` | The R20 cron | cron secret | no | 5 |

`GET /privacy` (outside `/api/v1`) is the static privacy policy page, from Phase 5.

**Environment**

One zod schema validates the server's variables at boot, and a missing one fails loudly.
Values live in Vercel's environment variables and an untracked `.env.local`; a variable is added in the phase that first needs it, so nothing holds a placeholder.
The Supabase service-role key is never in Vercel or the app.

| Variable | Used by | Source | From phase |
|---|---|---|---|
| `SUPABASE_URL`, `SUPABASE_ANON_KEY` | API (`getUser`) | Supabase project settings | 1 |
| `DATABASE_URL` | API runtime | Supabase transaction-mode pooler (port 6543), role `postgres` | 1 |
| `DIRECT_DATABASE_URL` | `pnpm db:migrate`, `pnpm db:seed`, `pnpm metric`, on the operator's machine only | Supabase direct connection | 1 |
| `RELEASE_DATE` | API | Operator, `YYYY-MM-DD`; a provisional date until release day | 1 |
| `ANTHROPIC_API_KEY` | API | The Anthropic workspace with the $25 monthly spend limit (Q30) | 3 |
| `APPLE_TEAM_ID`, `APPLE_KEY_ID`, `APPLE_PRIVATE_KEY`, `APPLE_CLIENT_ID` | API | Apple Developer (Sign in with Apple key; the client id is the bundle id) | 5 |
| `TOKEN_ENCRYPTION_KEY` | API | Operator: `openssl rand -base64 32` | 5 |
| `CRON_SECRET` | API, Vercel cron | Operator: `openssl rand -hex 32` | 5 |
| `EXPO_PUBLIC_API_URL`, `EXPO_PUBLIC_SUPABASE_URL`, `EXPO_PUBLIC_SUPABASE_ANON_KEY`, `EXPO_PUBLIC_GOOGLE_IOS_CLIENT_ID`, `EXPO_PUBLIC_GOOGLE_IOS_URL_SCHEME` | App, per EAS profile | development and production: the hosted API and project; e2e: the local stack | 1 |
| `EXPO_PUBLIC_E2E` | App, `e2e` profile only | Fixed `1`; shows the test-only email sign-in | 1 |

**Reference facts (checked 2026-12-13; rows marked * checked 2026-12-14)**

| Fact | Source |
|---|---|
| * Hono's `hc<AppType>` infers request and response types from a type-only import of the route type (chained routes, `strict` in both tsconfigs). A call returns the `fetch` `Response`, whose `body` is a `ReadableStream`; `hc` accepts a custom `fetch` and async `headers` | [Hono RPC](https://hono.dev/docs/guides/rpc); `hono` 5.0.2 `dist/client/` (package read) |
| * `drizzle-kit generate` writes SQL migrations from the schema: `.enableRLS()` emits `ENABLE ROW LEVEL SECURITY`, and `authUsers` from `drizzle-orm/supabase` gives cascading foreign keys to `auth.users` (run with `drizzle-kit` 0.31.11, `drizzle-orm` 0.45.4). Drizzle v1 renames `.enableRLS()` to `pgTable.withRLS(...)` | [drizzle-kit generate](https://orm.drizzle.team/docs/drizzle-kit-generate), [Drizzle RLS](https://orm.drizzle.team/docs/rls) |
| * Vercel Hobby cron: 100 jobs per project, each at most once a day, run anywhere within its hour. Vercel now calls Cron Jobs legacy, to be migrated to Schedules | [Cron usage and pricing](https://vercel.com/docs/cron-jobs/usage-and-pricing) |
| Cron calls are GETs to production with `Authorization: Bearer <CRON_SECRET>`; entries may share a path; delivery is best effort | [Cron jobs](https://vercel.com/docs/cron-jobs), [Managing cron jobs](https://vercel.com/docs/cron-jobs/manage-cron-jobs) |
| Hono deploys to Vercel with zero config; files in `public/` are served from the CDN | [Hono on Vercel](https://vercel.com/docs/frameworks/backend/hono) |
| `waitUntil` shares the function's time limit; Hobby's maximum duration is 300 s | [`@vercel/functions`](https://vercel.com/docs/functions/functions-api-reference/vercel-functions-package), [Duration](https://vercel.com/docs/functions/configuring-functions/duration) |
| Hono's `stream` helper and default error handler `console.error` the whole error unless an `onError` is given; a `DrizzleQueryError` message holds the query and its parameters | `hono` `dist/helper/streaming/stream.js`, `dist/hono-base.js`; `drizzle-orm` `errors.js` (packages read) |
| Expo SDK 58: React Native 0.88, Xcode 26.4 or later; EAS's `sdk-58` image uses Xcode 27.1. Expo supports pnpm workspaces and documents Maestro for e2e | [Expo SDK versions](https://docs.expo.dev/versions/latest/), [Upgrading to SDK 58](https://expo.dev/blog/how-to-upgrade-to-sdk-58), [Expo monorepos](https://docs.expo.dev/guides/monorepos/), [E2E tests with EAS](https://docs.expo.dev/eas/workflows/examples/e2e-tests/) |
| iOS 27 shipped 2026-09-14 with Xcode 27, so the two newest majors are iOS 27 and iOS 26 | [iOS 27 release notes](https://developer.apple.com/documentation/ios-ipados-release-notes/ios-ipados-27-release-notes), [MacRumors](https://macrumors.com/2026/09/13/ios-27-release-date-new-features/) (secondary) |
| `expo/fetch` streams response bodies (`resp.body.getReader()`) on iOS | [expo package](https://docs.expo.dev/versions/latest/sdk/expo/) |
| `expo-apple-authentication`: `signInAsync({ nonce })` returns `identityToken` and `authorizationCode`; `getCredentialStateAsync` returns REVOKED, AUTHORIZED, NOT_FOUND or TRANSFERRED and always throws on the simulator | [Expo Apple Authentication](https://docs.expo.dev/versions/latest/sdk/apple-authentication/) |
| Supabase native Apple sign-in uses `signInWithIdToken` with the bundle id in Client IDs; the token's nonce must equal the SHA-256 of the raw nonce | [Supabase: Login with Apple](https://supabase.com/docs/guides/auth/social-login/auth-apple), [`token_oidc.go`](https://github.com/supabase/auth/blob/master/internal/api/token_oidc.go) |
| Supabase recommends `@react-native-google-signin/google-signin` plus `signInWithIdToken`, with "Skip nonce check" on for iOS; it needs a development build | [Supabase: Login with Google](https://supabase.com/docs/guides/auth/social-login/auth-google?platform=swift), [Google Sign-In Expo setup](https://react-native-google-signin.github.io/docs/setting-up/expo) |
| Automatic linking uses only verified emails, unless email autoconfirm is on | [`linking.go`](https://github.com/supabase/auth/blob/master/internal/models/linking.go) |
| Deleting a user removes the `auth.users` row and its sessions; an issued access token stays valid until expiry unless checked against the Auth server | [Supabase: managing user data](https://supabase.com/docs/guides/auth/managing-user-data) |
| With the Data API disabled, no generated REST endpoint responds | [Supabase: securing your API](https://supabase.com/docs/guides/api/securing-your-api) |
| Supabase Free projects pause after a week of low activity and have no automated backups; Pro has neither limit | [Project pausing](https://supabase.com/docs/guides/platform/free-project-pausing), [Pricing](https://supabase.com/pricing) |
| Apple revocation: `POST https://appleid.apple.com/auth/revoke` takes a refresh token, obtained by validating the authorization code at `/auth/token`; it returns 200 also for an already-invalid token | [Token revocation](https://developer.apple.com/documentation/signinwithapplerestapi/revoke-tokens), [TN3194](https://developer.apple.com/documentation/technotes/tn3194-handling-account-deletions-and-revoking-tokens-for-sign-in-with-apple) |
| Vercel's terms limit Hobby to "personal or non-commercial use"; Vercel can pause a Hobby team that exceeds its included usage | [Terms, section 4](https://vercel.com/legal/terms), [Fair use guidelines](https://vercel.com/docs/limits/fair-use-guidelines) |
| Anthropic workspaces take a monthly spend limit; `claude-sonnet-5-5` is a current model id | [Workspaces](https://platform.claude.com/docs/en/manage-claude/workspaces), [Models overview](https://platform.claude.com/docs/en/about-claude/models/overview) |
| `eas submit --platform ios` needs `ascAppId`; the build appears in TestFlight after processing | [EAS Submit for iOS](https://docs.expo.dev/submit/ios/) |
| App Store privacy details: Email Address, Other User Content, User ID; a privacy policy URL is required | [App privacy details](https://developer.apple.com/app-store/app-privacy-details/) |
| Guidelines 4.8 (a private login option beside Google), 5.1.1(i) (privacy policy contents), 5.1.1(v) (in-app account deletion), 5.1.2(i) (permission before sharing with third-party AI) | [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) |
| Organization enrolment needs a D-U-N-S number: up to 5 business days from D&B, then up to 2 for Apple | [Apple: D-U-N-S](https://developer.apple.com/help/account/membership/D-U-N-S/) |

## Relevant files

### Existing in drop-v2 (verified 2026-12-13)

- `docs/prd/core-product.md` - the product contract; every live FR and C id is covered below.
- `shared/schema.ts`, `server/routes.ts`, `server/DatabaseStorage.ts` - today's schema, endpoints and queries; reference for behavior, replaced by R4 to R13.
- `server/services/anthropic.ts` - the coach system prompt to port (R11), without its self-tally sentence.
- `server/services/analysisLLM.ts`, `server/services/analysisService.ts` - the analysis prompt and parsing to port (R12, R13).
- `client/src/` - today's web screens and hooks; reference for behavior only, not ported.
- Everything else (the Replit app, its tests, `tasks/`, `.github/workflows/`) stays as is and is archived with the repository in Phase 6.

### Existing in dropapp (checked 2026-12-14)

- PR #1 (`seed/plans-and-design`) - copies of the PRD and this plan, and `docs/design/` (prototypes, assets, the directions brief, the principles doc).
- PR #2 (`design/system`) - `docs/design/DESIGN.md` (tokens, type, materials, motion, haptics, components), `BRAND.md` and `PATTERNS.md`; `Status: Candidate` until Luke sets `Status: Approved`.

### New in dropapp

- `packages/shared/` - schemas, error codes, constants, date and question functions; exists so the app, the API and a later Android app share one copy.
- `apps/api/src/db/` - `index.ts` (the repository entry), `schema.ts`, `client.ts`, `repo/` (with `repo/system`); the database access layer.
- `apps/api/src/` - the Hono app and its routes, `middleware.ts`, the error handler and log function, `clock`, `llm.ts`, `apple.ts`, `runInBackground`, the stream helper, the env schema; a Vercel entry and one local entry that wires the fakes.
- `apps/api/drizzle/` - generated SQL migrations; `apps/api/queries/` - the two metric queries; `apps/api/public/privacy/index.html`; `apps/api/vercel.json` (300 s, the two cron entries).
- `apps/mobile/` - `app.config.ts`, `eas.json` (development, e2e, production), `src/api/client.ts`, the session module, `<Screen>`, the theme, the stream hook, the screens, and one Maestro flow at `e2e/flow.yaml`.
- `supabase/config.toml` - the local stack only.
- `README.md`, `AGENTS.md`, `.env.example` - setup, commands, the environment table, deploy and release notes.

## Questionables

- **Q0:** Existing data, sign-in, mobile route, backend shape?
  **Decision (2026-12-12, Luke):** fresh start with no data migration; Expo later; Next.js rewrite; Google-only sign-in on Supabase Auth.
  Superseded on 2026-12-13 by Q8 to Q11; the no-migration decision stands.
- **Q1:** How does the coach's reply reach the client?
  **Decision (2026-12-12, Luke):** streamed in the response to the request (PRD Q9).
- **Q2:** What is "today's question"?
  **Decision (2026-12-12, Luke):** deterministic per local date from the active list, same for everyone on that date (PRD Q8, FR-1.c).
- **Q3:** Which Claude model?
  **Decision (2026-12-12, Luke):** `claude-sonnet-5-5` for chat and analysis.
- **Q4:** What happens to the Jest tests?
  **Decision (2026-12-12, Luke):** deleted; replaced by Vitest integration tests against local Supabase and an e2e suite (Q15).
- **Q5:** Custom domain and email sender?
  **Decision (2026-12-12, Luke):** no custom domain; the API and privacy page run on the Vercel default URL. No email is sent.
- **Q6:** Archive the Replit database before shutdown?
  **Decision (2026-12-12, Luke):** yes, one private `pg_dump`; the same access produces the question export (PRD Q5).
- **Q7:** Port today's screens, or design new ones?
  **Decision (2026-12-12, Luke):** design new ones from the PRD: a visual direction, a prototype iterated with Luke, then a design system in `docs/design/`. Styled screens start only after Luke approves it.
  **Decision (2026-12-14, Luke):** approved the Clearing prototype (`direction-b-clearing.html`); the design system is written from it (Q38).
- **Q8:** Web first or native first, and which platforms?
  **Decision (2026-12-13, Luke):** native first, skipping mobile web; iOS first, Android later from the same code (PRD Q11).
- **Q9:** App technology?
  **Decision (2026-12-13, Luke):** Expo / React Native in TypeScript, sharing its rules code with the API.
- **Q10:** Server shape?
  **Decision (2026-12-13, Luke):** a small API-only service on Vercel (routes, streamed coach, bearer tokens), plus Supabase for Postgres and Auth. The only web surface is the static privacy page.
- **Q11:** Sign-in on iOS?
  **Decision (2026-12-13, Luke):** Sign in with Apple and Google through Supabase Auth; the same verified email is one account (PRD Q12, PRD Q15).
- **Q12:** How do the styled screens get their design?
  **Decision (2026-12-13, Luke):** from the design system written in `docs/design/` after Luke approves the prototype (Q7, Q38).
- **Q13:** Which framework runs the API on Vercel: Hono, plain Vercel functions or Next.js route handlers?
  **Decision (2026-12-13, Luke):** Hono: routes and auth middleware in one place, and tests need no server.
- **Q14:** Repo layout and package manager?
  **Decision (2026-12-13, Luke):** one repo with pnpm workspaces, so shared code changes land with both consumers in one PR.
- **Q15:** Which iOS e2e tool, Maestro or Detox?
  **Decision (2026-12-13, Luke):** Maestro: Expo documents it and flows stay readable.
- **Q16:** Where does the iOS e2e suite run?
  **Decision (2026-12-13, Luke):** on the build Mac before every PR, with the recording attached; CI runs everything else. Local Supabase needs Docker, which GitHub-hosted macOS runners are not known to provide (unverified).
- **Q17:** How is the privacy page hosted?
  **Decision (2026-12-13, Luke):** a static file in the API's Vercel project; it adds no service.
- **Q18:** Which Expo SDK?
  **Decision (2026-12-13, Luke):** pin SDK 58; upgrades go through a plan amendment.
- **Q19 (product, Luke as PRD answerer):** Which oldest iOS may install the app, 26.0 or Expo's 16.4?
  **Decision (2026-12-13, Luke):** iOS 26.0 minimum deployment target, so only tested versions install.
- **Q20:** Which Google sign-in path: the library's free Original module, its paid Universal module with a nonce, or browser OAuth?
  **Decision (2026-12-13, Luke):** the Original module of `@react-native-google-signin/google-signin` with `signInWithIdToken`. Supabase's nonce check is skipped for Google (R17, Accepted risk).
- **Q21:** How is the account row deleted? Options: (a) SQL `delete from auth.users` inside the erase transaction (R15) / (b) `auth.admin.deleteUser`, with the service-role key in Vercel.
  **Decision (2026-12-13, Luke):** (a), one atomic step. Supabase does not document SQL deletion, so the decline flow proves it on the hosted project in Phase 1 (G1.12); if it fails there, the plan is amended to (b).
- **Q22 (Luke):** Which Vercel plan, and what schedules the jobs?
  **Decision (2026-12-13, Luke):** stay on Hobby, at App Store release too, accepting the pause risk (Accepted risk); moving to Pro is the remedy if Vercel pauses the team.
  Mechanics superseded 2026-12-14 by Q35: one cron route called by two daily cron entries (R20), with no other trigger and no job records.
- **Q23:** How long may an unagreed identity exist before the sweep erases it?
  **Decision (2026-12-13, Luke):** 1 hour; an Agree sent after the sweep gets 401 and returns to sign-in.
  Since 2026-12-14 (Q35) the sweep runs only at the daily cron, so the identity can outlive the hour (Accepted risk).
- **Q24:** How is FR-5.h proven automatically? Options: (a) a test Auth server with two stub ID-token issuers / (b) a PRD amendment to a manual check.
  **Decision (2026-12-13, Luke):** (a).
  Superseded 2026-12-14 by Q36.
- **Q25 (product, Luke as PRD answerer):** If the Apple code exchange fails at sign-in, does sign-in fail?
  **Decision (2026-12-13, Luke):** yes: it fails with the FR-5.d message and the person can retry; letting it pass could not meet FR-6.j.
- **Q26 (product, Luke as PRD answerer):** App Store Connect requires a Support URL and the privacy policy needs a contact; the PRD names neither. Options: (a) a contact section on the privacy page, used as the Support URL / (b) the GitHub repository's issues page.
  **Decision (2026-12-13, Luke):** deferred; Luke supplies the contact in Phase 6 before submission (G6.7), and it stays out of the repo until then. Non-blocking for plan approval.
- **Q27 (Luke):** Apple Developer Program enrolment as an individual or an organization?
  **Decision (2026-12-13, Luke):** an Organization; the App Store seller name is the organization's legal entity name (Phase 0b).
- **Q28:** How do automated smokes get a session on hosted projects, where email sign-in is off?
  **Decision (2026-12-13, Luke):** password sign-in on the Preview project only, for operator-created test users; Production stays Apple and Google only.
  Superseded 2026-12-14 by Q37: there is no Preview project and no hosted smoke user; Luke's manual script proves the hosted API in each phase.
- **Q29 (Luke):** Where is the rebuild built?
  **Decision (2026-12-13, Luke):** a new repository named `dropapp`, seeded with the PRD, this plan and `docs/design/`; drop-v2 is archived read-only after the Replit shutdown (Phase 6).
- **Q30 (Luke):** Cost-limit values?
  **Decision (2026-12-13, Luke):** per-person attempt limits, a daily model budget derived from the spend limit, and Anthropic workspace spend limits of $25 a month in Production and $10 in Preview.
  Superseded 2026-12-14 by Q35: only the $25 monthly workspace limit and the per-call output limits remain (R11).
- **Q31 (Luke):** What share of the daily model budget may accounts younger than 24 hours use?
  **Decision (2026-12-13, Luke):** 25%.
  Superseded 2026-12-14 by Q35: there is no daily budget.
- **Q32 (Luke):** Which Supabase plan? Free projects pause after a week of low activity and have no automated backups.
  **Decision (2026-12-13, Luke):** Free until launch; Production moves to Pro before App Store submission (G6.7). Until then it can pause and has no automated backups (Accepted risk).
  Since 2026-12-14 (Q37) there is one project, and it is the one that moves to Pro.
- **Q33 (Luke):** What daily cost cap per person?
  **Decision (2026-12-13, Luke):** 20% of the daily budget, raised the same day to 35%.
  Superseded 2026-12-14 by Q35: there is no per-person cap.
- **Q34 (Luke):** Vercel's terms limit Hobby to "personal or non-commercial use" and do not define it; the App Store seller is an organization (Q27). Move to Pro before submission, stay on Hobby, or ask Vercel?
  **Decision (2026-12-13, Luke):** stay on Hobby at release, accepting the terms risk (Accepted risk); no Pro gate.
- **Q35 (Luke):** How much machinery does a product with 1 to 2 users need?
  **Decision (2026-12-14, Luke):** the simplest whole that minimizes long-term maintenance: common patterns in one place, one safe database layer, shippable phases validated one at a time, no app-level AI spend guard beyond the Anthropic workspace limit and per-call output limits, and no edge-case hardening (Notes lists what was cut).
- **Q36 (product, Luke as PRD approver):** How is FR-5.h proven without the stub sign-in issuers that Q35 cuts? Options: (a) a manual check on the TestFlight build, as the PRD already does for FR-5.b and FR-5.g / (b) keep a test Auth server with two stub issuers for this one criterion.
  **Decision (2026-12-14, Luke):** (a): a manual check on the TestFlight build in Phase 5 (sign in with Apple, sign out, sign in with Google under the same email, see the same drops; G5.13). No stub issuers; the unverified-email case rests on Supabase's email-confirmation setting (R17).
- **Q37:** How many hosted environments?
  **Decision (2026-12-14, from Luke's Q35 direction):** one Supabase project and one Vercel project until Drop has users beyond Luke. A bad migration or deploy hits the only environment; with a fresh start nothing real is lost before release.
- **Q38:** When are screens styled, and who signs off screens that were never prototyped?
  **Decision (2026-12-14, from Luke's Q35 direction):** each phase builds its screens styled from the design system, once `docs/design/DESIGN.md` reads `Status: Approved` (Q7). The Feed, Profile, sign-out, account deletion, the done state, a failed analysis and analysis not-found get no prototype round: each phase composes them from the design system's tokens and components (`PATTERNS.md` lists them), Luke's manual acceptance of that phase is their design sign-off, and a look he rejects is fixed inside the phase. The app icon is a Phase 6 listing task.
- **Q39 (Luke):** Drop will likely become a consumer app where people share drops with circles of friends, and possibly insights. What must the backend do now so that sharing is an additive change?
  **Decision (2026-12-14, Luke):** build no sharing now (the PRD lists it as not planned), and keep these seams: access decided in the repository by one owner filter and one visibility filter; uuid ids for drops and analyses; response schemas named by audience; `accounts` as the person table; id-addressed routes under `/api/v1`; every owned table cascading from `auth.users` (Notes, "Designed to extend").

## Phases

- Order: strictly 1 to 6. Phase 5's gate needs Phases 2 to 4 (G5.5, G5.10, G5.11), so early Apple enrolment only means earlier TestFlight builds.
- Phase 0a blocks Phase 1. Phase 0b runs beside Phases 1 to 4 and blocks Phase 5 and TestFlight; its Replit export blocks only Phase 6.
- Within a phase, API and app work could run in parallel once the route types exist.
- Each build phase is one PR (or a few) with a four-part gate: the automated suite, its table-driven lines, the e2e line and a manual script.
- Automated and e2e lines pass before the PR merges. `pnpm db:migrate` applies the phase's migration, which only adds tables and columns, to the hosted database before the merge that needs it, and the merge deploys the API. Luke then runs the manual script; the next phase starts once his confirmation is on the PR.

Reading the gate lines:

- **Automated suite:** every build phase's gate includes `pnpm typecheck && pnpm lint && pnpm test && pnpm test:integration` passing in CI; it is stated here once.
- **Unmarked lines** are proven by integration tests (handlers against local Supabase with local email users, the fakes and the test clock, awaiting `runInBackground`) and, where a line says what the screen or app shows, by jest-expo component tests.
- **Mutant:** applied alone, it must make that line's test fail; the observed failure goes on the PR.
- **All routes, all tables, all data screens:** the table grows as phases add them.
- **e2e** lines are the one Maestro flow, extended each phase: `pnpm test:e2e:ios` on the iOS 27 simulator against the local stack and the fake model.
- **Manual** lines are run by Luke against the hosted API, on a simulator development build unless TestFlight is named, and confirmed on the PR.

### Phase 0a - Accounts and services (human)

- [ ] Luke: decide whether to upgrade to GitHub Pro (or make `dropapp` public) so `main` can be protected; until then it is unprotected (Notes).
- [ ] Choose the bundle id; record it in Notes.
- [ ] Supabase: one project on Free (Q32, Q37), Data API off, Google enabled with "Skip nonce check" on, email confirmation on, email, phone and anonymous sign-in off.
- [ ] Vercel: one project on Hobby (Q22), Root Directory `apps/api`, function region beside Supabase's, building `main` only.
- [ ] Anthropic: one key in a workspace with a $25 monthly spend limit (Q30).
- [ ] Expo account and EAS project; record the EAS project id in Notes.
- [ ] Google Cloud: an iOS OAuth client for the bundle id (plus a web client if the library needs one), consent screen published, client ids in Supabase's Google provider.
- [ ] Build Mac: Xcode 27.1 or later, the iOS 27 and iOS 26 simulator runtimes, Docker, a Java runtime, Maestro.
- [ ] Put the Phase 1 variables (environment table) in Vercel and in an untracked `.env.local`.

**Validation gate**

- [ ] **G0a.1** `xcodebuild -version` reports 27.1 or later; `xcrun simctl list runtimes` lists iOS 27 and iOS 26; `docker info`, `maestro --version` and `eas whoami` succeed.
- [ ] **G0a.2** Luke confirms in Notes: Supabase has the Data API off and only Google sign-in on; Vercel builds `main` only and holds the Phase 1 variables; the Anthropic workspace shows the $25 limit.

### Phase 0b - Apple enrolment and the Replit export (human, lead time)

- [ ] Obtain a D-U-N-S number for the organization's legal entity; start first.
- [ ] Enrol in the Apple Developer Program as an Organization (Q27).
- [ ] Register the bundle id with the Sign in with Apple capability; create the App Store Connect record and note its Apple ID (`ascAppId`); let EAS manage signing.
- [ ] Create a Sign in with Apple key; enable Apple in Supabase with the bundle id in Client IDs.
- [ ] From Replit, for Phase 6: one private `pg_dump` kept outside both repositories, and the active questions exported in id order (the order today's app serves unused questions). Tests use a fixture list until then.

**Validation gate**

- [ ] **G0b.1** Apple Developer shows an active Organization membership; the App Store Connect Apple ID is in Notes; Supabase shows Apple enabled with the bundle id.
- [ ] **G0b.2** The question export exists outside both repositories with the row count it reported; the private `pg_dump` exists.

### Phase 1 - Walking skeleton: sign in, agree, see today's question

App UI tasks start once `docs/design/DESIGN.md` reads `Status: Approved` and the approving commit is in Notes (Q38); API and data tasks do not wait.

- [ ] Replace the plan copy in `dropapp` with the approved version; open a tracking issue there, point the header at it, and close drop-v2#2 with a link.
- [ ] Workspace: pnpm; `apps/mobile` (Expo SDK 58, Expo Router, iOS 26.0 target, portrait, no `locales`), `apps/api` (Hono), `packages/shared`; strict TypeScript, ESLint with the database import rule, Vitest, jest-expo; `README.md`, `AGENTS.md`, `.env.example`; CI.
- [ ] `supabase/config.toml` for the local stack (email and password sign-up on, pooler in transaction mode); `pnpm db:start`.
- [ ] `packages/shared`: schemas, error codes, constants, the R4 and R5 functions.
- [ ] Database layer: `schema.ts` with `accounts` and `questions`, `client.ts`, `forUser` with its owner and visibility filters, `repo.tx`, the erase function (R15), the lint rule; `pnpm db:generate`, `pnpm db:migrate`, `pnpm db:seed` (fixture questions).
- [ ] API: the env schema, the clock, `AppError` and `onError`, the validator helper, the middleware chain; the Phase 1 routes; the exported route type; the Vercel entry and one local entry for dev, integration and e2e, which wires the fakes as phases add them; `vercel.json` (300 s).
- [ ] Migrate and seed (fixture questions) the hosted database, then deploy.
- [ ] App: theme and base components from the design system; `<Screen>`; the API module; the session module (R18); Continue with Google (R17) and the test-only email sign-in; the agreement screen; Today showing the question; Profile with the email and sign out; the tab bar with Today and Profile (each later phase adds its tab).
- [ ] `eas.json` profiles: development, e2e (simulator, `EXPO_PUBLIC_E2E=1`, local stack), production.
- [ ] The Maestro flow at `apps/mobile/e2e/flow.yaml` and `pnpm test:e2e:ios`.

**Validation gate**

- [ ] **G1.1** Signed out (R1), sign-out included: all routes except health answer 401 to no token, a malformed token and a signed-out session's token; the app shows only sign-in, on every screen and deep link. Mutants: remove `requireUser` from one route group; remove the app's signed-in guard.
- [ ] **G1.2** Consent (R3): an unagreed identity gets 403 `consent_required` from all data routes and sees only the agreement screen, which names Anthropic; after Agree the same request succeeds and Today opens. Mutant: remove `requireAccount` from one route group.
- [ ] **G1.3** Decline (R3): Decline, and an unagreed session found at launch, leave no `auth.users` or `auth.identities` row and show sign-in; the next sign-in is a new user and is asked again; an agreed account's decline gets 409. Mutant: skip the agreed check.
- [ ] **G1.4** Session (R18): an agreed person opens on Today at sign-in and at every relaunch; the first launch after a reinstall clears a leftover Keychain session, and signing in again reaches the same account (from Phase 2, the same drops). Mutant: remove the first-launch clear.
- [ ] **G1.5** Sign-in step: a cancelled or failed step (Google now, Apple from Phase 5) shows the did-not-complete message and stores no session. Mutant: continue after a cancel.
- [ ] **G1.6** Profile shows the `GET /me` email and no text input. Mutant: add a text input.
- [ ] **G1.7** Dates and questions (R4, R5): at one instant `Pacific/Auckland` and `America/Los_Angeles` get their own dates, and everyone on a date gets the same question; release date R gives question 1, R+1 question 2, R+n question 1, R-1 question n; a missing or invalid zone gets 400; nothing is written.
- [ ] **G1.8** RLS, all tables: on the local stack, where Supabase's Data API is on by default, the anon key and a signed-in person's token read and write nothing through it. Mutant: disable RLS on one table.
- [ ] **G1.9** Load failure, all data screens: a failed load shows an error with a retry, never the empty, done or not-found state. Mutant: render the empty state on error.
- [ ] **G1.10** Test seam: `EXPO_PUBLIC_E2E` is set in the `e2e` profile only, and the test sign-in renders only when it is set.
- [ ] **G1.11** e2e: test sign-in, the agreement screen, Agree, Today with the question and date, Profile with the email, sign out to sign-in; a second person declines and lands on sign-in.
- [ ] **G1.12** Manual: (1) Continue with Google returns to the agreement screen naming Anthropic; (2) Decline returns to sign-in, the Supabase dashboard no longer lists the user, and signing in asks again; (3) Agree opens Today with today's question; (4) Profile shows the Google email and nothing to edit; (5) reopening the app stays signed in; (6) Sign out returns to sign-in; (7) Profile, never prototyped, looks right.

### Phase 2 - Daily drop and Feed

- [ ] Schema: `drops` with the unique index on `(user_id, local_date)`.
- [ ] API: `POST /drops` (R6), `GET /drops`, `GET /drops/:id`; `GET /today` gains the done state.
- [ ] App: Today's writing area and done state with the R19 refresh; the drop's conversation screen showing the question and the drop; the Feed tab and its empty state; not-found.
- [ ] Start the access and log tests that later phases extend (G2.7, G2.8).

**Validation gate**

- [ ] **G2.1** Drop limits (R6): blank text and 5,001 characters get 400 and store nothing, and 5,000 is accepted; the screen keeps the question on a blank submit and shows the limit. Mutants: remove each check.
- [ ] **G2.2** One drop per date (R6): a date on or before the latest drop's gets 409 `already_dropped`; a date in the body is ignored; two simultaneous creates yield one; a second row written straight through the database layer is refused. Mutants: remove the date check; drop the unique index.
- [ ] **G2.3** Failed submit (R6): the text stays with a retry; a retry after a lost response gets 409, and the app opens the saved drop instead of creating another.
- [ ] **G2.4** Day change (R6, R19): a create carrying the earlier date's question id gets 409 `day_changed` and stores nothing, and the screen keeps the text, says the day changed and shows the new question; a return to the foreground, or the date changing, refetches Today, keeping unsent text if it can write and discarding it if done. Mutant: remove the question check.
- [ ] **G2.5** Today state: with no drops, or a date after the latest drop's, Today shows the question, the date and a place to write; with a date on or before it, the done message, ways to that drop's conversation and the Feed, and no place to write.
- [ ] **G2.6** Feed: `GET /drops` lists the person's drops newest first with date, question and text; an empty Feed offers a way to Today.
- [ ] **G2.7** Access (R2), all routes with an id: person B gets the same 404 for A's id as for a nonexistent one and sees not-found with a way to the Feed (the analysis list, from Phase 4); B's lists hold nothing of A's, and B's writes to A's drop store nothing. Mutants: make the visibility filter accept any viewer; make the owner filter accept any person.
- [ ] **G2.8** Logs (R14): across every integration flow, a forced database error and (from Phase 3) a forced model error, the captured API logs hold none of the seeded drop, message or analysis text; neither app's dependency list holds an analytics or crash-reporting package. Mutants: log a response body; add such a package.
- [ ] **G2.9** e2e: Today shows the question; a submitted drop opens its conversation with the question and the drop; Today then shows the done state; the Feed lists the drop; a missing drop shows not-found.
- [ ] **G2.10** Manual: (1) Today shows the question, the date and a place to write; (2) a submitted drop opens its conversation screen; (3) Today shows the done state and its two controls work; (4) the Feed lists the drop; (5) the next day, returning from the background shows the next question; (6) the Feed and the done state, never prototyped, look right.

### Phase 3 - Coach conversation

- [ ] Schema: `messages`; `drops.reply_claimed_at`, `drops.reply_failed`.
- [ ] `llm.ts` with the real client and the fake, which the local entry wires; port the coach system prompt per R11; add `ANTHROPIC_API_KEY`.
- [ ] `runInBackground`, the stream helper, the conversation-state function, and the claim, call, save helper (R9) that Phase 4 reuses.
- [ ] API: `POST /drops/:id/reply`, `POST /drops/:id/messages` (R8, R10); `GET /drops/:id` gains messages, exchanges used and the pending state.
- [ ] App: the stream reader, the stream hook and the refetch-while-pending hook; the conversation's composer, counter, waiting, error and retry, and complete states; continuing from the Feed.

**Validation gate**

- [ ] **G3.1** Message limits (R7, R8): blank text and 2,001 characters get 400, an 8th message gets 409 `limit_reached`, and each stores nothing and calls no model; 2,000 characters is accepted; a body's `role` is ignored; the screen will not send over 2,000 characters, and after 7 exchanges shows complete and no composer. Mutants: remove each check; read the role from the body.
- [ ] **G3.2** Exchanges (R7): used is 0 after the opening reply and rises only when a coach reply is saved; the screen shows n of 7; the 7th exchange succeeds; three days later a conversation with exchanges left still takes a message and gets a reply.
- [ ] **G3.3** Model request (R11): for every reply the fake model receives exactly the question, the drop and every earlier saved message of that conversation, in order; exchange 6 adds the one-message-left instruction, exchange 7 the close-and-summarize instruction, exchanges 1 to 5 neither.
- [ ] **G3.4** One reply at a time (R8, R9): while a reply is pending a new message gets 409 `reply_pending`, from any session, and the screen shows a waiting indicator and no composer; two overlapping reply attempts save one coach message with one model call. Mutants: remove the pending check; remove the claim condition.
- [ ] **G3.5** Failed reply (R9): a model error, for the opening reply or a later one, ends the stream with `error`, saves no coach message and shows an error with a retry; the retry replies to the same message, which stays saved once.
- [ ] **G3.6** Completion (R9, R10): a client disconnect mid-stream still ends with the whole reply saved, and a returning client waits, refetching every 2 seconds, then shows it; past 2 minutes an attempt reads `failed` and its late save is discarded. Mutant: save without checking the claim.
- [ ] **G3.7** Streaming: the server sends `delta` events, then one `saved` or `error`; the app's reader handles a body split mid-event and reports a stream with no terminal event; the screen shows text as it arrives, and the saved reply equals the text shown.
- [ ] **G3.8** e2e: the opening reply appears with no input, under the question and the drop; messages show in the order sent; ways to Today and the Feed are offered, and the tab bar shows with the keyboard closed; the drop reopened from the Feed takes another message.
- [ ] **G3.9** Manual, real model: (1) the opening reply appears as it is written; (2) a message gets a streamed reply and the counter reads 1 of 7; (3) after sending, closing the app and reopening a minute later, the whole reply is there; (4) the 6th reply says one message is left, the 7th summarizes, and the conversation shows complete; (5) an earlier drop opened from the Feed takes a message; (6) with the network off a send shows an error and a retry, and the retry leaves one message and one reply.

### Phase 4 - Analysis

- [ ] Schema: `analyses` with the one-generating index; `drops.analysis_id`.
- [ ] Port the analysis prompt and parsing; implement R12 and R13 on the Phase 3 helper, with the analysis-state function.
- [ ] API: `GET /analyses`, `POST /analyses`, `GET /analyses/:id`.
- [ ] App: the Insights tab with list, progress, request, generating and failed states, detail and not-found.

**Validation gate**

- [ ] **G4.1** Threshold (R12): with 2 unanalyzed drops a request gets 409 `not_enough_drops`, and Insights shows 2 of 3 and no request control, with the empty-state message when there are no analyses; with 3 the control shows and a request gets 202. Mutant: remove the threshold check.
- [ ] **G4.2** One at a time (R13): two simultaneous requests yield one analysis and one 409; while generating, Insights shows the indicator and a disabled control, refetches every 2 seconds and opens the saved analysis unprompted. Mutant: drop the one-generating index.
- [ ] **G4.3** Selection (R12): with 12 unanalyzed drops the fake model receives the 10 most recent with their questions and conversations as at request start; a message and a drop added during generation are absent; afterwards the unanalyzed count is 3, and a second analysis shares no drop with the first.
- [ ] **G4.4** Validity and failure (R13): outputs with no summary, no body, 2 key points or 6, and a model error, each save nothing and leave the unanalyzed count unchanged, and Insights shows an error with the request control; 3 and 5 key points save; past 5 minutes a request reads as failed, its late save is discarded and a new request is accepted. Mutant: save without the 5-minute check.
- [ ] **G4.5** Completion: a client disconnect after `POST /analyses` still ends with the analysis saved; a second session reads generating, then the analysis.
- [ ] **G4.6** Reading: `GET /analyses` lists saved analyses newest first with saved date and summary; an analysis opens in full and leads back to the list.
- [ ] **G4.7** Dates kept (R4): a drop, a message and an analysis each return the local date of the request that created them when read from another zone.
- [ ] **G4.8** e2e: with 3 drops Insights shows the request control; requesting shows generating, then the analysis in full; back shows the list.
- [ ] **G4.9** Manual, real model: (1) under 3 unanalyzed drops Insights shows n of 3 and no request control; (2) with 3, requesting shows generating; (3) after closing and reopening the app the analysis is generating or listed; (4) it opens with a summary, a body and 3 to 5 key points, and leads back to the list; (5) the PR's screenshots of the failed-analysis and not-found states, never prototyped, look right.

### Phase 5 - Sign in with Apple, account deletion and privacy

Needs Phases 1 to 4 and Phase 0b.

- [ ] Add the Phase 5 variables to Vercel and the env schema.
- [ ] Schema: `apple_tokens`.
- [ ] `apple.ts`: the client-secret JWT, code exchange, revoke, token encryption, and the fake, which the local entry wires.
- [ ] API: `POST /auth/apple`; `DELETE /account` with revocation after the erase (R15, R16); `GET /jobs/daily` and the two cron entries in `vercel.json` (R20).
- [ ] App: Sign in with Apple with the code post; the credential-state check (R18); Profile's delete control and confirmation; the privacy links on sign-in and Profile.
- [ ] Privacy page: write the data inventory (email, Apple or Google account identifier, drops, messages, analyses and their dates; every use; each recipient); draft the policy from it with retention and how to delete the account; Luke approves the wording; serve it as `apps/api/public/privacy/index.html`.
- [ ] First TestFlight build: `eas build --platform ios --profile production`, `eas submit --platform ios`.

**Validation gate**

- [ ] **G5.1** Apple token (R16): `POST /auth/apple`, from a signed-in person who has not agreed yet, with a code the fake Apple client accepts stores one token, encrypted; a rejected code stores nothing, and the app signs out with the did-not-complete message.
- [ ] **G5.2** Deletion (R15): the confirmation says every drop, conversation and analysis is erased permanently and cannot be recovered; after Confirm no row for the user remains in any public table or in `auth.users`, `auth.identities` and `auth.sessions`, the app shows sign-in, and the next sign-in is a new, empty account.
- [ ] **G5.3** Cancel: Cancel on the confirmation sends no request and changes nothing. Mutant: send the delete before the confirmation.
- [ ] **G5.4** Other devices (R1): after deletion the old token gets 401 on all routes, from a second session too, and the app shows sign-in on its next request. Mutant: verify the token locally instead of with `getUser`.
- [ ] **G5.5** All or nothing (R15): with a fault injected before commit, `DELETE /account` returns 5xx `deletion_failed` and changes no row, and the app stays signed in with an error and a retry; a reply and an analysis in flight at deletion save nothing.
- [ ] **G5.6** Revocation (R16): after an Apple-reached account is deleted the fake Apple client receives its refresh token and the token row goes; with Apple failing, the account is still erased and the ownerless row stays until `GET /jobs/daily` revokes it; a repeat run does nothing.
- [ ] **G5.7** Daily job (R20): `GET /jobs/daily` answers 401 to no bearer, a wrong one or a user token; a run erases sign-ins unagreed for over 1 hour and leaves agreed accounts and younger sign-ins. Mutants: skip the secret check; drop the unagreed filter.
- [ ] **G5.8** Apple credential state (R18): at launch with an Apple-reached session, REVOKED or NOT_FOUND signs out, and AUTHORIZED or an error keeps the session. Mutant: skip the launch check.
- [ ] **G5.9** Privacy page: a test finds in it a section for each of: what is collected and how, uses, third parties (Anthropic, Supabase, Vercel, Apple, Google), retention, account deletion; the production `/privacy` returns 200 as HTML with no credentials; Luke's approval of the wording is on the PR.
- [ ] **G5.10** Any client: the integration suite is a Node client that drives the API through `hc<AppType>` with an agreed account's bearer token and no app code; it has completed drop, conversation, feed, analysis, the `GET /me` email, sign-out and account deletion.
- [ ] **G5.11** e2e: the privacy links on sign-in and on Profile open the page and return; Delete account, then Cancel, leaves the Feed unchanged; Confirm shows sign-in; signing in again shows the agreement screen and an empty Feed.
- [ ] **G5.12** Manual, TestFlight on an iPhone: Continue with Google, and Sign in with Apple once sharing the email and once hiding it, each complete, show the agreement screen and after Agree open Today; the hidden-email Profile shows Apple's relay address.
- [ ] **G5.13** Manual, TestFlight on an iPhone: sign in with Apple and write a drop, sign out, sign in with Google under the same email: the Feed shows that drop; the hidden-email sign-in of G5.12 has an empty Feed.
- [ ] **G5.14** Manual, TestFlight on an iPhone: within 24 hours of deleting an Apple-reached account, the Apple Account's Sign in with Apple list in Settings no longer shows Drop.
- [ ] **G5.15** Manual, TestFlight on an iPhone: (1) Delete account shows the confirmation and Cancel changes nothing; (2) Confirm returns to sign-in, and the simulator build on the same account shows sign-in on its next action; (3) after Drop is removed under Sign in with Apple in Settings, the next launch shows sign-in; (4) Vercel lists two daily cron jobs for `/api/v1/jobs/daily`; (5) the deletion screens, never prototyped, look right.

### Phase 6 - Release

- [ ] Metric: check in the two queries (parameters `release_date`, `as_of`) and `pnpm metric`, with the seeded test.
- [ ] Run the e2e flow on iOS 27 and iOS 26 and on the narrowest (375 pt) and widest (440 pt) iPhone simulators; capture every screen at both widths.
- [ ] Delete every pre-release account from Profile (the erase path, R15), because drops point at the fixture questions; then load the Replit question export into the hosted database with `pnpm db:seed`, replacing the fixture list.
- [ ] Move the Supabase project to Pro (Q32).
- [ ] Luke supplies the support contact (Q26); add it to the privacy page and set the Support URL.
- [ ] Listing: name, description, keywords, the app icon (Q38), screenshots, the privacy policy URL, age rating, review notes (sign-in, the agreement screen, where deletion lives).
- [ ] App Privacy answers from the Phase 5 inventory (Email Address, User ID, Other User Content; linked to the user; not tracking; App Functionality); `ITSAppUsesNonExemptEncryption` false.
- [ ] Once G6.1 to G6.9 pass, submit the TestFlight build for review with manual release.
- [ ] Release day: set `RELEASE_DATE`, redeploy, release; then confirm the `pg_dump` exists, stop the Replit deployment and delete its secrets.
- [ ] If a new iOS major ships before release, amend the plan first (SDK, Xcode, deployment target, simulators).
- [ ] Archive drop-v2 on GitHub; finish `README.md` and `AGENTS.md`.

**Validation gate**

- [ ] **G6.1** `pnpm install --frozen-lockfile` and the automated suite pass on a clean checkout in CI.
- [ ] **G6.2** The e2e flow passes on the iOS 27 and iOS 26 simulators, and Luke completes the real Apple and Google sign-ins on the major his iPhone does not run (a simulator is acceptable); both repeat on the two newest majors if a new one ships before release.
- [ ] **G6.3** The e2e flow passes on the narrowest (375 pt) and widest (440 pt) iPhone simulators, asserting on Today and the conversation that the text field and its submit or send control are visible with the keyboard up; the PR's screenshots of every screen at both widths show no sideways scrolling and nothing under the notch, Dynamic Island or home indicator.
- [ ] **G6.4** A config test finds no `locales` in the Expo config, and the G6.3 screenshots show English text and no language setting. Mutant: add a locale.
- [ ] **G6.5** The two metric queries return the hand-computed 7-day return and return-after-first-analysis for a seeded cohort with these boundary people: no message in the first conversation (excluded); a second drop on date 7 (counted) and on date 8 (not); a drop 7 dates after the analysis was saved (counted); a first drop before the release date (excluded); an erased person (absent). `pnpm metric` prints a value for each on the database the e2e flow wrote to.
- [ ] **G6.6** Questions: before the export loads, the hosted database holds no accounts and no drops; `pnpm db:seed --check` then finds the hosted `questions` table equal to the Replit export, row for row in export order.
- [ ] **G6.7** Before submission: the Supabase organization shows plan Pro; the production `/privacy` has the contact Luke supplied (Q26), and the Support URL returns 200.
- [ ] **G6.8** Before submission: a table on the PR pairs each App Privacy answer with the privacy page sentence that states it, with none unpaired either way; the listing's privacy policy URL is the production `/privacy`.
- [ ] **G6.9** Manual, TestFlight release candidate on an iPhone: one pass through sign-in, agreement, drop, conversation, Feed, analysis, Profile and the privacy policy works, and the app icon looks right.
- [ ] **G6.10** App Store Connect shows the build approved by App Review, with the date on the PR.
- [ ] **G6.11** Release day (Luke): the listing is live; the released app on an iPhone set to `America/Los_Angeles` shows question 1 of the export; the Replit URL no longer serves the app.
- [ ] **G6.12** `gh repo view lukelin10/drop-v2 --json isArchived` reports true; a clean clone of `dropapp` following only `README.md` reaches the app on the simulator against the local stack.

## Proof of work

- **Idioms.** This is a rebuild, so behavior gets plain assertions on observable results. Negative, security and absence claims carry a named mutant in the gate line, and the test must be watched failing under it: auth, the consent gate, ownership, the limits C-4 lists, the one-at-a-time guards for replies and analyses, logs and RLS. No failing-test-first claims: no bug is fixed against a base branch.
- **Suites that must be green:** `pnpm typecheck`, `pnpm lint`, `pnpm test` (shared unit tests and jest-expo component tests), `pnpm test:integration` (API handlers against local Supabase), `pnpm test:e2e:ios` (one Maestro flow on the build Mac, Q15, Q16).
- **Real dependencies.** Supabase is real in every integration and e2e test (local stack). The model and Apple's REST API are in-process fakes there, because they are nondeterministic, billed or need real accounts. The real model, real Google sign-in and the hosted database are exercised by Luke's manual script in every phase; real Apple sign-in and revocation on TestFlight in Phase 5.
- **Manual checks.** FR-5.b, FR-5.g, FR-6.j and C-9 are manual as the PRD says; FR-5.h is manual by Luke's Q36 decision; C-8 adds a manual sign-in pass on the second iOS major.
- **Old suite.** drop-v2's Jest suite is not carried over; it stays in the archived repository.
- **PR evidence.** Example JSON for each new or changed endpoint from the running API with one-line field semantics; a GIF of the phase's Maestro flow and a screenshot of each new screen and state (by browser upload, because `dropapp` is private); the mutant list with the observed failure for each; Luke's confirmation of the manual script.

## Requirements coverage

PRD version 9ddb261.
73 live ids (FR-1.a to FR-1.l, FR-2.a to FR-2.p, FR-3.a to FR-3.d, FR-4.a to FR-4.k, FR-5.a to FR-5.k, FR-6.a to FR-6.j, C-1 to C-9) and the metric, all covered.
Gate text is copied verbatim from the phases.

| PRD id | Requirement (short) | Phase | Gate line that proves it | Proof idiom |
|---|---|---|---|---|
| FR-1.a | Today shows question, date, place to write | 2 | **G2.5** Today state: with no drops, or a date after the latest drop's, Today shows the question, the date and a place to write; with a date on or before it, the done message, ways to that drop's conversation and the Feed, and no place to write. | plain assertion |
| FR-1.b | Today is the device zone's date; dates are kept | 1, 4 | **G1.7** Dates and questions (R4, R5): at one instant `Pacific/Auckland` and `America/Los_Angeles` get their own dates, and everyone on a date gets the same question; release date R gives question 1, R+1 question 2, R+n question 1, R-1 question n; a missing or invalid zone gets 400; nothing is written.<br>**G4.7** Dates kept (R4): a drop, a message and an analysis each return the local date of the request that created them when read from another zone. | plain assertion |
| FR-1.c | Exported questions, fixed order from release date | 1, 6 | **G1.7** Dates and questions (R4, R5): at one instant `Pacific/Auckland` and `America/Los_Angeles` get their own dates, and everyone on a date gets the same question; release date R gives question 1, R+1 question 2, R+n question 1, R-1 question n; a missing or invalid zone gets 400; nothing is written.<br>**G6.6** Questions: before the export loads, the hosted database holds no accounts and no drops; `pnpm db:seed --check` then finds the hosted `questions` table equal to the Replit export, row for row in export order. | plain assertion |
| FR-1.d | Empty drop refused | 2 | **G2.1** Drop limits (R6): blank text and 5,001 characters get 400 and store nothing, and 5,000 is accepted; the screen keeps the question on a blank submit and shows the limit. Mutants: remove each check. | mutation: remove the blank check |
| FR-1.e | 5,000 character limit | 2 | **G2.1** Drop limits (R6): blank text and 5,001 characters get 400 and store nothing, and 5,000 is accepted; the screen keeps the question on a blank submit and shows the limit. Mutants: remove each check. | mutation: remove the length check |
| FR-1.f | Submit lands in the conversation | 2 | **G2.9** e2e: Today shows the question; a submitted drop opens its conversation with the question and the drop; Today then shows the done state; the Feed lists the drop; a missing drop shows not-found. | plain assertion |
| FR-1.g | Done state | 2 | **G2.5** Today state: with no drops, or a date after the latest drop's, Today shows the question, the date and a place to write; with a date on or before it, the done message, ways to that drop's conversation and the Feed, and no place to write. | plain assertion |
| FR-1.h | One drop per date | 2 | **G2.2** One drop per date (R6): a date on or before the latest drop's gets 409 `already_dropped`; a date in the body is ignored; two simultaneous creates yield one; a second row written straight through the database layer is refused. Mutants: remove the date check; drop the unique index. | mutation: drop the unique index |
| FR-1.i | Failed submit keeps text, no duplicate | 2 | **G2.3** Failed submit (R6): the text stays with a retry; a retry after a lost response gets 409, and the app opens the saved drop instead of creating another. | plain assertion |
| FR-1.j | Only the current date, never on or before the latest | 2 | **G2.2** One drop per date (R6): a date on or before the latest drop's gets 409 `already_dropped`; a date in the body is ignored; two simultaneous creates yield one; a second row written straight through the database layer is refused. Mutants: remove the date check; drop the unique index. | mutation: remove the date check |
| FR-1.k | Date change while writing saves nothing | 2 | **G2.4** Day change (R6, R19): a create carrying the earlier date's question id gets 409 `day_changed` and stores nothing, and the screen keeps the text, says the day changed and shows the new question; a return to the foreground, or the date changing, refetches Today, keeping unsent text if it can write and discarding it if done. Mutant: remove the question check. | mutation: remove the question check |
| FR-1.l | Foreground and date change refresh Today | 2 | **G2.4** Day change (R6, R19): a create carrying the earlier date's question id gets 409 `day_changed` and stores nothing, and the screen keeps the text, says the day changed and shows the new question; a return to the foreground, or the date changing, refetches Today, keeping unsent text if it can write and discarding it if done. Mutant: remove the question check. | plain assertion |
| FR-2.a | Question, drop and messages in order | 3 | **G3.8** e2e: the opening reply appears with no input, under the question and the drop; messages show in the order sent; ways to Today and the Feed are offered, and the tab bar shows with the keyboard closed; the drop reopened from the Feed takes another message. | plain assertion |
| FR-2.b | Opening reply appears unprompted | 3 | **G3.8** e2e: the opening reply appears with no input, under the question and the drop; messages show in the order sent; ways to Today and the Feed are offered, and the tab bar shows with the keyboard closed; the drop reopened from the Feed takes another message. | plain assertion |
| FR-2.c | Reply visible before complete; saved equals shown | 3 | **G3.7** Streaming: the server sends `delta` events, then one `saved` or `error`; the app's reader handles a body split mid-event and reports a stream with no terminal event; the screen shows text as it arrives, and the saved reply equals the text shown. | plain assertion |
| FR-2.d | Reply built from question, drop, earlier messages | 3 | **G3.3** Model request (R11): for every reply the fake model receives exactly the question, the drop and every earlier saved message of that conversation, in order; exchange 6 adds the one-message-left instruction, exchange 7 the close-and-summarize instruction, exchanges 1 to 5 neither. | plain assertion on the exact request |
| FR-2.e | 7 exchanges; opening reply is not one | 3 | **G3.2** Exchanges (R7): used is 0 after the opening reply and rises only when a coach reply is saved; the screen shows n of 7; the 7th exchange succeeds; three days later a conversation with exchanges left still takes a message and gets a reply. | plain assertion |
| FR-2.f | Counter of exchanges used | 3 | **G3.2** Exchanges (R7): used is 0 after the opening reply and rises only when a coach reply is saved; the screen shows n of 7; the 7th exchange succeeds; three days later a conversation with exchanges left still takes a message and gets a reply. | plain assertion |
| FR-2.g | Complete after 7; further message refused | 3 | **G3.1** Message limits (R7, R8): blank text and 2,001 characters get 400, an 8th message gets 409 `limit_reached`, and each stores nothing and calls no model; 2,000 characters is accepted; a body's `role` is ignored; the screen will not send over 2,000 characters, and after 7 exchanges shows complete and no composer. Mutants: remove each check; read the role from the body. | mutation: remove the limit check |
| FR-2.h | Warn on 6th, close on 7th | 3 | **G3.3** Model request (R11): for every reply the fake model receives exactly the question, the drop and every earlier saved message of that conversation, in order; exchange 6 adds the one-message-left instruction, exchange 7 the close-and-summarize instruction, exchanges 1 to 5 neither. | plain assertion |
| FR-2.i | Message empty or over 2,000 refused | 3 | **G3.1** Message limits (R7, R8): blank text and 2,001 characters get 400, an 8th message gets 409 `limit_reached`, and each stores nothing and calls no model; 2,000 characters is accepted; a body's `role` is ignored; the screen will not send over 2,000 characters, and after 7 exchanges shows complete and no composer. Mutants: remove each check; read the role from the body. | mutation: remove the length check |
| FR-2.j | Failed reply shows error and retry | 3 | **G3.5** Failed reply (R9): a model error, for the opening reply or a later one, ends the stream with `error`, saves no coach message and shows an error with a retry; the retry replies to the same message, which stays saved once. | plain assertion |
| FR-2.k | Message saved once; one reply per message | 3 | **G3.4** One reply at a time (R8, R9): while a reply is pending a new message gets 409 `reply_pending`, from any session, and the screen shows a waiting indicator and no composer; two overlapping reply attempts save one coach message with one model call. Mutants: remove the pending check; remove the claim condition.<br>**G3.5** Failed reply (R9): a model error, for the opening reply or a later one, ends the stream with `error`, saves no coach message and shows an error with a retry; the retry replies to the same message, which stays saved once. | mutation: remove the claim condition; plain assertion |
| FR-2.l | Reply whole or nothing; finishes after close; 2 minute limit | 3 | **G3.5** Failed reply (R9): a model error, for the opening reply or a later one, ends the stream with `error`, saves no coach message and shows an error with a retry; the retry replies to the same message, which stays saved once.<br>**G3.6** Completion (R9, R10): a client disconnect mid-stream still ends with the whole reply saved, and a returning client waits, refetching every 2 seconds, then shows it; past 2 minutes an attempt reads `failed` and its late save is discarded. Mutant: save without checking the claim. | mutation: save without checking the claim; plain assertion |
| FR-2.m | No new message while a reply is pending | 3 | **G3.4** One reply at a time (R8, R9): while a reply is pending a new message gets 409 `reply_pending`, from any session, and the screen shows a waiting indicator and no composer; two overlapping reply attempts save one coach message with one model call. Mutants: remove the pending check; remove the claim condition. | mutation: remove the pending check |
| FR-2.n | Continue on a later day | 3 | **G3.2** Exchanges (R7): used is 0 after the opening reply and rises only when a coach reply is saved; the screen shows n of 7; the 7th exchange succeeds; three days later a conversation with exchanges left still takes a message and gets a reply. | plain assertion |
| FR-2.o | Person cannot save a coach message | 3 | **G3.1** Message limits (R7, R8): blank text and 2,001 characters get 400, an 8th message gets 409 `limit_reached`, and each stores nothing and calls no model; 2,000 characters is accepted; a body's `role` is ignored; the screen will not send over 2,000 characters, and after 7 exchanges shows complete and no composer. Mutants: remove each check; read the role from the body. | mutation: read the role from the body |
| FR-2.p | Ways back; tab bar visible | 3 | **G3.8** e2e: the opening reply appears with no input, under the question and the drop; messages show in the order sent; ways to Today and the Feed are offered, and the tab bar shows with the keyboard closed; the drop reopened from the Feed takes another message. | plain assertion |
| FR-3.a | Feed newest first | 2 | **G2.6** Feed: `GET /drops` lists the person's drops newest first with date, question and text; an empty Feed offers a way to Today. | plain assertion |
| FR-3.b | Open and continue from the Feed | 3 | **G3.8** e2e: the opening reply appears with no input, under the question and the drop; messages show in the order sent; ways to Today and the Feed are offered, and the tab bar shows with the keyboard closed; the drop reopened from the Feed takes another message. | plain assertion |
| FR-3.c | Feed empty state | 2 | **G2.6** Feed: `GET /drops` lists the person's drops newest first with date, question and text; an empty Feed offers a way to Today. | plain assertion |
| FR-3.d | Not-found state, including another person's item | 2, 4 | **G2.7** Access (R2), all routes with an id: person B gets the same 404 for A's id as for a nonexistent one and sees not-found with a way to the Feed (the analysis list, from Phase 4); B's lists hold nothing of A's, and B's writes to A's drop store nothing. Mutants: make the visibility filter accept any viewer; make the owner filter accept any person. | mutation: make the visibility filter accept any viewer |
| FR-4.a | A drop is in at most one analysis | 4 | **G4.3** Selection (R12): with 12 unanalyzed drops the fake model receives the 10 most recent with their questions and conversations as at request start; a message and a drop added during generation are absent; afterwards the unanalyzed count is 3, and a second analysis shares no drop with the first. | plain assertion |
| FR-4.b | Under 3: progress, no request | 4 | **G4.1** Threshold (R12): with 2 unanalyzed drops a request gets 409 `not_enough_drops`, and Insights shows 2 of 3 and no request control, with the empty-state message when there are no analyses; with 3 the control shows and a request gets 202. Mutant: remove the threshold check. | mutation: remove the threshold check |
| FR-4.c | Covers the 10 most recent, as at request start | 4 | **G4.3** Selection (R12): with 12 unanalyzed drops the fake model receives the 10 most recent with their questions and conversations as at request start; a message and a drop added during generation are absent; afterwards the unanalyzed count is 3, and a second analysis shares no drop with the first. | plain assertion |
| FR-4.d | Generating indicator; opens when saved | 4 | **G4.2** One at a time (R13): two simultaneous requests yield one analysis and one 409; while generating, Insights shows the indicator and a disabled control, refetches every 2 seconds and opens the saved analysis unprompted. Mutant: drop the one-generating index. | plain assertion |
| FR-4.e | Saved only with summary, body, 3 to 5 points | 4 | **G4.4** Validity and failure (R13): outputs with no summary, no body, 2 key points or 6, and a model error, each save nothing and leave the unanalyzed count unchanged, and Insights shows an error with the request control; 3 and 5 key points save; past 5 minutes a request reads as failed, its late save is discarded and a new request is accepted. Mutant: save without the 5-minute check. | plain assertion |
| FR-4.f | Failure saves nothing; 5 minute limit | 4 | **G4.4** Validity and failure (R13): outputs with no summary, no body, 2 key points or 6, and a model error, each save nothing and leave the unanalyzed count unchanged, and Insights shows an error with the request control; 3 and 5 key points save; past 5 minutes a request reads as failed, its late save is discarded and a new request is accepted. Mutant: save without the 5-minute check. | mutation: save without the 5-minute check |
| FR-4.g | Unanalyzed count after saving | 4 | **G4.3** Selection (R12): with 12 unanalyzed drops the fake model receives the 10 most recent with their questions and conversations as at request start; a message and a drop added during generation are absent; afterwards the unanalyzed count is 3, and a second analysis shares no drop with the first. | plain assertion |
| FR-4.h | Simultaneous requests give one analysis | 4 | **G4.2** One at a time (R13): two simultaneous requests yield one analysis and one 409; while generating, Insights shows the indicator and a disabled control, refetches every 2 seconds and opens the saved analysis unprompted. Mutant: drop the one-generating index. | mutation: drop the one-generating index |
| FR-4.i | Finishes if the person leaves or closes the app | 4 | **G4.5** Completion: a client disconnect after `POST /analyses` still ends with the analysis saved; a second session reads generating, then the analysis. | plain assertion |
| FR-4.j | List and open analyses | 4 | **G4.6** Reading: `GET /analyses` lists saved analyses newest first with saved date and summary; an analysis opens in full and leads back to the list. | plain assertion |
| FR-4.k | Analysis empty state | 4 | **G4.1** Threshold (R12): with 2 unanalyzed drops a request gets 409 `not_enough_drops`, and Insights shows 2 of 3 and no request control, with the empty-state message when there are no analyses; with 3 the control shows and a request gets 202. Mutant: remove the threshold check. | plain assertion |
| FR-5.a | Signed-out sees only sign-in, privacy, agreement | 1 | **G1.1** Signed out (R1), sign-out included: all routes except health answer 401 to no token, a malformed token and a signed-out session's token; the app shows only sign-in, on every screen and deep link. Mutants: remove `requireUser` from one route group; remove the app's signed-in guard. | mutation: remove `requireUser`; remove the signed-in guard |
| FR-5.b | Sign in with Google | 5 | **G5.12** Manual, TestFlight on an iPhone: Continue with Google, and Sign in with Apple once sharing the email and once hiding it, each complete, show the agreement screen and after Agree open Today; the hidden-email Profile shows Apple's relay address. | manual check on an installed build (PRD) |
| FR-5.c | First agreed sign-in creates the account | 1 | **G1.2** Consent (R3): an unagreed identity gets 403 `consent_required` from all data routes and sees only the agreement screen, which names Anthropic; after Agree the same request succeeds and Today opens. Mutant: remove `requireAccount` from one route group. | plain assertion |
| FR-5.d | Cancelled or failed Apple or Google step | 1, 5 | **G1.5** Sign-in step: a cancelled or failed step (Google now, Apple from Phase 5) shows the did-not-complete message and stores no session. Mutant: continue after a cancel.<br>**G5.1** Apple token (R16): `POST /auth/apple`, from a signed-in person who has not agreed yet, with a code the fake Apple client accepts stores one token, encrypted; a rejected code stores nothing, and the app signs out with the did-not-complete message. | mutation: continue after a cancel; plain assertion |
| FR-5.e | Lands on Today after sign-in and after agreeing | 1 | **G1.2** Consent (R3): an unagreed identity gets 403 `consent_required` from all data routes and sees only the agreement screen, which names Anthropic; after Agree the same request succeeds and Today opens. Mutant: remove `requireAccount` from one route group.<br>**G1.4** Session (R18): an agreed person opens on Today at sign-in and at every relaunch; the first launch after a reinstall clears a leftover Keychain session, and signing in again reaches the same account (from Phase 2, the same drops). Mutant: remove the first-launch clear. | plain assertion |
| FR-5.f | Stays signed in; reinstall signs in again; account kept | 1 | **G1.4** Session (R18): an agreed person opens on Today at sign-in and at every relaunch; the first launch after a reinstall clears a leftover Keychain session, and signing in again reaches the same account (from Phase 2, the same drops). Mutant: remove the first-launch clear. | mutation: remove the first-launch clear |
| FR-5.g | Sign in with Apple, including hidden email | 5 | **G5.12** Manual, TestFlight on an iPhone: Continue with Google, and Sign in with Apple once sharing the email and once hiding it, each complete, show the agreement screen and after Agree open Today; the hidden-email Profile shows Apple's relay address. | manual check on an installed build (PRD) |
| FR-5.h | Same verified email is one account; hidden email is its own | 5 | **G5.13** Manual, TestFlight on an iPhone: sign in with Apple and write a drop, sign out, sign in with Google under the same email: the Feed shows that drop; the hidden-email sign-in of G5.12 has an empty Feed. | manual check on an installed build (Q36) |
| FR-5.i | Sign-in links to the privacy policy | 5 | **G5.11** e2e: the privacy links on sign-in and on Profile open the page and return; Delete account, then Cancel, leaves the Feed unchanged; Confirm shows sign-in; signing in again shows the agreement screen and an empty Feed. | plain assertion |
| FR-5.j | Agreement before Today; decline keeps nothing; server refuses unagreed | 1, 5 | **G1.2** Consent (R3): an unagreed identity gets 403 `consent_required` from all data routes and sees only the agreement screen, which names Anthropic; after Agree the same request succeeds and Today opens. Mutant: remove `requireAccount` from one route group.<br>**G1.3** Decline (R3): Decline, and an unagreed session found at launch, leave no `auth.users` or `auth.identities` row and show sign-in; the next sign-in is a new user and is asked again; an agreed account's decline gets 409. Mutant: skip the agreed check.<br>**G5.7** Daily job (R20): `GET /jobs/daily` answers 401 to no bearer, a wrong one or a user token; a run erases sign-ins unagreed for over 1 hour and leaves agreed accounts and younger sign-ins. Mutants: skip the secret check; drop the unagreed filter. | mutation: remove `requireAccount`; skip the agreed check; drop the unagreed filter |
| FR-5.k | Apple revoked in settings signs out by next launch | 5 | **G5.8** Apple credential state (R18): at launch with an Apple-reached session, REVOKED or NOT_FOUND signs out, and AUTHORIZED or an error keeps the session. Mutant: skip the launch check. | mutation: skip the launch check |
| FR-6.a | Profile shows the email, relay address for hidden email | 1, 5 | **G1.6** Profile shows the `GET /me` email and no text input. Mutant: add a text input.<br>**G5.12** Manual, TestFlight on an iPhone: Continue with Google, and Sign in with Apple once sharing the email and once hiding it, each complete, show the agreement screen and after Agree open Today; the hidden-email Profile shows Apple's relay address. | plain assertion; manual check |
| FR-6.b | Sign out | 1 | **G1.1** Signed out (R1), sign-out included: all routes except health answer 401 to no token, a malformed token and a signed-out session's token; the app shows only sign-in, on every screen and deep link. Mutants: remove `requireUser` from one route group; remove the app's signed-in guard. | mutation: remove `requireUser`; remove the signed-in guard |
| FR-6.c | No editable fields | 1 | **G1.6** Profile shows the `GET /me` email and no text input. Mutant: add a text input. | mutation: add a text input |
| FR-6.d | Deletion with confirmation erases everything; new sign-in is new | 5 | **G5.2** Deletion (R15): the confirmation says every drop, conversation and analysis is erased permanently and cannot be recovered; after Confirm no row for the user remains in any public table or in `auth.users`, `auth.identities` and `auth.sessions`, the app shows sign-in, and the next sign-in is a new, empty account. | plain assertion |
| FR-6.e | Not confirming keeps everything | 5 | **G5.3** Cancel: Cancel on the confirmation sends no request and changes nothing. Mutant: send the delete before the confirmation. | mutation: send the delete before the confirmation |
| FR-6.f | Profile links to the privacy policy | 5 | **G5.11** e2e: the privacy links on sign-in and on Profile open the page and return; Delete account, then Cancel, leaves the Feed unchanged; Confirm shows sign-in; signing in again shows the agreement screen and an empty Feed. | plain assertion |
| FR-6.g | Public privacy policy page with required contents | 5 | **G5.9** Privacy page: a test finds in it a section for each of: what is collected and how, uses, third parties (Anthropic, Supabase, Vercel, Apple, Google), retention, account deletion; the production `/privacy` returns 200 as HTML with no credentials; Luke's approval of the wording is on the PR. | plain assertion |
| FR-6.h | In-flight work discarded; deletion all or nothing | 5 | **G5.5** All or nothing (R15): with a fault injected before commit, `DELETE /account` returns 5xx `deletion_failed` and changes no row, and the app stays signed in with an error and a retry; a reply and an analysis in flight at deletion save nothing. | plain assertion |
| FR-6.i | Other devices return to sign-in | 5 | **G5.4** Other devices (R1): after deletion the old token gets 401 on all routes, from a second session too, and the app shows sign-in on its next request. Mutant: verify the token locally instead of with `getUser`. | mutation: verify the token locally |
| FR-6.j | Apple ID no longer lists Drop; erasure independent; within 24 hours | 5 | **G5.6** Revocation (R16): after an Apple-reached account is deleted the fake Apple client receives its refresh token and the token row goes; with Apple failing, the account is still erased and the ownerless row stays until `GET /jobs/daily` revokes it; a repeat run does nothing.<br>**G5.14** Manual, TestFlight on an iPhone: within 24 hours of deleting an Apple-reached account, the Apple Account's Sign in with Apple list in Settings no longer shows Drop. | plain assertion; manual check on an installed build (PRD) |
| C-1 | Private to the person; other's item equals nonexistent | 1, 2 | **G2.7** Access (R2), all routes with an id: person B gets the same 404 for A's id as for a nonexistent one and sees not-found with a way to the Feed (the analysis list, from Phase 4); B's lists hold nothing of A's, and B's writes to A's drop store nothing. Mutants: make the visibility filter accept any viewer; make the owner filter accept any person.<br>**G1.8** RLS, all tables: on the local stack, where Supabase's Data API is on by default, the anon key and a signed-in person's token read and write nothing through it. Mutant: disable RLS on one table. | mutation: loosen either filter; disable RLS |
| C-2 | No journal text in logs or analytics | 2 | **G2.8** Logs (R14): across every integration flow, a forced database error and (from Phase 3) a forced model error, the captured API logs hold none of the seeded drop, message or analysis text; neither app's dependency list holds an analytics or crash-reporting package. Mutants: log a response body; add such a package. | mutation: log a response body; add an analytics package |
| C-3 | Fits 375 to 440 pt, safe areas, controls above keyboard | 6 | **G6.3** The e2e flow passes on the narrowest (375 pt) and widest (440 pt) iPhone simulators, asserting on Today and the conversation that the text field and its submit or send control are visible with the keyboard up; the PR's screenshots of every screen at both widths show no sideways scrolling and nothing under the notch, Dynamic Island or home indicator. | plain assertion and screenshots |
| C-4 | Limits hold for any client | 1 to 4 | **G1.2** Consent (R3): an unagreed identity gets 403 `consent_required` from all data routes and sees only the agreement screen, which names Anthropic; after Agree the same request succeeds and Today opens. Mutant: remove `requireAccount` from one route group.<br>**G2.1** Drop limits (R6): blank text and 5,001 characters get 400 and store nothing, and 5,000 is accepted; the screen keeps the question on a blank submit and shows the limit. Mutants: remove each check.<br>**G2.2** One drop per date (R6): a date on or before the latest drop's gets 409 `already_dropped`; a date in the body is ignored; two simultaneous creates yield one; a second row written straight through the database layer is refused. Mutants: remove the date check; drop the unique index.<br>**G3.1** Message limits (R7, R8): blank text and 2,001 characters get 400, an 8th message gets 409 `limit_reached`, and each stores nothing and calls no model; 2,000 characters is accepted; a body's `role` is ignored; the screen will not send over 2,000 characters, and after 7 exchanges shows complete and no composer. Mutants: remove each check; read the role from the body.<br>**G3.4** One reply at a time (R8, R9): while a reply is pending a new message gets 409 `reply_pending`, from any session, and the screen shows a waiting indicator and no composer; two overlapping reply attempts save one coach message with one model call. Mutants: remove the pending check; remove the claim condition.<br>**G4.1** Threshold (R12): with 2 unanalyzed drops a request gets 409 `not_enough_drops`, and Insights shows 2 of 3 and no request control, with the empty-state message when there are no analyses; with 3 the control shows and a request gets 202. Mutant: remove the threshold check.<br>**G4.2** One at a time (R13): two simultaneous requests yield one analysis and one 409; while generating, Insights shows the indicator and a disabled control, refetches every 2 seconds and opens the saved analysis unprompted. Mutant: drop the one-generating index. | mutation: the mutants named in each line |
| C-5 | English only | 6 | **G6.4** A config test finds no `locales` in the Expo config, and the G6.3 screenshots show English text and no language setting. Mutant: add a locale. | mutation: add a locale |
| C-6 | Flows completable by a client other than the iPhone app | 5 | **G5.10** Any client: the integration suite is a Node client that drives the API through `hc<AppType>` with an agreed account's bearer token and no app code; it has completed drop, conversation, feed, analysis, the `GET /me` email, sign-out and account deletion. | plain assertion |
| C-7 | Load failure shows error with retry | 1 | **G1.9** Load failure, all data screens: a failed load shows an error with a retry, never the empty, done or not-found state. Mutant: render the empty state on error. | mutation: render the empty state on error |
| C-8 | Every flow on the two newest major iOS versions | 6 | **G6.2** The e2e flow passes on the iOS 27 and iOS 26 simulators, and Luke completes the real Apple and Google sign-ins on the major his iPhone does not run (a simulator is acceptable); both repeat on the two newest majors if a new one ships before release. | plain assertion; manual check |
| C-9 | Accepted by App Review; listing privacy matches the page | 6 | **G6.10** App Store Connect shows the build approved by App Review, with the date on the PR.<br>**G6.8** Before submission: a table on the PR pairs each App Privacy answer with the privacy page sentence that states it, with none unpaired either way; the listing's privacy policy URL is the production `/privacy`. | external result (App Review) and side-by-side check |
| Metric | 7-day return, and return after a first analysis, excluding deleted accounts | 6 | **G6.5** The two metric queries return the hand-computed 7-day return and return-after-first-analysis for a seeded cohort with these boundary people: no message in the first conversation (excluded); a second drop on date 7 (counted) and on date 8 (not); a drop 7 dates after the analysis was saved (counted); a first drop before the release date (excluded); an erased person (absent). `pnpm metric` prints a value for each on the database the e2e flow wrote to. | plain assertion |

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
- **2026-12-14** (Claude, same session): simplified for 1 to 2 users at Luke's direction (Q35, Q37, Q38; Q36 opened) and recorded the seams for later sharing (Q39). Rules went from 35 to 20 and were renumbered, gates from 133 to 77 with new ids, phases from 13 to 8 as vertical slices each validated by Luke. Cut: app-level AI budgets, the Preview environment, the job ledger and lease, claim tokens, idempotency keys, the separate client package, hand-written migrations, and the hardening and audit gates (Notes). Recorded the approved Clearing prototype and the design system candidate.
- **2026-12-14** (Claude, same session): recorded Luke's decision on Q36 (FR-5.h by a manual TestFlight check) and folded the simplicity review. Main changes: phases strictly 1 to 6; the route table states each route's middleware and zone use; access split into an owner filter and a visibility filter; the database layer closed by lint; every write through the transaction helper; one `apple_tokens` table, so the erase is the `auth.users` delete alone; `questions.is_active` and Feed paging cut; one local API entry; pre-release accounts erased before the question export loads; the suite line stated once and the any-client gate cut, taking gates from 77 to 71, renumbered.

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

- Row Level Security with no policies, the Data API off, environment validation, `GET /health` and the CI workflow.
- Apple token storage and the daily cron (R16, R20): what FR-6.j and FR-5.j need.
- The model change to `claude-sonnet-5-5` (Q3) and the private database archive (Q6).
- App Store listing items the PRD does not name: Support URL (Q26), app icon, screenshots, age rating, export compliance.

**Cut on 2026-12-14 (Q35): what to add back if Drop grows**

- AI budgets (per-person attempt limits, a daily model budget, per-person and new-account caps): when sign-up opens to strangers.
- A Preview environment (second Supabase project, Vercel Preview deployments, hosted smoke scripts): when a bad deploy would hurt real users.
- A job ledger and lease (recorded runs, backlog ages, a trigger on app traffic): when a missed cron run must be detected.
- A WAF rate-limit rule and usage estimates: with public traffic.
- Idempotency keys on drop and message create: if duplicate messages or lost-response retries appear.
- Index gates (`EXPLAIN` on a large seed) and Feed paging (a cursor on `GET /drops`, which can be added without breaking clients): when tables grow.
- Stub sign-in issuers on a test Auth server: for automated proof of FR-5.h (Q36).
- Smaller cuts: Postgres log-verbosity settings and their test, Auth and Realtime configuration audits, a secret-source checker, bundle scans, a layout frame checker, single-flight token refresh, the Apple revoke listener, Apple token key rotation.

**Designed to extend: sharing with circles (Q39)**

- Nothing about sharing is built now, and no gate covers it.
- Today's code must not assume the viewer is the owner anywhere outside the repository's two filters.
- Sharing would add: tables `circles`, `circle_members`, `drop_shares` and `analysis_shares`, each cascading from `auth.users`; the visibility filter widened to "owner, or shared with a circle the viewer is in"; `SharedDrop` and `SharedAnalysis` schemas, which are new schemas and never filtered reuses of `OwnDrop`; a circle feed route beside `GET /drops`, which stays "my drops"; profile columns on `accounts` (display name, avatar, handle).
- Already in place: the drop's text, its conversation and an analysis are separate rows, so a shared view can return a drop without its conversation or reply state; everyone on a date sees the same question (FR-1.b, FR-1.c), which a circle feed relies on.
- It needs a PRD amendment first, covering consent and privacy-policy wording for shared content.

**Recorded ids**

- `dropapp` (2026-12-13): `lukelin10/dropapp`, private (Luke's choice), default branch `main`, squash merges only, branches deleted on merge. A ruleset protecting `main` was refused (GitHub 403: "Upgrade to GitHub Pro or make this repository public"), so `main` is unprotected until Luke decides (Phase 0a).
- Design (2026-12-14): Luke approved the Clearing prototype. The design system candidate is on `dropapp` branch `design/system` (PR #2); the commit that sets `DESIGN.md` to `Status: Approved` is recorded here before Phase 1's app work.
- The bundle id, EAS project id and App Store Connect Apple ID are recorded here as Phases 0a and 0b produce them.

**Accepted risk**

- A person who changes the reported time zone can create up to three consecutively dated drops within minutes and so unlock an analysis early. R6 still prevents two drops on one date and any backfill.
- Supabase skips the nonce check for Google (R17, Q20), so a fresh Google ID token for Drop's client taken from a device could be replayed to sign in until it expires.
- No app-level spend guard (Q35, Luke): a runaway client can spend up to the $25 monthly Anthropic limit, after which every reply and analysis fails until Luke raises it or the month ends.
- Hobby scheduling (Q22, Q23): cron delivery is best effort and lands anywhere in its hour. A sign-in that never agrees and never returns lives until the next run, about 13 hours at worst, or a day if a run is missed; before Phase 5 nothing sweeps it. Apple removal misses 24 hours only if the 3 attempts after deletion and both of that day's runs fail, and nothing records that it happened.
- Hobby at release (Q22, Q34, Luke): Vercel can pause a Hobby team that exceeds its included usage, and its terms limit Hobby to "personal or non-commercial use" while the App Store seller is an organization. Either stops the API, the privacy page and the cron; the remedy is moving to Pro.
- Supabase Free until launch (Q32, Luke): the project can pause after a week of low activity and has no automated backups; G6.7 moves it to Pro before submission.
- One hosted environment (Q37): a bad migration or deploy hits it directly; nothing real is lost before release.
- The runtime connects as `postgres`, which can do more than the API needs; a narrower role would also need `delete` on `auth.users`.
- No retry key on creates (Q35): if a message and its reply are saved but the response is lost, and a client sends the same text again, it is saved as a new message. The app refetches after a failed send instead (R8).
- Postgres's own server logs are not hardened or tested (Q35); G2.8 covers the API's logs. The API validates before writing, so a constraint violation that would print a row is not expected.

**For the Android follow-on**

- Android reuses `apps/mobile` and `packages/shared`; Sign in with Apple is not native on Android and needs Supabase's browser OAuth flow there.

**Constraints**

- drop-v2 is public and `dropapp` is private; neither holds secrets, emails or journal content in commits, fixtures or PR evidence.
- Not verified while writing: whether GitHub-hosted macOS runners can run Docker (Q16); whether SQL deletion of `auth.users` behaves like the admin API on the hosted project (Q21, G1.12); whether the Supabase session fits one Keychain value (if not, the session module splits it per Supabase's React Native guidance); whether `hc`'s types resolve from `apps/mobile` without TypeScript project references (if not, add them, per Hono's monorepo guidance). No Xcode is installed on the planning machine, so no simulator command here has been run.
- The plan was written without running drop-v2's test suite (dependencies not installed); nothing here depends on its state.
