# Rebuild Drop on Vercel and Supabase with a mobile-ready architecture

> **Status:** Draft
> **Tracking issue:** lukelin10/drop-v2#2 · **Created:** 2026-12-12 · **Last amended:** none (see Amendments)
> **PRD:** [docs/prd/core-product.md](../docs/prd/core-product.md) · version ed29ce0
>
> Markers: `[ ]` idle · `[wip]` in progress · `[x]` done · `[f]` failed/blocked (always with a note)

## Purpose

Drop is a daily journaling app with an AI coach: answer one question a day, talk it through, and get an analysis of patterns after a few entries.
People who want to reflect regularly but face a blank page get one question, a coach that answers back, and a record they can reread.
Drop runs only on Replit and only in a browser, with its limits enforced only on screen.
This plan rebuilds it as one Next.js app on Vercel with Supabase for the database and sign-in, following the approved PRD, and shaped so a native Expo app can later use the same API and rules.

**Implications:** Replit sign-in is replaced by Google sign-in, and the app gets a new visual design.
Existing accounts and journal entries are not carried over; the question list is.
The display name and analysis favorites are removed.
The Replit deployment is shut down after cutover.
The native app is a follow-on plan.

## Problem

The product contract is the PRD.
The app as built cannot meet it: it only runs on Replit, its AI replies depend on a long-lived server, and its rules live in the browser, so neither Vercel hosting nor a second client works without a rebuild.

Verified against the tree on 2026-12-12:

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
- Auth is cookie-only (`credentials: "include"` in `client/src/lib/queryClient.ts`); navigation uses `window.location.href` (`BottomNavigation.tsx`, `Header.tsx`, `Login.tsx`).

**Correctness and safety**

- Only the opening coach call receives the question and drop; later calls send saved messages only (`generateResponse`, `createDrop`).
- A failed coach call saves a stand-in message as the coach (`routes.ts`, `DatabaseStorage.createDrop`).
- Analysis eligibility is "drops created after `lastAnalysisDate`", so a drop written while an analysis is generating is never analyzed (`getUnanalyzedDrops`, `createAnalysis`); there is no cap on drops per analysis.
- `createAnalysis` and `createMessage` do multi-statement writes without a transaction.
- Most storage reads catch errors and return `[]` or `undefined`.
- `SESSION_SECRET` falls back to a hardcoded string; the request logger prints response bodies (journal text) to logs (`server/index.ts`).
- Both LLM calls pin `claude-3-7-sonnet-20250219`.

**Structure, data and tests**

- The server imports from the client (`getRandomInt` in `DatabaseStorage.ts`, unused); the client imports from root `lib/` and `types/` (`Settings.tsx`).
- `migrations/0000_initial.sql` does not match `shared/schema.ts`; the real schema is applied by `drizzle-kit push`.
- `scripts/reset-questions-simple.js` refers to question ids of 398 and above; the repo holds only lists of 20 (`questionsList`) and 74 (`attached_assets/`), so the live list exists only in the Replit database.
- API tests replace storage, auth and both LLM services with mocks (`tests/setup-server.ts`, `tests/api/*.test.ts`).
- `README.md` holds only a title; `node_modules` is absent, so the existing suite was not run for this plan and its pass state is unknown.

## Solution

**The flows, in plain terms**

1. Sign in: a person taps Continue with Google and lands on Today. The first sign-in creates their account.
2. Daily drop: the person sees today's question for their local date and writes an answer. One drop per date; a missed day stays missed.
3. Conversation: the coach's opening reply appears as it is written. The person gets 7 messages, each with a reply; the coach warns on the 6th and summarizes on the 7th, then the conversation is closed.
4. A failed reply shows an error and a retry. Nothing fake is saved, and the person cannot send something new until the reply arrives.
5. Feed: the person rereads past drops and can continue any conversation that has exchanges left.
6. Analysis: with 3 unanalyzed drops the person asks for an analysis of up to the 10 most recent. It finishes even if they leave, and asking twice gives one.
7. Profile: the person sees their email and signs out.
8. A future native app performs flows 2 to 7 through the same API with a sign-in token.

**Shape**

- One repo, pnpm workspaces. One deployable (`apps/web`, Next.js App Router on Vercel) serving the web UI and a versioned JSON API under `/api/v1`.
- The API is the only path to data for every client. It authenticates a Supabase session from either the web cookie or an `Authorization: Bearer` token through one `requireUser` function.
- Business rules live in `packages/core` (pure TypeScript, no DOM, no Node APIs): schemas, exchange counting, date and question-of-the-day functions, analysis selection. Web, API and the future Expo app import it.
- `packages/api-client` is a typed fetch client over those schemas that takes a token provider. The web UI uses it; Expo will too.
- Data access is Drizzle against Supabase Postgres, server-only, with every multi-statement write in a transaction. Row Level Security is enabled on all tables with no policies for the public roles.
- Supabase Auth owns identity with Google as the only provider. There is no profiles table; rows reference the auth user id, and the email comes from the session.
- The screens are built new from a design system designed from the PRD (Q7); no old screen code is carried over.
- Old code is deleted at the end, not kept alongside.

**Alternatives that lost**

- Lift the Express app onto Vercel first, refactor second: with a fresh start and a Next.js rewrite chosen, the lift would be built and thrown away.
- Clients talk to Supabase directly with RLS policies: rules would move into SQL and each client.
- Server Actions as the web data path: the native app cannot call them, giving two code paths for one operation.
- Email-code sign-in: Supabase's built-in email delivers only to project members, and Resend needs a verified domain Drop does not have.
- WorkOS hosted sign-in: works without a domain, but adds a vendor and still needs a Google client for Google sign-in.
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
  Web["Web UI (Next.js, apps/web)"] -->|api-client, cookie session| API["/api/v1 route handlers (Vercel)"]
  Native["Expo app (follow-on plan)"] -.->|api-client, bearer token| API
  Web --> SupaAuth["Supabase Auth"]
  SupaAuth --> Google["Google sign-in"]
  API -->|requireUser verifies session| SupaAuth
  API -->|Drizzle, transactions| PG["Supabase Postgres (RLS on, no public policies)"]
  API -->|streamed reply| Claude["Anthropic API"]
  Core["packages/core (schemas + rules)"] --- Web
  Core --- API
  Core -.- Native
```

**Schema after**

```mermaid
erDiagram
  AUTH_USERS ||--o{ DROPS : "user_id"
  QUESTIONS ||--o{ DROPS : "question_id"
  DROPS ||--o{ MESSAGES : "drop_id"
  AUTH_USERS ||--o{ ANALYSES : "user_id"
  ANALYSES ||--o{ ANALYSIS_DROPS : "analysis_id"
  DROPS ||--o| ANALYSIS_DROPS : "drop_id"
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

**Rules (each stated once; phases point here)**

| # | Rule | PRD |
|---|---|---|
| R1 | Every `/api/v1` route except `GET /health` requires a valid Supabase session by cookie or bearer token, verified with the Supabase Auth server on every request, never by decoding the token locally; otherwise 401. Sign-out revokes the session server-side. | FR-5.a, FR-6.b, C-6 |
| R2 | A person reads and writes only their own rows; another person's id returns the same 404 as a nonexistent one, before any other check. | C-1 |
| R3 | The routes that derive a date (today, drop create, message create, reply, analysis request) read the device's IANA time zone from an `X-Time-Zone` header and compute the date from the server clock in that zone; a missing or invalid zone is 400. No client-supplied date is read. | FR-1.b |
| R4 | A drop, a message and an analysis each store the date derived for the request that created them (`local_date`); that stored date is what is shown and measured. | FR-1.b |
| R5 | Question for a date = active questions ordered by `position`, index `(days since RELEASE_DATE) mod n`, counting backwards for earlier dates. Pure function; reading it writes nothing. | FR-1.c |
| R6 | Drop create runs in one transaction holding a per-person advisory transaction lock. It first looks up the required `Idempotency-Key` header value (400 when absent), unique on `(user_id, idempotency_key)`, and returns the existing drop on a hit. It accepts only when the derived date is after the person's latest drop date. Unique index on `(user_id, local_date)`. | FR-1.h, FR-1.i, FR-1.j |
| R7 | Drop create carries the `question_id` the person was shown; if it is not the derived date's question the response is 409 `day_changed` and nothing is saved. | FR-1.k |
| R8 | Message role is set by the server. A coach message stores `reply_to` (the person message it answers; null for the opening reply). Two partial unique indexes: `(reply_to) where reply_to is not null`, and `(drop_id) where role = 'coach' and reply_to is null`. | FR-2.k, FR-2.o |
| R9 | Exchanges used = person messages that have a saved reply. Limit 7; the constant lives in `packages/core`. Message create locks the drop row (`for update`) while it checks the limit and the pending state. | FR-2.e, FR-2.g |
| R10 | A reply attempt claims its target (the person message, or the drop for the opening reply) in one `update ... returning` that sets a fresh `reply_claim_token` and `reply_claimed_at`, only when the target has no saved reply and the claim is empty or older than 2 minutes; otherwise 409 with no model call. The reply is saved only while the token is still the attempt's own and under 2 minutes old. A failed or aborted attempt clears its token and sets `reply_failed`. The pending state a client reads is `none` (reply saved), `not_started`, `in_progress` (live claim) or `failed` (`reply_failed`, or a claim older than 2 minutes). While a target has no saved reply, new messages are refused. | FR-2.k, FR-2.l, FR-2.m |
| R11 | The server streams the reply and keeps reading the model stream to completion if the client disconnects, then saves the whole reply. A failed or aborted attempt saves nothing. No database transaction is held across a model call. | FR-2.c, FR-2.l |
| R12 | Every coach request contains the question, the drop and all earlier saved messages. The request for exchange 6 adds the one-message-left instruction; for exchange 7 the close-and-summarize instruction. The old self-tally sentence is removed from the prompt. | FR-2.d, FR-2.h |
| R13 | A drop is unanalyzed when it has no `analysis_drops` row; `drop_id` is that table's primary key, so a drop joins at most one analysis. A request needs 3; it selects the 10 most recent and snapshots their conversations at request start. | FR-4.a to FR-4.c |
| R14 | `analyses.status` is `generating`, `saved` or `failed`. A request, in one transaction, marks the person's generating rows older than 5 minutes as failed, then inserts a generating row; `unique (user_id) where status = 'generating'` refuses a second. Save is one transaction: `update ... where id = ? and status = 'generating'` within 5 minutes, plus the `analysis_drops` rows; zero rows updated means discard. A failure marks the row failed. Only saved rows are listed. `POST /analyses` returns 202 with the generating row at once and generation runs in the background; the status endpoint reports generating, or failed when the latest row is failed or has been generating over 5 minutes. | FR-4.d to FR-4.i |
| R15 | Replies and analyses finish after the client disconnects, using the platform's background-completion call and an explicit maximum duration on both routes (names and limits checked against current Vercel and Next.js documentation in Phase 1). All background work goes through one `runInBackground` module that wraps the platform call and gives tests a hook to await pending work. Clients poll while waiting: the conversation every 2 seconds while `in_progress`, the analysis status every 3 seconds while generating. A conversation screen that finds `not_started` requests the reply itself. | FR-2.b, FR-2.l, FR-4.i |
| R16 | Every time comparison in R3, R10, R14 and R18 uses the application clock, passed into SQL as a bind parameter, never the database's `now()`. | |
| R17 | Caps: drop 5,000 characters, message 2,000; over-cap is 400. | FR-1.e, FR-2.i |
| R18 | Cost limits: per person, 30 coach or analysis attempts per hour, counted in `rate_limits` (key = the person's id) by one upsert before the model call, failed and retried attempts included; beyond is 429. A global daily cap, counted the same way under the key `global` and set by `GLOBAL_DAILY_MODEL_REQUESTS` (default 2,000), returns 503. Each model call sets an output-token limit. A transient model error is retried up to twice, only before any text has been streamed and inside the attempt's time limit. | |
| R19 | Storage errors propagate as 5xx; no read returns an empty result on failure. Logs and error bodies never contain journal, message or analysis text, on success or failure paths. No analytics client is added. | C-2, C-7 |
| R20 | Cookie-authenticated non-GET requests need an `Origin` equal to the app origin, else 403. Bearer requests are exempt. | |
| R21 | Errors are JSON with a `code` from one enum in `packages/core` (`day_changed`, `already_dropped`, `limit_reached`, `reply_pending`, `not_enough_drops`, `analysis_in_progress`, `rate_limited`, and so on); clients branch on the code, not the status. A stream sends `delta` events, then one `saved` or `error` event. | |
| R22 | Test seams exist only outside production: a model base-URL override pointing at a local stub server, and an `X-Test-Now` header that sets the application clock. Both are honored only when `NODE_ENV` is not `production` and `VERCEL` is unset, so no deployment can enable them; the e2e suite therefore runs against the dev server. Sessions for tests come from the local Supabase admin API through a helper that lives only under test directories. | |
| R23 | Required environment variables are validated at boot by one schema; a missing one fails loudly. No fallback secrets. The runtime uses the pooled database URL and migrations the direct one. The service-role key is never in `.env.example` or Vercel. | |
| R24 | Google is the only sign-in: the hosted Auth project has email, phone and anonymous sign-in disabled. | FR-5.b |
| R25 | Coach and analysis use `claude-sonnet-5-5`, set in one config value. | |
| R26 | Lists are bounded: the feed pages by `local_date` (30 per page, the UI loads further pages on scroll) with question text joined in the same query; the analysis list selects date and summary only; the 10 conversations for an analysis load in one query. | FR-3.a, FR-4.j |
| R27 | Schema constraints: `not null` throughout except the columns the rules leave empty; `check` on `role` and `status` values; a person message has no `reply_to`; `unique (position)` on questions; deleting an auth user cascades to their drops and analyses, and from those to messages and `analysis_drops`. | |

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

The two metric queries are whole-table reports run by hand and are not index-gated.

**API surface (`/api/v1`)**

| Method and path | Purpose |
|---|---|
| `GET /health` | Liveness, no auth, no data, no time zone |
| `GET /me` | Signed-in email |
| `POST /session/sign-out` | Revoke the session |
| `GET /today` | Today's date, question, and whether the person can write or is done (with the latest drop id) |
| `GET /drops`, `POST /drops`, `GET /drops/:id` | Feed page; create (body: text, question id; header: `Idempotency-Key`); read with messages, exchanges used and pending state |
| `POST /drops/:id/reply` | Stream the opening reply, or retry the pending reply |
| `POST /drops/:id/messages` | Save a message and stream its reply |
| `GET /analyses`, `POST /analyses`, `GET /analyses/:id` | List saved, request, read |
| `GET /analyses/status` | Unanalyzed count, threshold, any generating request, and whether the latest request failed |

## Relevant files

### Existing (verified 2026-12-12)

- `docs/prd/core-product.md` - the product contract; every FR and C id is covered below.
- `shared/schema.ts` - current Drizzle schema; source for the new schema.
- `server/routes.ts` - current endpoints and ownership checks.
- `server/DatabaseStorage.ts` - current queries, daily-question and eligibility logic replaced by R5, R6, R13.
- `server/services/anthropic.ts` - coach system prompt to port per R12.
- `server/services/analysisLLM.ts`, `server/services/analysisService.ts` - analysis prompt and parsing to port; guards and retries replaced by R14, R18.
- `server/replitAuth.ts`, `server/db.ts`, `server/index.ts`, `server/vite.ts` - deleted, replaced by Supabase Auth and Next.js.
- `client/src/pages/*.tsx`, `client/src/components/*.tsx` - today's screens; reference for behavior only, not ported (Q7).
- `client/src/hooks/*.ts`, `client/src/lib/queryClient.ts` - replaced by `packages/api-client` hooks; rules move to `packages/core`.
- `docs/design/` - the design system and approved prototype Phase 5 builds from (Q7); `docs/design/prototypes/core-product.html` is today's design, kept as reference.
- `tests/`, `jest.config*.ts`, `tsconfig.test.json`, `lib/`, `types/`, `migrations/`, `scripts/`, `.replit`, `replit.md`, `.cursor/`, `attached_assets/`, `generated-icon.png`, `vite.config.ts`, `drizzle.config.ts` - deleted in Phase 7.
- `.github/workflows/integration-tests.yml` - replaced by the new CI workflow.
- `tasks/*.md` - historical; keep `prd-eval-system.md`, delete the rest once the PRD supersedes them.

### New

- `apps/web/` - the Next.js app: UI routes, `/api/v1` handlers, server-only data layer and model services.
- `packages/core/` - shared schemas and rules; must exist so the native app does not copy them.
- `packages/api-client/` - typed client and TanStack Query hooks; the one way any UI calls the API.
- `supabase/` - `config.toml`, SQL migrations (schema, RLS), the exported question seed, and `queries/` holding the two metric queries.
- `e2e/` - Playwright specs against the running app and local Supabase.
- `README.md`, `AGENTS.md` - setup, commands, environment variables, deploy notes.
- `.env.example` - every variable R23 validates, including `RELEASE_DATE`.
- `e2e/stub-model/` - the local stub model server the e2e suite scripts (R22).

## Questionables

- **Q0:** Existing data, sign-in, mobile route, backend shape?
  **Decision (2026-12-12, Luke):** fresh start with no data migration; Expo / React Native later; rewrite as Next.js; sign-in is Google only on Supabase Auth (PRD Q7), replacing the first choice of email code plus Apple plus Google.
- **Q1:** How does the coach's reply reach the client?
  **Decision (2026-12-12, Luke):** streamed in the response to the request (PRD Q9).
- **Q2:** What is "today's question"?
  **Decision (2026-12-12, Luke):** deterministic per local date from the active list, same for everyone on that date (PRD Q8, FR-1.c).
- **Q3:** Which Claude model?
  **Decision (2026-12-12, Luke):** `claude-sonnet-5-5` for chat and analysis.
- **Q4:** What happens to the Jest tests?
  **Decision (2026-12-12, Luke):** deleted; replaced by Vitest integration tests against local Supabase and Playwright e2e.
- **Q5:** Custom domain and email sender?
  **Decision (2026-12-12, Luke):** no custom domain; the app runs on the Vercel default URL. No email is sent at launch, so Resend is not used.
- **Q6:** Archive the Replit database before shutdown?
  **Decision (2026-12-12, Luke):** yes, one private `pg_dump`; the same access produces the question export (PRD Q5).
- **Q7:** Port today's screens, or design new ones?
  **Decision (2026-12-12, Luke):** design new ones from the PRD: a visual direction, a prototype of the PRD's flows iterated with Luke, then a design system in `docs/design/`. Phase 5 builds from that. The design work runs alongside Phases 0 to 4.

## Phases

Phases 1 to 5 build beside the old code and need only local Supabase; Phase 7 removes the old code.
Phase 5 screens are independent of each other and could run in parallel once Phase 4's API exists.

### Phase 0 - Accounts, credentials and export (human)

- [ ] Create two Supabase projects (production and preview, so Preview deployments never touch real journals) and the Vercel project; link the repo.
- [ ] Create the Google OAuth client with the Supabase callback URL; enable Google in both Auth projects. The production project allows only the production URL as a redirect; the preview project allows the team-scoped Preview URL pattern and `http://localhost:3000`.
- [ ] In both Auth projects, disable email, phone and anonymous sign-in (R24).
- [ ] Confirm the Vercel plan allows a function to run 5 minutes; if it does not, say so before Phase 4 so the plan is amended.
- [ ] Provide an Anthropic API key for Preview and Production.
- [ ] From Replit: take one private `pg_dump`, and export the active questions in id order to `supabase/seed/questions.sql`.
- [ ] Put all values in Vercel environment variables and a local `.env.local`; never in the repo.

**Validation gate**

- [ ] Every variable in `.env.example` has a value in Vercel Preview and Production (`vercel env ls`).
- [ ] `supabase/seed/questions.sql` exists and its row count matches the count of active questions reported by the export.

Phase 6 cannot start before this gate passes. Until the export lands, tests use a fixture list.

### Phase 1 - Workspace and skeleton

- [ ] Create the pnpm workspace with `apps/web`, `packages/core`, `packages/api-client`, strict TypeScript, ESLint, Vitest, Playwright.
- [ ] Add `supabase/` with local config; `pnpm db:start` runs local Supabase.
- [ ] Add env validation (R23) and `GET /api/v1/health`.
- [ ] Check the current Vercel and Next.js documentation for the background-completion call and maximum-duration setting R15 needs, and the Supabase documentation for pooled connections with Drizzle; record the exact names in `AGENTS.md`.
- [ ] Add the CI workflow: install, typecheck, lint, unit, integration against local Supabase, e2e, build.
- [ ] Lint rule: `packages/core` and `packages/api-client` may not import `react-dom`, `next`, `node:*` or `apps/*`.

**Validation gate**

- [ ] `pnpm typecheck && pnpm lint && pnpm build` pass.
- [ ] `pnpm test:integration` shows `GET /api/v1/health` returns 200.
- [ ] Boot with a required variable unset fails with a message naming it. Mutant: make the variable optional in the schema; the test must fail.
- [ ] Mutant for the lint rule: add `import "next/server"` to `packages/core`; `pnpm lint` must fail.

### Phase 2 - Schema and data layer

- [ ] Write SQL migrations for the "Schema after" diagram with every index in the read-path table and every constraint in R27.
- [ ] Enable RLS on every table with no policies for `anon` or `authenticated`.
- [ ] Seed `questions` with `position` from the export (fixture list until it lands).
- [ ] Define the Drizzle schema to match and the server-only repository functions, each scoped by user id.

**Validation gate**

- [ ] `pnpm db:reset` applies all migrations and seed from empty with no error.
- [ ] With a row seeded in every table, a Supabase client using the anon key, and one using a signed-in person's key, read zero rows and fail to insert, update and delete in each; a catalog query shows row security enabled on every public table. Mutant: disable RLS on `drops`; the test must fail.
- [ ] Generating migrations from the Drizzle schema against the migrated database emits nothing.

### Phase 3 - Sign-in and session

- [ ] Unstyled sign-in screen (styled in Phase 5) with Continue with Google through Supabase Auth, cookie sessions, callback route, landing on Today.
- [ ] `requireUser` (R1); session refresh in middleware; the origin check (R20); `GET /me`; `POST /session/sign-out`.
- [ ] Route protection in one layout, with placeholder pages for Today and Profile.
- [ ] Unstyled Profile screen: email and sign out only.
- [ ] Test session helper and test seams (R22).

**Validation gate**

- [ ] **A2** e2e: a browser holding a helper-created session that opens sign-in lands on Today.
- [ ] **A4** e2e: the sign-in callback given a cancelled or failed Google response lands on sign-in with the did-not-complete message and no session.
- [ ] **A5** e2e: a signed-in browser context reloaded from saved storage state is still signed in, and a context built with an expired access token and a valid refresh token is refreshed and stays signed in.
- [ ] **A6** One table-driven test: every `/api/v1` route in the route table except health returns 401 with no credentials, an expired token and a malformed token; re-run at the end of Phase 4 over the full table. Mutant: remove `requireUser` from one handler; the test must fail.
- [ ] **A7** e2e: Profile shows the signed-in account's email and contains no input, select or textarea.
- [ ] **A8** After sign-out the old cookie and the old bearer token both get 401. Mutants: skip session revocation; verify the token locally instead of with the Auth server; the test must fail under each.
- [ ] **A9** A production build contains no test sign-in path: the test-session helper is absent from the build output. Mutant: import the helper from app code; the check must fail.
- [ ] **A10** A cookie-authenticated non-GET request with a missing or foreign `Origin` returns 403 and changes nothing; the same request with a bearer token and no cookie succeeds. Mutant: remove the origin check; the test must fail.

### Phase 4 - API and rules

- [ ] `packages/core`: zod schemas for every request and response, R3 to R5 date and question functions, R9 exchange counting, R13 selection, the R21 error codes and stream events.
- [ ] Implement the API surface table over the Phase 2 repositories, with the application clock injected everywhere (R16).
- [ ] Coach service: port the system prompt per R12, claim and save per R10, stream and finish per R11 and R15.
- [ ] Analysis service: port the prompt and parsing; implement R13 to R15.
- [ ] Caps, cost limits, error handling and logging (R17 to R19).
- [ ] `packages/api-client`: typed functions and Query hooks for every endpoint, including streamed sends; it attaches the time zone header.
- [ ] The `runInBackground` module (R15).
- [ ] Model client behind one module: integration tests inject a scripted stream in-process; e2e points it at the stub server (R22).
- [ ] Check in the two metric queries and the `pnpm metric:return` script.

**Validation gate** (integration tests run handlers against local Supabase with a scripted model stream)

- [ ] **A3** A brand-new identity's first signed-in request succeeds with an empty feed and no extra step or screen.
- [ ] **B0** Every Phase 4 integration test authenticates with a bearer token and sends no cookie, and together they complete drop, conversation, feed, analysis and sign-out.
- [ ] **B1** A person with no drops, and a person whose latest drop date is before the current date, each get today's question, today's date and can-write true; a person whose current date is the same as, or before, their latest drop's date gets the done state with that drop's id.
- [ ] **B2** With the clock fixed, `Pacific/Auckland` and `America/Los_Angeles` each resolve to their own calendar date; two people on the same date get the same question; a drop, a message and an analysis each keep the date of the request that created them when later read from another zone.
- [ ] **B3** With release date R and a list of n questions: R shows question 1, R+1 question 2, R+n question 1, R-1 question n; none of these reads changes any row.
- [ ] **B4** Drop text: empty and whitespace-only return 400 and store nothing; 5,001 characters returns 400 naming the limit; 5,000 is accepted. Mutant for each: remove the check; its case must fail.
- [ ] **B5** A second drop for the same date returns 409, two simultaneous creates yield one drop, and a duplicate row inserted directly, bypassing the API, is refused by the database. Mutant: drop the unique index; the direct-insert case must fail.
- [ ] **B6** A date supplied in the request body is ignored; a create whose zone-derived date is the same as, or earlier than, the latest drop's date returns 409; two simultaneous creates from different zones yield one drop. Mutants: remove the latest-date comparison; remove the per-person lock; the matching case must fail.
- [ ] **B6b** A create carrying the question shown before midnight, sent after the derived date has moved on, returns 409 `day_changed` and stores nothing. Mutant: remove the question precondition; the test must fail.
- [ ] **B6c** A create repeated with the same `Idempotency-Key` returns the same drop and leaves one row, including when the first response was never delivered; person B sending person A's key gets their own result, never A's drop.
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
- [ ] **B23** Captured logs for a full drop, conversation and analysis flow and for a forced database failure and a forced model error, contain none of the seeded drop, message or analysis strings, as do the 5xx bodies; the build bundles no analytics client. Mutants: log one response body; log a caught error object; the test must fail under each.
- [ ] **B24** Gates B4, B5, B6, B6b, B8, B10, B14, B16, B18 and B21 call the API directly with no UI in the loop.
- [ ] **B25** Request 31 to a coach or analysis endpoint within an hour by one person returns 429, counting failed and retried attempts; a request past the global daily cap returns 503; each model call carries the configured output-token limit. Mutants: remove the limiter; keep the counter in module memory with modules reset between requests; the test must fail under each.
- [ ] **B26** With 50 people, 5,000 drops, 40,000 messages, 500 analyses and their `analysis_drops` seeded and `ANALYZE` run, `EXPLAIN (FORMAT JSON)` for each query in the read-path table names its index and shows no sequential scan on drops, messages or analyses. Mutant, per query: drop its index; the check must fail.
- [ ] **B27** A fixed seeded cohort gives the hand-computed 7-day return and return-after-first-analysis values exactly, grouped by week, including these boundary people: no message; first message on date 8; second drop on date 7 and on date 8; a drop on the analysis date and on date 8 after it.
- [ ] **B28** With `NODE_ENV=production`, and separately with `VERCEL` set, the model base-URL override and the `X-Test-Now` header are ignored. Mutants: honor each in production; the test must fail under each.
- [ ] **B29** Today, drop create, message create, reply and analysis request each return 400 and store nothing when `X-Time-Zone` is missing or not a valid zone; drop create returns 400 without an `Idempotency-Key`.
- [ ] **B30** Gate A6 passes again over the complete route table.

### Phase 5 - Web UI

Starts only when Luke has approved the prototype and the design system in `docs/design/` (Q7).

- [ ] Build the design tokens, components, layout and navigation from `docs/design/`, using router links.
- [ ] Build the screens from the approved prototype on `packages/api-client` hooks: sign-in, Today with done state, conversation, Feed, Insights list and detail, Profile, not-found.
- [ ] Loading, empty, error and not-found states for every screen (C-7).
- [ ] The stub model server and the e2e helpers that script it and set the test clock.

**Validation gate**

- [ ] **A1** e2e: a signed-out browser opening Today, Feed, Insights, Profile, a conversation URL and an analysis URL lands on sign-in each time and the page contains no seeded journal text. Mutant: remove route protection from one screen; the test must fail.
- [ ] **U1** e2e, fresh person and a returning person whose latest drop is on an earlier date: Today shows the question, the date and a place to write; submitting lands in the conversation with the question and drop above the messages; the opening reply appears with no input from the person, part of it is visible before it completes, and the final text equals the saved reply.
- [ ] **U2** e2e: the counter reads n of 7 and rises only when a reply is saved; a conversation seeded at 7 shows the complete state and no place to write.
- [ ] **U3** e2e: a person with a drop for the current date, and one whose zone puts them on a date before their latest drop, each see the done message, a link that opens their latest drop's conversation, a link to the Feed, and no place to write.
- [ ] **U4** e2e: with the create request forced to fail, the text stays on screen and retrying creates exactly one drop; the same holds when the server saved the drop but the response was dropped.
- [ ] **U5** e2e: with the clock moved past midnight while writing, submitting saves nothing, the text stays, the day-changed message shows and the new date's question is displayed.
- [ ] **U5b** e2e: submitting an empty drop keeps the question and the writing area on screen; a drop over 5,000 characters shows a message stating the limit.
- [ ] **U6** e2e: a failed opening reply and a failed later reply each show an error and a retry control, and retry succeeds; reopening a conversation whose reply is in progress shows a waiting indicator and no place to write, then the reply when it lands; a drop whose opening reply never started gets it on opening the conversation.
- [ ] **U7** e2e: a conversation offers a way to Today and to the Feed, and the bottom navigation is visible.
- [ ] **U8** e2e: the Feed lists the person's drops newest first, each with date, question and text; with 31 drops seeded, scrolling reaches all 31.
- [ ] **U9** e2e: opening a drop from the Feed shows its conversation with the seeded messages in the order they were sent, and one with exchanges left accepts a message.
- [ ] **U10** e2e: a person with no drops sees the Feed's empty-state message and a link to Today.
- [ ] **U11** e2e: a nonexistent conversation URL and another person's conversation URL show not-found with a link to the Feed; the same for an analysis URL with a link to the analysis list.
- [ ] **U12** e2e: requesting an analysis shows a generating indicator and a disabled request control until it is saved, then the full analysis is displayed with no further action; a forced failure shows an error and a retry; a second browser context shows it generating; returning after a timed-out request shows the request control.
- [ ] **U13** e2e: Insights lists analyses newest first, each with its saved date and summary; one opens in full and offers a way back to the list.
- [ ] **U14** e2e: with no analyses, Insights shows the empty-state message with progress n of 3 and no request control under 3 drops, and the request control at 3.
- [ ] **U15** e2e: with the data request forced to fail, Today, a conversation, the Feed, Insights, an analysis and Profile each show an error with a retry, not an empty, done or not-found state. Mutant: return an empty list on error; the test must fail.
- [ ] **U16** e2e: at 390 px and at 1280 px wide, every screen's document scroll width is no greater than the viewport width.
- [ ] **U17** The document language is `en`, and no screen contains a language control.
- [ ] **U18** e2e: signing out from Profile lands on sign-in, and opening Today, Feed, Insights, Profile, a conversation URL and an analysis URL afterwards each land on sign-in.
- [ ] **M1** `pnpm metric:return` runs both checked-in queries against the database the e2e suite just wrote to and prints a number for each (the exact values are proven by B27).
- [ ] Visual check at 390 px and 1280 px against the approved prototype and `docs/design/`; record the U1 path as a GIF for the PR.

### Phase 6 - Deploy and cut over

- [ ] Apply migrations and the exported question seed to both hosted Supabase projects; set `RELEASE_DATE`.
- [ ] Deploy Preview against the preview Supabase project, then Production.
- [ ] Run the production smoke.
- [ ] Human: confirm the archive exists, then shut down the Replit deployment and delete its secrets.

**Validation gate**

- [ ] **P1** On the production URL, signing in with a real Google account completes and lands on Today (manual).
- [ ] **P1b** On both hosted Auth projects, a sign-up request with the public key by email, phone or anonymously is refused.
- [ ] **P1c** On a Preview deployment, closing the tab mid-reply and mid-analysis still leaves the whole reply and the analysis saved (manual, signed in with Google).
- [ ] **P2** The hosted questions table matches the Replit export row for row, in export order.
- [ ] **P3** On the production URL: create a drop, receive a real streamed coach reply, and with 3 drops create a real analysis.
- [ ] **P4** `GET /api/v1/health` returns 200 on production, and the Vercel logs for the smoke contain no journal text.
- [ ] **P5** `pnpm metric:return` runs against production and prints a number or 'no cohort yet'.
- [ ] **P6** The Replit URL no longer serves the app (human-confirmed).

### Phase 7 - Remove the old app and document

- [ ] Delete everything from the old app: `server/`, `client/`, `shared/`, `lib/`, `types/`, `tests/`, `migrations/`, `scripts/`, `attached_assets/`, `.cursor/`, `.replit`, `replit.md`, `generated-icon.png`, `vite.config.ts`, `drizzle.config.ts`, `jest.config*.ts`, `jest.config.simple.js`, `tsconfig.test.json`, `postcss.config.js`, `components.json`, `tailwind.config.ts`, the root `tsconfig.json`, `package.json` and `package-lock.json` where the workspace replaced them, and the completed files under `tasks/`.
- [ ] Write `README.md` and `AGENTS.md`: setup, commands, env vars, test strategy, deploy, and the `packages/core` import rule.

**Validation gate**

- [ ] `git grep -il replit -- . ':!plans' ':!docs/prd'` returns nothing. Mutant: re-add `.replit`; the check must fail.
- [ ] `pnpm install --frozen-lockfile && pnpm typecheck && pnpm lint && pnpm test && pnpm test:integration && pnpm test:e2e && pnpm build` pass on a clean checkout and in CI.
- [ ] A clean clone following only `README.md` reaches a running local app.

## Proof of work

- **Idioms.** This is a rebuild, so behavior gets plain assertions on observable results. Every negative or security claim carries its named mutant in the gate line, and the test must be watched failing under it. No failing-test-first claims: no bug is fixed against the base branch.
- **Suites that must be green:** `pnpm typecheck`, `pnpm lint`, `pnpm test` (unit, `packages/core`), `pnpm test:integration` (handlers against local Supabase), `pnpm test:e2e` (Playwright), `pnpm build`.
- **Real dependencies.** Supabase is real in every integration and e2e test (local stack). The model is scripted in CI because its output is nondeterministic and billed; P3 exercises the real API, and so does one opt-in local test that runs when `ANTHROPIC_API_KEY` is set. Google sign-in cannot run in CI and is proven by P1.
- **Old suite.** The Jest suite is deleted, not kept green.
- **PR evidence.** Example JSON for every `/api/v1` endpoint from the running app with one-line field semantics; the U1 GIF hosted on the `qa-assets` branch (the repo is public); the mutant list with the observed failure for each.

## Requirements coverage

PRD version ed29ce0. One row per live id.

| PRD id | Requirement (short) | Phase | Gate line that proves it | Proof idiom |
|---|---|---|---|---|
| FR-1.a | Today shows question, date, place to write | 4, 5 | **B1** A person with no drops, and a person whose latest drop date is before the current date, each get today's question, today's date and can-write true; a person whose current date is the same as, or before, their latest drop's date gets the done state with that drop's id.<br>**U1** e2e, fresh person and a returning person whose latest drop is on an earlier date: Today shows the question, the date and a place to write; submitting lands in the conversation with the question and drop above the messages; the opening reply appears with no input from the person, part of it is visible before it completes, and the final text equals the saved reply. | plain assertion |
| FR-1.b | Today is the device zone's date; dates are kept | 4 | **B2** With the clock fixed, `Pacific/Auckland` and `America/Los_Angeles` each resolve to their own calendar date; two people on the same date get the same question; a drop, a message and an analysis each keep the date of the request that created them when later read from another zone. | plain assertion |
| FR-1.c | Exported questions, fixed order from release date | 4, 6 | **B3** With release date R and a list of n questions: R shows question 1, R+1 question 2, R+n question 1, R-1 question n; none of these reads changes any row.<br>**P2** The hosted questions table matches the Replit export row for row, in export order. | plain assertion |
| FR-1.d | Empty drop refused | 4, 5 | **B4** Drop text: empty and whitespace-only return 400 and store nothing; 5,001 characters returns 400 naming the limit; 5,000 is accepted. Mutant for each: remove the check; its case must fail.<br>**U5b** e2e: submitting an empty drop keeps the question and the writing area on screen; a drop over 5,000 characters shows a message stating the limit. | mutation: remove each check; plain assertion |
| FR-1.e | 5,000 character limit | 4, 5 | **B4** Drop text: empty and whitespace-only return 400 and store nothing; 5,001 characters returns 400 naming the limit; 5,000 is accepted. Mutant for each: remove the check; its case must fail.<br>**U5b** e2e: submitting an empty drop keeps the question and the writing area on screen; a drop over 5,000 characters shows a message stating the limit. | mutation: remove each check; plain assertion |
| FR-1.f | Submit lands in the conversation | 5 | **U1** e2e, fresh person and a returning person whose latest drop is on an earlier date: Today shows the question, the date and a place to write; submitting lands in the conversation with the question and drop above the messages; the opening reply appears with no input from the person, part of it is visible before it completes, and the final text equals the saved reply. | plain assertion |
| FR-1.g | Done state | 4, 5 | **U3** e2e: a person with a drop for the current date, and one whose zone puts them on a date before their latest drop, each see the done message, a link that opens their latest drop's conversation, a link to the Feed, and no place to write.<br>**B1** A person with no drops, and a person whose latest drop date is before the current date, each get today's question, today's date and can-write true; a person whose current date is the same as, or before, their latest drop's date gets the done state with that drop's id. | plain assertion |
| FR-1.h | One drop per date | 4 | **B5** A second drop for the same date returns 409, two simultaneous creates yield one drop, and a duplicate row inserted directly, bypassing the API, is refused by the database. Mutant: drop the unique index; the direct-insert case must fail. | mutation: drop the unique index |
| FR-1.i | Failed submit keeps text, no duplicate | 4, 5 | **B6c** A create repeated with the same `Idempotency-Key` returns the same drop and leaves one row, including when the first response was never delivered; person B sending person A's key gets their own result, never A's drop.<br>**U4** e2e: with the create request forced to fail, the text stays on screen and retrying creates exactly one drop; the same holds when the server saved the drop but the response was dropped. | plain assertion |
| FR-1.j | Only the current date, never on or before the latest | 4 | **B6** A date supplied in the request body is ignored; a create whose zone-derived date is the same as, or earlier than, the latest drop's date returns 409; two simultaneous creates from different zones yield one drop. Mutants: remove the latest-date comparison; remove the per-person lock; the matching case must fail. | mutation: remove the date comparison |
| FR-1.k | Date change while writing saves nothing | 4, 5 | **B6b** A create carrying the question shown before midnight, sent after the derived date has moved on, returns 409 `day_changed` and stores nothing. Mutant: remove the question precondition; the test must fail.<br>**U5** e2e: with the clock moved past midnight while writing, submitting saves nothing, the text stays, the day-changed message shows and the new date's question is displayed. | mutation: remove the question precondition; plain assertion |
| FR-2.a | Question, drop and messages in order | 5 | **U1** e2e, fresh person and a returning person whose latest drop is on an earlier date: Today shows the question, the date and a place to write; submitting lands in the conversation with the question and drop above the messages; the opening reply appears with no input from the person, part of it is visible before it completes, and the final text equals the saved reply.<br>**U9** e2e: opening a drop from the Feed shows its conversation with the seeded messages in the order they were sent, and one with exchanges left accepts a message. | plain assertion |
| FR-2.b | Opening reply appears unprompted | 5 | **U1** e2e, fresh person and a returning person whose latest drop is on an earlier date: Today shows the question, the date and a place to write; submitting lands in the conversation with the question and drop above the messages; the opening reply appears with no input from the person, part of it is visible before it completes, and the final text equals the saved reply. | plain assertion |
| FR-2.c | Reply visible before complete | 5 | **U1** e2e, fresh person and a returning person whose latest drop is on an earlier date: Today shows the question, the date and a place to write; submitting lands in the conversation with the question and drop above the messages; the opening reply appears with no input from the person, part of it is visible before it completes, and the final text equals the saved reply. | plain assertion |
| FR-2.d | Reply built from question, drop, earlier messages | 4 | **B7** For the opening reply and each later reply, the scripted model receives the question, the drop and every earlier saved message of that conversation in order, and no text from a second seeded conversation. Mutant: leave the drop out of the context; the test must fail. | mutation: omit the drop from context |
| FR-2.e | 7 exchanges; opening reply is not one | 4 | **B8** After the opening reply exchanges used is 0; it equals the count of person messages with a saved reply; the 7th exchange succeeds; an 8th message returns 409 and stores nothing. Mutant: remove the limit check; the test must fail. | mutation: remove the limit check |
| FR-2.f | Counter of exchanges used | 5 | **U2** e2e: the counter reads n of 7 and rises only when a reply is saved; a conversation seeded at 7 shows the complete state and no place to write. | plain assertion |
| FR-2.g | Complete after 7; further message refused | 4, 5 | **B8** After the opening reply exchanges used is 0; it equals the count of person messages with a saved reply; the 7th exchange succeeds; an 8th message returns 409 and stores nothing. Mutant: remove the limit check; the test must fail.<br>**U2** e2e: the counter reads n of 7 and rises only when a reply is saved; a conversation seeded at 7 shows the complete state and no place to write. | mutation: remove the limit check; plain assertion |
| FR-2.h | Warn on 6th, close on 7th | 4 | **B9** The model request for exchange 6 contains the one-message-left instruction, for exchange 7 the close-and-summarize instruction, and for exchanges 1 to 5 neither. | plain assertion |
| FR-2.i | Message empty or over 2,000 refused | 4 | **B10** Message text: empty, whitespace-only and 2,001 characters return 400; 2,000 is accepted. Mutant: remove the check; the test must fail. | mutation: remove the check |
| FR-2.j | Failed reply shows error and retry | 5 | **U6** e2e: a failed opening reply and a failed later reply each show an error and a retry control, and retry succeeds; reopening a conversation whose reply is in progress shows a waiting indicator and no place to write, then the reply when it lands; a drop whose opening reply never started gets it on opening the conversation. | plain assertion |
| FR-2.k | Message saved once; one reply per message | 4 | **B11** A scripted model error ends the stream with an `error` event (or an error status when nothing was sent), leaves the person's message saved once and no coach message; three retries still leave one person message and each asks for a reply to it; exchanges used is unchanged until a reply is saved; a transient model error before any text is sent is retried without duplicated text, and one after text has been sent is not retried.<br>**B12** Two overlapping reply attempts for one message, and for one drop's opening reply, save exactly one coach reply with exactly one model call; a duplicate coach reply inserted directly is refused by the database; a reply request for a target that already has a saved reply returns 409 with no model call. Mutants: remove the reply claim (the one-model-call case must fail); drop each partial unique index in R8 (the direct-insert case must fail). | plain assertion; mutation: remove the reply claim; drop each index |
| FR-2.l | Reply whole or nothing; 2 minute limit | 4, 5 | **B13** A stream aborted midway saves no coach message; a client disconnect mid-stream still ends with the whole reply saved; with the clock advanced past 2 minutes the attempt reads as failed, its late completion is discarded, and a retry is accepted at once after any failure.<br>**U6** e2e: a failed opening reply and a failed later reply each show an error and a retry control, and retry succeeds; reopening a conversation whose reply is in progress shows a waiting indicator and no place to write, then the reply when it lands; a drop whose opening reply never started gets it on opening the conversation. | plain assertion |
| FR-2.m | No new message while a reply is pending | 4 | **B14** While a message or the drop has no saved reply, a new message returns 409, including from a second session; two simultaneous messages on one conversation save one. Mutants: remove the pending check; remove the row lock; the matching case must fail. | mutation: remove the pending check |
| FR-2.n | Continue on a later day | 4 | **B15** With the clock advanced 3 days, a conversation with exchanges left accepts a message and gets a reply. | plain assertion |
| FR-2.o | Person cannot save a coach message | 4 | **B16** A message body carrying a role or from-user field is still saved as the person's message. Mutant: read the role from the body; the test must fail. | mutation: read role from the body |
| FR-2.p | Ways back; bottom navigation | 5 | **U7** e2e: a conversation offers a way to Today and to the Feed, and the bottom navigation is visible. | plain assertion |
| FR-3.a | Feed newest first | 5 | **U8** e2e: the Feed lists the person's drops newest first, each with date, question and text; with 31 drops seeded, scrolling reaches all 31. | plain assertion |
| FR-3.b | Open and continue from the Feed | 5 | **U9** e2e: opening a drop from the Feed shows its conversation with the seeded messages in the order they were sent, and one with exchanges left accepts a message. | plain assertion |
| FR-3.c | Feed empty state | 5 | **U10** e2e: a person with no drops sees the Feed's empty-state message and a link to Today. | plain assertion |
| FR-3.d | Not-found state | 5 | **U11** e2e: a nonexistent conversation URL and another person's conversation URL show not-found with a link to the Feed; the same for an analysis URL with a link to the analysis list. | plain assertion |
| FR-4.a | A drop is in at most one analysis | 4 | **B18** With 2 unanalyzed drops the count reads 2 of 3 and a request returns 409; with 3 it is accepted; across two successive analyses no drop appears in both. Mutant: remove the threshold check; the test must fail. | mutation: remove the threshold check |
| FR-4.b | Under 3: progress, no request | 4, 5 | **B18** With 2 unanalyzed drops the count reads 2 of 3 and a request returns 409; with 3 it is accepted; across two successive analyses no drop appears in both. Mutant: remove the threshold check; the test must fail.<br>**U14** e2e: with no analyses, Insights shows the empty-state message with progress n of 3 and no request control under 3 drops, and the request control at 3. | mutation: remove the threshold check; plain assertion |
| FR-4.c | Covers the 10 most recent, as at request start | 4 | **B19** With 12 unanalyzed drops the model request holds the 10 most recent, each with its question and conversation as at request start; a message and a drop added during generation are absent; afterwards the unanalyzed count is 3 (2 beyond the 10 plus the 1 created during generation). | plain assertion |
| FR-4.d | Generating indicator; opens when saved | 5 | **U12** e2e: requesting an analysis shows a generating indicator and a disabled request control until it is saved, then the full analysis is displayed with no further action; a forced failure shows an error and a retry; a second browser context shows it generating; returning after a timed-out request shows the request control. | plain assertion |
| FR-4.e | Saved only with summary, body, 3 to 5 points | 4 | **B20** Scripted outputs with no summary, no body, 2 key points and 6 key points each save nothing, leave the status reading failed and the unanalyzed count unchanged; 3 and 5 key points are saved. | plain assertion |
| FR-4.f | Failure saves nothing; 5 minute limit | 4, 5 | **B20** Scripted outputs with no summary, no body, 2 key points and 6 key points each save nothing, leave the status reading failed and the unanalyzed count unchanged; 3 and 5 key points are saved.<br>**B22** A client disconnect during generation still ends with the analysis saved; a second session reads it as generating, then saved; with the clock advanced past 5 minutes it reads as failed, its late completion is discarded, a new request is accepted, and the status then shows the request control.<br>**U12** e2e: requesting an analysis shows a generating indicator and a disabled request control until it is saved, then the full analysis is displayed with no further action; a forced failure shows an error and a retry; a second browser context shows it generating; returning after a timed-out request shows the request control. | plain assertion |
| FR-4.g | Unanalyzed count after saving | 4 | **B19** With 12 unanalyzed drops the model request holds the 10 most recent, each with its question and conversation as at request start; a message and a drop added during generation are absent; afterwards the unanalyzed count is 3 (2 beyond the 10 plus the 1 created during generation). | plain assertion |
| FR-4.h | Simultaneous requests give one analysis | 4 | **B21** Two simultaneous analysis requests by one person yield one analysis and one 409. Mutant: drop the one-generating-per-person constraint; the test must fail. | mutation: drop the one-generating constraint |
| FR-4.i | Finishes if the person leaves | 4, 5, 6 | **B22** A client disconnect during generation still ends with the analysis saved; a second session reads it as generating, then saved; with the clock advanced past 5 minutes it reads as failed, its late completion is discarded, a new request is accepted, and the status then shows the request control.<br>**U12** e2e: requesting an analysis shows a generating indicator and a disabled request control until it is saved, then the full analysis is displayed with no further action; a forced failure shows an error and a retry; a second browser context shows it generating; returning after a timed-out request shows the request control.<br>**P1c** On a Preview deployment, closing the tab mid-reply and mid-analysis still leaves the whole reply and the analysis saved (manual, signed in with Google). | plain assertion |
| FR-4.j | List and open analyses | 5 | **U13** e2e: Insights lists analyses newest first, each with its saved date and summary; one opens in full and offers a way back to the list. | plain assertion |
| FR-4.k | Analysis empty state | 5 | **U14** e2e: with no analyses, Insights shows the empty-state message with progress n of 3 and no request control under 3 drops, and the request control at 3. | plain assertion |
| FR-5.a | Signed-out sees only sign-in | 3, 5 | **A1** e2e: a signed-out browser opening Today, Feed, Insights, Profile, a conversation URL and an analysis URL lands on sign-in each time and the page contains no seeded journal text. Mutant: remove route protection from one screen; the test must fail.<br>**A6** One table-driven test: every `/api/v1` route in the route table except health returns 401 with no credentials, an expired token and a malformed token; re-run at the end of Phase 4 over the full table. Mutant: remove `requireUser` from one handler; the test must fail. | mutation: remove route protection; mutation: remove requireUser |
| FR-5.b | Sign in with Google | 6 | **P1** On the production URL, signing in with a real Google account completes and lands on Today (manual). | plain assertion |
| FR-5.c | First sign-in creates the account | 4 | **A3** A brand-new identity's first signed-in request succeeds with an empty feed and no extra step or screen. | plain assertion |
| FR-5.d | Cancelled or failed Google step | 3 | **A4** e2e: the sign-in callback given a cancelled or failed Google response lands on sign-in with the did-not-complete message and no session. | plain assertion |
| FR-5.e | Lands on Today | 3, 6 | **A2** e2e: a browser holding a helper-created session that opens sign-in lands on Today.<br>**P1** On the production URL, signing in with a real Google account completes and lands on Today (manual). | plain assertion |
| FR-5.f | Stays signed in | 3 | **A5** e2e: a signed-in browser context reloaded from saved storage state is still signed in, and a context built with an expired access token and a valid refresh token is refreshed and stays signed in. | plain assertion |
| FR-6.a | Profile shows the email | 3 | **A7** e2e: Profile shows the signed-in account's email and contains no input, select or textarea. | plain assertion |
| FR-6.b | Sign out | 3, 5 | **A8** After sign-out the old cookie and the old bearer token both get 401. Mutants: skip session revocation; verify the token locally instead of with the Auth server; the test must fail under each.<br>**U18** e2e: signing out from Profile lands on sign-in, and opening Today, Feed, Insights, Profile, a conversation URL and an analysis URL afterwards each land on sign-in. | mutation: skip revocation; verify locally; plain assertion |
| FR-6.c | No editable fields | 3 | **A7** e2e: Profile shows the signed-in account's email and contains no input, select or textarea. | plain assertion |
| C-1 | Private to the person; other's item equals nonexistent | 4 | **B17** One table-driven test: for every route in the route table that takes an id, person B gets a 404 identical to a nonexistent id, B's feed, today, analysis list and analysis status contain nothing of A's, and B's writes to A's drop store nothing and make no model call even when A's own request would get 409. Mutant, applied per route: drop the user filter from that route's query; its case must fail. | mutation: drop the user filter |
| C-2 | No journal text in logs or analytics | 4 | **B23** Captured logs for a full drop, conversation and analysis flow and for a forced database failure and a forced model error, contain none of the seeded drop, message or analysis strings, as do the 5xx bodies; the build bundles no analytics client. Mutants: log one response body; log a caught error object; the test must fail under each. | mutation: log a response body |
| C-3 | No sideways scrolling at 390 and 1280 | 5 | **U16** e2e: at 390 px and at 1280 px wide, every screen's document scroll width is no greater than the viewport width. | plain assertion |
| C-4 | Limits hold for any client | 4 | **B24** Gates B4, B5, B6, B6b, B8, B10, B14, B16, B18 and B21 call the API directly with no UI in the loop. | plain assertion |
| C-5 | English only | 5 | **U17** The document language is `en`, and no screen contains a language control. | plain assertion |
| C-6 | Completable by a non-browser client | 4 | **B0** Every Phase 4 integration test authenticates with a bearer token and sends no cookie, and together they complete drop, conversation, feed, analysis and sign-out.<br>**A3** A brand-new identity's first signed-in request succeeds with an empty feed and no extra step or screen. | plain assertion |
| C-7 | Load failure shows error with retry | 5 | **U15** e2e: with the data request forced to fail, Today, a conversation, the Feed, Insights, an analysis and Profile each show an error with a retry, not an empty, done or not-found state. Mutant: return an empty list on error; the test must fail. | mutation: return empty on error |
| Metric | 7-day return, and return after a first analysis | 4, 5 | **B27** A fixed seeded cohort gives the hand-computed 7-day return and return-after-first-analysis values exactly, grouped by week, including these boundary people: no message; first message on date 8; second drop on date 7 and on date 8; a drop on the analysis date and on date 8 after it.<br>**M1** `pnpm metric:return` runs both checked-in queries against the database the e2e suite just wrote to and prints a number for each (the exact values are proven by B27). | plain assertion |

## Lane map (only if fanned out)

| Lane | Phases | One-line scope | Depends on / lands after | Dispatch issue (if any) | Status |
|---|---|---|---|---|---|
| - | - | - | - | - | - |

## Amendments

None.

## Notes

**Design check:** pending.
It must be run by the PRD's approver (Luke) or a delegate who did not write this plan; its verdict is recorded here before the approval merge.

**Non-goals (PRD Out of scope, verbatim)**

Not planned:

- Carrying over existing accounts, drops, conversations or analyses.
- Editing or deleting a drop or a message.
- Answering a past date's question, skipping a question, or choosing a different one.
- People writing their own questions.
- Sharing or exporting drops, conversations or analyses.
- Working offline.

Later:

- The native iOS and Android app (why it waits: the web rebuild comes first; it is the next plan).
- Reminders by email or push (why it waits: best delivered as push in the native app, and first measure return without them).
- Telling the person inside a conversation that an analysis is ready (why it waits: the Insights tab already shows progress; add it if analyses go unrequested).
- Deleting an account and its data from inside the product (why it waits: not needed for the web launch, but required before an App Store submission).
- A way to add or edit questions inside the product (why it waits: the list changes rarely; it is maintained as content for now).
- A display name, and the coach using it (why it waits: nothing uses a name today).
- Marking an analysis as a favorite (why it waits: nothing lists or filters by the mark; it returns with a favorites view).
- Sign-in by a code sent to email (why it waits: Drop has no domain to send email from).
- Sign in with Apple (why it waits: it arrives with the native app, where the App Store expects it beside Google). When more than one sign-in method exists, methods that share one verified email reach the same account (Q1).
- The evaluation system for coach quality in `tasks/prd-eval-system.md` (why it waits: separate initiative).

**Enabling work beyond the PRD**

- Cost limits (R18, B25): failed replies do not count toward the 7, and sign-up is open, so retries would otherwise be an unbounded cost.
- Row Level Security with no public policies, the origin check (R20), environment validation, `GET /health`, the index checks (B26) and the CI workflow.
- The model change to `claude-sonnet-5-5` (Q3) and the private database archive (Q6).

**Follow-ups for the mobile plan**

- `apps/mobile` (Expo) consuming `packages/core` and `packages/api-client`; token storage in the device keychain; native Google and Apple sign-in.
- Confirm streamed responses work with the Expo fetch implementation chosen then.

**Accepted risk**

- A person who changes the reported time zone can create up to three consecutively dated drops within minutes and so unlock an analysis early. R6 still prevents two drops on one date and any backfill. This slightly inflates the return metric and is accepted.

**Constraints**

- The repo is public; no secrets, emails or journal content in commits, fixtures or PR evidence.
- The plan was written without running the existing test suite (dependencies not installed); nothing here depends on its state.
