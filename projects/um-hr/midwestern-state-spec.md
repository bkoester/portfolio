---
title: Midwestern State simulator spec
bucket: um-hr
status: in-progress
publish: false
visibility: description-only
repos: []
papers: []
next: Ben accepts or changes the assumptions (decisions listed in the build plan)
---

# Midwestern State simulator spec

Draft, 2026-11-29. A fictional university workforce with planted causes of leaving, so an attrition model can be
scored against a known truth. Every number here is a proposal for Ben to accept or change. The order of work
is in the [build plan](midwestern-state-plan.md).

Ground rules (from this repo's CLAUDE.md): assumptions come from Ben's own judgment or public sources, never
from U-M records or U-M figures; nothing is tuned to match U-M; code is written fresh on personal equipment and
time.

## What it has to make possible

1. Check whether a model recovers the true causes of leaving, and how badly it is fooled by look-alikes.
2. Show leakage: features that exist only because someone is already on the way out.
3. Show why time-to-exit beats a yes/no label, and why a random train/test split flatters the model.
4. Run fairness checks across groups where the truth is known.
5. Compare "what the model says would happen if pay gaps closed" with what actually happens in the simulator.
6. Feed the [Databricks pipeline](databricks-medallion.md) with realistically messy HR tables.

## The institution

- Staff only, no faculty: about 12,000 regular staff at any time.
- Eight years, monthly: January 2018 to December 2025. Long enough to hold the 2021 to 2023 turnover surge
  and the return to normal.
- Seven divisions, about 120 departments, managers with 5 to 12 direct reports.
- Eight job families, each with levels 1 to 5 and a pay band per level: administrative support, research
  staff, IT, finance and HR, student services, facilities and trades, clinical and health, management.
- Hiring keeps headcount roughly level, so the workforce turns over and has a realistic tenure mix.

## What is recorded about a person

- Fixed: hire date, age at hire, education, gender and a race and ethnicity group (synthetic, for fairness
  checks only).
- Changing month to month: department, job family, level, pay, FTE, exempt or non-exempt, manager, work mode
  (on-site, hybrid, remote), annual performance rating.
- Derived by the pipeline, not the simulator: tenure, time in level, pay against market, months since a
  manager change, team departures in the last three months.

## Ways of leaving

Four outcomes compete each month:

| Outcome | Driven by |
| --- | --- |
| Quit | The planted causes below |
| Retirement | Age and years of service only |
| Involuntary termination | A small flat rate, higher in the first year |
| Planned end | Term-limited appointments reaching their end date |

Internal transfers are not exits, but the raw tables record some of them as a termination followed by a
rehire. That is deliberate (see Traps).

## Planted causes of quitting (the truth)

Monthly quit hazard = baseline by tenure × the product of these effects.

| # | Cause | Shape |
| --- | --- | --- |
| 1 | Tenure | Highest in the first two years, falling steadily after |
| 2 | Pay below market for the job family and level | Stronger the further below; strongest in IT |
| 3 | Stuck in level | No effect for three years, then rising |
| 4 | New manager | Raised for six months after a manager change |
| 5 | Manager quality | A hidden trait of each manager, never recorded; shows up only as clustering |
| 6 | Team departures | Raised for three months after a teammate quits |
| 7 | Losing remote work | A return-to-office rule in mid-2023 for three divisions |
| 8 | Outside job market | A calendar effect: surge from mid-2021, peak in 2022, easing through 2024 |

Market pay moves by job family and year; IT market pay jumps in 2021 and 2022, so cause 2 and cause 8 overlap
in time. That is deliberate: the model has to separate them.

## Traps

**Look-alikes that cause nothing**

- Training hours: higher under good managers, so it correlates with staying but has no effect of its own.
- Commute distance: no effect at all.
- Department size: correlated with division, no effect of its own.

**Leakage**

- Performance review missing in the final cycle (people who have given notice skip it).
- Paid-leave balance drawn down in the last two months.
- A benefits end date that is filled in before the termination row appears.

**Labels**

- Transfers recorded as termination plus rehire.
- Some retirements coded as voluntary quits.
- Planned ends that look like quits unless the appointment type is read.

**Planted unfairness**

- One group is promoted slightly more slowly at the same performance rating. Group has no direct effect on
  quitting, but it reaches the hazard through causes 2 and 3. A model that never sees group still scores that
  group as higher risk.

**Mess for the pipeline**

- Effective-dated job rows with late corrections, a department re-code in 2021, duplicate rows from a re-sent
  extract, and pay missing on about 2% of rows.

## What the simulator writes

HR-system-shaped tables, in Parquet:

- `person`: one row per person
- `job_history`: effective-dated rows for department, job, level, pay, manager, FTE and work mode
- `actions`: hires, promotions, transfers, pay changes and terminations with a reason code
- `performance_reviews`, `leave_balances`, `benefits`
- `market_pay`: by job family, level and year

And, kept apart from the above so no model can see it:

- `truth_person_month`: the true monthly probability of each outcome and each cause's contribution
- `truth_params`: every parameter and the random seed

## Calibration targets (public)

The simulator's aggregate rates should land near these, not match them exactly.

- Voluntary turnover (quits, not retirements) for full-time higher-ed staff: about 8 to 9% a year in 2020-21,
  about 12 to 13% in 2021-22, about 14 to 15% at the 2022-23 peak, lower in 2023-24 and roughly level since
  ([CUPA-HR press release, May 2024](https://www.cupahr.org/press-releases/voluntary-turnover-in-the-higher-ed-workforce-is-trending-downward/),
  [CUPA-HR turnover trends](https://cupahr.org/resource/higher-ed-workforce-turnover/))
- Turnover of all kinds, faculty and staff together: about 12% before the pandemic, 16% in 2022-23, 14% in
  2023-24 (same press release)
- Involuntary turnover around 1.5 to 2% a year and retirement around 2% for full-time staff (CUPA-HR turnover
  trends; confirm the survey year before quoting these anywhere public)
- The shape over time, not the level, of the monthly quits rate in state and local government education, which
  is mostly K-12: 0.8% in 2021, 1.0% in 2022, 0.9% in 2023 and 2024, 0.8% in 2025
  ([BLS JOLTS table 22](https://www.bls.gov/news.release/jolts.t22.htm))
- Tenure curves: the group-level exit curves from OPM federal workforce data (see [attrition](attrition.md))

## Modeling plan

- One row per person per month, features as of the start of the month.
- Models: a discrete-time hazard model with splines as the baseline, a Cox model with time-varying features,
  and a gradient-boosted survival model. Quits, retirements and other exits as competing outcomes.
- Splits: train through 2022, test on 2023 and 2024. Then repeat with a random split to show how much it
  flatters the model.
- Scoring: discrimination and calibration over time; recovery of each planted cause against `truth_params`;
  performance with and without the leakage features; risk scores and calibration by group.
- One intervention test: raise pay to market for one job family in the simulator, re-run, and compare the true
  change in quits with what each model predicted.

## Decisions for Ben

- [ ] Staff only, about 12,000 people, 2018 to 2025 monthly: right size and span?
- [ ] The eight planted causes: add, drop or change any?
- [ ] Keep the planted unfairness, and through promotion speed?
- [ ] Where the code lives: a new repo (name?), public from the first commit or private until it works?
- [ ] Python package plus notebooks, with the same tables then loaded into Databricks Free Edition: agreed?
