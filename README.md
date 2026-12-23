# Movie Insights

Exploratory analysis of the TMDB 5000 Movies dataset with Python and pandas.

## Dataset
[TMDB 5000 Movie Dataset](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata) on Kaggle.
Download `tmdb_5000_movies.csv` and `tmdb_5000_credits.csv` and place them in a `data/` folder.

## Notebooks
1. `01_cleaning.ipynb` - merging, parsing JSON columns, cleaning
2. `02_genre_analysis.ipynb` - revenue, profit, ROI and ratings by genre

## Setup
    python -m venv .venv
    .venv\Scripts\activate
    pip install -r requirements.txt

## Tools
Python, pandas, matplotlib