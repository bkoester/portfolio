---
title: WCC pathfinder
bucket: live
status: in-progress
publish: false
visibility: public
repos: [wcc-pathfinder]
papers: []
next: Ben reads the draft, then runs one worked path on the host so Results has a real example
---

# WCC pathfinder

Which courses actually count, and what does it actually cost, to start at Washtenaw Community College and
finish at a Michigan university? A tool that puts all 141 WCC programs against the official transfer
evaluations of eight universities, course by course, and prices the two-plus-two path beside four years at the
university.

## The problem

Starting at a community college saves money only if the credits transfer, and into the major, not as loose
electives. The answer exists, but in pieces: every university keeps its own lookup tool, in its own format, and
none of them starts from "here is the associate degree I am taking". A family comparing three universities has
to look up sixty courses three times.

## Data

All public, and only College Scorecard has a documented API.

- **The WCC catalog**, 2026-27 edition: 84 subjects, 1,170 courses and 141 programs with their required
  courses, semester plans and electives. 1,062 of the courses link to a master syllabus.
- **Official transfer evaluations** from eight universities: U-M Ann Arbor, Eastern Michigan, Michigan State,
  Central Michigan, Grand Valley State, Wayne State, Western Michigan and Oakland. Between 859 and about 3,600
  rows a school, each saying what a WCC course becomes there.
- **MiTransfer Pathways**, the statewide agreements for ten majors, read from each university's own published
  worksheet.
- **Costs** from the College Scorecard for each university (2025-26), and WCC's per-credit rates.

## Approach

- **One file per university.** A school is a YAML file naming its sources. Adding one needs no code unless
  it publishes in a format nobody else uses.
- **An adapter per format, one output.** JSON endpoints behind three of the lookup tools, a CSV download, an
  XML file, HTML tables, PDF worksheets, and two tools that only answer a real browser session and are walked
  once with Playwright. Every adapter emits the same record: this WCC course, that receiving course, and what
  kind of credit.
- **Four kinds of credit.** A specific course, credit in a department with no specific course, general
  elective credit, or nothing. The difference between the first and the rest is the whole question, and most
  lookup tools bury it in a course number like "1XX".
- **Best evidence wins.** Where sources disagree, one evaluation is kept per course and university, ranked: a
  hand-checked entry, then the official database, then a transfer guide, then a pathway worksheet. Anything
  inferred carries a confidence below 1 and is drawn differently from anything official.
- **The matrix.** Pick a WCC program and get its courses down the side and the universities across the top,
  with a scorecard per university of how many courses come across as what.
- **The cost model.** Semesters at WCC, then years at the university, living at home, on campus or off, with
  inflation; set beside going straight to the university for all four years. Pure functions, with tests.
- **A shortlist.** A private profile narrows the page to a student's likely programs and majors once the
  general picture exists.
- **Everything is cached.** Raw pages are kept, so a re-run needs no network, and the page shows when each
  source was last fetched.

It runs on the [EC2 host](ec2-platform.md), and the same container runs on a laptop.

## Results

- The matrix is filled for all eight universities: every WCC program against every school's own evaluations.
- U-M's lookup returned 891 evaluations of WCC courses, and 751 of them are departmental credit, not a named
  course. All of them are evaluations by one college of the university; Engineering keeps its own list.
- Of the ten statewide pathways, U-M Ann Arbor has signed two (Psychology and Social Work); Eastern Michigan
  has signed all ten.

Open question: one worked path. A named WCC degree into a named major at two or three of these universities,
with the courses that count and the dollars saved, is the result this page should lead with. It needs the
fetched data, which is on the host and not in the repo.

## Running it

- **Counting the same thing three times.** The first scrape reported 168 subjects and 357 programs. The index
  page lists each link under several tabs; the real numbers are 84 and 141.
- **The wrong school's costs.** The ID first used for WCC in the federal data was Wayne State's.
- **Two page layouts in one catalog.** Certificates list courses in one kind of table and degrees in a
  semester grid, with a part-time copy of the same grid to skip.
- **Courses that programs require but the catalog does not list.** Two of them.
- **Terms of use.** One statewide site bundles every school's pathway worksheet into single files, and its
  terms forbid downloading them. The tool reads each university's own copy instead, which is slower and
  leaves two schools to be saved by hand.
- **A library that broke on one kind of processor.** The same pyarrow release that took down the
  [solar pipeline](solar.md) is pinned here for the same reason.

## Code

- wcc-pathfinder (private until this case study is finished): the adapters, the merge and cost models, the
  API, the page and 33 tests

## What I'd do differently

- Save the normalised data with the code. The fetched tables are small, and without them nobody can open the
  page, or check a number in this write-up, without repeating every fetch.

## To resolve

- [ ] Ben: read the draft
- [ ] One worked path for Results. On the host: pick a program, open its matrix for two or three universities
      and note courses by kind of credit; then `pathfinder cost <university> --living home` for each
- [ ] Ben: decide how much the public page says about fetching. Two of the lookup tools refuse scripts and
      were read through a real browser session; the catalog site needs a browser's user-agent. The draft says
      only that two tools "only answer a real browser session"
- [ ] Ben: check "What I'd do differently"; it is a guess
- [ ] The U-M figures in Results (891 rows, 751 departmental) are from the repo's notes of October 2026, not
      re-counted
- [ ] Keep the student profile, and whose shortlist it is, off the page
- [ ] Make the repo public
