# taxi_trips.csv

- **Source:** NYC Taxi and Limousine Commission (TLC), "2025 Yellow Taxi Trip Data" on NYC Open Data
  - Page: https://data.cityofnewyork.us/Transportation/2025-Yellow-Taxi-Trip-Data/irx2-vgm4
  - Zone names: `taxi_zone_lookup.csv` from https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page
- **Original data:** every trip of a yellow taxi in New York in 2025, about 48 million trips. The taxi meter records the distance, the time and the price.
- **License:** open data of the City of New York, free to use (NYC Open Data Terms of Use).
- **Downloaded:** 2026-12-19
- **Size:** 9 980 rows × 10 columns. One row = one trip.

## Changes

- A random sample: 200 random 10-minute moments of 2025, up to 50 trips from each.
- Codes were replaced with words: rate, payment, zones and boroughs.
- The column `minutes` was added: drop-off time minus pick-up time.
- Only the price from the meter (`fare`) was kept. Taxes, extra charges, tips and tolls were left out.
- Strange rows (0 miles, negative prices, very long trips) were **not** removed. Cleaning is part of the task.

## Columns

| Column | Meaning |
|---|---|
| `pickup_time` | Date and time of the pick-up |
| `miles` | Length of the trip in miles (1 mile = 1.609 km) |
| `minutes` | Length of the trip in minutes |
| `fare` | Price from the meter in US dollars, without taxes, tips and tolls. Negative = money given back |
| `rate` | How the price was made: `Standard` (the normal meter), `JFK airport`, `Newark airport`, `Nassau or Westchester` (outside the city), `Negotiated` (agreed with the driver), `Flex fare` (price fixed in an app before the trip), `Unknown` |
| `payment` | `Card`, `Cash`, `Flex fare`, `No charge` or `Dispute` |
| `pickup_zone` | Zone of the pick-up, for example `Central Park`. A few are missing: unknown zone or outside New York |
| `pickup_borough` | Part of the city of the pick-up, for example `Manhattan`, `Queens`, `Brooklyn` |
| `dropoff_zone` | Zone of the drop-off |
| `dropoff_borough` | Part of the city of the drop-off |
