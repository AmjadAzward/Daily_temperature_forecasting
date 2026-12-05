# Daily Minimum Temperature Forecasting

<div align="center">

**Time Series Forecasting Mini-Project**

Forecasting daily minimum temperature in Melbourne and measuring how forecast error changes as the forecast horizon gets longer.

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Statsmodels](https://img.shields.io/badge/Statsmodels-Time_Series-4051B5?style=for-the-badge)

</div>

---

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Dataset](#dataset)
- [Project Workflow](#project-workflow)
- [Forecasting Models](#forecasting-models)
- [Results and Model Comparison](#results-and-model-comparison)
- [Key Findings](#key-findings)
- [Technologies Used](#technologies-used)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Future Improvements](#future-improvements)
- [References](#references)
- [Author](#author)

## Project Overview

This project analyses ten years of daily minimum temperatures in **Melbourne, Australia (1981-1990)** and forecasts the **next 30 days**.

The series has a strong yearly cycle and no meaningful trend. The project fits AR, MA and ARIMA models to the daily data, compares them with simple baselines including a same-day-of-year climatology, studies how error grows with the forecast horizon, and fits a SARIMA model on monthly averages.

The work follows a five-day time-series forecasting workflow, from initial data exploration through model evaluation and interpretation. Data are always split in time order and never shuffled.

## Objectives

- Explore the yearly cycle and the daily noise in the temperature series.
- Check the data for non-numeric entries, missing days and outliers.
- Convert daily data to monthly averages and compare the two views.
- Test stationarity with ADF and KPSS and use ACF/PACF to choose AR and MA orders.
- Fit moving-average, AR, MA and ARIMA models and compare them with naive and climatology baselines.
- Measure forecast error at 7-day and 30-day horizons, and averaged over 24 forecast windows.
- Explain why daily models are harder to tune than monthly models.

## Dataset

The project uses the **Daily Minimum Temperatures in Melbourne** dataset.

| Property | Description |
|---|---|
| Dataset | Daily minimum temperature, Melbourne, Australia |
| Time period | 1 January 1981 - 31 December 1990 |
| Number of observations | 3,650 rows (3,652 days after filling two missing days) |
| Frequency | Daily |
| Target variable | Minimum temperature |
| Unit | Degrees Celsius |
| Summary | Mean 11.2, standard deviation 4.1, range 0.0 to 26.3 |
| Odd entries | None found (all values numeric) |

The file omits 31 December 1984 and 31 December 1988; these two days are filled by linear interpolation. If the CSV is missing, the notebook downloads it from the original public source.

## Project Workflow

The project is organised around five stages:

### Day 1 - Data Import and Exploration

- Load the data, convert dates and set a daily index.
- Check for non-numeric or odd temperature entries.
- Plot the full ten-year series.

### Day 2 - Time-Series Components and Exploratory Analysis

- Plot 30-day rolling mean and standard deviation.
- Decompose the series (additive, period 365) and describe the yearly cycle.
- Draw a box plot of temperature by month.

### Day 3 - Preprocessing and Stationarity

- Handle missing values and flag outliers on the de-seasonalised residual.
- Resample to monthly means and compare with the daily plot.
- Run ADF and KPSS tests on daily and monthly series.
- Plot ACF and PACF to choose AR and MA orders.

### Day 4 - Forecasting Models

- Fit AR, MA and ARIMA models on the daily data (orders chosen by AIC).
- Build moving-average, naive and climatology baselines.
- Fit SARIMA with period 12 on monthly averages.

### Day 5 - Evaluation and Interpretation

- Hold out the last 30 days as test data and compute MAE, MSE, RMSE and MAPE.
- Compare 7-day and 30-day forecast error.
- Average absolute error by horizon over 24 forecast windows.
- Produce a 30-day forecast for January 1991.

## Forecasting Models

Seven forecasting approaches are compared:

| Model | Description |
|---|---|
| Moving Average (30 days) | Mean of the last 30 days, held flat. |
| Naive | Last observed value, held flat. |
| Climatology | Average of the same calendar day in past years, smoothed over 15 days. |
| AR(7) | Autoregressive model; order chosen by AIC. |
| MA(10) | Moving-average model; order chosen by AIC. |
| ARIMA(3,0,1) | Chosen by AIC from 15 combinations; d = 0 because the series passes both stationarity tests. |
| SARIMA(0,0,2)(0,1,1,12) | Seasonal model fitted to monthly mean temperatures. |

MAPE can mislead when values are near zero. The test window ranges from 10.0 to 20.5 degrees C, so MAPE is usable here, but over the whole series the minimum is 0.0 degrees C.

## Results and Model Comparison

The last 30 days (2 to 31 December 1990) form the test set; everything earlier is training data.

| Model | MAE | RMSE | MAPE |
|---|---:|---:|---:|
| **Climatology (same day, past years)** | **1.85** | **2.68** | **12.2%** |
| Naive (last value) | 1.88 | 2.73 | 12.1% |
| Moving average (30 days, flat) | 2.28 | 3.08 | 14.5% |
| AR(7) | 2.53 | 3.20 | 16.2% |
| ARIMA(3,0,1) | 2.44 | 3.21 | 15.5% |
| MA(10) | 3.10 | 3.76 | 19.8% |

*MAE and RMSE are in degrees Celsius. Lower values indicate lower forecast error.*

**The simple climatology had the lowest error**, followed closely by the naive forecast. The best required models were AR(7) (RMSE 3.20) and ARIMA(3,0,1) (RMSE 3.21). The monthly SARIMA model was far more accurate in relative terms (MAE 0.60, RMSE 0.80, MAPE 5.5% on the 12 months of 1990).

## Key Findings

- There is a strong yearly cycle: monthly means range from 6.7 degrees C (July) to 15.4 degrees C (February), and trend plus seasonality explain about 60% of daily variance. There is no meaningful long-term trend.
- The daily series passes both ADF and KPSS (d = 0), but a strong seasonal cycle remains, because ADF looks for stochastic trends rather than repeating seasonality.
- The ACF decays very slowly while the PACF cuts off after lag 1, so an MA model needs many terms; MA(10) was the worst model.
- In the single 30-day window the 7-day error was larger than the 30-day error, so one window is too noisy to show horizon effects.
- Averaged over 24 windows, ARIMA error rises from about 1.2 degrees C on day 1 to about 2.3 by day 2 and then levels off near 2 to 2.5, as forecasts revert to the mean.
- Daily data are harder to model: residual noise is 2.5 degrees C against 0.8 for monthly means, and a yearly period of 365 days cannot be handled by a standard seasonal ARIMA.

### 30-Day Forecast for January 1991

ARIMA(3,0,1) refitted on all 3,652 days gives a nearly flat forecast of about 13.0 to 13.1 degrees C, with a 95% interval of roughly 8 to 18 degrees C on day 1 widening to 7 to 20 by day 30. The January climatology is warmer (14.6 to 15.3 degrees C), so the ARIMA forecast is probably too cool for midsummer.

Use short-horizon forecasts for specific decisions and the seasonal average for planning beyond about three days.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Jupyter Notebook | Analysis and experimentation |
| Pandas | Data loading, manipulation and time-series indexing |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| Statsmodels | Decomposition, stationarity tests, smoothing, ARIMA and SARIMA |
| Scikit-learn | Forecast evaluation metrics |

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/AmjadAzward/Daily_Temperature_Forecasting.git
cd Daily_Temperature_Forecasting
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv
```

Activate it:

**macOS / Linux**

```bash
source venv/bin/activate
```

**Windows**

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install pandas numpy matplotlib statsmodels scikit-learn jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `daily_temperature_forecasting.ipynb` and run the cells from top to bottom (Kernel > Restart & Run All). The notebook also works in Google Colab.

> **Dataset note:** Keep `daily_min_temperatures.csv` in the same directory as the notebook. If it is missing, the notebook downloads it from the original public source (internet connection required). The full run takes about two to three minutes.

## Project Structure

```text
Daily_Temperature_Forecasting/
│
├── daily_temperature_forecasting.ipynb
│   └── Complete five-stage analysis and forecasting workflow (executed, with outputs)
│
├── daily_min_temperatures.csv
│   └── Melbourne daily minimum temperatures (1981-1990)
│
├── daily_temperature_forecasting_report.pdf
│   └── Project report: findings, charts and model evaluation
│
├── daily_temperature_forecasting_report.docx
│   └── Editable Word version of the report
│
├── figures/
│   └── Charts used in the report
│
├── results/
│   └── Metric tables and forecasts exported as CSV
│
└── README.md
    └── Project documentation
```

*The notebook creates the `figures/` and `results/` folders when it is run.*

## Future Improvements

- Add Fourier terms for the yearly cycle to a daily regression with ARMA errors.
- Test exogenous variables such as pressure, humidity and cloud cover.
- Produce probabilistic forecasts and evaluate interval coverage.
- Compare against more stations and years.

## References

1. Daily minimum temperatures in Melbourne, Australia, 1981-1990. Time Series Data Library (R. J. Hyndman). https://github.com/jbrownlee/Datasets
2. Box, G. E. P., Jenkins, G. M., Reinsel, G. C., & Ljung, G. M. *Time Series Analysis: Forecasting and Control*. Wiley.
3. Hyndman, R. J., & Athanasopoulos, G. *Forecasting: Principles and Practice*. https://otexts.com/fpp3/
4. Statsmodels documentation. https://www.statsmodels.org/
5. Scikit-learn documentation. https://scikit-learn.org/stable/

## Author

**Amjad Azward**

- GitHub: [@AmjadAzward](https://github.com/AmjadAzward)
- Email: amjadazward693@gmail.com

---

<div align="center">

**Daily Minimum Temperature Forecasting | Time Series Analysis | Python**

</div>
