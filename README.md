# Final Project: Infection Rates During a Simulated Infectious Disease Outbreak in California, 2023

Infection rates per 100,000 population during a simulated novel infectious respiratory disease outbreak in California (May 29–December 25, 2023), compared by county, age, sex, and race/ethnicity.

**Authors:** Ruby Yun and Jackie Zintel

**Course project:** R for Public Health, UC Berkeley - Final Project

**Tools:** R, R Markdown, tidyverse, ggplot2

**Report:** [Read the full report on RPubs](https://rpubs.com/ruby_yun/1482088)

## Research question

How did infection rates during a simulated infectious disease outbreak vary by county, age, sex, and race/ethnicity across California?

## Data

| Source | File | Dates |
|---|---|---|
| Simulated morbidity, California | `sim_novelid_CA.csv` | 29 May – 25 Dec 2023 |
| Simulated morbidity, Los Angeles County | `sim_novelid_LACounty.csv` | 29 May – 25 Dec 2023 |
| Population estimates, California Department of Finance | `ca_pop_2023.csv` | 2023 |

Seven variables were used: county, age category, sex, race/ethnicity, new infections, population, and diagnosis date.

## Methods

- Standardized variable names and race/ethnicity categories across datasets; removed " County" from county names.
- Combined ages 0–4, 5–11, and 12–17 into a single 0–17 group in the population estimates to match the age categories in the morbidity data.
- Converted diagnosis dates to a common format, combined the California and Los Angeles morbidity datasets, and joined the 2023 population estimates by county, age category, sex, and race/ethnicity. Population estimates were summed by those groups before joining.
- Calculated infection rates as total infections divided by population, multiplied by 100,000.
- No missing values and no negative new infections. 1,426 rows had a population of 0, corresponding to 46 unique strata; these were excluded from rate calculations and graphs only, and the original dataset was retained.
- This is an ecological analysis: rates were calculated for groups, not for individuals, so group-level rates cannot be interpreted as individual risk.

## Results

Results are reported by county, by age group and sex, and by race/ethnicity

- **County:** Imperial County had the highest infection rate (43,767.2 per 100,000), followed by Inyo County (26,885.9) and Kern County (24,193.1).

  ![Table 1 / Figure 1](final_1.png)

- **Age and sex:** Rates were highest in people aged 65+ (males: 19,370.1; females: 18,892.1), followed by people aged 18–49. Males had higher rates than females in every age group.

  ![Figure 2](final_2.png)
  
- **Race/ethnicity:** American Indian or Alaska Native had the highest rate (13,988.0 per 100,000), followed by White, non-Hispanic (12,844.7) and Black, non-Hispanic (12,291.8). Multiracial had the lowest rate (7,222.5). The American Indian or Alaska Native result should be interpreted with caution because of the small population.

  ![Figure 3](final_3.png)

## Files

- `Project Milestone #6.Rmd` — the single report file. Knit it to HTML to reproduce the report.
- The knitted HTML shows results only: no code, comments, warnings, or messages.

## How to reproduce

1. Place the three data files in `../phw251_projectdata/scenario_1/` relative to the `.Rmd` file.
2. In R, install the packages used in the report: `tidyverse`, `janitor`, `gt`, `knitr`, and `kableExtra`.
3. Knit `Project Milestone #6.Rmd` to HTML.

## Limitations

- The data are simulated, so results do not describe a real outbreak.
- This is an ecological, group-level analysis.
- Differences may also reflect factors not examined here, such as testing, population density, and access to care.
- Rates for small-population groups should be interpreted with caution.

## Status

Final version (December 2026)
