# Drop core product: PRD

> **Status:** Approved (version 9ddb261; amends ed29ce0 to a native iPhone app) · **Size:** Full · **Owner:** Luke · **Approver:** Luke · **Last updated:** 2026-12-13

This PRD states what the rebuilt Drop must do.
It starts from the product as it behaves today (sources: `tasks/prd-core-flow.md`, `tasks/prd-analysis-feature.md`, and the running code) and lists every change from it under "Changes from today".
The engineering plan is `plans/2026-12-12-rebuild-on-vercel-supabase.md`, to be amended to this version.

## The user and the core problem

Adults who want to reflect on their day regularly but do not keep a journal.
A blank page gives them no starting point and nothing answers back, so the habit does not form.
Today they either do nothing or write sporadically in a notes app.
All of this is an assumption: no user research or analytics exist for Drop.

## Why it matters

Reflection only helps when it is regular, and a person reflecting alone tends to miss their own patterns (assumption, carried from the problem statements in the two existing PRDs).
Why now: Drop exists but runs only on Replit and only in a browser, and its limits are enforced only on screen.
A rebuild is already decided, as a native iPhone app (Q11); it needs a written product contract so the new build, its tests and a later Android app all follow the same rules.

## User success (qualitative)

A person spends a few minutes on one question each day, feels heard by a coach that helps them think one step further, can look back on what they wrote, and every few days reads an insight about themselves that they had not seen.

## Core loop

A **question** is the one reflective prompt shown on a given day.
A **drop** is a person's written answer to that day's question; one per day.
A **conversation** is the chat with the AI coach about one drop, up to 7 exchanges, where an exchange is one message from the person plus the coach's saved reply to it.
An **analysis** is the coach's write-up of patterns across 3 or more drops and their conversations.
The **release date** is the date the app is first available on the App Store; test builds come before it.

1. A person opens Drop, sees today's question and writes a drop (FR-1).
2. The coach replies and they talk it through in a conversation (FR-2).
3. On a later day they reread past drops and conversations (FR-3). Nothing in this version prompts the return; the new daily question is the only pull (reminders: see Later).
4. Once 3 drops are unanalyzed, they ask for an analysis and read it (FR-4).

## Company success

- **Qualitative:** people describe Drop as the place they think through their day, and mention the coach or an analysis as the reason they return.
- **Quantitative:** 7-day return moves from unknown (no baseline; the first 4 weeks after the release date set it) to 40% for the group whose first drop falls in week 8 after release.
  The 40% target is an assumption taken from `tasks/prd-core-flow.md` and is revisited once the baseline exists.
  7-day return is, of the people who sent a message in their first drop's conversation on or before the 7th date after that drop's date, the share with another drop dated 1 to 7 dates after it.
  It is measured from stored drop, message and analysis dates, per person, grouped by the week of the first drop. People who deleted their account are not counted.
  FR-4 cannot move this number, because an analysis needs 3 drops; its effect is read separately as, of the people with a saved first analysis, the share with a drop dated 1 to 7 dates after the date it was saved.

## Functional requirements

| # | User flow | Outcome for the user | Tier |
|---|---|---|---|
| FR-1 | Daily drop | Answers one question instead of facing a blank page | Core |
| FR-2 | Conversation with the coach | Feels heard and thinks one step further | Core |
| FR-3 | Feed | Rereads past drops and conversations | Core |
| FR-4 | Analysis | Sees patterns across recent drops | Core |
| FR-5 | Sign in | Reaches their own private journal | Supporting |
| FR-6 | Account | Sees who they are signed in as, signs out, or deletes their account | Supporting |

### FR-1: Daily drop · Core

As a signed-in person, I want to see one question each day and answer it so that I can reflect without facing a blank page.

**Acceptance criteria:**

- **FR-1.a** A signed-in person with no drops, or whose current date is after the date of their latest drop, sees today's question, today's date, and a place to write.
- **FR-1.b** "Today" is the calendar date in the time zone the person's device reports now; it follows them when they travel. The product, not the device, works out the date from that zone. Two people with the same date see the same question. Each drop keeps the date it was accepted for; that date is the one shown everywhere and used for 7-day return. A message and an analysis each keep a date the same way: the calendar date, in the zone the device reported, of the request that created it.
- **FR-1.c** Questions are the active questions exported from the current product, shown in the order of that export, one per date. The first question falls on the release date and each later date shows the next, whether or not anyone visits. When the list is used up it starts again from the first. A date before the release date counts backwards through the list the same way.
- **FR-1.d** A drop that is empty or only whitespace cannot be submitted, and the question stays on screen.
- **FR-1.e** A drop longer than 5,000 characters cannot be submitted, and the person is told the limit.
- **FR-1.f** After submitting, the person is taken into the conversation for that drop.
- **FR-1.g** A person whose current date is on or before the date of their latest drop sees the done state: a message that the day is done, a way to open their latest drop's conversation, a way to the Feed, and no place to write.
- **FR-1.h** A person has at most one drop per date. A second attempt for the same date is refused, including from a second device.
- **FR-1.i** If submitting fails, the written text stays on screen, the person can retry, and a retry never creates two drops.
- **FR-1.j** A drop is accepted only for the current date in the time zone the device reports, and never for a date on or before the date of the person's latest drop.
- **FR-1.k** If the date changes while the person is writing, submitting saves nothing: the text stays on screen, the person is told the day changed, and the new day's question is shown.
- **FR-1.l** When the app returns to the foreground, or the date changes while it is open, Today shows the state for the current date (FR-1.a or FR-1.g) without the person restarting the app. If the person has unsent text and the new state is FR-1.a, the text stays in the place to write and they are told the day changed, as in FR-1.k. If the new state is FR-1.g, unsent text is discarded.

**Clarifying details:**

- The rebuild keeps today's screens: Today, Feed, Insights, Profile, reached from the bottom tab bar.
- A missed day stays missed, including for a person who travels back across a date line.
- The done state is today's "completed for today" screen. Its "Continue Chat" button opens the latest drop's conversation directly; the separate latest-chat redirect is removed.

### FR-2: Conversation with the coach · Core

As a person who has just written a drop, I want the coach to respond and talk it through with me so that I can feel heard and think one step further.

**Acceptance criteria:**

- **FR-2.a** A conversation shows its question and drop above the messages, and all saved messages in the order they were sent.
- **FR-2.b** When a drop is created, the coach's opening reply appears in its conversation without the person doing anything.
- **FR-2.c** Part of a coach reply is visible before the reply is complete, and the saved reply equals the full text shown.
- **FR-2.d** The request sent to the AI model for each reply contains the question, the drop and every earlier saved message of that conversation, in order, and no text from any other conversation.
- **FR-2.e** A conversation allows 7 exchanges. The opening reply is not an exchange.
- **FR-2.f** The conversation shows how many of the 7 exchanges have been used. Exchanges used is the number of the person's messages that have a saved coach reply.
- **FR-2.g** After the 7th exchange the conversation shows as complete, has no place to write, and any further message is refused.
- **FR-2.h** The model request for the 6th exchange's reply includes an instruction to say that one message is left; the request for the 7th includes an instruction to close and summarize the conversation; requests for exchanges 1 to 5 include neither.
- **FR-2.i** A message that is empty, only whitespace, or longer than 2,000 characters cannot be sent.
- **FR-2.j** If a coach reply fails, including the opening reply, the person sees an error and a way to retry.
- **FR-2.k** The person's message is saved exactly once across any number of retries. A retry asks for a reply to that saved message. Each message, and the drop, has at most one saved coach reply, including when a retry overlaps an attempt still in progress.
- **FR-2.l** No coach message is saved for a failed attempt. A reply is saved whole or not at all. A reply in progress finishes if the person leaves or closes the app; until it is saved, a return or a second device shows a waiting indicator and no place to write. A reply not saved within 2 minutes counts as failed, and an attempt that completes after that is discarded.
- **FR-2.m** While a message or the drop has no saved coach reply, no new message is accepted in that conversation, from any device.
- **FR-2.n** A conversation with exchanges left can be continued on any later day.
- **FR-2.o** A person can send only their own messages; nothing they send can be saved as a coach message.
- **FR-2.p** A conversation always offers a way back to Today and to the Feed, and the tab bar stays visible while the keyboard is closed.

**Clarifying details:**

- The coach's voice stays as it is today: kind, candid, like a close friend rather than a therapist, concise, and asking one question at a time (source: the system prompt in `server/services/anthropic.ts`).

### FR-3: Feed · Core

As a returning person, I want to see my past drops so that I can reread what I wrote and how the conversation went.

**Acceptance criteria:**

- **FR-3.a** The feed lists all of the person's drops, newest first, each with its date, question and drop text.
- **FR-3.b** Opening a drop from the feed shows its conversation (FR-2.a), which can be continued if exchanges are left (FR-2.n).
- **FR-3.c** With no drops, the feed shows an empty-state message and a way to today's question.
- **FR-3.d** Opening a conversation or analysis that does not exist, or belongs to someone else, shows a not-found state with a way to the Feed (for a conversation) or to the analysis list (for an analysis).

### FR-4: Analysis · Core

As a person with several drops, I want the coach to analyze them together so that I can see patterns I would not notice myself.

**Acceptance criteria:**

- **FR-4.a** A drop is unanalyzed until it has been included in an analysis. Each drop is included in at most one analysis.
- **FR-4.b** With fewer than 3 unanalyzed drops, the person sees how many they have out of 3 and cannot request an analysis.
- **FR-4.c** With 3 or more, the person can request an analysis. It covers the 10 most recent unanalyzed drops, each with its question and its conversation as it stands when the request starts. Messages added later are not analyzed. Unanalyzed drops beyond those 10 stay unanalyzed for the next request.
- **FR-4.d** From the request until the analysis is saved or fails, a generating indicator shows and a second request cannot be made. When saved, the full analysis is shown without further action.
- **FR-4.e** An analysis is saved only with a non-empty summary, a non-empty body and 3 to 5 key points; otherwise FR-4.f applies.
- **FR-4.f** If generation fails, the person sees an error and can retry, nothing is saved, and their unanalyzed count is unchanged. An analysis not saved within 5 minutes counts as failed, and an attempt that completes after that is discarded; a person returning after a failure sees the request from FR-4.c.
- **FR-4.g** After an analysis is saved, the unanalyzed count is the number of drops it did not cover: those beyond the 10 and those created since the request started.
- **FR-4.h** Two requests at the same time by one person produce one analysis.
- **FR-4.i** An analysis in progress finishes if the person leaves or closes the app. On return, or on another device, they see it in progress or in the list.
- **FR-4.j** The person can list their analyses, newest first, each with the date it was saved and its summary, and open any one to read it in full. An open analysis offers a way back to the list.
- **FR-4.k** With no analyses, the list shows an empty-state message and the progress from FR-4.b, or the request from FR-4.c once 3 drops are unanalyzed.

**Clarifying details:**

- The analysis voice and format stay as today: a summary of 15 words or fewer, a body of at most 3 paragraphs, 3 to 5 key points, drawing on coaching and cognitive behavioral ideas (source: `tasks/prd-analysis-feature.md`, `server/services/analysisLLM.ts`). The word and paragraph limits are instructions to the model, not save rules.
- Analyses are requested by the person, never generated automatically (kept from `tasks/prd-analysis-feature.md`).

### FR-5: Sign in · Supporting

As a person new to or returning to Drop, I want to sign in quickly so that I can reach my own private journal.

**Acceptance criteria:**

- **FR-5.a** A signed-out person who opens any screen sees sign-in and nothing else, apart from the privacy policy (FR-5.i) and the agreement step (FR-5.j).
- **FR-5.b** A person can sign in with their Google account (proven by a manual check on an installed build of the app, not an automated test).
- **FR-5.c** The first sign-in that is agreed to (FR-5.j) creates the account. There is no separate sign-up step.
- **FR-5.d** A person who cancels or fails the Apple or Google step is not signed in and is returned to sign-in with a message that it did not complete.
- **FR-5.e** After signing in, and the first time after agreeing (FR-5.j), the person lands on Today.
- **FR-5.f** A person stays signed in across app launches on the same device until they sign out. After the app is deleted and reinstalled they sign in again, and deleting the app never deletes the account.
- **FR-5.g** A person can sign in with Apple, including with their email hidden (proven by a manual check on an installed build of the app, not an automated test).
- **FR-5.h** Signing in with Apple and with Google under the same verified email reaches the same account (Q1). An Apple sign-in with a hidden email reaches an account that only that Apple ID reaches.
- **FR-5.i** The sign-in screen links to the privacy policy.
- **FR-5.j** Before first reaching Today, the person is told that their drops and messages are sent to a named third-party AI to write coach replies and analyses, and Today is reachable only after they agree. A person who declines is not signed in, no account or identity is kept for them, and their next sign-in asks again. Leaving the step without agreeing counts as declining. No drop, message or analysis request is accepted from an account that has not agreed.
- **FR-5.k** A person who stops using Sign in with Apple for Drop in their Apple ID settings is signed out on that device by the next app launch.

**Clarifying details:**

- Replit sign-in is removed. No existing account is carried over (decided 2026-12-12).

### FR-6: Account · Supporting

As a signed-in person, I want to see which account I am using, sign out, and delete my account so that I control who can read my journal.

**Acceptance criteria:**

- **FR-6.a** The Profile screen shows the email of the account the person is signed in with (for an Apple sign-in with a hidden email, the relay address Apple provides).
- **FR-6.b** Signing out returns the person to sign-in, and no screen or content is reachable until they sign in again.
- **FR-6.c** The Profile screen has no editable fields.
- **FR-6.d** Profile offers account deletion. The confirmation step says that every drop, conversation and analysis is erased permanently and cannot be recovered. After the person confirms, every drop, message, analysis and the account are erased, the person is signed out, and a later sign-in with any identity that reached the account starts a new, empty account.
- **FR-6.e** A person who starts deletion and does not confirm keeps everything unchanged.
- **FR-6.f** Profile links to the privacy policy.
- **FR-6.g** The privacy policy is a public web page, readable without the app or signing in, that states what is collected and how, every use, each third party that receives it (including the AI provider), retention, and how to delete the account.
- **FR-6.h** A coach reply or analysis still in progress when the account is deleted is discarded and never saved. Deletion is whole or not at all: if it fails, nothing is erased, and the person stays signed in and sees an error with a way to retry.
- **FR-6.i** After deletion, any other device signed in to the account reaches no content and returns to sign-in on its next request.
- **FR-6.j** Deleting an account that was reached with Apple also removes Drop from that Apple ID's apps using Sign in with Apple. Erasure in FR-6.h does not depend on it: if the removal fails, the account is still erased and the removal completes within 24 hours (proven by a manual check in the Apple ID's Sign in with Apple settings on an installed build, not an automated test).

**Clarifying details:**

- Sign out lives only on Profile. The header's log-out button is removed, along with its notification, search and add icons, which do nothing today.

## Constraints

- **C-1** A person's drops, conversations and analyses are visible only to that person. Asking for another person's item behaves the same as asking for one that does not exist.
- **C-2** The text of drops, messages and analyses never appears in operational logs or in any analytics.
- **C-3** Every screen in FR-1 to FR-6 fits iPhone screens from 375 to 440 points wide in portrait, with no sideways scrolling, no content under the notch, Dynamic Island or home indicator, and, while writing, the text field and its submit or send control visible above the keyboard.
- **C-4** The limits in FR-1.d, FR-1.e, FR-1.h, FR-1.j, FR-2.g, FR-2.i, FR-2.m, FR-2.o, FR-4.b, FR-4.h and FR-5.j hold for any client, including a modified one; they are not only checked on screen.
- **C-5** All interface text is in English; there is no language setting.
- **C-6** Every flow in FR-1 to FR-4, and FR-6.a, FR-6.b and FR-6.d, can be completed by a signed-in client, of an account that has agreed (FR-5.j), other than the iPhone app, under the same rules, so a later Android app needs no new rules.
- **C-7** A screen whose content cannot be loaded shows an error with a way to retry, never an empty, done or not-found state.
- **C-8** Drop ships as an iPhone app on the App Store. Every flow in FR-1 to FR-6 completes on iPhones running each of the two newest major iOS versions on the release date (Q11, Q13).
- **C-9** The release build is accepted by App Review. FR-5.g, FR-5.i, FR-5.j, FR-6.d, FR-6.f, FR-6.g and FR-6.j exist to meet the App Review Guidelines; the App Store listing's privacy details and privacy policy link match FR-6.g.

## Changes from today

- Drop becomes an iPhone app; the Replit web version stops on the release date, after the question export (Q5, Q11).
- Sign-in with Apple or Google replaces Replit sign-in.
- A person can delete their account and all its data from Profile.
- The editable display name on Profile and the favorite mark on analyses are removed (see Later).
- One question per local date replaces one question per UTC day; "already answered" no longer assumes UTC-7.
- A question is used up every date, starting from the first on the release date; today one is used only on days someone opens Drop.
- The done screen's "Continue Chat" opens the latest drop's conversation; today it leads to a not-found page.
- A reply or analysis that does not finish in time counts as failed and can be retried.
- New length limits: 5,000 characters for a drop, 2,000 for a message.
- Every coach reply sees the question and the drop; today only the opening reply does.
- The product counts exchanges and tells the coach when to close; today the coach counts for itself.
- The exchange count rises when the coach's reply is saved; today it rises on send.
- A failed reply saves nothing and can be retried; today a stand-in message is saved as the coach.
- The analysis list shows each summary without the body preview shown today.
- A finished analysis opens; today a notice appears and the person stays on the list.
- An analysis missing its summary or key points is not saved; today placeholders are saved.
- A drop is analyzed once it is in an analysis; today it is "created after the last analysis", which can skip a drop written during generation.
- Removed: the 30-minute wait between analyses (3 new drops already take 3 days), and the refusal of analysis when a drop is under 10 characters.
- Continuing a conversation on a later day is now stated; `tasks/prd-core-flow.md` excluded it but the product allows it.

## Out of scope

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

## Open questions

All decided.

- **Q1** Is the same verified email one account across sign-in methods?
  **Decided (2026-12-12, Luke):** yes, one account. It applies when a second method is added (see Later).
  Applied by Q12 (2026-12-13): Apple and Google (FR-5.h).
- **Q2** Should people be able to set a display name?
  **Decided (2026-12-12, Luke):** no; Profile shows the email and sign out only.
  Amended by Q12: Profile also offers deletion and the privacy policy.
- **Q3** Which people are in the 7-day return denominator?
  **Decided (2026-12-12, Luke):** anyone who sent at least one message in their first drop's conversation.
- **Q4** Does the coach warn before the last exchange?
  **Decided (2026-12-12, Luke):** yes; the 6th reply says one message is left and the 7th is the summary.
- **Q5** Which question list does the rebuild start with? The repository holds lists of 20 and 74, but a maintenance script refers to question ids of 398 and above, so the live database appears to hold a larger list that exists nowhere else.
  **Decided (2026-12-12, Luke):** export the active questions from the Replit database before shutdown and use them in their current order.
- **Q6** Keep favorites on analyses?
  **Decided (2026-12-12, Luke):** no; moved to Later.
- **Q7** Which sign-in does the web launch use? Email code needs a sending domain Drop does not have; a hosted sign-in vendor (WorkOS) was considered.
  **Decided (2026-12-12, Luke):** Google only, on the existing account system; email code and Apple move to Later. This replaces the earlier decision of email code plus Apple plus Google.
  Superseded by Q12 for the native app.
- **Q8** Local date for each person, or one fixed time zone for everyone?
  **Decided (2026-12-12, Luke):** local date.
- **Q9** Replies shown as they are written, or whole after a typing indicator?
  **Decided (2026-12-12, Luke):** as they are written.

- **Q10** How many drops can one analysis cover? Today there is no limit, so a long backlog could exceed what one request to the coach can hold.
  **Decided (2026-12-12, Luke):** the 10 most recent unanalyzed drops; older ones stay unanalyzed for the next request.
- **Q11** Web rebuild first, or native app first, and on which platforms?
  **Decided (2026-12-13, Luke):** native first, skipping mobile web; iOS ships first, Android later. Reason: since the product is being rebuilt anyway, build the app people keep on their phone rather than a web version to replace later.
- **Q12** Which sign-ins and App Store requirements are in v1?
  **Decided (2026-12-13, Luke):** Sign in with Apple and Google, account deletion in Profile, and a privacy policy page linked from sign-in and Profile.
- **Q13** Which iOS versions must the app support?
  **Decided (2026-12-13, Luke):** the two newest major iOS versions on the release date.
- **Q14** Where is consent to send writing to the third-party AI asked (App Store Review Guideline 5.1.2(i)), and what happens on decline?
  **Decided (2026-12-13, Luke):** once, after the first sign-in and before Today; declining signs the person out (FR-5.j).
- **Q15** Does iOS v1 need Google sign-in, given Guideline 4.8 requires only an equivalent privacy-preserving option?
  **Decided (2026-12-13, Luke):** yes, keep Apple and Google; the same verified email reaches one account (Q1).

## Review

Amendment round 3 of 3 (2026-12-13, native iOS) · Standard · READY FOR APPROVAL · independent pass (7 lenses, 1 reviewer). 0 BLOCKING, 0 MAJOR; MINOR clarity fixes folded in.
**Approved (2026-12-13, Luke):** version 9ddb261.
Round 1 (2 reviewers) found 1 BLOCKING and 12 MAJOR, folded in or decided (Q13 to Q15); round 2 found 4 MAJOR, folded in.
The BLOCKING finding was the missing consent for sending writing to a third-party AI (Guideline 5.1.2(i)), now FR-5.j.
The ed29ce0 approval was at NEEDS EDITS with the approver's override (2026-12-12, Luke).

Findings not taken, one line each (all rounds):

- Complexity (amendment): Apple-only sign-in on iOS v1. Kept Apple and Google (Q15).
- Complexity (amendment): anchor the question sequence to a fixed date instead of the App Store date. Kept; the release date is known before launch day is set.

- Complexity: remove the Profile screen and put sign-out in a menu. Kept; Profile is an existing screen and the home for Later items.
- Complexity: show the conversation on Today instead of a done state. Kept the existing done screen.
- Complexity: generate the analysis automatically on opening Insights. Kept manual, per `tasks/prd-analysis-feature.md`.
- Complexity: allow answering a skipped date after travel by dropping "before" from FR-1.j. Kept; "a missed day stays missed" is the rule, and FR-1.g defines the screen.
- Complexity: let an analysis be re-requested rather than finish after the person leaves. Kept FR-4.i; a lost analysis costs the person a wait.
- Complexity: weaken C-6 to "no rule depends on a browser". Kept; the stronger form is what a test can prove.
- Product mapping: fold FR-6 into FR-5. Kept separate; sign-out is the privacy state a Supporting flow owes.
- Product mapping: announce an available analysis inside the 3rd conversation. Moved to Later as new scope.
- Brevity: drop "how it is measured" from Company success. Kept; the plan must instrument exactly that data.
- Brevity: delete FR-4.g and FR-1.h as implied by other criteria. Kept; each is the line a test gates.
- Completeness: allow a 60-minute grace after midnight. Replaced by the simpler FR-1.k.
