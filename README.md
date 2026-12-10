# Literacy Rate Analysis Across Indian States

Analysis of literacy rates and the male–female literacy gap across Indian states and UTs, using Python, pandas and Matplotlib.

## Dataset
[Indian Census Household and Population Data 2011 (Kaggle)](https://www.kaggle.com/datasets/shraddha4ever20/indian-census-household-and-population-data-2011)

## What I did
- Cleaned and checked district-level data
- Combined districts into state-level figures
- Calculated the gender gap (male minus female literacy)
- Created 4 charts and wrote findings for them

## Key findings (in this dataset)
- Kerala, Goa and Sikkim have the highest overall literacy; Bihar has the lowest.
- Female literacy is lower than male literacy in every state and UT covered.
- Rajasthan has the largest gender gap (22.49 points).

## Limitations
- Data is from 2011, so it does not show current literacy levels.
- Rates are noticeably lower than official Census figures, probably because they are based on total population instead of ages 7 and above.
- Covers 31 of 35 states/UTs and 517 of 640 districts.
- Not an official source; built for learning.

## Tools
Python, pandas, Matplotlib, Google Colab

## How to run
1. Download the dataset from the Kaggle link above.
2. Open `literacy_rate_analysis.ipynb` in Google Colab.
3. Upload the data file as `India.csv` and click **Runtime → Run all**.
