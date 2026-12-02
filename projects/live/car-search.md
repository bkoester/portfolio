---
title: Car search
bucket: live
status: in-progress
publish: false
visibility: public
repos: [car-search]
papers: []
next: Ben reads the draft and writes "What I'd do differently"; screenshots; settle the repo audit, make it public, then publish
---

# Car search

Can one buyer see every hybrid for sale within 100 miles, with what the government knows about each model year
beside the price? Yes: a tracker built for one real purchase joined dealer and private listings to federal
safety, recall, complaint, fuel-economy and insurance-loss data, ran for nine weeks on a free data tier, and was
archived the day the shopping ended. What it bought was peace of mind more than a better price.

## The problem

A car listing shows price and miles. Whether that model year has a known hybrid-system fault, what owners
complain about, whether the manufacturer has quietly extended a warranty, and whether the price is good for that
exact car are spread across a dozen government and industry sources. No listing site puts them side by side,
and none keeps a car's price history once the ad is gone.

## Data

- **Listings.** Dealer inventory and private-seller ads from the Marketcheck API: price, miles, trim, dealer,
  VIN. New, certified and used hybrids and plug-in hybrids within 100 miles of Ann Arbor.
- **Safety.** NHTSA star ratings, recall counts and owner complaints, with the complaint narratives.
- **Manufacturer bulletins.** Every technical service bulletin, service campaign and warranty extension a
  manufacturer files with NHTSA, from the agency's flat files, 2015 to today.
- **Fuel economy.** EPA mileage, electric range and charge times.
- **Insurance losses.** IIHS-HLDI's published index of what insurers paid out per model against the average.

Everything but the listings is free and needs no key. The listings come from a free tier that allows 500 calls
a month and will not page past 500 rows, and most of the design follows from those two limits.

## Approach

- **Ingest and de-duplicate.** One query per condition and powertrain. Two traps had to be handled: dealer
  groups that list every store's cars nationwide under one Michigan address, and new cars listed under
  placeholder VINs for units still in transit.
- **Never delete.** SQLite, with a price row every time a price changes. A car that leaves the feed is marked
  gone, not removed, so its last asking price and time on the market stay. That is the nearest thing to
  sold-price data a free tier allows.
- **A table, a map and histograms.** A FastAPI back end and a SvelteKit front end. The map colours each car
  against the median of comparable cars (same model family, powertrain, condition and year), so a pin says
  "12% below the median of nine like it".
- **Complaints, digested.** Claude Haiku on Bedrock reads the owner complaints for a model year and returns
  themes with counts, safety-critical reports and questions to ask the dealer. It is told to count honestly
  and add nothing from outside the complaints.
- **Research dossiers.** A Claude Code worker on the [EC2 host](ec2-platform.md), allowed web search and
  page fetches and nothing else, writes a cited dossier for a model year: known problems, hybrid-system
  longevity, what to check at purchase. It is given model-year facts only, never a VIN or a dealer.
- **Shortlist ranking.** Ticked cars are ranked against a preference text that can be edited on the page, with
  a verdict, a score per criterion and a "watch out" for each car.
- **Spending is deliberate.** Every metered or paid action asks for a password and fails closed if none is set.
  Every API call goes in a ledger, and a refresh refuses to start once the month's budget is used.

## Results

Built and used between 3 September and 7 November 2026.

- At retirement the database held marks on 192 cars (stars, notes, rule-outs, ex-rental flags), 19 complaint
  digests, 18 research dossiers and three shortlist rankings.
- About 180 model years were on sale locally at a time. New hybrids alone ran to about 850 listings, well past
  the 500-row limit.
- A refresh of used, certified and private listings cost about 28 of the month's 500 calls; a narrow refresh
  of two models cost about 7.

**What it changed about the purchase**

- **Peace of mind, mostly.** Instinct would have been right for the most part. The car that was bought ranked
  well on the shortlist.
- **One assumption was wrong:** that Ann Arbor would be the most expensive place to buy. There were cheaper
  cars, and perhaps slightly better deals, but they were an hour and a half to two hours away.
- **A feel for the market.** How often the cars of interest come up within an hour's drive, what condition
  they are in, and what there was to like about each.
- **What to ask.** The searches of owner forums and NHTSA records, and the links to vehicle-history reports,
  did not give the whole picture of any one car. They did say what to ask about, recalls above all, and they
  ruled out makes and models whose known problems were already showing in the price.
- **A shared notebook.** Being able to flag cars, comment on them and pass notes around the family was used
  throughout.
- **More deliberation, not less.** The decision probably took longer with the tool than without it, and that
  was worth it.

## Running it

- **The schedule ate the budget.** A refresh every two days used about 400 of the 500 monthly calls on its own.
  It was removed; every refresh became a button press with a password.
- **The row ceiling.** When a query passes 500 rows the sweep splits it by make, then model, then year, using
  the counts the first page already returned, so a split costs one extra call.
- **Missing is not bad.** An early shortlist packet read an unset accident flag as a branded title. Absent data
  is now passed as "not reported".
- **History that would have vanished.** The provider returns whatever is in its index today, and old records
  age out. Per-car market history is merged into what is held, never replaced.
- **A model that talks before it writes.** The research worker sometimes narrated before the dossier began;
  everything before the first heading is dropped.
- **Retired on purpose.** When the shopping ended the app came off the host the same day. The repo keeps the
  host configuration and a restore runbook, and a final database snapshot went to S3, so it can come back in
  about half an hour.

## Code

- car-search (private and archived; to be made public): ingestion, enrichment, the complaint digests, the
  research and ranking workers, the API and the front end

## What I'd do differently

<!-- Ben: this section is yours. The stub below is built only from what you said; rewrite it in your own words, then delete this line. -->

- Research the sale, not only the car. The tool covered the car's history and the market, but nothing in it
  prepared for the dealer's hard sell of extended warranties once the car and the price were settled. Next
  time it would gather what is known about each dealer's warranty and add-on pitch before the visit.

## To resolve

- [ ] Ben: read the draft, then say publish
- [x] What the tool changed about the purchase: written from Ben's account (2026-11-30). The car itself is
      not named
- [ ] Ben: rewrite "What I'd do differently" in your own words. The stub holds only your warranty point; the
      earlier guess about deciding the refresh budget first was cut because it came from the commit history,
      not from you. Add it back if it is true
- [ ] Before the repo goes public (audit 2026-12-02; no keys or tokens in any file version):
  - [ ] S3 bucket name (`ARCHIVED.md`, `deploy/scripts/car-search-backup.sh`) and laptop paths (`CLAUDE.md`,
        `ARCHIVED.md`) are still in the current files, not scrubbed
  - [ ] `CAR_SEARCH_ZIP` defaults to a home zip code in `src/car_search/fetch.py`
  - [ ] 30 of 35 commits carry the U-M email as author, 5 the personal one; going public shows both
  - [ ] `docs/car-search-dealer-websites.*`: 431 dealer names, towns and websites (no phones or emails), plus
        three private-seller rows with a town each. Keep, trim the private rows, or drop
  - [ ] Then flip it (archived: if GitHub won't change visibility while archived, unarchive, flip, re-archive)
- [ ] Screenshots, which need the app running from the snapshot: the price map, the expanded row with the
      bulletins and complaint digest, a research dossier, a shortlist ranking, and the plots page
- [ ] Counts in Results come from ARCHIVED.md and the README, not from the database snapshot. Tighten them if
      the snapshot is opened
