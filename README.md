# Data Collection Using Python Web Scraping

## Project Overview
This project demonstrates how to collect structured data from a website using Python web scraping techniques.

The project uses [Books to Scrape](https://books.toscrape.com/), a practice website designed for learning web scraping.

A total of 1,000 books were collected across 50 catalogue pages.

## Objectives
- Understand the fundamentals of web scraping.
- Extract structured information from webpages.
- Automate data collection using Python.
- Organise scraped information into a structured dataset.

## Technologies Used
- Python
- Requests
- BeautifulSoup
- Pandas
- Jupyter Notebook

## Data Collected
The dataset contains information about 1,000 books, including:

- Book title
- Genre
- Price
- Rating
- Availability
- UPC
- Product type
- Tax
- Number of reviews
- Product URL

## Methodology
1. Accessed the website using the Requests library.
2. Downloaded webpage HTML.
3. Parsed HTML using BeautifulSoup.
4. Extracted information from individual book pages.
5. Automated collection across 50 catalogue pages.
6. Stored the collected information in a structured dataset.

## Project Files
- `data_collection_webscraping.ipynb` – Jupyter Notebook containing the scraping process.
- `books_dataset.xlsx` – Collected book dataset.

## Source
[Books to Scrape](https://books.toscrape.com/)

## Project Outcome
Successfully collected structured information about 1,000 books using Python web scraping techniques.
