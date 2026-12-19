
# PROJECT CONTEXT — URBAN HEAT INTELLIGENCE SYSTEM

## 1. Project Identity

**Project Name:** Urban Heat Intelligence System

**Project Type:** Data Analytics, Environmental Analysis, Geospatial Analytics and Predictive Modelling

**Primary Study Location:** Vadodara, Gujarat, India

**Geographical Scope:** Vadodara as the primary case study, supported by selected major Indian cities.

**Project Repository:** https://github.com/alis1246/urban-heat-intelligence-system

**Project Status:** Initial repository setup and project planning.

---

## 2. Project Overview

The Urban Heat Intelligence System is an end-to-end Data Analytics project designed to investigate urban heat patterns, environmental conditions, unusual heat events and potential future heat-risk trends across selected Indian cities.

The project will use real-world environmental, meteorological, geographical and satellite-derived datasets.

Vadodara will serve as the primary case study. Other selected Indian cities will provide comparative geographical and climatic perspectives.

The objective is to move beyond basic temperature visualization and develop an analytical system capable of investigating:

- How urban heat patterns vary across cities and seasons.
- How atmospheric conditions relate to heat stress.
- When temperatures become unusually high relative to historical patterns.
- How land surface temperature varies across urban areas.
- Whether environmental and historical patterns can support useful heat-risk estimates.

The project must prioritize analytical correctness, reproducibility and meaningful findings over visual complexity.

---

## 3. Primary Objectives

1. Collect historical weather and environmental datasets from reliable public sources.
2. Integrate multiple datasets with consistent timestamps, units and geographical identifiers.
3. Build a reproducible data-cleaning and processing pipeline.
4. Store relevant structured data in PostgreSQL.
5. Perform exploratory and statistical analysis.
6. Investigate relationships between environmental variables and heat conditions.
7. Identify unusual heat events using justified analytical methods.
8. Explore satellite-derived land surface temperature.
9. Perform geospatial analysis where data availability permits.
10. Develop and evaluate suitable predictive models.
11. Present important findings through an interactive Power BI dashboard.
12. Document the methodology, findings, assumptions and limitations.

---

## 4. Research Questions

### 4.1 Core Research Questions

- How do temperature patterns vary across selected Indian cities?
- How does Vadodara compare with the selected comparison cities?
- What monthly and seasonal heat patterns can be identified?
- How are temperature, humidity, wind speed and precipitation related?
- Can historical baselines identify unusually hot periods?
- Can suitable historical observations support basic heat-risk forecasting?

### 4.2 Advanced Research Questions

- How does land surface temperature vary across different urban locations?
- Are vegetation and land-cover characteristics associated with different surface-temperature patterns?
- Can satellite-derived surface temperature and meteorological observations provide complementary insights?
- Can environmental variables improve predictive estimates of heat conditions?
- Are there persistent spatial or temporal patterns in urban heat exposure?

These questions may be refined after examining the available datasets.

---

## 5. Geographical Scope

### Primary City

**Vadodara, Gujarat**

Vadodara is the main case study. Its historical environmental and weather patterns will receive the greatest analytical attention.

### Potential Comparison Cities

- Ahmedabad
- Delhi
- Mumbai
- Jaipur
- Bengaluru
- Hyderabad

The final comparison cities must be selected based on:

- Data availability.
- Historical coverage.
- Climatic diversity.
- Geographical relevance.
- Analytical usefulness.
- Project feasibility.

The project does not need to include every proposed city.

---

## 6. Potential Data Sources

The following are candidate sources. Their suitability, exact datasets, access methods and historical coverage must be verified before implementation.

### 6.1 Meteorological Data

**Open-Meteo Historical Weather API**

Website: https://open-meteo.com/

Potential variables:

- Temperature at 2 metres.
- Relative humidity.
- Wind speed.
- Precipitation.
- Cloud cover.
- Solar radiation, where available.

Purpose:

Historical atmospheric analysis, environmental relationship investigation, heat-risk calculations and predictive modelling.

### 6.2 Satellite Data

**USGS Landsat Collection 2 Level-2**

Website: https://www.usgs.gov/landsat-missions

Potential use:

- Land surface temperature analysis.
- Urban surface-temperature comparisons.
- Spatial heat-pattern investigation.

Important:

Land surface temperature is not equivalent to near-surface air temperature.

Satellite observations are affected by cloud cover, acquisition frequency, spatial resolution and processing limitations.

### 6.3 Geographical Data

Potential sources:

- OpenStreetMap.
- Public administrative boundary datasets.
- Suitable land-cover and vegetation datasets.

Purpose:

Geographical mapping, spatial comparisons and contextual analysis.

### 6.4 Additional Sources

Other authoritative environmental datasets may be introduced if they materially improve the research.

Every source must be documented with its provider, variables, resolution, historical coverage, access method and limitations.

---

## 7. Analytical Methodology

The following methods are candidates, not mandatory requirements. Final selection must be based on the research questions and available data.

### 7.1 Data Processing

- Data acquisition through APIs and public datasets.
- Data validation.
- Missing-value investigation.
- Duplicate detection.
- Unit and timestamp standardization.
- Data integration.
- Feature engineering.

### 7.2 Exploratory Data Analysis

- Descriptive statistics.
- Distribution analysis.
- Monthly and seasonal trends.
- City comparisons.
- Correlation analysis.
- Outlier investigation.
- Visual exploration.

### 7.3 Statistical Analysis

Potential methods:

- Mean, median, variance and standard deviation.
- Percentiles and IQR.
- Pearson and Spearman correlation.
- Hypothesis testing.
- Confidence intervals.
- Linear and multiple regression.

Methods must be selected and interpreted appropriately.

### 7.4 Anomaly Detection

Potential methods:

- Historical percentile thresholds.
- Z-scores.
- Rolling averages and deviations.
- Seasonal baselines.

Anomaly definitions must account for seasonal patterns.

### 7.5 Predictive Modelling

Potential methods:

- Moving-average baselines.
- Linear regression.
- Multiple regression.
- Suitable time-series forecasting methods.

Model evaluation may use:

- MAE.
- RMSE.
- R-squared where appropriate.

Time-series validation must respect chronological order and avoid data leakage.

### 7.6 Geospatial Analysis

Potential tools:

- GeoPandas.
- Shapely.
- Rasterio.
- Other justified geospatial libraries.

Potential work:

- Spatial data processing.
- Satellite raster analysis.
- Land surface temperature mapping.
- Urban spatial comparisons.

---

## 8. Proposed Technology Stack

### Programming and Analysis
- Python
- NumPy
- Pandas
- SciPy
- Scikit-learn

### Visualization
- Matplotlib
- Seaborn
- Power BI

### Database
- PostgreSQL
- SQLAlchemy

### Data Acquisition
- Requests
- REST APIs
- JSON processing

### Geospatial Analysis
- GeoPandas
- Shapely
- Rasterio, if required

### Development
- Visual Studio Code
- Git
- GitHub

Dependencies must be installed gradually and only when needed.

---

## 9. High-Level Data Pipeline

The proposed system follows this workflow:

1. Data acquisition from APIs and public datasets.
2. Raw data storage.
3. Data validation and quality checks.
4. Cleaning and transformation.
5. Dataset integration.
6. PostgreSQL storage where appropriate.
7. Exploratory data analysis.
8. Statistical investigation.
9. Geospatial analysis.
10. Anomaly detection.
11. Predictive modelling.
12. Visualization and reporting.

The architecture may evolve as data availability and implementation requirements become clearer.

---

## 10. Expected Final Deliverables

The intended deliverables are:

- Dedicated public GitHub repository.
- Documented data sources.
- Reproducible data acquisition scripts.
- Data-cleaning and validation pipeline.
- PostgreSQL database and SQL queries.
- Python analytical scripts.
- Exploratory analysis and visualizations.
- Statistical analysis report.
- Heat anomaly detection component.
- Evaluated predictive model.
- Satellite-derived land surface temperature analysis, if feasible.
- Geospatial visualizations, where supported.
- Interactive Power BI dashboard.
- Technical documentation.
- Final project report and presentation.

The scope may be adjusted to preserve implementation quality.

---

## 11. Development Environment

The developer uses:

- Operating System: Windows.
- Primary Editor: Visual Studio Code.
- Python Version: 3.14.7.
- Virtual Environment: `.venv`.
- GitHub Desktop for staging, commits and pushes.
- GitHub for version control and project hosting.

Python `.py` files are the primary development format.

Jupyter notebooks should only be introduced when they provide a meaningful advantage.

---

## 12. Project Development Principles

- Prioritize real and reproducible datasets.
- Never fabricate analytical findings.
- Maintain separation between raw, intermediate and processed data.
- Keep code modular and maintainable.
- Document important analytical decisions.
- Verify calculations and model performance.
- Avoid causal claims based solely on correlation.
- Distinguish actual measurements from derived indicators and predictions.
- Report uncertainty and limitations.
- Avoid unnecessary dependencies.
- Prefer a working and reliable system over an incomplete collection of advanced features.

---

## 13. Project Scope and Feasibility

This project is being developed as an internship project within a limited timeframe.

Core analytical functionality must take priority over optional advanced features.

The weather-analysis pipeline should remain useful independently of satellite processing.

Satellite analysis, advanced geospatial processing and sophisticated forecasting should be included only when the required data, time and technical feasibility support reliable implementation.

Do not claim neighbourhood-level or street-level predictive accuracy unless the data and validation genuinely support it.

---

## 14. Repository Separation

This repository is exclusively for the Urban Heat Intelligence System.

The developer maintains a separate learning repository:

https://github.com/alis1246/data-analytics-internship

Do not place project implementation files in the learning repository.

The two repositories must remain independent.
