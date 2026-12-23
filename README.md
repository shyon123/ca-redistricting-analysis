# California Redistricting and AB 604

How would the 2024 presidential vote have fallen under California's new congressional map? This project
re-runs the vote on the AB 604 map (adopted through Prop 50) and compares its partisan advantage with the
map used in 2024.

| | 2024 map | AB 604 map |
|---|---|---|
| Districts carried by Democrats (of 52) | 41 | 47 |
| Efficiency gap (positive favors Democrats) | 6.9% | 19.6% |
| Mean-median score (positive favors Democrats) | 0.95 points | -2.79 points |

| 2024 map | AB 604 map |
|---|---|
| ![2024 map, districts colored by presidential winner](figures/map-2024.png) | ![AB 604 map, districts colored by estimated presidential winner](figures/map-ab604.png) |

## Method

1. Clean the precinct-level results: handle masked counts, drop empty precincts, and check House totals
   against the official results.
2. Measure partisan advantage under the 2024 map using the two-party presidential vote.
3. Split each precinct's votes across its census blocks by share of registered voters, then add the blocks up
   into the AB 604 districts.

**Limitations.** This uses presidential votes, not House votes, so it ignores candidates and incumbency. It
assumes every block votes like its precinct. Masked precincts and Madera County are incomplete.

## Read the report

The full dashboard is [`index.html`](index.html). GitHub shows its source rather than the page, so download it
and open it in a browser. The code is in [`index.qmd`](index.qmd).

## Reproduce it

You need R, [Quarto](https://quarto.org), and the `tidyverse`, `readxl`, and `sf` packages. The source data
isn't included. Download it into `data/` with these names:

| File in `data/` | Source |
|---|---|
| `state_g24_sov_data_by_g24_srprec.csv`, `state_g24_sr_blk_map.csv`, `g24-candidates-by-district.csv` | [Statewide Database, 2024 General Election](https://statewidedatabase.org/d20/g24.html) |
| `g24-results-by-district.xlsx` | [California Secretary of State](https://www.sos.ca.gov/elections/prior-elections/statewide-election-results/general-election-nov-5-2024) |
| `ab604_blocks.csv`, `shapefiles/AB604/` | [Assembly Elections Committee](https://aelc.assembly.ca.gov/proposed-congressional-map) |
| `shapefiles/tl_2024_06_cd119/` | [U.S. Census Bureau TIGER/Line](https://www2.census.gov/geo/tiger/TIGER2024/CD/) |

Then run `quarto render index.qmd`.

Built for Stat 133 at UC Berkeley, Fall 2026. The `page-code` extension in `_extensions/` was written by the
course staff.
