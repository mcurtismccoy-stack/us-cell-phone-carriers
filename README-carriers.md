# List of US Cell Phone Carriers and MVNOs: Host Network and Shutdown Status

- Publisher: BestCellular.com, operated by Assertive Holdings, LLC
- Managed by: M. Curtis McCoy, Director of Marketing, BestCellular.com
- Version: 2026-11-27.3 (snapshot 2026-11-27)
- DOI (this version): https://doi.org/10.5281/zenodo.24619104
- DOI (all versions): https://doi.org/10.5281/zenodo.24614145
- Live, maintained version: https://BestCellular.com/data/
- Companion dataset (carriers that shut down): https://doi.org/10.5281/zenodo.24618486
- License: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)

## What this is

A list of US cell phone carriers, MVNOs and phone-service brands, each mapped to the network that carries its calls (its host network), with a flag for brands that no longer operate. BestCellular.com is a free reference for US carrier account numbers, transfer PINs and port-out steps. It is not a carrier and sells no wireless service.

## What changed in this version

The README only. The data file is byte-identical to version 2026-11-27.2 (same MD5, 240f19c3cf33db7807272e90f0d0d03f). The File section now states the line endings correctly: the six # lines end in CRLF, and the header row and all 317 data rows end in LF. Version 2026-11-27.2 said the whole file used CRLF.

## What changed in version 2026-11-27.2

22 shut-down brands were corrected:

- 20 brands that ran on Sprint's network, which T-Mobile retired in 2022 (3G on March 31, LTE on June 30), now read "Sprint (retired)". Sixteen were blank in version 2026-11-27. Four read T-Mobile: Disney Mobile, Mobile ESPN, Sprint Postpaid and Sprint Prepaid.
- Nextel (its own iDEN network) and Clearwire (its own WiMAX network) now read "Own network" instead of T-Mobile.
- verified now reads 2026-11-27 for every record (this release's date).

## Snapshot counts

- 317 US carriers and phone-service brands: 300 mobile, 12 wireline, 5 internet calling (VoIP).
- 152 still operate. 165 no longer operate (shut down, merged, acquired or renamed). Their records stay in the file so the names still resolve.
- Host network across all 317 records: Verizon 47, T-Mobile 50, AT&T 43, own network 58, more than one 35, Sprint (retired) 20, not confirmed 64.
- Of the 141 operating mobile carriers: 29 run on T-Mobile, 27 on Verizon, 21 on AT&T, 33 on their own networks, 17 on more than one network. 14 do not publish which network they use.

## File

bestcellular-us-carriers-mvnos-2026-11-27.csv: 317 records, 8 columns, UTF-8. The six # lines end in CRLF; the header row and the 317 data rows end in LF. Common CSV readers, including pandas, R and Excel, accept both. The first six lines start with # and hold source, license and verification notes. Skip them when loading, for example pandas.read_csv(path, comment="#"). No data field contains #.

## Fields

| Field | Meaning |
|---|---|
| provider | Brand name |
| slug | Record ID, also the page path on BestCellular.com |
| url | The record's page on BestCellular.com |
| host_network | Verizon, T-Mobile, AT&T, Own network, More than one, Sprint (retired), or blank when not confirmed |
| type | mobile, wireline or voip |
| status | confirmed or not confirmed (whether the host network is confirmed) |
| defunct | yes if the provider no longer operates, blank if it still does |
| verified | The date this dataset release was generated |

"Sprint (retired)" appears only on shut-down brands.

## How a host network is recorded

Only when the provider states it, or a public record such as a regulatory filing or a carrier announcement shows it. "Sprint (retired)" also needs two independent sources. Without that evidence the field stays blank and status reads "not confirmed". BestCellular.com does not guess.

## Coverage

Consumer-facing brands a person can port a phone number away from. It is not the full list of FCC filers.

## How to credit

BestCellular.com. (2026). List of US Cell Phone Carriers and MVNOs: Host Network and Shutdown Status (Version 2026-11-27.2) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24618934

## Corrections

https://BestCellular.com/contact/
