# Race calendar 2027

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24463912.svg)](https://doi.org/10.5281/zenodo.24463912)

709 races with a fixed date in 2027: running, trail, skiing, cycling, swimming, triathlon, HYROX and obstacle races. Most are in Sweden; the rest are Nordic and international races that Swedes and Amble's readers travel to.

- **Made by:** [Amble](https://amble.coach), an AI fitness coach
- **File:** `race-calendar-2027.csv` (709 rows, UTF-8 with BOM, comma separated)
- **Refreshed:** 2026-11-26. Organiser pages were last read between 2026-11-12 and 2026-11-26.

## Columns

| Column | Meaning |
|---|---|
| `name` | Race name |
| `sport` | running, trail, skiing, cycling, swimming, triathlon, hyrox, obstacle and so on |
| `start_date, end_date` | ISO dates (same day for one-day races) |
| `city` | Start town |
| `county` | Swedish county (län), Swedish races only |
| `country` | ISO 3166-1 alpha-2 country code |
| `distances` | Distances, separated by `; ` |
| `longest_km` | Longest distance in km |
| `official_url` | The organiser's own page |
| `date_checked` | The day the organiser's page was last read |
| `date_confidence` | `verified` = the date is stated on the organiser's page, `likely` = an announced pattern, not yet confirmed |
| `amble_page` | Old page on our previous site, no longer online |

## Source and how it was checked

Dates, places and distances are read from each organiser's or federation's own site. Every row keeps the organiser link and the day it was checked. Export checks: every start and end date parses, end_date is not before start_date, and the CSV and JSON on the site agree on the row count. Races move: always check the official page before you sign up.

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), full text in [LICENSE](LICENSE). Credit: "Amble race calendar (amble.coach)" with a link to https://amble.coach/races/

Cite: https://doi.org/10.5281/zenodo.24463912 (the DOI is the Zenodo record of the first edition, 266 races; this file grows as races are added).
