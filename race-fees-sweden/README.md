# Swedish race fees and price changes

Entry fees for 21 Swedish races, read from each organiser's own registration page. For races with a price ladder (the fee rises in steps as the race gets closer) there is one row per price period, with the change from the previous period.

- **Live pages:** each race page on amblecoach.com shows its price ladder (column `amble_page`), for example https://amblecoach.com/events/vasaloppet-2027/
- **File:** `race-fees-sweden.csv` (68 rows: 15 races with a ladder, 6 without a published price)
- **Prices checked:** 2026-11-24. Refreshed from the site data on 2026-11-26.

## Columns

| Column | Meaning |
|---|---|
| `race_id, race, class, distance_km` | Race id (same as on amblecoach.com), name, entry class and distance the price is for |
| `status` | `ladder` = several price periods published; `not_published` = the organiser has not published the 2027 fee yet |
| `period_no, period_from, period_to` | Price period number and its first and last day (ISO) |
| `price_sek` | Entry fee in SEK for that period |
| `change_from_previous_sek` | Rise compared with the period before |
| `official_url` | The organiser's registration page |
| `checked` | The day the page was read |
| `note` | Notes on how the dates were read (Swedish) |
| `amble_page` | The race page on amblecoach.com |

## Source and how it was checked

Read from each organiser's own registration page, with the page address kept on every row. Where the organiser's dates lack a year, the year is derived and the note says so. Some organisers publish price periods without dates; those rows have empty `period_from` and `period_to`. Export checks: dated periods are in date order and prices are positive numbers. Fees change: always check the organiser's page before you sign up. Only organiser prices are included, no entrant data of any kind.

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit: "Amble race fees (amblecoach.com)".
