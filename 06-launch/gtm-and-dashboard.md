# GTM Strategy & Success Dashboard

> **Module 6 · ★ Deliverable 6.** Repo file `06-launch/gtm-and-dashboard.md` — part of your submission.
> Do the lab in the **Module 6 · Exercise Guide** (linked from the Module 6 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **GTM Strategy & Success Dashboard** slide of your Module 6 final deck.

## Go-to-market summary

_A concise overview of your launch plan: channels, launch size, and overall strategy._

**Personalized Spotlight Queue, v1** at StreamLine (B2C) · **Goal:** Engagement · **Launch tier:** M, Targeted · **Persona:** The Lapsed Loyalist

The goal is to get Lapsed Loyalists to use the "Your Spotlight" row to find titles they care about, so fewer sessions end without a title start. This is a targeted (M) launch, not a broad one. We go to subscribers who are leaving the app without finding a title and show them that StreamLine is investing in discovery, which gives them a reason to come back.

**Channels**
- **Owned, email:** a campaign to subscribers with low engagement today, introducing the Spotlight row.
- **Earned, micro-influencer seeding:** power users publish short videos about the new row to build awareness.
- **Paid:** not used for this launch. A targeted M-tier launch to existing subscribers doesn't need paid reach.

**Enablement & assets:** an email template for the campaign, and Product Marketing outreach to power users for the influencer content.

**Ownership:** the PM owns the plan. Product Marketing owns the email template and influencer outreach.

**Timeline**
- **Week 1, beta:** Spotlight goes to a small group of power-user influencers, who try it and post video feedback.
- **Week 2, launch:** production launch behind the feature flag, with the A/B split from the experimentation plan, plus the email campaign.
- **Week 3, campaign read:** check early campaign signals (email engagement, re-engagement).
- **Day 90, decision:** the fixed experiment read date. The ship / iterate / kill rule from the experimentation plan decides the outcome.

**Bad signal to watch for:** no change in engagement. **Likely post-launch decision:** double down, if the 90-day read meets the ship rule.

## Success dashboard

| KPI | Baseline | Target | Measurement window |
|---|---|---|---|
| Session → title-start rate (primary) | 29% | 34% (+5 pts, p < 0.05) | 90 days (fixed read date) |
| Sessions ending without a title start (drop-off) | >70% | ≤66% | 90 days |
| Spotlight adoption: % of returning subscribers who start a title from the row | 0% (new row) | Set from week-1 beta results | Week 3 early read; 90 days final |
| Re-engagement of emailed low-engagement subscribers (returned and started a title) | Past campaign benchmark | Above past benchmark | Week 3 |
| Churn and Mo. 0→1 retention (outcome) | Current rates | Moving in the right direction (not powered for significance) | 90 days |
| Guardrail: weekly watch hours per active subscriber | Control arm | No more than 2% below control | 90 days |
| Guardrail: homepage p95 load time | Control arm | No more than 10% above control | Weekly through 90 days |
