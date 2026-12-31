# Home is Where the Heart Learns: The Impact of Affordable Housing on School Attendance

Code and data for my honors thesis in Quantitative Theory and Methods at Emory University (2025). Advised by Kevin McAlister and Michael Rich.

The full thesis is in this repo: [Clark_Thesis_Affordable_Housing_and_School_Attendance.pdf](Clark_Thesis_Affordable_Housing_and_School_Attendance.pdf)

![Map of affordable housing developments and schools in South Fulton](output/atlanta_school_map1.png)

*Affordable housing developments and elementary schools in South Fulton. Areas outside Fulton County Schools are shaded. © Stadia Maps © OpenMapTiles © OpenStreetMap*

## Summary

This study investigates the relationship between federally subsidized affordable family housing and school attendance among economically disadvantaged elementary students, predominantly Black, in Fulton County Schools in metro Atlanta. I used a generalized synthetic control model (Xu 2017) along with qualitative interviews with FCS homeless liaisons, social workers, and a South Fulton housing nonprofit director.

A new subsidized family housing development in an elementary school zone is associated with an average 7.74 percentage point increase in the percentage of economically disadvantaged students with strong attendance (missing 5% or fewer school days). The effect is concentrated in the first two years after the development opens (8.61 points in the first year, 9.48 in the second). Effects for Black students are also positive but smaller and less significant (ATT = 3.12, p = 0.138).

![Average treatment effect on the treated from family affordable housing](figures/fig12_att_family_housing.png)

*Average treatment effect on the treated from family affordable housing (thesis Figure 12). The solid line is the treated schools' average and the dashed line is the estimated counterfactual (Y(0)). Years are shown relative to when each school received its development.*

To check the results, I ran placebo models on the nearest untreated neighboring schools and on every school in the donor pool. The nearest-neighbor placebo estimated a small negative effect (-0.58%). In the donor pool placebo, the treated model's ATT ranked 4th highest out of 41 trials, and the schools that ranked above it had very small economically disadvantaged (ED) enrollment and noisy attendance data for those students. After finishing the thesis, I removed the treated schools from the placebo group. With the current gsynth version, 3 of 37 placebos were at least as large as the main result.

## Data

- School attendance and enrollment by subgroup: Georgia Governor's Office of Student Achievement (GOSA) downloadable data
- LIHTC developments: Georgia Department of Community Affairs LIHTC applications, HUD's LIHTC Property Database, and the National Housing Preservation Database
- Census tract covariates: American Community Survey 5-year estimates (2005-2009, 2010-2014)
- School district boundaries: Census TIGER/Line shapefiles

Five FCS elementary schools received a new family LIHTC development during the study period, with 46 untreated FCS elementary schools in the donor pool.

The cleaned spreadsheets I built from these sources are in `data/`.

## Code

- `code/1_data_and_maps.Rmd`: merging school, housing, and census data, picking control schools by distance, maps of the treated and control schools, and descriptive plots
- `code/2_gsynth_models.Rmd`: generalized synthetic control models (family developments, all developments, ED and Black student outcomes), placebo tests, and results tables

These are my working notebooks from the project, so they include some exploratory and abandoned steps.

R packages used: tidyverse, readxl, openxlsx, sf, mapview, ggmap, ggrepel, gsynth, panelView, gtsummary. gsynth was installed from GitHub (`devtools::install_github('xuyiqing/gsynth')`).

The results in the thesis come from my runs in early 2025. Re-running the models with current package versions (gsynth 1.4.0) gives a slightly different main estimate (ATT of about 7.4 instead of 7.74), and the bootstrapped standard errors and p-values change a little on every run.

The school and housing map uses a Stadia Maps basemap, which needs a free API key set as the `STADIA_MAPS_KEY` environment variable. Running the code writes intermediate spreadsheets and the map to `output/`.
