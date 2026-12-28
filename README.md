# Retail Customer Segmentation

## Question

Which customers should an online retailer focus on, and what should it do for each group?

## Findings

![Share of customers and revenue by segment](images/segment_shares.png)

- **Champions matter most.** They are 22% of customers but bring in 70% of revenue.
- **At risk customers are worth winning back.** These 627 customers spent about £3,900 each, but half of them had not ordered in at least 128 days.
- **Many customers bought only once.** 28% placed a single order in the two years covered.

| Segment | Customers | Share of revenue | Suggested action |
| --- | --- | --- | --- |
| Champions | 1,304 | 70.3% | Offer early access and a personal contact |
| At risk | 627 | 15.0% | Contact them personally and offer a discount |
| Casual | 1,060 | 4.7% | Follow up soon after each order |
| Inactive | 2,887 | 10.0% | Send low-cost emails only |

## Data

[Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) by Daqing Chen, from the UCI Machine Learning Repository, licensed under CC BY 4.0. It covers a UK online gift retailer from December 2009 to December 2011. The file `online_retail_II.xlsx` is not stored in this repo.

## Method

1. Combined both sheets and removed 22,523 rows that appeared in both
2. Left out rows with no customer ID or a price of zero or less
3. Counted cancellations in spend, but not as orders
4. Scored 5,878 customers from 1 to 5 on recency, frequency and spend
5. Grouped them into four segments by how recently they bought and how valuable they are

## Limitations

- 15.1% of sales had no customer ID, so those buyers are not in any segment.
- The data ends in December 2011. A store should rerun this on current data before sending offers.
- I chose the cutoffs for "recent" and "high value". Different cutoffs would move some customers between segments.
- Champions are partly defined by high spend, so a high share of revenue is expected.
- The suggested actions have not been tested. An A/B test would show whether they work.

## How to run

1. Clone this repo and create a virtual environment
2. Run `pip install -r requirements.txt`
3. Create a `data` folder and save the dataset in it as `online_retail_II.xlsx`
4. Open the notebook in `notebooks/`