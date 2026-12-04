# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> Do the lab in the **Module 5 · Exercise Guide** (linked from the Module 5 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview

_A high-level validation strategy to test your hypothesis before full-scale development._

A 50/50 A/B test of **Personalized Spotlight Queue, v1** for **The Lapsed Loyalist** at StreamLine (B2C). It checks whether a homepage row ranked from each returning subscriber's own watch history gets more sessions to end in a title start, without lowering total watch time. The read date is fixed at 90 days. Churn and Mo. 0→1 retention are tracked as the downstream outcome.

## Parameters

| Parameter | Decision |
|---|---|
| Feature under test | Personalized Spotlight Queue, v1 |
| Persona | The Lapsed Loyalist |
| Eligible population | Returning subscribers (including win-backs) with enough watch history to rank 10 titles |
| Expected outcome | Lapsed Loyalists start titles inside StreamLine instead of relying on outside curators. More sessions end in a title start, Mo. 0→1 retention improves, churn drops, and LTV is protected among high-value tenured subscribers. |
| Primary success metric | Session → title-start rate |
| Baseline rate | 29% (M3 funnel: more than 70% of sessions end before a title starts) |
| Secondary (outcome) metric | Churn rate and Mo. 0→1 retention, tracked for direction (not powered for significance) |
| Guardrail metric | Total weekly watch hours per active subscriber |
| Guardrail boundary | Variant must not fall more than 2% below control |
| Second guardrail | Homepage load time (p95) must not rise more than 10% vs. control |
| Minimum Detectable Effect | +5 points absolute (29% → 34%) |
| Sample size per arm | 1,354 (two-sided, α = 0.05, 80% power) |
| Traffic split | 50/50 |
| Test duration | 90 days |
| Significance threshold | p < 0.05 (95% confidence) |

## Control vs. Variant

- **Control (A):** Current homepage with no personalized row, only the existing Trending and Full Library rows. Lapsed Loyalists have to search or browse to find something relevant.
- **Variant (B):** A "Your Spotlight" homepage row of 10 titles ranked from each returning subscriber's own watch history and taste tags. It uses rules only, with no new model. Tapping **Not for me** replaces a title with the next-best match in the same slot.
- **Held constant (isolation check):** App version, notifications, onboarding experience, pricing and promotions, the rest of the homepage layout, and content release schedule (applies to both arms).

## Hypothesis

> We believe **Personalized Spotlight Queue, v1** will lead **Lapsed Loyalists** to start titles inside StreamLine instead of relying on outside curators. This will be measured as a **+5-point increase in session → title-start rate (29% → 34%) within 90 days**, while **total weekly watch hours per active subscriber** stays within 2% of control.

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | A personalized "Your Spotlight" row raises session → title-start rate for Lapsed Loyalists by ≥5 points without lowering weekly watch hours |
| Experiment design (A/B, etc.) | A/B test, 50/50 split, 1,354 subscribers per arm, 90 days, fixed read date, launched behind a feature flag |
| Primary metric | Session → title-start rate (baseline 29%, MDE +5 pts) |
| Guardrail metric | Total weekly watch hours per active subscriber (variant may not fall more than 2% below control). Second guardrail: homepage p95 load time (may not rise more than 10%). |
| Decision rule (ship / kill / pivot) | **Ship** if title-start rate rises ≥5 points at p < 0.05 and both guardrails hold. **Iterate** if the direction is positive but the lift is below the MDE or not significant, with guardrails holding. **Kill** if the primary metric is flat or negative, or if either guardrail is breached, whatever the primary result. |

## Shipping criteria

> We will **ship** if session → title-start rate rises by ≥5 points at p < 0.05, weekly watch hours per active subscriber in B fall no more than 2% below A, and homepage p95 load time rises no more than 10%, all after 90 days.
> We will **iterate** if the direction is positive but the lift is below the MDE or not statistically significant, and both guardrails hold.
> We will **kill** if the primary metric shows no improvement or moves negatively, or if either guardrail is breached.
> The read date is fixed at the end of 90 days. No results are reviewed before this date.

## Findings & decision _(after running it)_

_Not yet run. Results and the ship / iterate / kill decision go here after the 90-day read date._
