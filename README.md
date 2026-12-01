# Rural–Urban Disparities in Healthcare Access in the United States

## Team
Adithya (solo)

## Format
Option 3 — Data analysis using data wrangling and modeling tools in R

## Research Question
Do rural counties in the United States have poorer healthcare access than urban counties, measured by uninsured rates and primary care physician availability, and is this gap still present after accounting for poverty?

## Data
**County Health Rankings & Roadmaps (2025 release):** 2025 CHR CSV Analytic Data (county-level uninsured rate, primary care physician rate, children in poverty, median household income, population; identified by 5-digit county FIPS) and 2025 CHR CSV Trends Data (selected measures across multiple release years). Source: https://www.countyhealthrankings.org/health-data/methodology-and-sources/data-documentation

**USDA ERS Rural–Urban Continuum Codes (2023):** 9-level county classification (3 metro, 6 nonmetro), CSV with FIPS codes. Source: https://ers.usda.gov/data-products/rural-urban-continuum-codes

**County boundaries:** via the `tigris` package (for maps)

## Variables
**Outcomes:** % uninsured (population under 65); primary care physicians per 100,000 population

**Main exposure:** rurality, collapsed from RUCC into Metro (1–3), Nonmetro adjacent to metro (4, 6, 8), Nonmetro not adjacent (5, 7, 9)

**Control:** % of children in poverty (median household income as an alternative)

**Grouping:** state

## Methods
**Step 1, Wrangling (`dplyr` / `data.table`):** read raw files, select and rename variables, standardize FIPS codes, merge CHR and RUCC, handle suppressed/missing values

**Step 2, Interpolation:** if the trends file covers these measures across years, build a county-year panel and fill missing county-years with linear interpolation (`approx()`)

**Step 3, Visualization (`ggplot2`):** distributions of uninsured rate and PCP rate by rurality group; scatter plot of poverty vs uninsured rate, colored by rurality; county choropleth maps of rurality, uninsured rate, and PCP rate

**Step 4, Modeling:** linear regression `lm(uninsured ~ child_poverty + rurality, data = df)` (and the same for PCP rate); linear mixed-effects model with state random intercepts `lmer(uninsured ~ child_poverty + rurality + (1 | state), data = df)`, since state policy (e.g., Medicaid expansion) shapes insurance coverage; compare the two models and interpret the rurality coefficients

**Step 5, Output:** an R Markdown/Quarto report with figures, model tables, and findings

## Limitations
Measures come from different data years (e.g., PCP data in the 2025 release are from 2021). PCP counts exclude nurse practitioners and physician assistants. Connecticut's 2023 RUCC codes use planning regions rather than legacy counties, so Connecticut may need separate handling when merging. Results describe associations, not causal effects.

## Repository Structure
`data/raw/` (downloaded source files), `data/processed/` (cleaned, merged datasets), `R/` (scripts for cleaning, plotting, and modeling), `output/` (figures and tables), `report.Rmd` (final write-up)

## Timeline
**Dec 1–2:** Download data, set up repository

**Dec 3–4:** Clean, merge, and interpolate

**Dec 5–6:** Exploratory plots and maps

**Dec 7–8:** Fit and compare models

**Dec 9–10:** Write up results and document code

**Dec 11:** Final submission
