# Absolute Cinema

Do highly rated movies attract more audience votes? In this team project for SDS 311 Data Wrangling, we built a dataset from the Kinogo film catalog and explored the relationship between ratings and engagement in Power BI.

## Data and approach

Each row is a Kinogo film listing. We started with **11,982 scraped listings** and retained **9,668 listings and 13 variables** after cleaning. The data include genre, runtime, vote counts, and ratings from Kinogo, IMDb, and Kinopoisk.

We standardized runtimes and ratings, removed duplicate titles, and filtered out records missing essential fields. We used a log transformation to handle the skew in vote counts. The dashboard includes filters for genre and release year.

## What we found

Higher-rated films tended to receive more votes, with substantial variation among films at similar ratings. Vote counts reflect engagement on Kinogo and can also depend on how visible films are on that platform.

## My contribution

I scraped the Kinogo catalog using Python and Beautiful Soup and cleaned the raw movie records for the team's analysis.

## Explore the project

- [Python notebook](AbsoluteCinema_code.ipynb) and [cleaned dataset](AbsoluteCinema_dataset.xls)
- [Power BI dashboard](AbsoluteCinema_dashboard.pbix) — download and open in Power BI Desktop.
- [Project report](AbsoluteCinema_report.pdf) and [presentation](AbsoluteCinema_presentation.pdf)
