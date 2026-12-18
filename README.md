# Predicting Electricity Access in African Countries

A team capstone exploring whether economic and demographic indicators can help predict electricity access across selected African countries, in support of Sustainable Development Goal 7 (affordable and clean energy).

## Project files

- `SDG7_Africa_Electricity_Access_Capstone.ipynb` — analysis, data cleaning, visualisations, model comparisons, findings, and limitations.
- `SDG7_Africa_Electricity_Access_Capstone.html` — browser-friendly rendered version of the notebook.
- `data/wdi_africa_sdg7.csv` — World Bank indicator data used by the notebook.

This is collaborative capstone work. The public copy omits teammate names and student numbers. The original course assignment brief is not included.

## Research question

Can GDP per capita, urbanisation, and renewable-electricity share help predict the percentage of a country's population with access to electricity?

The project uses 45 selected African countries over 2012–2021 (450 country-year observations). It compares a mean baseline, linear regression models, and a log-GDP experiment. The notebook discusses the train/test split, missing values, model results, and responsible-use limitations.

## Data source

World Bank World Development Indicators (WDI), downloaded 28 November 2026. The notebook records the indicator codes, cleaning decisions, and analysis details. See the notebook for the source link and methodology.

## View the project

Open the `.ipynb` file in VS Code with the Jupyter extension, or open the `.html` file in a browser. To rerun the notebook, create a Python environment and install the packages listed in `requirements.txt`, then run the notebook from the project root so its relative data path works.

## Main limitation

The dataset is a small, selected country-year sample. The results show associations and rough predictive patterns; they do not establish causes or support decisions about where energy funding should go. National averages also hide differences within countries.

