# Competitive Analysis & Journey Map

> **Module 2 · Lab 2 — ★ Deliverable 2.** Repo file `02-discovery/competitive-and-journey.md` — part of your submission.
> Do the lab in the **Module 2 · Exercise 2 Guide** (linked from the Module 2 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Competitive Analysis & Journey Map** slide of your Module 6 final deck. Builds on your `ai-synthesis.md` and your Module 1 `problem-hook.md`.

## Responses

- **Role, who are you solving for?:** The Lapsed Loyalist: a long-standing subscriber with discerning taste who cancelled after years of loyalty because the service stopped feeling personal.
- **Goal, what is this user ultimately trying to achieve?:** To spend their limited viewing time on a few films they can trust are good, picked by someone who understands their taste.
- **Friction, the main barrier (moment of misery) stopping them:** The service "became a warehouse." Recommendations offered three more action sequels after one action film (BUG-1091), while a competitor emails two hand-picked films a week and they watch both. The moment of misery is realizing a single weekly email serves them better than a 15,000-title library.
- **External tools the user is forced to use:** A competitor's weekly curated email (two hand-picked films) and word-of-mouth recommendations from friends, which they trust "more than the algorithm."
- **The process, the 3–5 manual steps they take:** (1) Ignore the algorithmic rows after repetitive franchise suggestions. (2) Get picks from people instead: friends and, previously, human curators. (3) Search for each outside pick by its exact title, because descriptive search fails (BUG-1080). (4) Save it to My List, where it may disappear between phone and TV (BUG-1058). (5) Replace the whole chain with a competitor's curated email, then cancel.
- **Core frustration, where the process feels most "broken":** The user does all the curation work Streamline should do, and every hand-off (exact-title search, watchlist sync) can lose the pick. The only fully efficient version of the workaround takes them off the platform.
- **The evidence, a quote or behavior from the research:** "I cancelled last year. It became a warehouse. Volume went up, quality of my evenings went down. A competitor emails me two hand-picked films a week and I watch both." (UXR-04, lapsed subscriber)
- **Journey map, a shareable link or the map file you committed:** [`02-discovery/journey-map.md`](journey-map.md) (visual: [`journey-map.svg`](journey-map.svg))

## Evidence Notes

Steps 1, 2 and 5 were directly observed (UXR-02, UXR-04, UXR-10). Steps 3 and 4 are inferred: the descriptive-search and sync failures were reported by other participants (UXR-07, UXR-06) and by bug tickets, and are assumed to apply to this persona. The persona is built from three interviews, so it shows the direction of the problem, not its scale.
