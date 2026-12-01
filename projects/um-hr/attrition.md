---
title: Attrition modeling
bucket: um-hr
status: in-progress
visibility: description-only
repos: [midwestern-state-hr-simulator]
papers: []
next: Simulator phase 3b step 5, involuntary exits, second appointments and paid leave, then the review, training, leave and benefits tables (all eight causes are built)
---

# Attrition modeling

## How to describe it publicly

Built an employee attrition model for a large university workforce.

## Public parallel: Midwestern State

A fictional university whose workforce is simulated from stated assumptions, with known true drivers of exit.
The same simulated workforce also feeds the [Databricks pipeline](databricks-medallion.md) and the
[catalogue](data-catalogue.md).

The case study shows:

- the model recovering the true drivers, or failing to
- leakage traps, such as features that exist only because someone already gave notice
- why time-to-exit (survival) framing beats a yes/no classifier
- fairness checks across groups
- what HR should and shouldn't do with a risk score: fix systemic causes, never target individuals

## Data for the parallel

Hand-built simulator: departments, job families, tenure, pay against market, time since promotion, manager
changes. Rates and tenure curves tuned to public sources:

- [OPM Federal Workforce Data](https://data.opm.gov/explore-data/data/data-downloads): record-level monthly
  separations and accessions
- BLS JOLTS quit rates by industry
- CUPA-HR higher-ed turnover surveys (voluntary, involuntary and retirement rates by staff category)

Builds on [SSU](../past/synthetic-transcripts.md), the earlier synthetic-transcript generator.

## Federal workforce data: what it holds (checked 2026-11-09)

OPM's [Federal Workforce Data](https://data.opm.gov/) publishes three record-level monthly files from EHRI:
employment (month-end snapshot, about 2.1M rows), accessions and separations. The new format runs from about
2021, monthly, through a free Parquet API with no key; older FedScope files go back to 1998 (headcount) and
FY2005 (separations). Fields: agency and sub-agency, occupation, grade and pay plan, salary, age bracket,
education, years of service, supervisory status, appointment type, work schedule, duty station; separations add
a reason code (quit, retirement, RIF, termination, transfer) and a deferred-resignation flag.

Limits that shape the plan:

- **No person ID.** Records can't be linked across months, so no person-level attrition model from this data.
- **No sex, race, ethnicity or disability** (removed under 2025 executive orders); fairness checks only by age
  bracket and education.
- Some pay and about half of duty-station state values redacted; USPS and intelligence agencies excluded.
- 2025 is an outlier (about 125,000 separations in September 2025 against a typical 20,000 a month).

So the two datasets split the work:

- **Federal data**: the medallion pipeline, and group-level exit curves. Separations by years of service
  divided by headcount at the same tenure gives real hazard curves by agency, occupation, grade and age bracket,
  split by reason.
- **Midwestern State**: person-level prediction, planted causes, leakage traps and fairness checks.

## To resolve

Plan and spec live in the simulator repo (private until alpha): [plan](https://github.com/bkoester/midwestern-state-hr-simulator/blob/main/docs/plan.md),
[spec](https://github.com/bkoester/midwestern-state-hr-simulator/blob/main/docs/spec.md). Decided 2026-11-29 and 2026-11-30: vendor-standard table names; 40,000 people by the end of 2025, growing about 1% a year
(about 70% staff, 15% faculty, 15% temporary; causes and prediction tasks on regular staff); departments
drift at their own rates; a hidden warm-up from about 1970 and an HR system go-live in 2000; window
2018 to 2025; eight planted causes with no promise of recovery; a COVID dip and
recovery; 14% quit rate; 20 job families with 5 to 20 job codes each; faculty, staff and temporary job types; 2% of
people with a second appointment; planted unfairness kept; local first with
a Databricks version. Purpose in order: a place to prove ML, text-to-SQL later, cause recovery for researchers.

- [x] Simulator spec and build plan (in the simulator repo)
- [x] Schema signed off for now (2026-11-29); schema file and setup-table generators written
- [x] Simulator: people and the monthly clock (2026-11-30)
- [x] Simulator: reality checks and a report page written by every build (2026-11-30)
- [x] Simulator: the fourteen faults the report found are fixed and tracked in a gap register the build writes (2026-11-30); the seven choices made while fixing them are settled (merit increases changed to 2 to 3% a year)
- [x] Simulator, causes step 1: the cause frame, the per-person monthly answer key, the COVID calendar on quitting and hiring (2026-11-30)
- [x] Simulator, causes step 2: promotion along career tracks, stuck in grade, and the planted unfairness (one group promoted more slowly), each recovered from the answer key by the build report (2026-11-30)
- [x] Simulator, causes step 3: managers and teams, with a new manager, the manager's hidden trait and teammates quitting as causes; the build rebuilds two of them from the job table and matches the answer key (2026-11-30)
- [x] Simulator, causes step 4: market pay and work mode, with pay below market and losing remote work as causes; all eight causes built and each recovered by the build (2026-11-30)
- [x] Simulator: a table of every department's target and headcount by month, and a standing check that none runs away from its target (2026-11-30)
- [ ] Simulator, step 5: involuntary exits, second jobs, leave; then the review, training, leave and benefits tables
- [ ] Simulator: the mess and the traps
- [ ] Group-level exit curves on the federal data (tenure hazard by agency, occupation, grade; quits vs retirements)
- [ ] Pipeline in PySpark (decided) and models, locally, then the Databricks version
- [ ] Write the case study
