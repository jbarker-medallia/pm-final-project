# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

**Scenario:** StreamLine Spotlight · **Persona:** The Lapsed Loyalist · **Primary metric:** Retention · **Guardrail:** Retention Rate
**Moment of misery:** search and recommendations don't surface relevant titles for what the user likes, and they're hard to use.
**Capacity:** 2 engineers + 1 designer · 3-week sprint.
**Quadrant rule:** Value 4–5 = high value; Effort 1–2 = low effort → Quick Win (high/low), Major Project (high/high), Fill-In (low/low), Time Sinker (low/high).

### Scoring

| ID | Feature | Value (1–5) | Effort (1–5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| A1 | Spotlight Curated Rail | 4 | 2 | Quick Win | 70 Core | Now | Human picks skip the algorithm the Lapsed Loyalist stopped trusting, so the homepage feels personal right away. This gives Retention a quick lift. |
| A2 | "Why You'll Love This" Label | 5 | 2 | Quick Win | 70 Core | Next | Telling users why a title fits them restores the sense of being understood and cuts decision paralysis. It reuses the taste signal from A5a, so it follows A5a. |
| A3 | Hidden Gem Badge | 3 | 1 | Fill-In | 70 Core | Later | Appeals to discerning taste but doesn't fix bad recommendations. It's cheap, but a distraction this quarter. |
| A4 | Mood-Based Entry Point | 2 | 2 | Fill-In | 10 Explore | Cut | It adds a step at login before the Lapsed Loyalist sees anything, and a service that knew them wouldn't need to ask how they feel. |
| A5a | Personalized Spotlight Queue, v1 | 5 | 3 | Major Project | 70 Core | Now | The first shippable "Your Spotlight" row, built from existing taste data, goes straight at irrelevant recommendations, the main Retention problem. |
| A5 | Personalized Spotlight Queue, full rollout | 5 | 5 | Major Project | 70 Core | Next | Full AI ranking, feedback loop and 100% rollout are too big for one sprint. Scale it once A5a shows a Retention lift. |
| A6 | Spotlight Digest Email | 4 | 2 | Quick Win | 20 Adjacent | Later | A win-back channel for lapsed loyalists, but it needs A5 picks to be good, or it spreads the same irrelevant recommendations. |
| A7 | Curator Profiles (light v1) | 3 | 2 | Fill-In | 10 Explore | Later | A light v1 (curator name and pick note on titles, no social graph or follow system) tests whether editorial voice makes Spotlight feel personal. |
| A8 | Watch Party (Spotlight) | 2 | 5 | Time Sinker | 10 Explore | Cut | Real-time sync plus chat doesn't address relevance, and the persona's pain is discovery, not co-viewing. |
| A9 | Advanced Filter Engine | 3 | 3 | Time Sinker | 70 Core | Cut | Puts the discovery work back on the user. More controls aren't "personal" and won't win back a Lapsed Loyalist. |
| A10 | Offline Download | 2 | 4 | Time Sinker | 20 Adjacent | Cut | DRM and storage work with no link to the relevance problem that drives churn. |

### Now

_Sized to capacity (2 eng + 1 designer, 3 weeks): one major project (first shippable version) + one quick win that moves Retention._

| ID | Item | What ships | Done when |
|---|---|---|---|
| A5a | Personalized Spotlight Queue, v1 | A "Your Spotlight" homepage row of 10 titles ranked from each subscriber's watch history and taste tags (rules-based, no new model), behind a feature flag for 50% of returning and reactivated subscribers. | Live to 50% of returning subscribers by the end of week 3, with impression, play and return-visit events reporting to the Retention dashboard. |
| A1 | Spotlight Curated Rail | An editor-picked rail of 12 titles, refreshed weekly from a CMS list, placed above the algorithmic rows on the homepage. | Live to 100% of users by the end of week 2, with rail click-through and play-start tracked and the first weekly refresh published. |

### Next

_Next 1–2 cycles; scoping has started._

| ID | Item | Scope |
|---|---|---|
| A5 | Personalized Spotlight Queue, full rollout | Replace rules-based ranking with the AI taste-profile model, add "not for me" feedback, and roll out to 100% if A5a holds or lifts Retention. |
| A2 | "Why You'll Love This" Label | A one-line, AI-generated reason on hover for titles in the Spotlight rows, grounded in the same taste signal as A5. |

### Later

_10% explore bets plus the rest of the backlog, including Fill-Ins (distractions this quarter)._

| ID | Item | Outcome | Request came from |
|---|---|---|---|
| A7 | Curator Profiles (light v1) | Lapsed loyalists trust Spotlight picks more because they come from a named curator with a point of view. | Content & editorial team |
| A6 | Spotlight Digest Email | Lapsed and at-risk subscribers come back to the app because of 3 picks that feel personal. | Lifecycle / CRM marketing team |
| A3 | Hidden Gem Badge | Discerning viewers spot high-quality titles that few people have seen, without having to dig. | Content & editorial team |

### Cut List

| ID | Feature | Reason |
|---|---|---|
| A4 | Mood-Based Entry Point | Rescored V2/E2: a mood picker at login adds friction before the persona sees a single title. Personalization (A5) should infer taste instead of asking for it. |
| A8 | Watch Party (Spotlight) | Time Sinker (V2/E5): real-time sync and chat would use the whole team for a co-viewing problem the persona doesn't have. |
| A9 | Advanced Filter Engine | Time Sinker (V3/E3): it pushes discovery back onto the user. Personalization (A5) addresses the same pain better. |
| A10 | Offline Download | Time Sinker (V2/E4): heavy DRM and storage work that has nothing to do with relevance-driven churn. |

### Now lane mix (70 / 20 / 10)

- **Now lane:** 70 Core 100% (A5a, A1) · 20 Adjacent 0% · 10 Explore 0%
- **Whole active roadmap (Now + Next + Later, 7 items):** 70 Core 71% (A1, A5a, A5, A2, A3) · 20 Adjacent 14% (A6) · 10 Explore 14% (A7)
- This cycle is all Core on purpose: the misery is in the core discovery experience, and the only Explore bet, A7 (light v1), is unvalidated, so it doesn't take a Now slot over a proven Retention quick win.

## Lab responses

### Your strategic anchors
- **Persona (M2), who are you solving for?:** The Lapsed Loyalist - A subscriber of many years with discerning taste. They cancelled after years of loyalty because the service stopped feeling personal.
- **Primary success metric (M3), your leading indicator:** Retention
- **Moment of misery (M2), the specific friction blocking the goal:** The searching algorithm is not giving consumers relevant content based on their interests and is not intuitive
- **Guardrail metric (M3), what must not drop or break:** Retention Rate

### Scan the backlog & set a human baseline
- **My instinctive highest-impact picks before Claude (2 to 3 feature IDs + why they move my M3 metric):** A1 - This gives customers content they are interested in right from the homepage, A2 - Gives customers content they are interested in based on content they have enjoyed in the past

### Override with your evidence
- **Where did you override Claude? (feature + old vs. new score or lane + why):** I disagree with the prioritization of Mood Based Entry point as this will be another step for the user to do once they login
- **Did Claude over-value a Sales/Eng request your M2 interviews don't support?:** No
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** Yes, Spotlight Curated Rail should have a higher value than the "Why you'll love this" Label

### Check the roadmap before you ship
- **My Now lane: one major project + one quick win, and what each ships:** Personalized Spotlight Queue v1 - This is a major effort and will ship "Your Spotlight" homepage row of 10 titles ranked from each subscriber's watch history and taste tags (rules-based, no new model), behind a feature flag for 50% of returning and reactivated subscribers. Spotlight Curated Rail is our Quick win and will consist of shipping an editor-picked rail of 12 titles, refreshed weekly from a CMS list, placed above the algorithmic rows on the homepage.
- **My 70 / 20 / 10 check: mix reported in the file matches what I intend to ship:** Yes
- **What I cut, and the "no" I'm protecting the scope from:** I cut Mood Based Entry point as this will be another step for the user to do once they login
- **My Later backlog: explore bets and requests I'm parking, and where each came from:** Curator Profiles (light v1), Spotlight Digest Email, Hidden Gem badge. All 3 of these came from our backlog

## PRD snippets

**Personalized Spotlight Queue v1 (A5a)** · **Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype

### 1. The big picture

**Vision:** Every returning subscriber opens StreamLine to a row of titles picked from their own viewing history, so the service feels personal again within seconds.

**Press release:**
> *StreamLine Spotlight brings back the feeling that the service knows you.* Long-time subscribers told us they left because StreamLine stopped feeling personal: search and recommendations showed what was popular, not what fit their taste. Starting this cycle, returning and reactivated subscribers land on **Your Spotlight**, a row of 10 titles ranked from their own years of watch history and taste tags, with nothing they've already finished.
>
> If a pick misses, one tap on **Not for me** swaps in the next-best match right away. A Lapsed Loyalist doesn't have to search, filter or answer questions at login. They see 10 titles that fit their taste, with no searching required. Spotlight v1 launches behind a feature flag to 50% of returning subscribers so we can prove it keeps them coming back.

**Success metrics:**

| Metric | Type | Target | Measured how |
|---|---|---|---|
| Retention | Primary | 30-day return rate for returning/reactivated subscribers in the 50% Spotlight cohort beats the 50% holdout (proposed target: +5 pts, to confirm in M3) | Return-visit events by flag cohort, Retention dashboard |
| Retention Rate | Guardrail | No drop vs. holdout for the overall subscriber base during the test window | Subscription status by cohort |

### 2. The details

**User stories**

1. *As a* Lapsed Loyalist returning after cancelling, *I want* the first row I see to reflect the titles I've loved over the years, *so that* StreamLine feels like it remembers me.
   - **AC:** "Your Spotlight" is the first content row on the homepage. It shows exactly 10 titles, and at least 8 of them share at least one of my top 3 taste tags.
2. *As a* subscriber with discerning taste, *I want* to never be shown titles I've already finished, *so that* I don't lose trust in the picks.
   - **AC:** 0 completed titles (≥ 90% watched) appear in the row, including after any number of dismissals.
3. *As a* returning subscriber, *I want* to dismiss a pick that misses and see a better one straight away, *so that* I keep browsing my own row instead of going back to search.
   - **AC:** "Not for me" removes the tile and fills the same slot with the next-ranked unseen title in under 300 ms. A dismissed title doesn't reappear in that session.

**Screens to build (3)**

| # | Screen | UI elements |
|---|---|---|
| 1 | **Entry point: Homepage after login** | "Welcome back" header with member-since year · **Your Spotlight** row (first row) · generic "Trending now" row below for contrast · theme toggle |
| 2 | **Feature core: Spotlight row and title panel** | 10 tiles (poster art, title, year, up to 3 taste-tag chips) · "Not for me" button per tile · tile select opens a title panel (synopsis, tags, runtime, **Play** button, Close) · live count of titles left in the pool |
| 3 | **Success / confirmation: Now playing** | "Now playing: [Title]" confirmation · which Spotlight slot it came from · "Back to Your Spotlight" button · session summary (picks viewed, dismissed, played) |

**Functional requirements (from Must have)**

1. **FR1:** For returning/reactivated subscribers, "Your Spotlight" renders as the **first** content row, with exactly **10** tiles when the pool holds at least 10 eligible titles.
2. **FR2:** Each eligible title's score = sum of matches between its tags and the subscriber's taste-tag weights. Weights come from completed titles in watch history, and titles from the last 3 years count double. Ties are broken by catalog quality rating. Rules only, no model.
3. **FR3:** Titles the subscriber has completed (≥ 90% watched) are excluded from the pool. 0 can appear.
4. **FR4:** "Not for me" removes the tile and backfills the **same slot** with the highest-scoring title not yet shown, in < 300 ms.
5. **FR5:** Dismissed titles are excluded for the rest of the session and are never re-shown by backfill.

**Smart behaviors**

| Situation (If…) | Outcome (Then…) |
|---|---|
| The subscriber dismisses 2 titles that share the same top tag in one session | That tag's weight is halved for the session, and the next backfills shift toward their other tags |
| A title is partly watched (1–89%) | It stays eligible but is ranked below unwatched titles of equal score. "Continue watching" isn't this row's job |
| Fewer than 10 eligible titles remain after dismissals | Show the remaining tiles plus a "That's all your strongest matches for now" note. Never pad with untagged or popular titles |
| Two titles have the same score | The higher catalog quality rating goes first |
| The subscriber presses Play | Go to Now playing and record the slot position and the dismiss count before the play (the Retention leading signal) |

**Technical constraints (what not to build)**

- **No external APIs:** the catalog, taste tags and watch history are a fixed in-file mock dataset. No recommendation service and no LLM calls.
- **No login:** the prototype opens already signed in as a mock returning subscriber, with a demo profile switcher for testing.
- **useState only:** all state lives in memory (one state object in the single-file prototype). No localStorage, backend or persistence, and state resets on reload.
- No video playback. Play goes to a confirmation screen.

### 3. The logistics

**Features out (Won't have now):** AI taste-profile ranking model and 100% rollout (A5, Next) · "Why You'll Love This" AI reasons (A2, Next) · mood picker at login (A4, cut) · advanced filters (A9, cut) · digest email (A6) and curator tags (A7) · changes to search results · blending taste across profiles in a household.

**Edge cases**

| Unhappy path | Handling |
|---|---|
| Subscriber has thin history (< 5 completed titles) | v1 ranks from what exists and shows a "We're still learning your taste" note. The A1 curated-rail fallback is a Should, not built in the prototype |
| Every eligible title has been dismissed | Row shows the empty-state note and a "Reset my picks" link. It never fills with generic titles |
| A title's tags or metadata are missing | It's excluded from scoring (score 0), so it can't rank on guesswork |
| **Safety / hallucination guard** | The row only shows titles whose IDs exist in the catalog, and tag chips come only from catalog metadata. v1 generates no text, so no reason or description can be made up. Any ID not in the catalog is dropped before render |

**Decision log**

1. **Rules-based ranking, not an AI model, for v1.** A model is A5 scope and wouldn't ship in 3 weeks with 2 engineers. Rules built on years of Loyalist history are enough to test whether *personal* beats *popular* for Retention.
2. **Dismiss is a Must; explanations are not.** "Not for me" lets a Loyalist fix a miss without leaving their row. "Why You'll Love This" text (A2) waits for Next, so v1 has no generated copy to fact-check.

**Evals**

| Eval | Target | How |
|---|---|---|
| Relevance accuracy | ≥ 80% of the 10 titles share at least one of the profile's top 3 taste tags, across all demo profiles | Automated check on generated rows |
| Time-on-task | A returning subscriber goes from homepage load to Play on a Spotlight title in ≤ 30 s | Usability test with 5 lapsed-subscriber participants |
| Safety triggers | 0 completed titles, 0 re-shown dismissed titles and 0 non-catalog IDs across 100 dismiss/backfill cycles | Scripted run of dismissals per profile |

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

**Prototype:** [`04-roadmap/prototype.html`](prototype.html). It shows a returning Lapsed Loyalist landing on a 10-title "Your Spotlight" row ranked from their own history, dismissing misses with instant same-slot backfill, and choosing a title to play.
