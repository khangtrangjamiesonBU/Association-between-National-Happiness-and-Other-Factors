# Multilevel-Analysis-National-Happiness
How Economic, Social, and Political Conditions Shape National Happiness

# Project Overview
This project investigates how economic, social, and political factors predict national happiness across countries using data from the 2021 World Happiness Report. Because countries are nested within global regions that differ culturally and institutionally, I use a multilevel (hierarchical) linear mixed-effects modeling framework to account for regional clustering and contextual heterogeneity.

The analysis demonstrates how multilevel models improve inference compared to single-level regression when data exhibit strong group structure.

# Research Question
To what extent do economic, social, and political factors explain cross-national differences in happiness, and how much variation is attributable to regional context?

# Data
- Source: World Happiness Report 2021 (via Kaggle)
- Observations: 149 countries
- Structure: Countries nested within 10 global regions
- Outcome Variable: Happiness (Ladder Score)

Key Predictors
- Logged GDP per capita
- Social support (family support)
- Freedom to make life choices
- Generosity
- Perceptions of corruption
- Healthy life expectancy

# Methodology
# Exploratory Analysis
- Descriptive statistics and region-level comparisons
- Density plots and boxplots to assess regional distributions
- Bivariate relationships between happiness and each predictor by region

# Statistical Modeling
1. Intercept-only (null) model
   - Estimated baseline happiness
   - Intraclass Correlation Coefficient (ICC ≈ 0.61), indicating strong regional clustering
2. Random-intercept multilevel model
   - Allowed each region to have its own baseline happiness
   - Significantly improved fit over single-level regression
3. Multilevel model with predictors
   - Included economic, social, and political covariates
   - Reduced ICC from ~61% to ~24%, explaining substantial between-region variance
4. Random-slope models
   - Tested whether key predictors vary in strength across regions
   - Found significant regional heterogeneity in the effect of freedom to make life choices

# Diagnostics
- Residual and random-effects Q–Q plots
- Residuals vs fitted values
- Multicollinearity checks (VIF < 3 for all predictors)

# Key Findings
1. Strongest predictors of happiness:
- Freedom to make life choices
- Social support
- GDP per capita (with diminishing returns in high-income regions)
2. Weak or non-significant after adjustment:
- Generosity
- Perceptions of corruption
- Healthy life expectancy
3. Regional context matters:
- Over 60% of happiness variation was regional before adjustment
- Even after controlling for covariates, meaningful regional differences remain
4. Freedom’s effect varies by region, indicating important contextual heterogeneity

# Methods:
- Multilevel linear mixed-effects models
- Likelihood ratio tests
- Model diagnostics and validation
