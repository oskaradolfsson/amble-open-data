# Amble open data

Open fitness and race data from Amble: Swedish outdoor gyms per municipality, race calendars and race-day weather. One folder per dataset, each with a CSV file and a README that lists the columns, the source, the licence and how the data was checked.

Maintained by Amble (https://amblecoach.com), an AI fitness coach. Each dataset links to its page on amblecoach.com.

| Folder | What it is | Rows | Licence | Data date | Live page |
|---|---|---|---|---|---|
| [`utegymsindex/`](utegymsindex/) | Outdoor gyms and lit tracks per 10,000 residents, all 290 Swedish municipalities | 290 | ODbL 1.0 | 2026-11-26 | [page](https://amblecoach.com/sv/data/utegymsindex/) |
| [`race-calendar-2027/`](race-calendar-2027/) | Races with a fixed 2027 date: Sweden, the Nordics and big races abroad | 709 | CC BY 4.0 | 2026-11-26 | [page](https://amblecoach.com/data/race-calendar-2027/) |
| [`race-weather-world/`](race-weather-world/) | Weather on race day, 447 races outside Sweden, 2006-2025 | 447 | CC BY 4.0 + NASA POWER and Copernicus credits | 2026-11-24 | [page](https://amblecoach.com/data/race-weather/) |
| [`race-weather-sweden/`](race-weather-sweden/) | Typical temperature and rain around the date of Swedish races | 162 | CC BY 4.0 (SMHI Open Data, CC BY 4.0) | 2026-11-26 | [page](https://amblecoach.com/sv/lopp-och-tavlingar/) |
| [`race-fees-sweden/`](race-fees-sweden/) | Entry fees and price ladders, 21 Swedish races | 68 | CC BY 4.0 | 2026-11-24 | [page](https://amblecoach.com/sv/lopp-och-tavlingar/) |

## Licences and credits

Each folder carries its own licence, so check the folder before you reuse a file.

- **Utegymsindex:** ODbL 1.0. Contains information from OpenStreetMap contributors (ODbL, https://www.openstreetmap.org/copyright) and SCB, Statistics Sweden (CC0).
- **Race calendar 2027, Swedish race fees, race-day weather summaries:** CC BY 4.0. Credit "Amble (amblecoach.com)" with a link to the dataset's live page.
- **Race weather, world:** also needs the source credits. NASA POWER: "These data were obtained from the NASA Langley Research Center POWER Project funded through the NASA Earth Science Directorate Applied Science Program." ERA5-Land (Copernicus): "Contains modified Copernicus Climate Change Service information 2026. Neither the European Commission nor ECMWF is responsible for any use that may be made of the information it contains."
- **Race weather, Sweden:** SMHI Open Data, CC BY 4.0.

No personal data is published: no athlete names, no entrant lists, no private contact details. Races move and prices change, so check the organiser's page before you sign up or publish a date.

## Cite

- Utegymsindex 2026: https://doi.org/10.5281/zenodo.24463909 (also the repo https://github.com/oskaradolfsson/utegymsindex)
- Race calendar 2027: https://doi.org/10.5281/zenodo.24463912 (also the repo https://github.com/oskaradolfsson/race-calendar-2027; the Zenodo record is the first edition, this folder grows with the calendar)
- Other datasets: cite the repository, https://github.com/oskaradolfsson/amble-open-data, and the dataset's live page.

## Refreshing

The files are generated from the site's data by `site/scripts/export-open-data.mjs` in the Amble site repository. Corrections: open an issue here.

Files in this repo were last exported on 2026-11-26.
