# US Cell Phone Carriers and MVNOs: Host Network and Shutdown Status

Two open datasets from [BestCellular.com](https://bestcellular.com/), a free reference for US carrier account numbers, transfer PINs and port-out steps. Managed by M. Curtis McCoy, Director of Marketing, BestCellular.com.

| Dataset | File | Rows | Cite this DOI |
|---|---|---|---|
| US cell phone carriers and MVNOs, with host network | `bestcellular-us-carriers-mvnos-2026-11-27.csv` | 317 | [10.5281/zenodo.24614145](https://doi.org/10.5281/zenodo.24614145) |
| US wireless carriers that shut down | `bestcellular-us-carriers-that-shut-down-2026-11-27.csv` | 165 | [10.5281/zenodo.24618486](https://doi.org/10.5281/zenodo.24618486) |

This repository mirrors the Zenodo records. Zenodo is the citable record. The live, maintained versions are https://BestCellular.com/data/ and https://BestCellular.com/carriers-that-shut-down/

Also on Hugging Face: https://huggingface.co/datasets/MCurtisMcCoy/us-cell-phone-carriers

## Snapshot (November 27, 2026)

- 317 US carriers and phone-service brands: 300 mobile, 12 wireline, 5 internet calling (VoIP).
- 152 still operate. 165 no longer operate (shut down, merged, acquired or renamed).
- Host network across all 317 records: Verizon 47, T-Mobile 50, AT&T 43, own network 58, more than one 35, Sprint (retired) 20, not confirmed 64.

Field definitions and method: [README-carriers.md](README-carriers.md) and [README-carriers-that-shut-down.md](README-carriers-that-shut-down.md).

## Load the data

Each CSV starts with six lines that begin with `#` (source, license and verification notes). No data field contains `#`.

```python
import pandas as pd

carriers = pd.read_csv("bestcellular-us-carriers-mvnos-2026-11-27.csv", comment="#")
shut_down = pd.read_csv("bestcellular-us-carriers-that-shut-down-2026-11-27.csv", comment="#")
```

```r
carriers <- read.csv("bestcellular-us-carriers-mvnos-2026-11-27.csv", comment.char = "#")
```

## How to cite

BestCellular.com (2026). *List of US Cell Phone Carriers and MVNOs: Host Network and Shutdown Status* (Version 2026-11-27.3) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24614145

BestCellular.com (2026). *US Wireless Carriers That Shut Down: Dates, What Happened and Where Customers Went* (Version 2026-11-27) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24618486

GitHub's "Cite this repository" button uses [CITATION.cff](CITATION.cff).

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit BestCellular.com and link to https://BestCellular.com/data/ or the DOI.

## Updates

New snapshots are published on Zenodo first, as new versions under the same DOIs above, then mirrored here. Corrections: open an issue with a source link.
