# Data Cleaning & Enrichment Automation

**Author:** Muhammad Umer
**Status:** Working tool with tests.

## Problem
Business CSVs arrive messy: duplicates, broken emails, inconsistent phone
formats, missing fields. Cleaning them by hand wastes hours and introduces
errors.

## Features
- Deduplication and normalization of names, emails, phones, URLs
- Invalid/missing field detection with a JSON quality report
- Optional enrichment of missing fields from each row's own public website
- Clean CSV output, original file untouched

## Tech
Python, csv/json standard library, requests.

## Run
```bash
pip install -r requirements.txt
# see usage examples below
```

## Honest status
Working and tested on sample datasets. Enrichment uses only the row's own
public website.

---

# Data Entry / Cleaning / Enrichment Tool
Messy CSV -> clean CSV + JSON report. Dedupes, normalizes
names/emails/phones/URLs, flags invalid/missing, optionally fills
missing fields from each row's own public website.

```bash
cd ~/workspace/scraper-v3
.venv/bin/python -m agency_scraper.gigs.data_clean \
  --input messy.csv --out output/clean.csv --report output/clean-report.json
# with enrichment from public websites
.venv/bin/python -m agency_scraper.gigs.data_clean \
  --input messy.csv --enrich --out output/clean.csv
```
Accepted headers (any case): company/business, name/contact/founder,
email, phone/mobile, website/url/domain, location/city, niche/industry,
role/title. Output: Company, Name, Role, Email, Phone, Website,
Location, Niche, Flags.

## Completeness gate (2026-12-11)
Only complete rows ship: every required field present and valid
(email/phone/URL/price/date formats checked). Missing fields are
enriched from other public pages of the same site first; rows still
incomplete are excluded from the output/sample, flagged with their
missing fields in `<stem>-incomplete.csv`, and never counted.
`<stem>-completeness.json` reports total/complete/excluded and
missing count + rate per field.
