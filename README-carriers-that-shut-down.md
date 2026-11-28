# US Wireless Carriers That Shut Down: Dates, What Happened and Where Customers Went

- Publisher: BestCellular.com, operated by Assertive Holdings, LLC
- Managed by: M. Curtis McCoy, Director of Marketing, BestCellular.com
- Snapshot: 2026-11-27 (records last verified 2026-11-15)
- DOI (this version): https://doi.org/10.5281/zenodo.24618487
- DOI (all versions): https://doi.org/10.5281/zenodo.24618486
- Live, maintained version: https://BestCellular.com/carriers-that-shut-down/
- Companion dataset (all US carriers with host networks): https://doi.org/10.5281/zenodo.24614145
- License: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)

## What this is

165 US wireless carriers, MVNOs and phone-service brands that no longer operate, with when each one ended, what happened to it and where its customers went. BestCellular.com is a free reference for US carrier account numbers, transfer PINs and port-out steps. It is not a carrier and sells no wireless service.

## Snapshot counts

- 165 brands: 159 mobile, 5 wireline, 1 internet calling (VoIP).
- 145 have a documented end: shut down, merged, acquired or renamed. 20 appear shut down: they no longer sell or activate service, and no end date is published.
- 124 records name an end year, from 2000 to 2026: 11 in the 2000s, 79 in the 2010s, 34 since 2020. 2017 has the most, with 13.

## File

bestcellular-us-carriers-that-shut-down-2026-11-27.csv: 165 records, 10 columns, UTF-8, CRLF line endings. The first six lines start with # and hold source, license and verification notes. Skip them when loading, for example pandas.read_csv(path, comment="#"). No data field contains #.

## Fields

| Field | Meaning |
|---|---|
| provider | Brand name |
| slug | Record ID, also the page path on BestCellular.com |
| url | The brand's page on BestCellular.com |
| type | mobile, wireline or voip |
| status | ended (shut down, merged, acquired or renamed) or appears shut down (no longer sells or activates service; no end date published) |
| when | The end date exactly as published, for example "May 2014", "Date not published" |
| end_year | The year from "when", filled only when "when" names one year; blank otherwise |
| what_happened | What happened to the brand |
| where_customers_went | Where its customers went |
| verified | Verification date (2026-11-15 for every record in this snapshot) |

## How a shutdown is confirmed

Every candidate is tested against one question: is the brand itself what ended, or did something happen to a network it used? Brands that are still operating are left out, and so are brands whose only available wording is speculative.

## How to credit

BestCellular.com. (2026). US Wireless Carriers That Shut Down: Dates, What Happened and Where Customers Went (Version 2026-11-27) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24618487

## Corrections

https://BestCellular.com/contact/
