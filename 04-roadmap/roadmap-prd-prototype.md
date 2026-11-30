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

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
