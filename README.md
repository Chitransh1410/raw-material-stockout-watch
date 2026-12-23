# Raw Material Stock-out Watch — which materials run out before the next PO lands

> A one-page early-warning report: stock-out date vs next PO ETA for every raw material, late POs, and the data problems that hide them.

**Live demo (synthetic data):** https://chitransh1410.github.io/raw-material-stockout-watch/

![Stock-out & late PO watch](docs/images/app.png)

## The business problem

Stock and purchase-order data were split across ERP tables. A material could be on track to run out in three days while its only PO was already a month late, and nobody would see it until the line stopped. During a regional supply disruption this was a business-continuity risk, not just a reporting gap.

## Who uses it

- **Procurement**: expedite or re-source
- **Planning / production**: what is about to stop a line
- **Management**: exposure at a glance

## Use case: how it works day to day

1. The report rebuilds from the latest ERP sync (pending vendor POs and stock summary).
2. Stock-out date = stock ÷ average daily consumption, compared with the next PO's revised ETA.
3. Sections, in priority order: *Due today, must land*, *Runs out before next PO* (with the gap in days), *Covered only by a late PO*, and *All late POs* (filter by how late).
4. Procurement works down the list. "What changed since last time" and "Data that still looks wrong" keep the source clean.

## What I built

- Stock-out and gap logic per item, late-PO ageing buckets, change tracking vs the previous snapshot
- Data-quality checks: duplicate PO lines, missing price decimals, ETA before PO date, very old open lines, two codes for one material

## Architecture

![Architecture](docs/images/architecture.png)

## How I delivered it (FDE approach)

- This grew out of a raw-material dashboard I started on my own initiative, which consolidated stock data that had been split across several sources
- That visibility let the business reorder early and secure about **3 months of raw-material cover ahead of a regional supply disruption**, so finished goods kept shipping

## Outcome

- Early reorders and expediting based on dates rather than gut feel
- The ERP data itself got cleaner because the errors were listed every time the report ran

## Tech stack

Python (ERP extracts) · static HTML report

## Run it

Open `index.html` in a browser.

## About the data

Built for and used inside a mid-size manufacturer in the GCC. **Everything shown is demo data.** Companies, people, products, item codes and every figure are generated from scratch.

## Author

**Chitransh Meena** — Data Analyst working as a forward-deployed builder inside a manufacturing business: sitting with the people who run sales, the plant, procurement and finance, then shipping the tool that fixes their problem.

[GitHub](https://github.com/Chitransh1410) · [LinkedIn](https://www.linkedin.com/in/chitransh141) · [Portfolio](https://chitransh1410.github.io)
