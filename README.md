# Real Estate and Economic Conditions in the United States

**Nick Blalock and Ozzie Shenk**  
DS 201: Final Project | Lafayette College

## Table of Contents

- [Introduction](#introduction)
- [Data Organization](#data-organization)
- [Exploratory Data Analysis](#exploratory-data-analysis)
- [Machine Learning](#machine-learning)
- [Deployment](#deployment)
- [Conclusions](#conclusions)
- [Future Directions](#future-directions)
- [More Information](#more-information)
- [Data Sources](#data-sources)
- [Acknowledgements](#acknowledgements)

## Introduction

Residential real estate is an important part of the U.S. economy and household wealth. Housing values vary substantially across states and over time, making it important to understand which economic conditions are associated with those differences.

**Research question:** Which economic factors are most predictive of residential real estate values across the United States?

We combine housing data from Zillow Research with economic indicators from the Federal Reserve Economic Database (FRED) to investigate this question using exploratory data analysis, statistical methods and machine learning. Our study covers all 50 states from 2010 through 2024, with 750 annual state-level observations.

## Data Organization

### Dataset 1: Zillow Research — Residential Real Estate

Zillow's Home Value Index (ZHVI) measures the typical value of mid-tier homes, including single-family homes and condominiums. We use the smoothed, seasonally adjusted state-level monthly series and calculate annual average values. This is our dependent variable, rather than individual home sale prices.

### Dataset 2: Federal Reserve Economic Database (FRED)

FRED supplies state-level income, unemployment, population and housing permits, together with a national 30-year fixed mortgage rate. The mortgage rate is shared by all states within a year.

### Data Dictionary

| Attribute | Description | Units |
| --- | --- | --- |
| State | Geographic unit | U.S. state |
| Year | Calendar year | 2010–2024 |
| Home value | Annual average of monthly ZHVI | Dollars |
| Income per capita | Annual personal income per person | Dollars |
| Mortgage rate | Annual average 30-year fixed mortgage rate | Percent |
| Unemployment rate | Annual average unemployment rate | Percent |
| Population growth | Change in population from the previous year | Percent |
| Housing permits per 1,000 residents | Annual authorized housing units divided by population, scaled by 1,000 | Units per 1,000 residents |
| Previous home value | Previous year's annual average ZHVI | Dollars |

### Data Preparation

Using Python in Google Colab, we automatically retrieved the data, standardized reporting frequencies, calculated population growth and permits per 1,000 residents, and merged the datasets by state and year. Data from 2009 were used to calculate lagged variables for 2010. We excluded the District of Columbia to maintain our 50-state scope.

The final dataset contains 750 unique state-year observations with no missing modeling values. Two annual home values in the study period were calculated using eleven available months rather than twelve. We retained these observations and assessed their impact in a sensitivity analysis.

## Exploratory Data Analysis

### 1. Typical residential home values approximately doubled between 2010 and 2024.

The unweighted average of typical state-level home values increased from **$182,450** in 2010 to **$365,651** in 2024, an increase of **100.41%** in nominal dollars. Appreciation accelerated particularly between 2020 and 2022.

![Line graph of average typical residential home values across the 50 states from 2010 to 2024](images/home_value_trends.png)

Housing market performance also varied across states. California and New Jersey began with similar typical home values in 2010 but followed different growth trajectories. Nevada, Idaho, Arizona, Florida and Utah experienced the greatest percentage appreciation over the study period.

![Historical home value trends in California, Florida, New Jersey, Ohio, Pennsylvania and Texas](images/selected_state_trends.png)

### Relationships Between Economic Conditions and Home Values

Income had the strongest pooled Pearson correlation with home values (**r = 0.723**). After removing each year's average from state-level observations, the relationship remained positive (**r = 0.567**). Income and population growth also reached conventional 5% statistical significance in our multiple linear regression using state- and year-clustered standard errors, although the limited number of year clusters warrants caution.

![Correlation heatmap for home values and five economic predictors](images/correlation_heatmap.png)

## Machine Learning

### Model Development and Evaluation

We trained our models on 600 observations from 2010–2021 and evaluated them on 150 observations from 2022–2024. Three expanding chronological validation folds were used to compare models and tune the random forest without fitting on the final testing years. Regression diagnostics and clustered standard errors were used to investigate the limitations of the linear model.


We compared seven valuation approaches, including multiple linear regression, random forest regression, two baselines, and supplementary models incorporating the previous year's observed home value. We evaluated model performance using R², root mean squared error (RMSE) and mean absolute error (MAE).

| Model | Testing R² | RMSE | MAE |
| --- | ---: | ---: | ---: |
| **Historical-only regression** | **0.973** | **$22,994** | **$16,279** |
| Combined regression | 0.958 | $28,826 | $25,539 |
| Previous-year baseline | 0.954 | $29,984 | $22,166 |
| Random forest | 0.313 | $115,936 | $85,129 |
| Tuned random forest | 0.253 | $120,845 | $89,331 |
| Multiple linear regression | 0.217 | $123,730 | $96,844 |
| Mean baseline | −0.967 | $196,177 | $143,309 |

![Bar charts comparing final testing RMSE and MAE across seven valuation approaches](images/model_comparison.png)

Historical-only regression achieved the strongest final testing performance, reducing RMSE by approximately 23.3% relative to simply using the previous year's home value. Combined regression performed best during chronological validation, but adding economic predictors did not improve final testing accuracy relative to historical-only regression. The tuned random forest was selected as our economic-only model based on validation, even though the original random forest had a slightly lower final testing RMSE.

The economic-only models also struggled to estimate expensive housing markets, particularly Hawaii and California. These results highlight the importance of historical market information and the limitations of relying exclusively on economic indicators.

### Economic Predictor Importance

To assess predictive importance, we removed one economic predictor at a time, retrained the selected tuned random forest and measured the change in mean chronological validation RMSE.

| Predictor removed | Change in validation RMSE |
| --- | ---: |
| Personal income per capita | +$29,548 |
| Housing permits per 1,000 residents | +$4,983 |
| Population growth | +$809 |
| Mortgage rate | −$208 |
| Unemployment rate | −$331 |

![Drop-column importance of economic predictors measured by changes in validation RMSE](images/predictor_importance.png)

Removing income increased validation RMSE by approximately **36.3%**, making it the most useful economic predictor in this model. Housing permits ranked second. Mortgage rates and unemployment added little predictive information under the selected model and validation design; this does not imply that they have no economic effect.

## Deployment

Our notebook includes an interactive Colab valuation tool that accepts five economic inputs and a previous-year home value. It returns estimates from the selected economic-only model, historical-only regression and combined regression, with warnings for inputs outside the training range.

For Pennsylvania in 2024, the actual typical home value was **$268,967**.

| Model | Estimated value | Absolute error |
| --- | ---: | ---: |
| Economic-only model | $369,588 | $100,621 |
| Historical-only regression | $271,170 | $2,203 |
| Combined regression | $240,678 | $28,289 |

Historical-only regression estimated Pennsylvania's value within approximately 0.82% of the observed value. This case is an illustration from the existing testing dataset, not an additional independent test.

To try the tool, open the [Colab notebook](https://colab.research.google.com/drive/1OyvM4GnQaBdmKunI9CTl_w1Fcwr-t9m8), run the notebook and navigate to **Section 6: Deployment**.

## Conclusions

Our analysis identifies personal income per capita as the strongest economic predictor among the five variables studied. Housing permits and population growth provide additional predictive information, but historical home values are more effective for estimating residential real estate values during our final testing period.

Our sensitivity analysis found that excluding five training observations affected by incomplete monthly Zillow data changed testing RMSE by less than 0.2% for each of the three models examined.

The results should be interpreted in the context of the following limitations:

- Observations represent state-level typical home values, not individual property prices.
- Home values and income are nominal, and mortgage rates are national rather than state-specific.
- Local housing supply, land scarcity, zoning and property characteristics are not directly measured.
- Same-year economic inputs and observed previous-year home values support conditional annual valuation, not an advance multi-year forecast. The full study period was examined during exploratory analysis, even though testing years were excluded from fitting and tuning.
- Predictor importance and regression associations do not establish causation. Model performance may change under different economic conditions.

## Future Directions

Future research could incorporate county- or metropolitan-level data, inflation-adjusted variables, additional housing supply measures and individual property characteristics.

## More Information

| Resource | Link |
| --- | --- |
| Code and complete analysis | [Jupyter notebook](./Data_Science_Final_Project_%284%29.ipynb) |
| Run the code in the cloud | [Open in Google Colab](https://colab.research.google.com/drive/1OyvM4GnQaBdmKunI9CTl_w1Fcwr-t9m8) |
| GitHub Pages website | [Project website](https://nblalock14.github.io/Economic-Factors-And-Home-Values/) — pending publication |
| Tutorial video | https://youtu.be/SW03CgKX8GU |
| Presentation video | https://youtu.be/9Ah6nn4RpQs |

### Reproducing the Analysis

Open the notebook in Google Colab and select **Runtime → Run all**. The notebook retrieves the original source data, prepares the dataset, produces visualizations, fits the models, evaluates performance and demonstrates the valuation tool. An internet connection is required for data retrieval. Zillow and FRED may revise historical observations, so rerunning the notebook may produce slightly different results from the saved outputs.

The complete notebook contains our detailed methods, statistical interpretations and references.

## Data Sources

- [Zillow Research — Housing Data](https://www.zillow.com/research/data/)
- [FRED — Federal Reserve Bank of St. Louis](https://fred.stlouisfed.org/)
- [30-Year Fixed Rate Mortgage Average (MORTGAGE30US)](https://fred.stlouisfed.org/series/MORTGAGE30US)
- State-level FRED series examples: [income per capita](https://fred.stlouisfed.org/series/CAPCPI), [unemployment](https://fred.stlouisfed.org/series/CAUR), [population](https://fred.stlouisfed.org/series/CAPOP), and [housing permits](https://fred.stlouisfed.org/series/CABPPRIV).

## Acknowledgements

We acknowledge Zillow Research and the Federal Reserve Bank of St. Louis for providing the data used in this study. This project was completed as part of DS 201 at Lafayette College. All figures shown are outputs from our project notebook.
