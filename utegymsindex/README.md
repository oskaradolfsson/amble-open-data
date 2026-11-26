# Utegymsindex: outdoor gyms per 10,000 residents in Sweden's 290 municipalities

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24463909.svg)](https://doi.org/10.5281/zenodo.24463909)

One row per municipality: outdoor gyms (utegym) and lit exercise tracks (elljusspår), population, and the rate per 10,000 residents, with rank.

- **Live page** (charts, ranking, method, in Swedish): https://amblecoach.com/sv/data/utegymsindex/
- **File:** `utegymsindex-2026.csv` (290 rows, UTF-8 with BOM, comma separated)
- **Data date:** counts as of 2026-11-26 (OpenStreetMap extract 2026-11-13; municipal and web counts re-checked through 25 November 2026).

## Columns

| Column | Meaning |
|---|---|
| `rank` | Rank by outdoor gyms per 10,000; municipalities with the same value share a rank |
| `municipality_code` | SCB municipality code (four digits, keep as text) |
| `municipality` | Municipality name |
| `county_code` | SCB county (län) code |
| `population` | Residents on 31 December 2025, SCB table TAB5557 |
| `outdoor_gyms` | Outdoor gyms counted (one site = one gym) |
| `at_least` | `yes` = the count is a floor, because no source is complete; `no` = the municipality's own list |
| `confidence` | `high` = municipality's own list, `medium` = two sources agree or Naturkartan, `low` = one source |
| `basis` | `official` (municipal list), `web` (named outdoor gyms found on public pages), `osm` (OpenStreetMap only) or the source that gave the highest count |
| `outdoor_gyms_per_10000` | outdoor_gyms / population x 10,000, two decimals |
| `osm_sites` | OpenStreetMap `leisure=fitness_station` sites after merging points that belong to one place |
| `osm_fitness_points` | Raw OpenStreetMap fitness-station points |
| `lit_tracks` | Lit exercise tracks (elljusspår) in OpenStreetMap |
| `lit_tracks_per_10000` | lit_tracks / population x 10,000 |
| `sources` | Pages used for the count, separated by spaces |
| `amble_page` | The municipality's page on amblecoach.com (only for municipalities with at least 3 places) |

## Source and how it was checked

- Outdoor gym counts: the municipality's own list where one exists, otherwise the highest of Naturkartan, OpenStreetMap and named outdoor gyms found on municipal, tourism or news pages. Map data (c) OpenStreetMap contributors.
- Population: [SCB, Statistics Sweden](https://www.statistikdatabasen.scb.se/pxweb/sv/ssd/), table TAB5557, year 2025 (CC0).
- Checks at build time: exactly 290 municipalities, every one has an SCB population, counts and rates are recomputed from the sources rather than typed in. `none` in a source means nothing was found, which is not proof that the municipality has no outdoor gym.

## Licence

[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/), full text in [LICENSE](LICENSE). Credit: "Utegymsindex by Amble (amblecoach.com), contains information from OpenStreetMap contributors (ODbL) and SCB." Derived databases must stay under ODbL.

Cite: https://doi.org/10.5281/zenodo.24463909 (the archived Zenodo version is the 23 November 2026 edition; some municipal counts have since been corrected here).
