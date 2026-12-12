# TMDB Movies – Exploratory Data Analysis (EDA)

## Project Overview
This project collects movie information from The Movie Database (TMDB) API and explores the resulting movie dataset with Python. The analysis focuses on movie ratings, popularity, budgets, revenue, estimated profit, genres, original languages, production countries, runtime, and release-year trends.

## Objectives
- Retrieve movie records from the TMDB API and store them in CSV format.
- Inspect dataset structure, data types, missing values, and duplicate records.
- Prepare release dates and numeric analysis fields.
- Compare highly rated, popular, and highest-grossing movies.
- Explore release trends, rating/runtime distributions, budgets, and revenue.
- Analyze genres, languages, production countries, and average ratings/runtime by genre.
- Examine relationships such as budget vs. revenue and popularity vs. rating.

## Project Files
| File | Description |
|---|---|
| `TMDB_Fetch_Data.ipynb` | Notebook that requests movie data from the TMDB API and prepares the CSV dataset. |
| `TMDB_Movies_EDA_Project.ipynb` | Main notebook for data cleaning, tables, charts, and interpretation. |
| `tmdb_movies_eda.csv` | Movie dataset used by the EDA notebook. |

## Technologies and Libraries
- Python
- Jupyter Notebook
- Requests – API requests
- Pandas – data handling and analysis
- NumPy – numerical operations
- Matplotlib and Seaborn – visualizations
- TMDB API – movie data source

## Data Source and API Setup
Movie data is retrieved from the [TMDB API](https://developer.themoviedb.org/docs). To fetch data, create your own TMDB API read access token and provide it securely through an environment variable. Do not commit API tokens or other credentials to a public repository.

For example, set an environment variable named `TMDB_API_TOKEN` and update the fetch notebook to read that variable rather than storing a token directly in the notebook. The current `TMDB_Fetch_Data.ipynb` contains a hard-coded bearer token: **revoke/rotate that token in your TMDB account before sharing or publishing this project**, then replace the hard-coded value with environment-variable loading.

## Analysis Workflow
### 1. Fetch the data
- Configure the TMDB API token and base API URL in `TMDB_Fetch_Data.ipynb`.
- Send API requests, collect movie records, and save the resulting dataset as `tmdb_movies_eda.csv`.

### 2. Explore and prepare the data
- Load `tmdb_movies_eda.csv`.
- Review sample rows, columns, data types, descriptive statistics, missing values, and duplicates.
- Convert release dates and relevant numeric fields for analysis.
- Derive estimated profit (revenue minus budget) and profit margin where the required values are available.

### 3. Analyze and visualize
- Review tables of top-rated, most popular, highest-revenue, and highest-estimated-profit movies.
- Explore yearly movie counts and distributions of ratings, runtime, budgets, and revenue.
- Compare budget with revenue and popularity with rating.
- Analyze genre frequency, original languages, and production countries.
- Compare average rating and runtime across genres.
- Review the final key findings and write a conclusion supported by the dataset.

## How to Run
1. Install Python 3 and Jupyter Notebook (or use JupyterLab/VS Code).
2. Open a terminal in this folder.
3. Install the required libraries:
   ```bash
   pip install pandas numpy requests matplotlib seaborn jupyter
   ```
4. If you need to fetch a fresh dataset, configure your TMDB API token securely and run `TMDB_Fetch_Data.ipynb`.
5. Ensure `tmdb_movies_eda.csv` is in this folder.
6. Open and run `TMDB_Movies_EDA_Project.ipynb` from top to bottom.

## Interpretation and Limitations
- Popularity is a TMDB metric and should not be treated as the same thing as audience rating.
- Estimated profit is only revenue minus budget; it does not account for marketing, distribution, revenue sharing, or other costs.
- Missing or zero budget/revenue values can affect financial comparisons.
- Genre and production-country counts can include a movie in multiple categories when multiple values are listed.
- Confirm the currency and meaning of financial fields from the source before making direct financial comparisons.
