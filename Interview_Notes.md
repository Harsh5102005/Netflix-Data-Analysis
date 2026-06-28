# Interview Notes

## Project Title

Netflix Data Analysis and Visualization using Python

## Short Explanation

I worked on a Netflix titles dataset with more than 8,000 records. I cleaned the data using Pandas, handled missing values, created new columns for analysis, and used Matplotlib and Seaborn to visualize trends in content type, genres, countries, release years, ratings, and movie duration.

## What I Did

- Loaded the CSV file into a Jupyter Notebook.
- Checked dataset shape, columns, data types, and missing values.
- Removed extra blank columns from the raw file.
- Filled missing values in important columns such as director, cast, country, rating, and duration.
- Converted the `date_added` column into datetime format.
- Created new columns like `year_added`, `month_added`, `primary_country`, and `primary_genre`.
- Compared Movies and TV Shows.
- Found the most common genres and countries.
- Analyzed release year trends and rating distribution.
- Created visualizations using Matplotlib and Seaborn.

## Key Findings

- Movies are more common than TV Shows in this dataset.
- International Movies, Dramas, and Comedies are among the most frequent genres.
- The United States, India, and the United Kingdom are major content-producing countries.
- Most titles were released after 2000.
- TV-MA and TV-14 are among the most common ratings.
- Most movies have a duration around the standard movie length range.

## Skills Shown

- Python basics
- Pandas data cleaning
- NumPy usage
- Exploratory Data Analysis
- Data visualization
- Jupyter Notebook presentation
- Business insight communication

## Resume Points

- Cleaned and analyzed 8,000+ Netflix titles using Python and Pandas.
- Conducted exploratory data analysis to identify trends across genres, countries, release years, and content types.
- Built visualizations using Matplotlib and Seaborn to communicate key insights.

## Possible Interview Questions

**Q. Why did you fill missing values with Unknown?**  
Because columns like director, cast, and country are text columns. Instead of deleting many rows, I filled missing values with `Unknown` so the dataset size remained useful for analysis.

**Q. Why did you split genres and countries?**  
Some titles have multiple genres or countries in one cell. Splitting them helps count each genre or country correctly.

**Q. What was your main insight?**  
The catalog is movie-heavy, and international content is very important in the Netflix library.

**Q. What can be improved in this project?**  
I can improve it by adding an interactive dashboard using Power BI, Tableau, Streamlit, or Plotly.
