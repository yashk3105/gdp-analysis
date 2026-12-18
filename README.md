# What explains a country's GDP per capita?

An analysis of 224 countries and territories using World Bank and CIA World Factbook data: which factors track income most closely, and how well they predict it.

## Results

| Model | R² on test data | Typical error (RMSE) |
|---|---|---|
| Linear regression | 0.72 | $14,802 |
| **Random forest** | **0.84** | **$7,158** |

The random forest explained more of the variation and cut the typical error by about half.

![Predicted against actual GDP per capita for each country, colored by region. Most points sit close to the diagonal.](images/predicted-vs-actual.png)

*Includes both training and test countries.*

## Strongest relationships with GDP per capita

| Factor | Correlation |
|---|---|
| Birth rate | −0.55 |
| Infant mortality | −0.48 |
| Service sector share | +0.44 |
| Agriculture share | −0.44 |
| Population density | +0.43 |
| Literacy | +0.39 |

These are correlations, not causes.

## How it works

1. Fill missing values with the median for the country's region, or the most common value for climate.
2. Explore income by region, economic sector and social factors.
3. Train both models on 70% of the countries and test them on the other 30%.

**Limits:** the results come from one random split without a fixed seed, so exact scores change a little on each run. With 224 rows, cross-validation would give a more reliable estimate.

## Run it

Open `GDP Analysis.ipynb` in Jupyter. The notebook reads `World.csv`, which isn't included here. It was written in 2021, so newer pandas versions need small changes.

**Built with:** Python, pandas, scikit-learn, Matplotlib, seaborn
