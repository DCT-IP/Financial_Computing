# Inflation Tracker
A Python-based inflation analysis tool that retrieves Consumer Price Index (CPI) data, calculates inflation rates, analyses price movements across consumption categories and compares personalized inflation against official CPI.

## 1. Overview
Inflation measures the rate at which the general price level of goods and services changes over time.

However, official inflation figures do not necessarily represent the experience of every household. Different households have different consumption patterns and expenditure distributions.

This project aims to build an inflation tracker that explores both official inflation measures and personalized inflation based on individual consumption baskets.

## 2. Objectives
- Retrieve and process CPI data.
- Calculate month-on-month and year-on-year inflation.
- Analyse inflation across different consumption categories.
- Construct a personalized consumption basket.
- Calculate personalized inflation using consumption weights.
- Compare personalized inflation against official CPI inflation.
- Visualize inflation trends and category-wise contributions.

## 3. Features
### CPI Data Analysis
- Retrieve historical CPI observations.
- Organize data by date and consumption category.
- Handle missing observations and inconsistent frequencies.
- Calculate and maintain price indices.

### Inflation Calculations
- Month-on-month inflation.
- Year-on-year inflation.
- Cumulative inflation.
- Annualized inflation.
- Rolling average inflation.

### Category-wise Analysis
- Compare inflation across consumption categories.
- Analyse category-wise price movements.
- Calculate weighted category contributions.
- Identify categories contributing most to overall inflation.

### Personalized Consumption Basket
- Define a custom basket of goods and services.
- Assign consumption weights to different categories.
- Calculate a personalized price index.
- Calculate personalized inflation.
- Compare personalized inflation with official CPI.

## 4. Mathematical Foundations
The project uses the following mathematical concepts.

**Percentage Change**

\[
\%\Delta P =
\frac{P_t-P_{t-1}}{P_{t-1}}\times100
\]

**Month-on-Month Inflation**

\[
\pi_{MoM} =
\frac{CPI_t-CPI_{t-1}}{CPI_{t-1}}\times100
\]

**Year-on-Year Inflation**

\[
\pi_{YoY} =
\frac{CPI_t-CPI_{t-12}}{CPI_{t-12}}\times100
\]

**Weighted Price Index**

\[
I_t =
\frac{\sum_i w_iP_{i,t}}
{\sum_i w_iP_{i,0}}\times100
\]

**Compound Growth**

\[
P_n=P_0(1+r)^n
\]

Additional statistical methods include arithmetic and weighted averages, variance, standard deviation, rolling averages and percentage distributions.

## 5. Technology Stack
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Streamlit (planned dashboard)

Jupyter Notebook will be used for exploratory analysis and validating calculations.

## 6. Project Structure
```text
Inflation-Tracker/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   └── exploratory_analysis.ipynb
│
├── src/
│   ├── data_collection.py
│   ├── data_cleaning.py
│   ├── inflation.py
│   ├── price_index.py
│   ├── statistics.py
│   └── visualization.py
│
├── outputs/
│   ├── figures/
│   └── reports/
│
├── tests/
│
├── app.py
├── requirements.txt
└── README.md
```

The structure may evolve as implementation progresses.

## 7. Development Roadmap
| Stage | Description |
|---|---|
| 1 | Data collection and exploration |
| 2 | Data cleaning and preprocessing |
| 3 | CPI and price index construction |
| 4 | Inflation calculations |
| 5 | Category-wise inflation analysis |
| 6 | Personalized consumption basket |
| 7 | Statistical analysis and visualizations |
| 8 | Interactive dashboard |
| 9 | Testing, validation and documentation |

## 8. Data Sources
The project will primarily focus on Indian CPI data.
Potential sources include:
- Ministry of Statistics and Programme Implementation (MoSPI).
- National Statistical Office (NSO).
- Other official government statistical publications where relevant.
Data sources, observation frequencies and methodological differences will be documented during implementation.

## 9. Expected Outcome
A functional inflation analysis application capable of:
- Tracking historical inflation.
- Comparing inflation across categories.
- Analysing changes in consumer prices.
- Estimating inflation for a personalized consumption basket.
- Comparing individual consumption-based inflation with official CPI inflation.

The project is intended as an educational and analytical tool, not an official inflation forecasting or statistical publication system.

---

**Project:** Inflation Tracker  
**Repository:** Financial Computing Lab  
**Status:** In Development