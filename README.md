#  Global Land Temperature Trend Analysis

A data analysis project exploring how global land temperature and measurement uncertainty evolved over time, with a simple forecast of the temperature trend up to 2025.

---

##  Project Overview

This project analyzes historical global land temperature data to answer three main questions:

* How has the global land temperature changed since 1850?
* How has scientific uncertainty evolved over time?
* What does a simple trend-based forecast suggest for 2025?

The project combines data cleaning, annual aggregation, exploratory analysis, and a basic predictive model.

---

##  Dataset

The dataset contains historical temperature observations, including:

* `LandAverageTemperature`
* `LandAverageTemperatureUncertainty`
* `LandMaxTemperature`
* `LandMinTemperature`
* `LandAndOceanAverageTemperature`

The analysis mainly focuses on:

* **LandAverageTemperature**
* **LandAverageTemperatureUncertainty**

---

##  Data Preparation

The workflow includes several preprocessing steps:

* removal of duplicate dates
* forward filling of missing values for time-series consistency
* outlier detection using the IQR method
* conversion of dates to datetime format
* filtering observations from **1850 onwards**
* aggregation of monthly observations into annual averages

---

##  Analysis

The project examines two key trends:

### 1. Temperature Trend

The evolution of annual average land temperature over time.

### 2. Uncertainty Trend

The evolution of annual average measurement uncertainty, used as a proxy for scientific confidence.

The analysis also includes:

* summary statistics
* correlation analysis
* historical visualization with uncertainty bands

---

##  Forecasting

A simple linear regression trend is fitted on data from **1950 onwards** to project the temperature trend up to **2025**.

This forecast is intended as a basic trend illustration rather than a full climate prediction model.

---

##  Tech Stack

* Python
* pandas
* numpy
* matplotlib
* Jupyter Notebook

---

##  Project Structure

```plaintext
ground-temperature-analysis/
│
├── data/
│   └── DHS4_Data_Altobelli_Cornu_Nay_Perion.csv
├── notebooks/
│   └── Ground Temperature.ipynb
├── outputs/
│   └── figures/
├── README.md
├── requirements.txt
└── .gitignore
```

---

##  How to Run

1. Install dependencies:

```bash
pip install -r requirements.txt
```

2. Launch Jupyter Notebook:

```bash
jupyter notebook
```

3. Open:

```plaintext
Ground Temperature.ipynb
```

4. Run the notebook step by step.

---

##  Key Learning Points

This project demonstrates:

* time-series cleaning
* missing data handling
* annual aggregation
* outlier detection
* data visualization
* simple forecasting
* interpretation of uncertainty in scientific data

---

##  Limitations

* the forecasting model is intentionally simple
* linear regression does not capture all climate dynamics
* uncertainty is used here as an analytical indicator, not a full scientific confidence framework



---

##  Author

Academic project focused on climate data analysis and trend forecasting.
