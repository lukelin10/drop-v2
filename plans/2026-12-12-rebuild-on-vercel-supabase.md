# Rebuild Drop on Vercel, Supabase and Resend with a mobile-ready architecture

> **Status:** Draft
> **Tracking issue:** lukelin10/drop-v2#2 · **Created:** 2026-12-12 · **Last amended:** none (see Amendments)
>
> Markers: `[ ]` idle · `[wip]` in progress · `[x]` done · `[f]` failed/blocked (always with a note)

## Purpose

Drop is a daily journaling app with an AI coach: answer one question a day, chat about it, and get a pattern analysis after a few entries.
It was built on Replit over a year ago and cannot leave Replit as written.
This plan rebuilds it as one Next.js app on Vercel, with Supabase for the database and sign-in and Resend for email, shaped so a native Expo app can later use the same API and shared code.

**Implications:** Replit sign-in is replaced by email code, Apple and Google sign-in.
Existing accounts and journal entries are not carried over (fresh start).
The Replit deployment is shut down after cutover.
The native app itself is a follow-on plan.

## Problem

The app only runs on Replit, its AI replies depend on a long-lived server, and its business rules live in the browser, so neither Vercel hosting nor a second client (native) works without a rebuild.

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

- The 7-exchange chat limit is enforced only in the browser and in the prompt (`MESSAGE_LIMIT` in `useMessages.ts`; system prompt in `server/services/anthropic.ts`). The API accepts unlimited messages.
- "Already answered today" is computed in the browser with a fixed UTC-7 offset (`hasAnsweredTodaysQuestion` in `client/src/hooks/useDrops.ts`), while the server picks the question by UTC day (`getDailyQuestion` in `DatabaseStorage.ts`).
- `GET /api/daily-question` writes to the database (`lastUsedAt`, `usageCount`) and the question is global, not per user.
- Clients send `fromUser` in the message body; the API trusts it (`insertMessageSchema`).
- Auth is cookie-only (`credentials: "include"` in `client/src/lib/queryClient.ts`); navigation and login use `window.location.href` (`BottomNavigation.tsx`, `Header.tsx`, `Login.tsx`).

**Correctness and safety**

- Analysis eligibility is "drops created after `lastAnalysisDate`", so a drop written while an analysis is generating is never analyzed (`getUnanalyzedDrops`, `createAnalysis`).
- `createAnalysis` and `createMessage` do multi-statement writes without a transaction.
- Most storage reads catch errors and return `[]` or `undefined`, hiding failures as empty states.
- `SESSION_SECRET` falls back to a hardcoded string; the request logger prints response bodies (journal text) to logs (`server/index.ts`).
- No input length caps on drops or messages; no rate limit on LLM endpoints.
- Both LLM calls pin `claude-3-7-sonnet-20250219`.

**Structure and tests**

- The server imports from the client (`getRandomInt` from `client/src/lib/utils` in `DatabaseStorage.ts`, unused); the client imports from root `lib/` and `types/` (`Settings.tsx`).
- `migrations/0000_initial.sql` creates a `users` table with a `password` column that does not match `shared/schema.ts`; the real schema is applied by `drizzle-kit push`.
- API tests replace storage, auth and both LLM services with mocks (`tests/setup-server.ts`, `tests/api/*.test.ts`), so they prove the mocks.
- Five overlapping `Settings*.test.tsx` files exist; `README.md` is empty; `node_modules` is absent, so the suite was not run for this plan and its current pass state is unknown.
- Nothing in the app sends email today.

## Solution

**The flows, in plain terms**

1. Sign in: a person enters their email and types the 6-digit code Resend delivers, or taps Apple or Google. A profile is created on first sign-in.
2. Daily drop: the person sees today's question, writes an answer, and lands in the chat. One drop per person per local day.
3. Chat: each message gets the coach's reply streamed back in the same request. After 7 exchanges the server refuses more and the chat shows as closed.
4. Feed: the person sees their past drops and can reopen any chat read-only or in progress.
5. Analysis: once 3 drops are unanalyzed, the person requests an analysis and sees it when it finishes. Asking twice at once produces one analysis.
6. Settings: the person edits their display name, sees their email, and signs out.
7. A future native app performs every flow above through the same API using a sign-in token.

**Shape**

- One repo, pnpm workspaces. One deployable (`apps/web`, Next.js App Router on Vercel) serving the web UI and a versioned JSON API under `/api/v1`.
- The API is the only path to data for every client. It authenticates a Supabase session from either the web cookie or an `Authorization: Bearer` token, through one `requireUser` function.
- Business rules live in `packages/core` (pure TypeScript, no DOM, no Node APIs): request and response schemas, the exchange limit, analysis eligibility, local-day calculation. Web, API and the future Expo app import it.
- `packages/api-client` is a typed fetch client over those schemas that takes a token provider. The web UI uses it; Expo will too.
- Data access is Drizzle against Supabase Postgres, server-only, with every multi-statement write in a transaction. Row Level Security is enabled on all tables with no policies for the public roles, so the Supabase client keys cannot read tables directly.
- Supabase Auth owns identity. `profiles.id` equals the auth user id. Resend is Supabase's SMTP provider for the email code.
- Coach replies stream in the response to the message request and are stored when the stream completes. No timers, no polling.
- The existing shadcn/Tailwind UI components and screens are ported, not redesigned. Routing moves from wouter to the Next router.
- Old code (`server/`, `client/`, `shared/`, `lib/`, `types/`, `tests/`, `migrations/`, `scripts/`, Replit and Cursor files) is deleted at the end, not kept alongside.

**Alternatives that lost**

- Lift the Express app onto Vercel first, refactor second: with a fresh start and a Next.js rewrite chosen, the lift would be built and thrown away.
- Clients talk to Supabase directly with RLS policies: rejected at decision time; rules would move into SQL and each client.
- Server Actions as the web data path: the native app cannot call them, which would create two code paths for one operation.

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
  Native -.-> SupaAuth
  SupaAuth -->|SMTP| Resend["Resend (email code)"]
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
  AUTH_USERS ||--|| PROFILES : "id"
  PROFILES ||--o{ DROPS : "user_id"
  QUESTIONS ||--o{ DROPS : "question_id"
  DROPS ||--o{ MESSAGES : "drop_id"
  PROFILES ||--o{ ANALYSES : "user_id"
  ANALYSES ||--o{ ANALYSIS_DROPS : "analysis_id"
  DROPS ||--o{ ANALYSIS_DROPS : "drop_id"
  PROFILES {
    uuid id PK
    text name
    text timezone
    timestamptz created_at
    timestamptz updated_at
  }
  QUESTIONS {
    serial id PK
    text text
    boolean is_active
    text category
  }
  DROPS {
    serial id PK
    uuid user_id FK
    int question_id FK
    text text
    date local_date
    timestamptz created_at
  }
  MESSAGES {
    serial id PK
    int drop_id FK
    text role
    text text
    timestamptz created_at
  }
  ANALYSES {
    serial id PK
    uuid user_id FK
    text content
    text summary
    text bullet_points
    boolean is_favorited
    timestamptz created_at
  }
  ANALYSIS_DROPS {
    int analysis_id PK
    int drop_id PK
  }
```

**Rules (each stated once; phases point here)**

| # | Rule |
|---|---|
| R1 | Every `/api/v1` route except `GET /api/v1/health` requires a valid Supabase session via cookie or bearer token; otherwise 401. |
| R2 | A user reads and writes only rows they own; another user's drop, message or analysis id returns 404. |
| R3 | Message role is set by the server; the request carries only text. |
| R4 | A drop holds at most 7 exchanges (one user message plus one coach reply). A message beyond that is refused with 409. The constant lives in `packages/core`. |
| R5 | One drop per user per local day, enforced by a unique index on `(user_id, local_date)`; a second returns 409. Local day comes from `profiles.timezone` (Q2). |
| R6 | Today's question is a pure function of the local date and the active question list (Q2); reading it writes nothing. |
| R7 | Unanalyzed drops are the user's drops with no row in `analysis_drops`. Analysis needs at least 3. |
| R8 | Analysis creation takes a per-user transaction-scoped advisory lock, re-reads unanalyzed drops inside it, and writes the analysis and its `analysis_drops` rows in one transaction. A concurrent request gets 409. |
| R9 | Caps: drop text 5,000 chars; message text 2,000 chars; name 100 chars; over-cap returns 400. LLM calls: 60 s timeout, 2 retries on transient errors. Per-user rate limit on message and analysis endpoints: 30 LLM requests per hour, 429 beyond. |
| R10 | A failed coach reply stores nothing and returns an error the client can retry; no canned fallback text is saved as a coach message. |
| R11 | Storage errors propagate as 5xx; no read returns an empty result on failure. Logs never contain journal, message or analysis text. |
| R12 | Message count and exchange count are derived from `messages`, not stored. |
| R13 | Required environment variables are validated at boot by one schema; a missing one fails the build or first request loudly. No fallback secrets. |

**API surface (`/api/v1`)**

| Method and path | Purpose |
|---|---|
| `GET /health` | Liveness, no auth, no data |
| `GET /me`, `PATCH /me` | Profile (name, timezone) |
| `GET /daily-question` | Today's question and whether the user has answered it |
| `GET /drops`, `POST /drops`, `GET /drops/:id` | Feed, create, read |
| `GET /drops/:id/messages`, `POST /drops/:id/messages` | Chat history; send a message and stream the reply |
| `GET /analyses`, `POST /analyses`, `GET /analyses/:id`, `PATCH /analyses/:id` | List (paged), create, read, favorite |
| `GET /analyses/eligibility` | Unanalyzed count and threshold |

## Relevant files

### Existing (verified 2026-12-12)

- `shared/schema.ts` - current Drizzle schema and seed question list; source for the new schema and seed.
- `server/routes.ts` - current endpoints and ownership checks; source for the API surface.
- `server/DatabaseStorage.ts` - current queries, daily-question and eligibility logic to re-specify per R5-R8.
- `server/services/anthropic.ts` - coach system prompt (port verbatim, minus the tally instruction if Q1 keeps server counting).
- `server/services/analysisLLM.ts`, `server/services/analysisService.ts` - analysis prompt, parsing and validation to port; retry and guard logic to replace per R8-R9.
- `server/replitAuth.ts`, `server/db.ts`, `server/index.ts`, `server/vite.ts` - deleted, replaced by Supabase Auth and Next.js.
- `client/src/pages/*.tsx`, `client/src/components/*.tsx`, `client/src/components/ui/*` - screens and shadcn components to port.
- `client/src/hooks/useMessages.ts`, `useDrops.ts`, `useAnalyses.ts`, `useAnalysisEligibility.ts`, `useAuth.ts`, `client/src/lib/queryClient.ts` - replaced by `packages/api-client` hooks; rules move to `packages/core`.
- `client/src/hooks/useNetworkStatus.ts` (278 lines) - used only by analysis screens; port only what a screen needs.
- `client/src/index.css`, `tailwind.config.ts`, `style-guide.md`, `components.json` - design tokens to carry over.
- `tests/`, `jest.config*.ts`, `tsconfig.test.json`, `lib/`, `types/`, `migrations/`, `scripts/`, `.replit`, `replit.md`, `.cursor/`, `attached_assets/`, `generated-icon.png`, `vite.config.ts`, `drizzle.config.ts` - deleted in Phase 7.
- `.github/workflows/integration-tests.yml` - replaced by the new CI workflow.
- `tasks/*.md` - historical PRDs; keep `prd-eval-system.md` (unbuilt, out of scope), delete completed task lists.

### New

- `apps/web/` - the Next.js app: UI routes, `/api/v1` handlers, server-only data layer and LLM services.
- `packages/core/` - shared schemas and rules; must exist so the native app does not copy them.
- `packages/api-client/` - typed client and TanStack Query hooks; the one way any UI calls the API.
- `supabase/` - `config.toml`, SQL migrations (schema, RLS, profile trigger), question seed, email template for the code.
- `e2e/` - Playwright specs against the running app and local Supabase.
- `README.md`, `AGENTS.md` - setup, commands, environment variables, deploy and release notes for this repo.
- `.env.example` - every variable R13 validates.

## Questionables

- **Q0:** What happens to existing data, which sign-in, which mobile route, which backend shape?
  **Decision (2026-12-12, Luke):** fresh start with no data migration; email code plus Apple plus Google; Expo / React Native; rewrite as Next.js.

- **Q1:** How does the coach's reply reach the client? Options: (a) stream it in the response to the message request / (b) wait and return the full reply as JSON / (c) return at once, generate in the background, client polls. Recommendation: (a) because it is serverless-safe, feels fastest, and works from Expo with a streaming fetch; (c) keeps today's polling and needs background execution.

- **Q2:** What is "today's question"? Options: (a) deterministic per local date from the active list, same for everyone on that date, day boundary from the user's stored timezone / (b) keep one global question per UTC day / (c) per-user rotation so nobody repeats until the list is exhausted. Recommendation: (a) because it removes the write-on-read and the UTC versus UTC-7 mismatch with no per-user state; (c) is nicer once the list is short relative to usage but adds state.

- **Q3:** Which Claude model for chat and analysis? Options: (a) `claude-sonnet-5-5` for both / (b) `claude-haiku-5-5` for chat, `claude-sonnet-5-5` for analysis / (c) `claude-opus-5-5` for analysis. Recommendation: (a) for coaching quality at hobby-scale cost; the model id is one config value either way.

- **Q4:** What happens to the 12,000 lines of Jest tests? Options: (a) delete and replace with Vitest integration tests against local Supabase plus Playwright e2e / (b) port the unit tests file by file. Recommendation: (a) because the existing API tests mock storage, auth and the LLM, so porting them preserves little proof.

- **Q5:** Does Drop have a custom domain, and which domain sends email? Options: (a) a domain you own, used for the app and as the Resend sender / (b) the Vercel default URL for the app and a Resend-verified domain you already use for sending. Resend needs a verified domain for the email code either way; Apple and Google sign-in need the final URLs. Recommendation: (a).

- **Q6:** Should the old Replit database be archived before shutdown even though nothing is migrated? Options: (a) take one `pg_dump` and keep it privately / (b) delete without a copy. Recommendation: (a); it costs one command and deletion is irreversible.

## Phases

Phases 1 to 6 build beside the old code; Phase 7 removes it.
Phase 5 screens are independent of each other and could run in parallel once Phase 4's API exists.

### Phase 0 - Accounts and credentials (human)

- [ ] Create the Supabase project and the Vercel project; link the repo.
- [ ] Verify the sending domain in Resend; create an SMTP credential.
- [ ] Create the Google OAuth client and the Apple Services ID and key for web sign-in.
- [ ] Provide an Anthropic API key for Preview and Production.
- [ ] Put all values in Vercel environment variables and a local `.env.local`; never in the repo.

**Validation gate**

- [ ] Every variable in `.env.example` has a value in Vercel Preview and Production (`vercel env ls`).

Phases 1 to 5 need only local Supabase and can start before Phase 0 finishes; Phase 6 cannot.

### Phase 1 - Workspace and skeleton

- [ ] Create the pnpm workspace with `apps/web`, `packages/core`, `packages/api-client`, strict TypeScript, ESLint, Vitest, Playwright.
- [ ] Add `supabase/` with local config; `pnpm db:start` runs local Supabase.
- [ ] Add env validation (R13) and `GET /api/v1/health`.
- [ ] Add the CI workflow: install, typecheck, lint, unit, integration against local Supabase, e2e, build.
- [ ] Lint rule: `packages/core` and `packages/api-client` may not import `react-dom`, `next`, `node:*` or `apps/*`.

**Validation gate**

- [ ] `pnpm typecheck && pnpm lint && pnpm build` pass.
- [ ] `pnpm test:integration` shows `GET /api/v1/health` returns 200.
- [ ] Boot with a required variable unset fails with a message naming it. Mutant: make the variable optional in the schema; the test must fail.
- [ ] Mutant for the lint rule: add `import "next/server"` to `packages/core`; `pnpm lint` must fail.

### Phase 2 - Schema and data layer

- [ ] Write SQL migrations for the "Schema after" diagram, including the `(user_id, local_date)` unique index, `drops (user_id, created_at)`, `messages (drop_id, created_at)`, `analyses (user_id, created_at)`.
- [ ] Enable RLS on every table with no policies for `anon` or `authenticated`.
- [ ] Add the trigger that creates a `profiles` row for each new auth user.
- [ ] Seed `questions` from `questionsList`.
- [ ] Define the Drizzle schema to match and the server-only repository functions, each scoped by user id.

**Validation gate**

- [ ] `pnpm db:reset` applies all migrations and seed from empty with no error.
- [ ] Creating an auth user produces exactly one profile row.
- [ ] A Supabase client using the anon key, and one using a signed-in user's key, read zero rows from every table. Mutant: disable RLS on `drops`; the test must fail.
- [ ] Drizzle schema matches the migrated database (`drizzle-kit` check reports no diff).

### Phase 3 - Sign-in

- [ ] Web sign-in screen: email code, Apple, Google, using Supabase Auth with cookie sessions; sign-out.
- [ ] Email code template sent through Resend SMTP in hosted environments; local uses Supabase's mail catcher.
- [ ] `requireUser`: accept cookie session or bearer token, verify with Supabase, return the user id (R1).
- [ ] `GET /me`, `PATCH /me`; capture the browser timezone on first sign-in.
- [ ] Route protection: signed-out visitors land on sign-in.

**Validation gate**

- [ ] e2e: request a code, read it from the local mail catcher, sign in, see the home screen, sign out, get redirected to sign-in.
- [ ] `/api/v1/me` returns 200 with a cookie session and 200 with the same user's bearer token and no cookie.
- [ ] Every protected route returns 401 with no credentials, an expired token, and a malformed token (one table-driven test over the route list). Mutant: remove `requireUser` from one handler; the test must fail.
- [ ] `PATCH /me` name: empty and 101 chars return 400; valid persists.

### Phase 4 - API and rules

- [ ] `packages/core`: zod schemas for every request and response, exchange counting (R4), eligibility (R7), local-day and question-of-the-day functions (R5, R6).
- [ ] Implement the API surface table over the Phase 2 repositories.
- [ ] Coach service: port the system prompt, call Anthropic with the Q3 model, stream per Q1, persist the user message and the reply (R3, R10).
- [ ] First coach message on drop creation uses the same service with the question and answer as context.
- [ ] Analysis service: port the prompt and response parsing; implement R8.
- [ ] Rate limit and caps (R9); error handling and logging (R11).
- [ ] `packages/api-client`: typed functions and Query hooks for every endpoint, including a streaming message send.
- [ ] Anthropic client behind one module so tests inject a scripted stream.

**Validation gate** (integration tests run handlers against local Supabase with a scripted Anthropic stream)

- [ ] Ownership (R2), one table-driven test: user B gets 404 on user A's drop, messages, analysis, and favorite toggle. Mutant: drop the user filter from one repository query; the test must fail.
- [ ] Role (R3): a body containing `role: "assistant"` or `fromUser: false` still stores a user message.
- [ ] Exchange limit (R4): exchange 7 succeeds, the next message returns 409 and stores nothing. Mutant: remove the limit check; the test must fail.
- [ ] One per day (R5): second drop on the same local date returns 409; a drop just after local midnight in `Pacific/Auckland` and `America/Los_Angeles` lands on the right date.
- [ ] Question of the day (R6): same date gives the same question across calls and users; the call issues no write (row counts and `updated` columns unchanged).
- [ ] Streaming: the response delivers chunks before completion and the stored reply equals the concatenated stream.
- [ ] Failed reply (R10): a scripted Anthropic error returns an error status, stores the user message at most once on retry, and stores no coach message.
- [ ] Eligibility (R7): 2 drops is ineligible, 3 is eligible; after an analysis the count is 0; a drop created during generation is counted as unanalyzed afterward.
- [ ] Concurrency (R8): two simultaneous `POST /analyses` yield one analysis and one 409. Mutant: remove the advisory lock; the test must fail.
- [ ] Atomicity (R8): a forced failure writing `analysis_drops` leaves no analysis row.
- [ ] Caps and limits (R9), one clause: drop 5,001 chars, message 2,001 chars return 400; request 31 in an hour returns 429; a scripted timeout is retried twice then surfaces an error. Mutant for each: remove the check; its case must fail.
- [ ] Errors (R11): a forced repository failure returns 5xx, not an empty list; captured logs for a full flow contain none of the seeded journal strings. Mutant: log a response body; the test must fail.
- [ ] `EXPLAIN` on the feed query, the chat-history query and the analyses list shows the named index scans. Mutant: drop the index; the check must fail.

### Phase 5 - Web UI

- [ ] Port design tokens, shadcn components in use, layout, header and bottom navigation (router links, no `window.location`).
- [ ] Port screens onto `packages/api-client` hooks: Daily Drop and success state, Chat (streamed reply, exchange counter, closed state from the server), Feed, Analysis list with eligibility progress, Analysis detail with favorite, Settings, Not found.
- [ ] Remove unused shadcn components and dependencies rather than porting them.
- [ ] Loading, empty and error states for every screen; retry on a failed coach reply.

**Validation gate**

- [ ] e2e happy path on a fresh user: sign in, answer today's question, see the streamed first reply, send a message, see the reply, open Feed and reopen the chat, edit name in Settings.
- [ ] e2e: a drop seeded at 7 exchanges shows the closed state and no input.
- [ ] e2e: with 3 seeded drops, request an analysis, open it, favorite it; the list shows it favorited after reload.
- [ ] e2e: returning the same day shows the answered state, not a second prompt.
- [ ] Visual check at 390 px and 1280 px widths against `style-guide.md`; record the happy path as a GIF for the PR.

### Phase 6 - Deploy and cut over

- [ ] Apply migrations and seed to the hosted Supabase project.
- [ ] Configure Supabase Auth: Resend SMTP, code template, Apple and Google providers, site and redirect URLs.
- [ ] Deploy Preview, then Production on Vercel; attach the domain (Q5).
- [ ] Run a production smoke with a real Anthropic call.
- [ ] Human: archive per Q6, then shut down the Replit deployment and delete its secrets.

**Validation gate**

- [ ] On the production URL: email code arrives from the Resend sender and signs in; Apple and Google each complete sign-in.
- [ ] On the production URL: create a drop, receive a real streamed coach reply, and (with 3 drops) create a real analysis.
- [ ] `GET /api/v1/health` returns 200 on production; Vercel logs for the smoke contain no journal text.
- [ ] The Replit URL no longer serves the app (human-confirmed).

### Phase 7 - Remove the old app and document

- [ ] Delete the old directories and files listed under Relevant files; remove now-unused dependencies.
- [ ] Write `README.md` and `AGENTS.md`: setup, commands, env vars, test strategy, deploy, and the `packages/core` import rule.

**Validation gate**

- [ ] `git grep -il replit -- . ':!plans'` returns nothing. Mutant: re-add `.replit`; the check must fail.
- [ ] `pnpm install --frozen-lockfile && pnpm typecheck && pnpm lint && pnpm test && pnpm test:e2e && pnpm build` pass on a clean checkout and in CI.
- [ ] A new contributor following `README.md` reaches a running local app with only the documented steps (verified by doing it from a clean clone).

## Proof of work

- **Idioms.** This is a rebuild, so behavior gets plain assertions on observable results. Every negative or security claim (R1, R2, R4, R8, R9, R11, RLS, Replit absence, the import rule) carries the named mutant in its gate line and the test must be watched failing under it. No failing-test-first claims: no bug is fixed against the base branch.
- **Suites that must be green:** `pnpm typecheck`, `pnpm lint`, `pnpm test` (unit, `packages/core`), `pnpm test:integration` (handlers against local Supabase), `pnpm test:e2e` (Playwright), `pnpm build`.
- **Real dependencies.** Supabase is real in every integration and e2e test (local stack: Postgres, Auth, mail catcher). Anthropic is scripted in CI because output is nondeterministic and billed; the Phase 6 production smoke exercises the real API, and so does one opt-in local test that runs when `ANTHROPIC_API_KEY` is set. Resend, Apple and Google are proven only in the Phase 6 smoke; they cannot run in CI.
- **Old suite.** The Jest suite is deleted (Q4), not kept green.
- **PR evidence.** Example JSON for every `/api/v1` endpoint taken from the running app, with one-line field semantics; the Phase 5 happy-path GIF recorded with Playwright and hosted on the `qa-assets` branch (the repo is public, so raw URLs render); the mutant list with the observed failure for each.

## Lane map (only if fanned out)

| Lane | Phases | One-line scope | Depends on / lands after | Dispatch issue (if any) | Status |
|---|---|---|---|---|---|
| - | - | - | - | - | - |

## Amendments

None.

## Notes

**Non-goals**

- Building the Expo app. This plan ends with an API and shared packages a native app can consume; the app is a follow-on plan.
- Migrating existing users or journal entries (Q0).
- Native Apple and Google sign-in configuration (bundle ids, native client ids); only web sign-in is configured here.
- Push or email reminders, notification preferences, and any product email beyond the sign-in code.
- The eval system in `tasks/prd-eval-system.md`.
- Visual redesign; screens are ported to match today's look.
- Account deletion and data export. The App Store requires in-app account deletion, so the mobile plan must add it.
- Offline support.

**Follow-ups for the mobile plan**

- `apps/mobile` (Expo) consuming `packages/core` and `packages/api-client`; token storage in the device keychain.
- Confirm streamed responses work with the Expo fetch implementation chosen at that time; if not, Q1 option (b) is the fallback for native only through the same endpoint with an `Accept` header.

**Constraints**

- The repo is public; no secrets, emails or journal content in commits, fixtures or PR evidence.
- The plan was written without running the existing test suite (dependencies not installed); nothing here depends on its current state.
