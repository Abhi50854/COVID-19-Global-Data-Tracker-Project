
# COVID-19 Global Data Tracker

This project analyzes global COVID-19 trends—**cases, deaths, and vaccinations**—using the Our World in Data dataset.
It includes data cleaning, exploratory data analysis (EDA), charts, and a short insights summary.

## How to Run
1. Download the dataset: `owid-covid-data.csv` from Our World in Data.
2. Put the file next to the notebook.
3. Open `COVID19_Global_Data_Tracker.ipynb` and run cells from top to bottom.

## Key Features
- Clean & filter data for selected countries (defaults: United States, India, Kenya, Nepal).
- Time-series charts for total cases, deaths, and daily new cases.
- Death-rate analysis (`total_deaths / total_cases`).
- Vaccination progress (cumulative + per-hundred).
- (Optional) Choropleth map with Plotly.
- Auto-generated quick insights for presentation.

## Tech Stack
- Python, Jupyter
- pandas, numpy
- matplotlib (charts)
- plotly (optional map)

## Deliverables
- Jupyter Notebook with code, visuals, and narrative cells.
- Optional CSV export of key metrics: `covid_latest_metrics.csv`.

> This repository is for educational analysis using public data. Please review and adapt as needed.
