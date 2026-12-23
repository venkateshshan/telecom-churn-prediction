# Telecom churn prediction and retention plan

Which customers are likely to leave, why, and who is worth spending a retention offer on. The model itself is only moderately accurate (AUC 0.66), but used for targeting it turns a loss-making campaign into a profitable one.

The data is a synthetic dataset from a course brief (a telecom operator called ConnectTel): 25,000 customers, 36 fields covering plan, usage, network quality, complaints, payments, engagement and NPS. Churn rate is 41.4%.

## Problem

Retention at ConnectTel is reactive: they act only after a customer asks to port out. The brief asked for three things: predict who is at high risk, understand the reasons (service, network, billing, price, engagement), and suggest targeted actions.

## What I did

- **Data checks:** 18 checks on keys, nulls, ranges, plan vs contract, 3-month complaints <= 12-month complaints, charges vs tenure. The data was mostly clean. I corrected 6 inconsistent late-payment flags.
- **EDA:** churn by plan, contract, value segment, tenure, complaints, network, payments and region, plus a look at customers who churn without ever complaining.
- **Features (20):** tenure buckets, bill shock flag, overage ratio, payment risk score, network pain score, share of recent complaints, unresolved contacts, detractor flag, engagement score, plan fit ratio, stickiness score, a rough CLV.
- **Models:** logistic regression, random forest, LightGBM and XGBoost, 5-fold stratified CV, class weights, 20% held-out test set.
- **Threshold:** picked the cut-off that gives the most campaign profit instead of using 0.5.
- **Explaining it:** SHAP for overall drivers, and a simple rule-based "main reason" per customer that a retention agent can read.
- **Action plan:** risk band x value segment gives a priority (P1-P4) and an offer based on the main reason.

## Results (test set, 5,000 customers)

| | |
|---|---|
| Model | Logistic regression. CV ROC-AUC 0.661, same as XGBoost/LightGBM, so I kept the simpler one |
| ROC-AUC / PR-AUC | 0.663 / 0.592 (PR-AUC baseline is 0.414) |
| Top 10% by risk | 70.6% actually churn, 1.7x the average |
| Top 30% by risk | covers 43% of all churners (random would be 30%) |
| Profit threshold (0.55) | precision 58%, recall 46%, contacts 33% of customers |
| Recall threshold (0.42) | recall 77%, precision 49% |

### Does a campaign make money?

| Strategy | Contacted | Churners reached | Net profit |
|---|---|---|---|
| Model-targeted (p >= 0.55) | 1,644 | 956 | +Rs 1.59 lakh |
| Random 30% | 1,500 | 616 | -Rs 1.14 lakh |
| Offer to everyone | 5,000 | 2,071 | -Rs 3.59 lakh |

My assumptions (can be changed in the notebook): Rs 50 per contact, offer is 30% off for 3 months, 25% of contacted churners are saved, 6 months of revenue counted per save. Giving the discount to everyone loses money because people who weren't going to leave take it too.

![Model performance](images/04_model_performance.png)

## Why customers leave

![Churn by segment](images/01_churn_by_segment.png)

- Prepaid churns at 46% vs 31% for postpaid. 2-year contracts churn the least (23%).
- Customers in their first 12 months churn at 56% vs 40% for the rest.
- Experience matters most: NPS detractors churn at 54% (vs 38%), service rating below 3 also 54%.
- A competitor offer raises churn from 40% to 52%.
- Network issues, complaints and payment delays each push churn up steadily.
- 46% of churners never complained in 12 months. You can't catch these from complaints, only from a model.
- Region and connection type barely matter (41-42% everywhere), so network problems are a customer-level issue, not a regional one.

![SHAP drivers](images/05_shap_drivers.png)

## Retention plan

![Retention targeting](images/06_retention_targeting.png)

| Priority | Who | Count | Action |
|---|---|---|---|
| P1 | High risk, high value | 287 | Senior agent call within 24h + personal offer |
| P2 | High risk + medium value, or medium risk + high value | 2,920 | Offer based on main reason |
| P3 | High risk, low value | 4,893 | Cheap digital nudge (app push, SMS, data top-up) |
| P4 | Everyone else | 16,900 | Monitor monthly |

| Main reason | Action | Team |
|---|---|---|
| Complaints / service | Priority queue, close tickets in 48h, apology credit | CX |
| Billing / payment | Right-size plan, overage cap, auto-pay cashback | Billing / Product |
| Network | Escalate to network ops, free data top-up, Wi-Fi calling | Network Ops |
| Competitor | Loyalty bundle before port-out | Marketing |
| Poor NPS | Care call + service credit | CX |

Bigger picture:
1. Move prepaid users to contracts. Contract customers churn 13-23 points less.
2. Focus on the first year. Customers in their first 6 months churn at 59%, so welcome calls and a 30-day check-in are worth it.
3. Call back every detractor (NPS below 0 or rating below 3) within 48h.
4. Give customers with a competitor offer a loyalty bundle before they ask to leave.
5. Score customers monthly and A/B test offers on P2 to see what actually works.

More detail in [`reports/business_report.md`](reports/business_report.md). A Power BI dashboard plan on top of the outputs is in [`reports/powerbi_dashboard_plan.md`](reports/powerbi_dashboard_plan.md).

## Limitations

- The signal is moderate (AUC about 0.66). All four model types hit the same ceiling, so the limit is in the features, not the algorithm. Each signal alone moves churn by only 5-15 points.
- It's a single snapshot with no monthly history, so I couldn't build real "usage dropping" or "bill going up" trend features. 3-6 months of history would help most.
- The campaign assumptions are illustrative. A proper A/B test should replace them.
- Next steps I'd try: uplift modelling (who can be persuaded, not just who is at risk) and monthly retraining.

## Structure

```
data/telecom_churn.csv            25,000 rows
notebooks/churn_analysis.ipynb    validation, EDA, features, models, strategy
images/                           charts used here
outputs/                          customer_risk_scores.csv, high_risk_customers.csv, metrics.json
reports/                          business_report.md, powerbi_dashboard_plan.md
```

## Run it

```bash
pip install -r requirements.txt
jupyter notebook notebooks/churn_analysis.ipynb
```

Python, pandas, scikit-learn, LightGBM, XGBoost, SHAP, matplotlib, seaborn.
