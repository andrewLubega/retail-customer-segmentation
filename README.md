# Retail Customer Segmentation

**Status:** In progress

## Question

Which customers should an online retailer focus on, and what should it do for each group?

## Findings

_To be added when the analysis is complete._

- Customer segments:
- Share of customers and revenue:
- Recommended actions:

## Data

[Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) by Daqing Chen, from the UCI Machine Learning Repository, licensed under CC BY 4.0. It covers a UK online gift retailer from December 2009 to December 2011. The file `online_retail_II.xlsx` is not stored in this repo.

## Method

1. Combine both sheets of the Excel file and check for overlapping rows
2. Set aside cancellations and rows with no customer ID, and report how many
3. Score each customer from 1 to 5 on recency, frequency and spend
4. Group the scores into named segments
5. Compare each segment's share of customers and revenue

## Limitations

_To be added._

## How to run

1. Clone this repo and create a virtual environment
2. Run `pip install -r requirements.txt`
3. Create a `data` folder and save the dataset in it as `online_retail_II.xlsx`
4. Open the notebook in `notebooks/`
