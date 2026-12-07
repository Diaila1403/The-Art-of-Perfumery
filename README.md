# The Art of Perfumery
## Exploring Global Fragrance Trends

**Author:** Diaïla Diallo  
**School:** ESILV  
**Course:** Programming for Data Science  
**Instructor:** Hugo Alatrista-Salas  
**Academic year:** 2026–2027

## Project Overview

This project explores global fragrance trends using data science, machine learning and interactive data visualization.

The objective is to identify common fragrance notes, discover associations between ingredients, analyse temporal trends and explore geographic differences.

## Datasets

- [Fragrantica Fragrance Dataset](https://www.kaggle.com/datasets/olgagmiufana1/fragrantica-com-fragrance-dataset): 24,063 fragrances from 53 countries.
- [World Bank Population Data](https://data.worldbank.org/indicator/SP.POP.TOTL): population statistics for 2023.

## Analysis and Methodology

The project includes six complementary analyses:

1. **Grouping:** identification of the most frequent fragrance notes.
2. **Frequent Pattern Mining:** discovery of fragrance note associations using Apriori.
3. **Temporal Analysis:** forecasting unisex fragrance trends using Prophet.
4. **Spatial Analysis:** geographic clustering using OPTICS and K-Means.
5. **Fragrance Signatures:** comparison of fragrance compositions across countries.
6. **Population Analysis:** comparison of fragrance representation relative to population size.

## Key Findings

- Musk is the most frequent fragrance note (45.5%).
- Saffron and oud have the strongest association, with a lift of 5.73.
- The share of unisex fragrances increased from 13.2% in 2000 to 52.3% in 2023.
- Prophet achieved a MAE of 3.69 percentage points, compared to 4.81 for the naive baseline.
- K-Means grouped 53 countries into seven geographic clusters.
- Musk appears in 63% of recorded Brazilian fragrances.
- The UAE has the highest population-adjusted ratio, with 11.64 fragrances per million inhabitants in 2023.

## Technologies

Python, Pandas, NumPy, Plotly, Scikit-learn, Mlxtend, Prophet, CountryInfo, Pycountry and Jupyter Notebook.

## Repository Structure

| File | Description |
|---|---|
| Diallo notebook.ipynb | Complete analysis and Python implementation |
| Diallo dashboard.html | Interactive visualization dashboard |
| fra_cleaned.csv | Fragrantica dataset |
| API_SP/ | World Bank population dataset |
| README.md | Project documentation |

## How to Run

1. Download or clone this repository.
2. Install the required Python libraries.
3. Open `Diallo notebook.ipynb` in Jupyter Notebook.
4. Run all cells.
5. Open the generated `Diallo_dashboard.html` file in a web browser.

## Interactive Dashboard

The dashboard presents the six analytical indicators and three key statistics through interactive Plotly visualizations.

A generated version is available in this repository as [Diallo dashboard.html](Diallo%20dashboard.html). Download the file and open it in a web browser.

## Limitations

The dataset represents recorded fragrances rather than the entire perfume market. The results do not directly measure sales, production or consumer preferences. Forecasts are estimates based on historical trends.
