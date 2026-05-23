# Netflix Content Analysis — Exploratory Data Analysis

A comprehensive exploratory data analysis (EDA) of the Netflix titles dataset, uncovering patterns in content types, geographic distribution, genres, ratings, and key contributors across the platform.

---

## Dataset

- **Source:** Kaggle — `shivamb/netflix-shows`
- **Records:** 8,807 titles
- **Columns:** 12 original features (expanded to 15 after feature engineering)

### Features

| Column | Description |
|---|---|
| `show_id` | Unique identifier for each title |
| `type` | Movie or TV Show |
| `title` | Title of the content |
| `director` | Director(s) of the title |
| `cast` | Main cast members |
| `country` | Country of production |
| `date_added` | Date added to Netflix |
| `release_year` | Original release year |
| `rating` | Content rating (e.g. TV-MA, PG-13) |
| `duration` | Runtime in minutes or number of seasons |
| `listed_in` | Genre categories |
| `description` | Short synopsis |

---

## Project Structure

```
netflix-eda/
│
├── Untitled1.ipynb       # Main analysis notebook
├── README.md             # Project documentation
└── /kaggle/input/
    └── netflix_titles.csv
```

---

## Data Preprocessing

- Cast all object columns to `str` to handle mixed types
- Parsed `date_added` into datetime and extracted `month`, `year`, and `day`
- Extracted numeric duration via regex into a new `duration_numeric` column
- Cleaned `show_id` by stripping the leading `s` prefix and converting to integer
- Reset index and set `show_id` as the DataFrame index

---

## Analyses & Visualizations

### 1. Distribution of Content Types
Bar chart comparing total Movies vs TV Shows. Movies significantly outnumber TV Shows on the platform.

### 2. Top 10 Countries by Content Volume
Horizontal bar chart of the most prolific content-producing countries. The United States leads by a wide margin, followed by India and the United Kingdom.

### 3. Movie Duration Distribution
Histogram with KDE showing the spread of movie runtimes. The most common runtime clusters around 90 minutes.

### 4. Release Year vs. Year Added to Netflix
KDE plot comparing when content was originally released versus when it was added to Netflix — highlighting the platform's strong preference for recent content (post-2015).

### 5. Prolific Directors
Top 10 directors by number of titles. Rajiv Chilaka leads the list, followed by Raúl Campos & Jan Suter, and Suhas Kadav.

### 6. Content Rating Distribution
Bar chart of rating categories. TV-MA and TV-14 dominate, indicating the platform skews toward mature audiences.

### 7. Top 10 Most Frequent Actors
Cast column was exploded (split by comma) to count individual appearances. Anupam Kher tops the list, followed by Shah Rukh Khan and Julie Tejwani.

### 8. Numerical Variable Correlation
Heatmap of correlations across `release_year`, `month`, `year`, `day`, and `duration_numeric`. Most variables show weak correlations, with a mild negative relationship between `release_year` and `duration_numeric` (−0.26).

### 9. Top 20 Genres on Netflix
`listed_in` column exploded and counted. International Movies, Dramas, and Comedies are the top three genres across the library.

---

## Key Findings

- Netflix's catalog is **movie-heavy**, with roughly 2× more movies than TV shows.
- The **United States** dominates content production, but India ranks a strong second — reflecting Netflix's global expansion strategy.
- Typical movie runtime is **~90 minutes**, with a right-skewed distribution indicating some very long films.
- Netflix heavily favors **recent content**, with most additions dating from 2015 onward.
- **TV-MA** is the single most common rating, suggesting a mature-audience-first strategy.
- **Anupam Kher** and **Shah Rukh Khan** are the most frequently appearing actors, driven by India's large content volume.
- **International Movies** is the top genre tag, underscoring the platform's global content push.

---

## Dependencies

```
pandas
numpy
matplotlib
seaborn
re (standard library)
```

Install via:

```bash
pip install pandas numpy matplotlib seaborn
```

---

## How to Run

1. Download the dataset from Kaggle: [Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows)
2. Open `Netflix-Content-Analysis.ipynb` in Google Colab or Jupyter Notebook
3. Run all cells sequentially

---

## Author
Priya Maurya 

Data analysis performed as part of an exploratory data science project on the Netflix content library.
