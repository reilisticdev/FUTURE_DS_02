# Who leaves a subscription service, and when

Task 2 of my Data Science and Analytics internship at Future Interns, January 2026.

A Power BI report on which customers cancel, and my first machine learning model. The report found something useful. The model did not work well, and working out why taught me more.

**The data:** a sample dataset of 963 customers with 21 columns. 169 of them had left, a churn rate of **17.55%**.

## Main finding: newer customers leave most often

| Account age | Customers | Left | Churn rate |
|---|---:|---:|---:|
| Up to 12 months | 105 | 38 | **36.2%** |
| 13 to 24 months | 98 | 28 | 28.6% |
| 25 to 48 months | 221 | 44 | 19.9% |
| Over 48 months | 539 | 59 | 10.9% |

The rate falls at every step. If this were a real business, the first year is where I would look first.

Support tickets point the same way, less strongly: customers with six or more tickets a month churned at 20.3%, against 13.9% for those with two or fewer.

## The model: an 80% score that meant very little

I trained a Random Forest (100 trees) on 770 customers and tested it on the other 193.

| | Result |
|---|---:|
| My model's accuracy | 80% |
| Accuracy of guessing that nobody ever leaves | 79% |
| Customers who left that the model caught | 3 of 40 |

I ran it twice. Filling the blanks with zero took it to 81%, and it still caught 3 of 40.

Most customers stay, so a model can look accurate while missing nearly everyone it was built to find. **This one should not be used to decide who to contact.** Its highest risk score for any customer was 59%.

The lesson: work out the simplest possible guess first, and check how many of the real cases a model catches before looking at accuracy.

## What I did

- **Power BI:** grouped account age and support tickets into bands, and wrote DAX measures such as Total Customers, Churned Customers and Churn Rate %. The report has three pages.
- **Python:** turned the text columns into numbers, split the data 80/20, trained the model, and exported its predictions for the third page of the report.

## Limits

- 906 of the 963 rows have at least one blank. In the report, blanks were filled in or added to an existing group, so I would not trust its revenue total, or its splits by subscription type, gender, payment method or genre.
- User rating has almost no link to churn here (correlation 0.002). An earlier version of this README said it was the top predictor. That was wrong.
- The dataset's original source is not recorded in this repository.

## Files

| Path | What it is |
|---|---|
| `data/Subscription_Service_Churn_Dataset.csv` | The data |
| `notebook_02/churn_model.ipynb` | The model, step by step |
| `notebook_02/*.csv` | Its exported predictions |
| `powerbi/Subscription_Churn_Analysis.pbix` | The report |
| `visuals/` | Screenshots of the report |

**Tools:** Power BI (DAX), Python, pandas, scikit-learn, Matplotlib, Seaborn, Jupyter in VS Code

See it with my other data projects: [reilyn-naidoo.vercel.app/projects/data-analytics](https://reilyn-naidoo.vercel.app/projects/data-analytics)
