# Race-day weather for Swedish races (SMHI)

Typical temperature and rain around the race date for 162 races in Sweden, from the nearest SMHI weather station.

- **Live pages:** each race page on amblecoach.com (column `amble_page`), for example https://amblecoach.com/events/kvantumloppet-med-trial-7-17km-2026/. Hub for races: https://amblecoach.com/sv/lopp-och-tavlingar/
- **File:** `race-weather-sweden.csv` (162 rows, UTF-8 with BOM)
- **Refreshed:** 2026-11-26.

## Method

The race date plus and minus 3 days in each of the last 10 years (2016-2025), read at the nearest SMHI station with enough data (distance in km given). `temp_mean_c` is the mean temperature over those days, `temp_low_c` and `temp_high_c` the mean daily low and high. `rain_days_1mm_pct` is the share of those days with 1 mm of rain or more. Every value is computed from SMHI's open observations, nothing is typed in.

## Columns

| Column | Meaning |
|---|---|
| `race_id, race, city, race_date` | Race id (same as on amblecoach.com), name, start town, race date |
| `temp_station, temp_station_km` | Station used for temperature and its distance from the start |
| `temp_years, temp_days` | Years and number of days in the sample |
| `temp_mean_c, temp_low_c, temp_high_c` | Mean, mean daily low and mean daily high, degrees Celsius |
| `rain_station, rain_station_km, rain_days` | Station and sample for rain |
| `rain_days_1mm_pct` | Share of days with at least 1 mm of rain |
| `amble_page` | The race page on amblecoach.com |

## Source and licence

SMHI Open Data, CC BY 4.0, https://opendata-download-metobs.smhi.se/. SMHI's open data is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). This summary is also CC BY 4.0. Credit: "Contains data from SMHI Open Data (CC BY 4.0), summarised by Amble (amblecoach.com)".
