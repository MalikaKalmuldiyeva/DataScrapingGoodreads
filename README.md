# Goodreads Listopia Web Scraping

This Algorithms and Programming coursework project turns Goodreads' [Best Books Ever list](https://www.goodreads.com/list/show/1.Best_Books_Ever) into a structured dataset. The notebook combines information from the list pages with details from individual book pages.

## Data and workflow

The saved notebook output shows **10,000 scraped rows and 9 columns** before cleaning. Each row represents a book listing. Fields include the title, author, average rating, rating count, review count, publication year, page count, Goodreads URL, and a generated ID.

- Collect titles, authors, and rating information with Python, Requests, and Beautiful Soup.
- Visit individual book pages to collect publication year, review count, and page count where available.
- Inspect missing values and duplicates, convert numeric fields, and validate values in pandas.
- Export the collected records to a CSV.

The data come from one Goodreads list and reflect what was visible at collection time. Missing detail fields and changes to page structure can affect the output.

## Explore the project

Open the [Jupyter notebook](final%20%281%29.ipynb) to see the workflow and saved outputs. The notebook uses Google Colab for file downloads. To rerun the data inspection and cleaning sections from an existing export, place `goodreads_dataset_10000_FINAL.csv` in the working directory. The notebook reads it with a semicolon separator and decimal commas.
