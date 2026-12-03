# The Effect of Hurricane Katrina on Racial Composition in Louisiana

Annapurna Maddali | Senior Honors Thesis | UC Santa Barbara  
Department of Economics | March 2025  
Advisor: Professor Olivier Deschenes

## Background

Natural disasters can reshape the socioeconomic composition of affected communities and exacerbate existing inequalities. Following Hurricane Katrina, many residents faced financial and institutional barriers to returning to their homes and rebuilding their communities.

The goal of my undergraduate thesis was to examine how Hurricane Katrina affected homeownership and rental rates across racial groups in Louisiana between 2000 and 2020, and whether these changes were indicative of implicit gentrification.

## Research Question

How has Hurricane Katrina affected homeownership rates across racial groups in Louisiana between 2000 and 2020, and what does this reveal about implicit gentrification?

## Data

The dataset consists of 165 census tracts across 20 ZIP codes in six Louisiana parishes:

- Ascension
- Lafourche
- Orleans
- St. Bernard
- St. Tammany
- Washington

The analysis uses demographic and housing data from 2000, 2010, and 2020.

| Data Source | Purpose |
|---|---|
| IPUMS NHGIS | Housing tenure, racial composition, income, and education data |
| HUD-USPS Crosswalk | Matching census tracts to ZIP codes |
| ESRI | Geographic classification of hurricane-affected areas |

## Methodology

### Data Preparation

I merged demographic and housing data from NHGIS with HUD-USPS geographic crosswalk data. Census tracts were assigned to treatment and control groups based on the extent of hurricane damage in their corresponding ZIP codes.

### Contextual Analysis

Before examining post-Katrina housing outcomes, I analyzed differences in educational attainment and median household income in 2000 to understand pre-existing socioeconomic disparities.

### Difference-in-Differences Analysis

I used a difference-in-differences (DiD) framework to compare changes in homeownership and rental rates between heavily affected and less affected areas before and after Hurricane Katrina.

Two regression specifications were evaluated:

- A basic DiD model with treatment, post-treatment, and interaction terms.
- A generalized DiD model incorporating year and ZIP code fixed effects.

Standard errors were clustered at the ZIP code level.

I also constructed two measures of housing tenure:

- r1: The proportion of owned or rented properties attributed to each racial group relative to the total number of owned or rented properties.
- r2: Homeownership and rental measures normalized by the population of each racial group.

These measures provided different perspectives on changes in housing tenure and racial composition.

## Results

The analysis identified persistent disparities in homeownership and rental patterns across racial groups before and after Hurricane Katrina.

Black residents experienced lower homeownership rates and higher rental rates relative to White and Asian residents. The basic regression models identified statistically significant changes in some rental outcomes following the hurricane.

However, statistical significance weakened after incorporating year and ZIP code fixed effects. This suggests that changes in housing outcomes cannot be attributed solely to Hurricane Katrina and may also reflect pre-existing socioeconomic disparities, neighborhood characteristics, and redevelopment patterns.

The findings highlight the importance of considering housing affordability, displacement, and existing structural inequalities when developing disaster recovery policies.

## Limitations and Future Research

- Decennial data does not capture short-term changes in housing and migration patterns.
- The availability of only one pre-treatment period limits the ability to evaluate the parallel trends assumption.
- Geographic classifications may not fully capture differences in hurricane exposure.
- Aggregate demographic data cannot directly track individual migration or displacement.

Future research could incorporate more frequent observations, individual-level migration data, and information on disaster recovery assistance to better understand the long-term consequences of natural disasters.

## Methods and Techniques

- Econometric analysis
- Difference-in-differences
- Fixed effects regression
- Clustered standard errors
- Census data integration
- Geographic data crosswalks
- Exploratory data analysis
- Literature review

## Research Paper

The original analysis code is unavailable. This repository documents the research question, empirical methodology, findings, and completed undergraduate thesis.
