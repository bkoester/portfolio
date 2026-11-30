---
title: College scraper
bucket: live
status: done
publish: false
visibility: public
repos: [college-scraper]
papers: []
next: Shelved (Ben, 2026-11-29): no results to report, not worth a case study
---

# College scraper

Shelved on 2026-11-29. Ben's call: with no record of runs or accuracy it is not worth a case study. The repo is
left as it is.

An agent that reads university websites and pulls out structured facts, using a local language model (Ollama) to
decide where to go and Microsoft's Playwright MCP server to drive the browser.

## Approach

Config-driven targets; robots.txt checks; IPEDS and Wikipedia as supporting sources; results as JSON with
confidence scores; optional Excel input and output; Docker Compose for the model and browser.

## Results

Open question: which schools it was run on, and how accurate the extracted fields were.

## Code

- [college-scraper](https://github.com/bkoester/college-scraper)

## To resolve

- [ ] Fold ARCHITECTURE, QUICKSTART, TESTING and the other setup docs into one README
- [ ] Add one example run with output
