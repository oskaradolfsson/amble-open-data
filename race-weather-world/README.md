# Race-day weather for the world's big races

What the weather has been on race day, for 447 races outside Sweden: temperature at the start and finish, heat stress (WBGT), rain, wind and cold, summarised over the 20 years 2006-2025.

- **Live page** (hub, ranking and one page per race): https://amblecoach.com/data/race-weather/
- **File:** `race-weather-world.csv` (447 rows, UTF-8 with BOM)
- **Refreshed:** 2026-11-26 (weather generated 2026-11-24).

Only derived summary statistics are published here (medians, percentiles, shares of days). The raw hourly series and the year-by-year values are not included.

## Method

For each race: the race's calendar date plus and minus 3 days in each year 2006-2025 (up to 140 days), hourly values read at the local clock time of the start. Temperatures are in degrees Celsius, wind in metres per second, shares in percent of the sampled days. WBGT is estimated from temperature and dewpoint (the Australian Bureau of Meteorology approximation from temperature and dewpoint); the bands are low under 18, moderate 18-23, high 23-28, extreme 28 and above, at two hours into the race. The finish is taken four hours after the start. Races whose grid cell is mostly sea are held out unless ERA5-Land (land cells only) covers them. 57 of the 447 races use ERA5-Land, the rest NASA POWER. Checked: every race needs a date quoted on the organiser's page and at least 100 sampled days.

## Columns

| Column | Meaning |
|---|---|
| `race_id, race, country, place, region` | Race id (same as on amblecoach.com), name, ISO country, start town, region code |
| `lat, lon` | Coordinates of the start town |
| `race_date_used` | The race date the window is centred on |
| `start_hour_local` | Local start hour |
| `years, days_sampled` | Years covered and number of days in the sample |
| `start_temp_*, finish_temp_*` | Temperature at the start and four hours later: median, 10th and 90th percentile |
| `day_max_*, day_min_*` | Daily maximum and minimum: median, 90th percentile, hottest and coldest day |
| `dewpoint_start_median_c` | Dewpoint at the start |
| `wbgt_*` | Estimated WBGT at the start and at two hours, with the share of days in each band |
| `days_max_20c_plus_pct, days_max_25c_plus_pct` | Share of days with a maximum of at least 20 and 25 degrees |
| `finish_18c_plus_pct` | Share of days at least 18 degrees at the finish |
| `start_below_0c_pct, start_below_5c_pct` | Share of days below 0 and 5 degrees at the start |
| `rain_*` | Share of days with 1 mm or more, 1 mm or more before midday, and 10 mm or more |
| `wind_*` | Wind at mid-race: median, 90th percentile, share of days at 8 m/s or more |
| `source, grid` | Data source and grid size |
| `amble_page` | The race's weather page on amblecoach.com |

## Credits (required)

- **NASA POWER** (390 races): "These data were obtained from the NASA Langley Research Center POWER Project funded through the NASA Earth Science Directorate Applied Science Program." https://power.larc.nasa.gov/ (free for any use with this credit).
- **ERA5-Land** (57 races): "Contains modified Copernicus Climate Change Service information 2026. Neither the European Commission nor ECMWF is responsible for any use that may be made of the information it contains." https://cds.climate.copernicus.eu/datasets/reanalysis-era5-land-timeseries (Copernicus licence: free use with this credit).

## Licence

The summary table is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), on top of the two source credits above. Credit: "Amble race-day weather (amblecoach.com)" with a link to https://amblecoach.com/data/race-weather/.
