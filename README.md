# steam-review-sentiment

STA141B Final Project: **Before and After the Patch: Measuring Player Sentiment Around Steam Game Updates**

## Research question

How does player sentiment on Steam change after major game updates, and what do players complain about most in the reviews that follow?

- **H1:** The share of positive reviews changes significantly in the 14 days after a major update compared with the 14 days before.
- **H2:** Negative reviews after an update mention bugs, performance, and monetization more often than negative reviews before the update.

## Data sources

All public, no API keys needed.

| Source | Endpoint | Used for |
|---|---|---|
| Steam reviews | `api.steampowered.com/IUserReviewsService/GetAppReviews/v1/` | Review text, date, thumbs up/down, playtime |
| Steam News API | `api.steampowered.com/ISteamNews/GetNewsForApp/v2/` | Update announcements and dates |
| Steam store API | `store.steampowered.com/api/appdetails` | Name, developer, release date, genres |
| SteamSpy | `steamspy.com/api.php` | Tags, owner estimates |

## Games

| Game | App ID | Group |
|---|---|---|
| Helldivers 2 | 553850 | Action / Co-op |
| Phasmophobia | 739630 | Action / Co-op |
| No Man's Sky | 275850 | Survival / Exploration |
| Enshrouded | 1203620 | Survival / Exploration |
| Palworld | 1623730 | Survival / Exploration |
| Satisfactory | 526870 | Building / Strategy |
| Cities: Skylines II | 949230 | Building / Strategy |
| Manor Lords | 1363080 | Building / Strategy |

## Repo structure

```
data/raw/          raw API responses (reviews, news, store, steamspy)
data/processed/    steam.db (SQLite) and clean_reviews.csv.gz (clean, analysis-ready reviews)
notebooks/         01_collect.ipynb, 02_clean.ipynb, 03_analysis.ipynb
figures/           figures used in the report (made by 03_analysis.ipynb)
tables/            summary tables used in the report (made by 03_analysis.ipynb)
```

## How to run

```
pip install -r requirements.txt
```

1. `notebooks/01_collect.ipynb`: downloads all data and builds `data/processed/steam.db`. Every download is cached, so re-running skips files that already exist.
2. `notebooks/02_clean.ipynb`: builds one clean, analysis-ready table of reviews (no analysis) and saves it to `data/processed/clean_reviews.csv.gz`. The notebook ends with a data dictionary describing every column. Load it with:
   ```python
   import pandas as pd
   reviews = pd.read_csv("../data/processed/clean_reviews.csv.gz")
   reviews[["review", "clean_text", "tokens"]] = reviews[["review", "clean_text", "tokens"]].fillna("")
   ```
3. `notebooks/03_analysis.ipynb`: regex text cleaning, two-proportion z-tests (H1), NLTK tokenizing, stop words, lemmatizing and word frequencies, keyword complaint themes (H2), a TF-IDF + Naive Bayes text sentiment classifier with an ROC curve, figures, and tables. Reads only from `steam.db`, so it never calls an API.

Notebooks 02 and 03 download three small NLTK data files the first time they run.

## Database tables

- `games`: one row per game (metadata from Steam store and SteamSpy)
- `updates`: one row per studied update, with review window start and end
- `news`: official Steam announcements per game
- `reviews`: one row per English review

## Clean data (`clean_reviews.csv.gz`)

One row per review (57,857 rows, 31 columns), each matched to exactly one update window, with the original text, cleaned text (`clean_text`), standardized words (`tokens`), before/after labels, days from the update, and reviewer details. See the data dictionary at the end of `02_clean.ipynb`.

## How to Download the Cleaned Data:
1. Clone the repo
git clone https://github.com/tsankar13/steam-review-sentiment.git
cd steam-review-sentiment
pip install -r requirements.txt

2. Inside a notebook
import pandas as pd
reviews = pd.read_csv("../data/processed/clean_reviews.csv.gz")
reviews[["review", "clean_text", "tokens"]] = reviews[["review", "clean_text", "tokens"]].fillna("")
