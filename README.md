# ACTG175-HIV-Clinical-Trial-Analysis

## Overview

This project analyzes data from the AIDS Clinical Trials Group Study 175 (ACTG 175), a randomized clinical trial that compared four antiretroviral treatment regimens in 2,139 HIV-1 infected adults. The trial was published by Hammer et al. in the New England Journal of Medicine in 1996 and was one of the studies that helped shift HIV treatment away from monotherapy toward combination regimens.

I apply three regression frameworks to the same dataset, each addressing a different aspect of the treatment effect:

- **Linear Regression** — What predicts CD4 T cell count at 20 weeks?
- **Logistic Regression** — What factors drive the probability of disease progression or death?
- **Survival Analysis (Cox PH)** — How does time to disease progression or death differ by treatment and patient characteristics?

The goal is to see whether the conclusions hold up regardless of how the outcome is defined. They do.

## Dataset

The data comes from the `speff2trial` R package. After excluding one patient with a baseline CD4 of zero, the analytic sample is 2,136 patients. Key variables include:

| Variable | Description |
|----------|-------------|
| `cd420` | CD4 count at 20 weeks (continuous outcome) |
| `cens` | Disease progression or death (1 = event, 0 = censored) |
| `days` | Follow-up time in days |
| `treat` | Treatment (0 = ZDV monotherapy, 1 = combination therapy) |
| `age` | Age in years |
| `gender` | Sex (0 = female, 1 = male) |
| `race` | Race (0 = white, 1 = non-white) |
| `cd40` | Baseline CD4 count |
| `karnof` | Karnofsky performance score (0–100) |
| `symptom` | Symptomatic at baseline (0 = no, 1 = yes) |
| `drugs` | History of IV drug use (0 = no, 1 = yes) |
| `strat` | Antiretroviral history (1 = naive, 2 = 1–52 wks, 3 = >52 wks) |

## Key Findings

- Combination therapy consistently outperformed ZDV monotherapy across all three frameworks: higher CD4 at 20 weeks (+49.1 units), lower odds of disease progression (OR = 0.49), and lower hazard of the composite endpoint (HR = 0.52).
- The treatment effect was stable after adjusting for covariates and did not differ by gender.
- Baseline CD4 count was the strongest predictor in every model.
- Symptomatic patients had worse outcomes by every measure.
- Model discrimination for the logistic regression was modest (AUROC = 0.688), and the Hosmer-Lemeshow test was borderline (p = 0.059 with 10 groups).
  
## Repository Structure

- **scripts/** — R Markdown source files
  - Part1_LinearRegression.Rmd
  - Part2_LogisticRegression.Rmd
  - Part3_SurvivalAnalysis.Rmd
- **output/** — Knitted HTML results
  - Part1_LinearRegression.html
  - Part2_LogisticRegression.html
  - Part3_SurvivalAnalysis.html
- **report/** — Written analysis
  - ACTG175_Analysis_Report.docx
- README.md

## How to Reproduce

1. Clone this repository and open the `.Rproj` file in RStudio
2. Install required packages:

```r
install.packages(c("speff2trial", "dplyr", "ggplot2", "tidyverse",
                    "aod", "multcomp", "car", "lmtest",
                    "ResourceSelection", "pROC", "survival", "gridExtra"))
```

3. Knit each Rmd file in order: Part1, Part2, Part3

## Methods

**Part 1** uses simple and multiple linear regression to model CD4 count at 20 weeks. Includes EDA with LOESS curves, predictor rescaling, log-transformation, dummy variable creation with Wald tests, confounding assessment, VIF checks, full residual diagnostics, interaction testing with glht, and prediction with confidence and prediction intervals.

**Part 2** uses logistic regression to model the binary outcome of disease progression or death. Includes EDA on both the probability and logit scales, incremental model building with odds ratio interpretation, likelihood ratio tests, Hosmer-Lemeshow goodness-of-fit testing, and ROC curve analysis with AUROC comparison via DeLong tests.

**Part 3** uses Kaplan-Meier estimation, log-rank tests, and Cox proportional hazards models to analyze time to event. Includes stratified KM curves, incremental Cox model building with hazard ratio interpretation, confounding assessment, and estimated survival curves from the adjusted model for specific patient profiles.

## References

- Hammer SM, et al. (1996). A trial comparing nucleoside monotherapy with combination therapy in HIV-infected adults with CD4 cell counts from 200 to 500 per cubic millimeter. *New England Journal of Medicine*, 335, 1081–1090.
- Juraska M, et al. (2012). speff2trial: Semiparametric Efficient Estimation for a Two-Sample Treatment Effect. R package.

