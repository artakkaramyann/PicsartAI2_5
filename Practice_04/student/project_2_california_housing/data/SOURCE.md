# housing.csv

- **Source:** "California Housing" data set, the version prepared by Aurélien Géron for his book "Hands-On Machine Learning"
  - Page: https://github.com/ageron/handson-ml2/tree/master/datasets/housing
  - First published by R. Kelley Pace and Ronald Barry, "Sparse Spatial Autoregressions", Statistics and Probability Letters 33 (1997)
- **Original data:** the 1990 US Census in California. One row is a "block group": a small district, usually with 600 to 3 000 people.
- **License:** the repository is under the Apache 2.0 license. The census data is public.
- **Downloaded:** 2026-12-19
- **Size:** 20 640 rows × 10 columns. One row = one district in 1990.

## Changes

None: the file is exactly as in the repository. Géron's version has two differences from the original data: he added the column `ocean_proximity` and randomly removed 207 values of `total_bedrooms`, so that students can practise with missing values.

## Columns

| Column | Meaning |
|---|---|
| `longitude` | Longitude of the district: more negative = more to the west |
| `latitude` | Latitude: bigger = more to the north |
| `housing_median_age` | Median age of the houses, in years. The data stops at 52: older houses also show 52 |
| `total_rooms` | Number of rooms in **all** houses of the district together |
| `total_bedrooms` | Number of bedrooms in all houses together (207 missing values) |
| `population` | Number of people who live in the district |
| `households` | Number of households (people who live together in one home) |
| `median_income` | Median income of a household per year, in tens of thousands of US dollars (3.5 = $35 000) |
| `median_house_value` | Median price of a house in US dollars, 1990 prices. The data stops at 500 001: more expensive districts also show 500 001 |
| `ocean_proximity` | Where the district is: `<1H OCEAN` (less than 1 hour to the ocean), `INLAND`, `NEAR OCEAN`, `NEAR BAY`, `ISLAND` |
