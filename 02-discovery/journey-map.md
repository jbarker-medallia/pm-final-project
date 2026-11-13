# Future-State Journey Map: Winning Back the Lapsed Loyalist

![Future-state journey: Invitation, Curated return, Seamless view, Taste dialogue](journey-map.svg)

**Persona:** A long-standing subscriber with discerning taste who cancelled after years of loyalty because the service stopped feeling personal.
**Goal:** To spend their limited viewing time on a few films they can trust are good, picked by someone who understands their taste.

## Stages

1. **The Invitation**
   - **User Action:** Opens a weekly email with two films picked by a named curator → it feels made for them, not mass-marketed.
   - **Internal State:** Skeptical at first, then curious → enough trust to come back once.
   - **Pain Point Addressed:** The "warehouse" feeling (UXR-04) → Streamline matches the competitor's best hook on its own platform.

2. **The Curated Return**
   - **User Action:** Lands on a "Tonight" shelf of a few picks, not 15,000 titles → chooses within minutes.
   - **Internal State:** Relieved and oriented → the library feels guided instead of overwhelming.
   - **Pain Point Addressed:** Repetitive franchise rows (BUG-1091) → each pick comes with a curator's note explaining why.

3. **Seamless Viewing**
   - **User Action:** Saves a pick on the phone, plays it on the TV, resumes anywhere → nothing gets lost.
   - **Internal State:** Absorbed and uninterrupted → finishes the film and the evening feels well spent.
   - **Pain Point Addressed:** Watchlist sync, resume and playback failures (BUG-1058, BUG-1061, BUG-1042) → the curated pick actually gets watched.

4. **The Taste Dialogue**
   - **User Action:** Rates picks and tells the curator "more like this" → next week's picks get sharper.
   - **Internal State:** Understood as "a person, not a genre" → loyal again.
   - **Pain Point Addressed:** Distrust of the algorithm (UXR-02, UXR-10) → curation shows that it learns from them.

## Competitive Advantages over the Manual Workaround

1. **Reliable instead of occasional:** Curated picks arrive every week and wait on the TV, so the user isn't dependent on a friend remembering to recommend something.
2. **One tap from pick to play:** The recommendation, the title and playback are in one place, with no exact-title searching or lost watchlist items in between.
3. **It learns:** Feedback stays on Streamline, so picks improve over time. Friends' tips and a competitor's email never feed Streamline's understanding of the user.

## Dependencies and Caveats

- **Stage 3 depends on fixing the basics.** If BUG-1058, BUG-1061 and BUG-1042 aren't fixed, the curated pick never gets watched and the journey fails at its most important step.
- **Curate within the library rather than shrink it.** The research supports guiding users through the catalogue, not reducing it.
