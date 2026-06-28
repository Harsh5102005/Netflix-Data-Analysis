# Netflix Data Analysis and Visualization

This is a beginner-friendly data analysis project using Python, NumPy, Pandas, Matplotlib, and Seaborn. The project analyzes 8,000+ Netflix titles and finds trends across content type, genres, countries, release years, ratings, and movie duration.

## Project Objective

The goal of this project is to clean the Netflix dataset, perform exploratory data analysis, and build clear visualizations that explain useful business insights from the catalog.

## Tools Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset

The dataset used is `netflix_titles.csv`, which contains Netflix title information such as:

- Title name
- Type: Movie or TV Show
- Director and cast
- Country
- Date added
- Release year
- Rating
- Duration
- Genre/category
- Description

## Folder Structure

```text
netflix-data-analysis/
├── data/
│   └── raw/
│       └── netflix_titles.csv
├── outputs/
│   └── charts/
├── Netflix_Data_Analysis.ipynb
├── README.md
└── requirements.txt
```

## Analysis Performed

- Removed unwanted blank columns from the raw CSV.
- Checked missing values and handled important missing fields.
- Converted date columns into proper datetime format.
- Created new columns like `year_added`, `month_added`, `primary_country`, and `primary_genre`.
- Compared Movies and TV Shows.
- Found top genres and top countries.
- Analyzed release year trends.
- Analyzed ratings and movie durations.

## Key Insights

- Netflix has more Movies than TV Shows in this dataset.
- International Movies, Dramas, and Comedies are among the most common genres.
- The United States and India are major content-producing countries.
- Most titles in the dataset were released after 2000.
- TV-MA is one of the most common content ratings.

## How to Run

1. Open this folder in Jupyter Notebook or VS Code.
2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Open `Netflix_Data_Analysis.ipynb`.
4. Run all cells from top to bottom.

## Resume Description

**Netflix Data Analysis and Visualization | Python, NumPy, Pandas, Seaborn, Matplotlib**

- Cleaned and analyzed 8,000+ Netflix titles using Python and Pandas.
- Conducted exploratory data analysis to identify trends across genres, countries, release years, and content types.
- Built visualizations using Matplotlib and Seaborn to communicate key insights.
