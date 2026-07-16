# VortexTech AI/ML Internship — Week 1: Data Cleaning & Exploratory Analysis

## What this is

A cleaned and explored version of the Titanic passenger dataset (891 rows), 
submitted as the Week 1 task for the VortexTech AI/ML Internship Track.

The notebook covers:
- Loading the data with Pandas and inspecting it with `.head()` / `.info()`
- Identifying missing values, duplicate rows, and data type issues
- Cleaning: median-fill for `age`, mode-fill for `embarked` / `embark_town`, 
  and an "Unknown" category for the mostly-missing `deck` column
- Removing duplicate rows
- Summary statistics (`.describe()`, value counts, survival rate by sex and class)
- Two visualizations: a histogram of passenger age and a bar chart of 
  survival rate by class
- Markdown notes explaining each step and what was observed

## Dataset

`titanic.csv` — the classic Titanic passenger dataset, loaded from the public 
[seaborn-data repository](https://github.com/mwaskom/seaborn-data).

## Files

- `Week1_Data_Cleaning_EDA.ipynb` — the main notebook
- `titanic.csv` — the dataset used
- `README.md` — this file

## How to run it

**Option 1 — Google Colab (recommended):**
Open `Week1_Data_Cleaning_EDA.ipynb` directly in Colab (click the file in this 
repo, then use the "Open in Colab" badge if present, or upload it manually via 
File → Upload notebook), then run all cells top to bottom.

**Option 2 — Locally:**
```bash
pip install pandas matplotlib seaborn jupyter
jupyter notebook Week1_Data_Cleaning_EDA.ipynb
```
Then run all cells top to bottom.
