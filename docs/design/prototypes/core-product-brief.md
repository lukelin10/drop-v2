# Drop core product: prototype design brief

Prototype: `docs/design/prototypes/core-product.html` (one self-contained file, open it in a browser).
Requirements: `docs/prd/core-product.md`.

## 1. Scope

**Question the prototype answers:** "What does today's visual design look like on the rebuilt product's flows, as the baseline for redesign?"

**Core loop (copied from the PRD):**

A **question** is the one reflective prompt shown on a given day.
A **drop** is a person's written answer to that day's question; one per day.
A **conversation** is the chat with the AI coach about one drop, up to 7 exchanges, where an exchange is one message from the person plus the coach's saved reply to it.
An **analysis** is the coach's write-up of patterns across 3 or more drops and their conversations.

1. A person opens Drop, sees today's question and writes a drop (FR-1).
2. The coach replies and they talk it through in a conversation (FR-2).
3. On a later day they reread past drops and conversations (FR-3). Nothing in this version prompts the return; the new daily question is the only pull (reminders: see Later).
4. Once 3 drops are unanalyzed, they ask for an analysis and read it (FR-4).

**Context used:** the files below at git revision `5d9b313`.
They are an observed baseline, not approved guidance.
Where they conflict, the code was treated as the truth, in this order:

- `client/src/index.css`, `tailwind.config.ts`
- `client/src/components/{Layout,Header,BottomNavigation,DailyDropSuccess,AnalysisCard,AnalysisProgress,AnalysisLoading,LoadingScreen}.tsx`
- `client/src/pages/{Login,DailyDrop,Chat,Feed,Analysis,AnalysisDetail,Settings}.tsx`
- `client/src/components/ui/{button,textarea,progress,card,toast}.tsx`, `client/src/lib/utils.ts`, `client/src/hooks/useAnalysisEligibility.ts`
- `client/index.html` (icon font) and the font import in `client/src/index.css`
- `style-guide.md`

The baseline was read from the code, not captured from the running app.
Today's app was not run for this round, because it needs Replit sign-in and its database.

Design system missing: no docs/design/ exists; style-guide.md is the only written guidance and is unapproved for the rebuild.
A design system will be created after the owner's feedback.

## 2. Banned patterns

None recorded: no approved design doc exists.

## 3. Screens

| # | Screen | Beat | Serves |
|---|---|---|---|
| 1 | Sign in | Before beat 1 | FR-5 |
| 2 | Today (question and writing area) | Beat 1 | FR-1.a, FR-1.f |
| 3 | Conversation | Beat 2 | FR-2 |
| 4 | Today, done state | Beat 1, after the drop | FR-1.g |
| 5 | Feed | Beat 3 | FR-3.a, FR-3.b |
| 6 | Insights | Beat 4 | FR-4.b, FR-4.c, FR-4.d, FR-4.j |
| 7 | Analysis detail | Beat 4 | FR-4.d, FR-4.j |
| 8 | Profile | Supporting | FR-6 |

The happy path is clickable end to end with scripted fixture data and no network calls other than the two web fonts.
All fixture data is invented: nine drops, their conversations, three analyses and the email `sam.rivera@example.com`.
The fixture date is fixed at December 12, 2026.

## 4. States beyond the happy path

| State | Where | Question it answers |
|---|---|---|
| Today, done state | Today, once today's drop exists | What does a person see when the day is done, and how do they get back to the conversation? (FR-1.g) |
| 6th-exchange warning | Conversation at 6/7 | How does a person learn that one message is left? (FR-2.h) |
| Closed conversation | Conversation at 7/7 | What does a finished conversation look like with no place to write? (FR-2.g) |
| Generating | Insights, after the request | What does a person see between asking for an analysis and reading it? (FR-4.d) |

The "Prototype" control at the top right jumps to any screen or state and toggles annotations.
It is prototype chrome, styled apart from the app, and is not a design proposal.
The generating state is held when reached from that control; on the happy path it lasts about 2.6 seconds.

## 5. Components

**Reused from today's app, unchanged:**

- Layout column (`max-w-lg`, centered at every width) and the fixed bottom navigation.
- Date pill, question card, floating-label textarea and the "Continue with Dropbot" button.
- Done-state card and its two buttons.
- Chat header, question header with counter, user and coach bubbles, typing dots, message box, send button, scroll-to-bottom button, end-of-chat block and the persistent "Go to Feed" button.
- Feed header and feed card.
- Analysis Progress card, "Your Analyses" header, Key Insights list and analysis body.
- Loading overlay ("Loading...") and the "Reflection Saved" toast.
- Sign-in card.
- Settings header, "Profile Information" card and "Account Actions" card.

**Reused with a reduction:**

- App header, without the Log out button and the notification, search and add icons (FR-6).
- Analysis card, without the body preview and the favorite heart (FR-4.j, Q6).
- Analysis detail top bar, without the favorite heart (Q6).
- "Profile Information" card, without the Name field and the Save Changes button (FR-6.c).

**New:**

- None.
  The streamed reply reuses the coach bubble, and the Google action reuses the sign-in button.

## 6. Deviations

**Differences from today's app, each with its PRD id:**

- Sign-in button reads "Continue with Google" in place of "Sign in with Replit" (FR-5.b, Q7).
- The header Log out button, the signed-in username shown beside it at 768 px and wider, and the notification, search and add icons are removed (FR-6 clarifying details).
  The header row was sized by the 36 px Log out button and is now sized by the 28 px title, so the header is 8 px shorter.
- The coach reply streams into the bubble word by word after the typing dots; today it appears whole (FR-2.c, Q9).
- The counter rises when the coach reply is saved; today it rises on send (FR-2.f).
- The 6th reply says one message is left and the 7th closes with a summary, as coach text with no new interface element (FR-2.h, Q4).
- The send button is disabled and Enter is ignored while a reply is in progress (FR-2.m).
- "Continue Chat" on the done state opens the latest drop's conversation; today it leads to a not-found page (FR-1.g).
- Analysis cards show the summary and saved date without the body preview (FR-4.j, "Changes from today").
- The favorite heart is removed from analysis cards and analysis detail (Q6).
- A finished analysis opens its detail screen; today an "Analysis Complete!" toast appears and the person stays on the list (FR-4.d).
- After an analysis the count returns to "0 out of 3" because every covered drop is marked analyzed (FR-4.a, FR-4.g).
- Profile shows the email and Log Out only; the Name field, its help text and Save Changes are removed (FR-6.c, Q2).

**Left out because this round's scope excludes them:**

- Error, empty, not-found and loading-skeleton states, the "Your reflection can't be empty" message, the "Submitting..." button label and the 5,000 and 2,000 character messages.
  An empty or over-length submission does nothing in the prototype.

**Conflicts between `style-guide.md` and the code (the code was followed):**

- Settings: the guide describes an avatar placeholder, toggle switches and theme previews; the code has an email field, a name field and a log out button.
- Buttons: the guide says rounded-full for primary actions; the button primitive is 14 px rounded, and only per-page overrides are pills.
  "Continue with Google" and "Run Analysis" are therefore 14 px rounded, while "Continue with Dropbot" is a pill.
- Cards: the guide says 1rem radius; feed cards use 1.5rem.
- Shadows: the guide reserves shadow-md for modals and dropdowns; the code puts it on the primary pill buttons.
- Touch targets: the guide says 44 px minimum; buttons are 40 px or 36 px high and the header icons were 36 px.
- Container: the guide says always 512 px; Sign in renders outside the layout as a 448 px card on a full-width page.
- App background `#F7F7F7`: the guide calls it the overall background; the code uses it only inside the chat message area and message box, and the page is warm cream.
- Feed: the guide says responses have a subtle background separation; the code has none.
- Today tab icon: the guide and the code name `ri-water-drop-line`, which Remix Icon 4.2.0 (the version `client/index.html` loads) does not define.
  The Today tab therefore shows a label with an empty icon slot, and the prototype reproduces that.
  This is inferred from the 4.2.0 stylesheet, not seen in the running app.

**Substitutions:**

- Icons are inline SVG paths taken from the Remix Icon 4.2.0 package, sized 1em like the icon font, in place of the icon font from the CDN.
  The package was downloaded from the public npm registry to read the paths.
- The toast close icon is a hand-written X in place of the Lucide icon.
- Tailwind classes were translated to plain CSS by hand, including the 640 px and 768 px breakpoints the code uses; the CSS was not compiled from the source.
- Web fonts load from the same Google Fonts URL the app imports (Inter and Fraunces).
  Fraunces is loaded up to weight 600, so the bold "Welcome to Drop" heading renders at 600, as it does today.
- Coach replies on the happy path are scripted by exchange number and do not respond to what is typed.

**Observed in today's layout and reproduced as is:**

- Profile shows two headers: the app header ("Drop") and the Settings header with a back arrow.
- On the conversation screen the persistent "Go to Feed" button sits under the fixed bottom navigation until the page is scrolled about 96 px.
- At 375 px the conversation's question, date and counter share one row, so the question wraps to about five lines and the date to two.
- The progress bar track is deep olive and the fill is terracotta.

## 7. Design questions

1. **Today tab icon.** It renders blank today.
   Proposed default: use `ri-drop-line`, which exists in the loaded icon set.
2. **Generating indicator.** Today the generic "Loading..." overlay covers the screen; a purpose-built "Creating Analysis" card (`AnalysisLoading.tsx`) exists but is not used anywhere.
   Proposed default: keep the generic overlay in this baseline and adopt the purpose-built card in the redesign, since FR-4.f allows generation to run for up to 5 minutes.
3. **"Go to Feed" under the navigation.** The bottom navigation already offers Feed and Today (FR-2.p).
   Proposed default: remove the persistent button so the conversation fits one screen without scrolling the page.
4. **Conversation header at phone width.** The question is squeezed by the date and counter.
   Proposed default: put the date and counter on their own row under the question.
5. **Profile headers and title.** The tab says "Profile", the screen says "Settings", and two headers stack.
   Proposed default: one header titled "Profile" with no back arrow.
6. **Google button.** It is text only, matching today's sign-in button.
   Proposed default: add the Google mark in the redesign; Google's branding rules for sign-in buttons were not checked for this round.
7. **Coach name.** The code writes "Dropbot" on the Today button and chat title and "DropBot" on message labels and the end-of-chat message; the PRD says "the coach".
   Proposed default: pick one spelling and use it everywhere.
8. **Sign-out wording.** The button says "Log Out" and its help text says "login page"; the PRD says "sign in" and "sign out".
   Proposed default: "Sign out" and "sign-in page".
9. **Counter meaning.** The counter shows exchanges used ("1/7"), as FR-2.f states, not exchanges left.
   Proposed default: keep "used", and decide in the redesign whether a label is needed.

## 8. Rounds

Round 1 (2026-12-12): first render.
Pre-show checks: Playwright headless Chromium ran the whole happy path at 375, 768 and 1280 px (sign in, Today, write and submit, streamed opening reply, send a message and get a reply, done state, Continue Chat, Feed, a past conversation, Insights with 3 unanalyzed, request, generating, analysis detail, back to the list at "0 out of 3", Profile, sign out), then the 6th-exchange warning, sending the 7th message to reach the closed state, and every "Prototype" jump with annotations on.
Results at each width: 29 of 29 steps passed, document and body scrollWidth never exceeded the viewport width, zero console messages, zero page errors, zero failed requests, the only external hosts requested were fonts.googleapis.com and fonts.gstatic.com, and no em dash in the rendered document.
Screenshots: one PNG per screen and state at 375 px, plus Today at 768 and 1280 px, in the session scratchpad.
Not checked: a side-by-side comparison against the running app, and browsers other than Chromium.

Round 1 feedback (2026-12-12, Luke): redesign the app from scratch from the PRD rather than port today's design.
Changed: nothing in the prototype; it is kept as the record of today's design, for reference only.
Next: a new visual direction, then a new prototype of the PRD's flows, then a design system in `docs/design/` (plan Q7).
Core loop acceptance: not yet given; it is asked again with the new prototype.
