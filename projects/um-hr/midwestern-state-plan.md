---
title: Midwestern State build plan
bucket: um-hr
status: in-progress
publish: false
visibility: description-only
repos: []
papers: []
next: Ben settles the five decisions in "Decisions before any code"
---

# Midwestern State build plan

Draft, 2026-11-29. No code exists yet. This is the order of work for the public attrition parallel: a fictional
university workforce, a pipeline that cleans it, and a model scored against a known truth. What gets simulated
is in the [simulator spec](midwestern-state-spec.md); this file is how it gets built.

It feeds three case studies: [attrition modeling](attrition.md), the
[Databricks pipeline](databricks-medallion.md) and the [catalogue](data-catalogue.md).

## What it has to show

1. **HR data handled the way HR data really arrives**: effective-dated job rows, late corrections, exits that
   are not exits. This is the part most public attrition demos skip.
2. **A model checked against the truth**: which planted causes it recovers, what fools it, and what happens
   when a policy changes.
3. **A pipeline someone else could run**: layered tables, tests, code in GitHub, on a free workspace.

## Where each kind of realism comes from

| Layer | Source | Rule |
| --- | --- | --- |
| Table structure: keys, effective dating, action and reason codes, service dates | The HR system vendor's public documentation | Vendor-delivered structure only; nothing from a local customization |
| Craft: late corrections, same-day sequences, transfers that look like exits | Ben's experience | Kept only if an analyst at another university on the same product would recognize it |
| Numbers and code values: rates, pay bands, job codes, department lists | Public data (federal workforce files, CUPA-HR, BLS) or invented | Never taken from a U-M query result, table or report, even by eye |
| Causes of leaving | Ben's stated assumptions, written down before any model is fit | Published with the data as the answer key |

Working rules, on top of this repo's ground rules:

- Personal laptop, personal time, personal Databricks Free Edition account. Nothing runs in a work workspace.
- No U-M data dictionary, table definition, code list or sample row is pasted into a chat, a notebook or a repo.
- The schema is drafted from the vendor's public documentation first, then Ben corrects it from memory in
  general terms. Knowledge flows in that direction only.
- Every parameter has a line saying where it came from: a public source with a link, or "assumed".

## Decisions before any code

- [ ] **Table and column names.** Vendor-standard names (recognizable to anyone who has worked on the product,
  cited to public documentation) or generic renamed ones (more cautious, since the vendor's names are also the
  names in Ben's source system at work). Claude's suggestion: vendor names, structure only.
- [ ] **Scope.** Staff only, about 12,000 people, 2018 to 2025 monthly (from the spec).
- [ ] **The planted causes.** Accept, drop or change the eight in the spec. These must be Ben's own.
- [ ] **Planted unfairness.** Keep it, and through slower promotion?
- [ ] **Repository.** A new repo (suggested name `midwestern-state`), public from the first commit or private
  until phase 5. Ben creates it; Claude cannot.

## Phases

Each phase ends with something that can be checked. Nothing in a later phase starts until the one before it
passes its check.

### Phase 0: Setup

- Settle the decisions above.
- Create the repo with secret scanning and the same commit hooks as the other repos.
- Confirm what Free Edition allows: compute, storage, scheduled jobs, and whether it can reach the federal
  data API.
- **Done when:** an empty repo exists with a README stating the ground rules, and the Free Edition limits are
  written down.

### Phase 1: Schema, on paper

- Draft the tables from the vendor's public documentation: person, employment with service dates,
  effective-dated job history, job code and department setup tables, action and reason codes, pay, reviews,
  leave, benefits.
- For each table: keys, how effective dating and same-day sequence work, which fields can be corrected after
  the fact, and the mistakes people make reading it.
- Invent the code values: job codes, departments, reason codes.
- Ben marks it up.
- **Done when:** a schema document Ben has signed off, and a list of "this is how it really behaves" notes
  that each pass the another-university test.

### Phase 2: Public calibration data

The first real pipeline, on real public data, before the simulator exists.

- Land the federal monthly employment, accession and separation files as raw tables.
- Clean and conform them: redacted values, code-and-label pairs, revised monthly releases.
- Build exit curves: separations by years of service over headcount at the same tenure, by occupation, grade
  and age bracket, split by reason (quit, retirement, other).
- Record the CUPA-HR and BLS figures as a small targets table with links.
- **Done when:** the exit curves are plotted, the 2025 outlier is handled on purpose, and the targets table
  is in the repo. This phase alone is enough for a first version of the pipeline case study.

### Phase 3: Simulator, in three steps

- **3a, skeleton.** Divisions, departments, managers, job codes, people. A monthly loop with hiring and a quit
  rate that depends on tenure only. Writes the schema from phase 1. Check: headcount stays level, tenure mix
  settles, yearly quit rate lands near the targets.
- **3b, causes.** The planted causes, retirement and involuntary exit as competing outcomes, market pay, the
  2023 return-to-office rule, and the truth tables. Check: each cause shows up in the truth tables at the
  size it was set to, and switching one off changes the quit rate by the expected amount.
- **3c, mess.** Late corrections, duplicate rows, the department re-code, missing pay, the leakage fields,
  transfers recorded as exit plus rehire, miscoded retirements. Check: a clean copy and a messy copy of the
  same workforce exist, and the mess can be counted.
- Same seed, same output, every time.
- **Done when:** one command produces the full set of tables plus the truth tables, and the checks above run
  as tests.

### Phase 4: Pipeline on the simulated tables

- **Bronze:** the raw extracts as delivered, mess included.
- **Silver:** the row in force on a given date, same-day sequences resolved, corrections applied, duplicates
  dropped, transfers re-joined, service dates derived, exits relabelled. Then one row per person per month.
- **Gold:** model features as of the start of each month, exit labels, and headcount and turnover metrics.
- Tests on every silver rule, run against the clean copy from 3c as the answer.
- Dev and test schemas; deployed as a Databricks bundle from GitHub.
- **Done when:** silver rebuilt from the messy copy matches the clean copy within a stated tolerance, and the
  mismatches that remain are explained.

### Phase 5: Models

- A yes/no classifier with a random split, as the naive version to beat.
- Time-to-exit models with quits, retirements and other exits as competing outcomes, trained through 2022 and
  tested on 2023 and 2024.
- Four checks, each against the truth tables: which causes are recovered and which look-alikes are mistaken
  for causes; how much the leakage fields inflate the score; risk and calibration by group; and one policy
  test (raise pay to market for one job family, re-run the simulator, compare with what the model predicted).
- **Done when:** each check has one chart and one paragraph, including the ones where the model fails.

### Phase 6: Write-up

- Three case studies in this repo: attrition, pipeline, catalogue. Each follows the case-study template.
- A short "what a risk score is for" section: fix causes across groups, never rank individuals.
- Published to the site only when Ben says so, one at a time.

## Order and dependencies

```mermaid
flowchart TD
    P0[0 Setup and decisions] --> P1[1 Schema on paper]
    P0 --> P2[2 Public calibration data]
    P1 --> P3[3 Simulator]
    P2 --> P3
    P3 --> P4[4 Pipeline]
    P4 --> P5[5 Models]
    P5 --> P6[6 Write-up]
    P2 -.-> P6
```

Phases 1 and 2 can run side by side: 1 needs Ben's review, 2 does not.

## Who does what

| Work | Ben | Claude |
| --- | --- | --- |
| Decisions, causes, sign-off on schema and assumptions | Decides | Drafts options |
| Schema from public documentation | Corrects from experience | Drafts |
| Federal data pipeline, simulator, tests | Reviews, runs in his own workspace | Writes |
| Running anything on Databricks | Runs it (Claude's sandbox cannot reach the workspace) | Writes the bundle and notebooks |
| Case studies | Edits, approves publishing | Drafts |

## Risks

- **Drifting toward U-M.** The longer this runs, the more tempting it is to "fix" a number so it looks like
  home. The source-per-parameter rule is the guard; a parameter with no public source is labelled assumed.
- **A model graded on its own homework.** Recovering causes you planted proves little alone. The hidden
  manager trait, the look-alikes, the policy test and the real federal curves are what make it a fair test.
- **Too clean to be believed.** Phase 3c exists for this; the mess is specified, not improvised.
- **Scope.** Three case studies hang off this. Phase 2 and phase 3a are each useful if everything after them
  slips.
- **Free Edition limits.** Unknown until phase 0. Fallback: generate and land files on the personal EC2 host,
  keep only the tables in Databricks.

## Open questions

- Does the simulator need faculty later, or is staff-only the permanent scope?
- One repo for simulator, pipeline and models, or the simulator alone so others can reuse it?
- Is the simulated dataset itself published (for example as a release download), and under what licence?
