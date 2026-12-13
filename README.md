

https://github.com/user-attachments/assets/26588fd3-ba08-411b-9f84-4f5d9b1d051f

# ETL Pipeline: World's Largest Banks

## Overview
This project is an ETL (Extract, Transform, Load) pipeline built with Python.
It collects data on the world's largest banks from Wikipedia, converts
currency values and stores the results in a SQL Server database.

## Objective
To turn raw data from a web page into a clean, structured table that can be
queried with SQL.

## Pipeline Flow
Wikipedia → Python (BeautifulSoup) → Pandas → SQL Server

### 1. Extract
- Reads the bank data table from Wikipedia
- Uses BeautifulSoup to pick out the required information

### 2. Transform
- Organises the data with Pandas
- Converts USD values to EUR, GBP and INR

### 3. Load
- Saves the final data to SQL Server
- Database: `BanksDB`
- Table: `largest_banks`

## Tech Stack
| Tool          | Purpose                  |
|---------------|--------------------------|
| Python        | Main programming language |
| BeautifulSoup | Web scraping             |
| Pandas        | Data transformation      |
| SQL Server    | Data storage             |

## Sample Queries
View all records:

    SELECT * FROM largest_banks;

View five records:

    SELECT TOP 5 * FROM largest_banks;

## What I Learned
- Scraping data from a web page
- Cleaning and transforming data with Pandas
- Loading data into SQL Server
- Building a complete ETL workflow

## Author
**Abdul Hannan**

