# Churn Prediction & Retention Strategy: Business Report
**ConnectTel Communications Ltd | Prepared for the CCO and retention stakeholders**

## Executive summary
- 41% of the 25,000 customers in the sample churned. Churn is concentrated in **prepaid (46%)**, **no-contract (46%)** and **first-year customers (56%)**.
- The strongest churn signals are **poor customer experience** (low NPS / service rating), **competitor offers**, **network problems**, **recent complaints** and **late payments**.
- **46% of churners never complained**, so complaint-based retention misses almost half of the problem.
- A churn model ranks customers well enough to make retention **profitable**: the top 10% risk group churns at **71%** (1.7x average), and a model-targeted campaign earns **+₹1.59 lakh per 5,000 customers**, while the same offer sent at random or to everyone **loses ₹1.1-3.6 lakh**.
- Recommended: a monthly scored call list with **P1-P4 priorities** and a **reason-specific offer** per customer.

## 1. Data quality
18 checks were run (unique IDs, nulls, ranges, plan/contract consistency, complaint counts, charges vs tenure, payment flags). The data was clean. Six customers had > 3 days average payment delay but no late-payment flag; their flag was corrected. 71 customers with total charges below one monthly bill were all in their first month (partial bill), so they were kept. The dataset has no date fields, so no chronology checks applied.

## 2. Who churns (by stakeholder)
**Customer Experience & Retention**
- NPS detractors: 54% churn vs 38% for others. Service rating < 3: 54% vs 40%.
- Slow complaint resolution (> 3 days): 50% vs 40%.
- 2-3 complaints in 3 months: ~54% churn.

**Marketing & Product**
- Prepaid 46% vs postpaid 31%. By contract: no contract 46%, month-to-month 33%, 1-year 31%, 2-year 23%.
- Tenure 0-6 months: 59%, 7-12 months: 53%, 4+ years: 39%.
- Low-value segment 45%, medium 39%, high 31%.
- A competitor offer lifts churn from 40% to 52%.

**Network Ops & QoS**
- Churn rises from 38% (0 network issues in 3m) to 57% (5+ issues).
- No region stands out (41-42% everywhere) and 4G/5G/fiber are similar. Network quality hurts **individual customers**, so fixes should target affected customers and cells, not whole circles.

**Finance & Strategy**
- High-value customers churn less (31%) but carry the most revenue per head. The P1 list (287 high-value, high-risk customers) is the best place for expensive interventions.
- Family plans, multi-service and auto-pay show **no** churn difference in this data; bundling alone is not a retention lever here.

## 3. Model
- Four models compared with 5-fold stratified cross-validation: Logistic Regression (ROC-AUC 0.661), XGBoost (0.661), LightGBM (0.660), Random Forest (0.653).
- **Logistic Regression was chosen**: equal accuracy, easier to explain to business teams and to audit.
- Held-out test set: ROC-AUC 0.663, PR-AUC 0.592 (vs 0.414 by chance).
- Lift: top decile 71% churn, top 3 deciles 59% average and 43% of all churners.
- Honest note: model separation is moderate. Every model family hit the same ceiling, so more and better data (monthly usage trend, recharge history, port-out enquiries) will help more than a fancier algorithm.

## 4. Choosing whom to contact
Every offer has a cost, and loyal customers who get a discount are pure cost. With these assumptions (₹50 contact, 30% off for 3 months, 25% of contacted churners saved, 6 months revenue per save), the profit-maximising threshold is **0.55**: contact 33% of customers, reach 46% of churners, 58% of contacted customers are real churners.
If the retention team prefers coverage, a **0.42** threshold catches **77%** of churners at 49% precision, at lower profit.

| Strategy (per 5,000 customers) | Contacted | Churners reached | Net profit |
|---|---|---|---|
| Model-targeted | 1,644 | 956 | +₹1.59 L |
| Random 30% | 1,500 | 616 | -₹1.14 L |
| Everyone | 5,000 | 2,071 | -₹3.59 L |

## 5. Retention plan
**Priorities**
- **P1 (287):** high risk + high value -> senior-agent call within 24h, best offer.
- **P2 (2,920):** high risk + medium value, or medium risk + high value -> personalised offer.
- **P3 (4,893):** high risk + low value -> low-cost digital nudge (app push, SMS, small data top-up).
- **P4 (16,900):** monitor.

**Offer by main reason** (each high-risk customer gets one primary reason)
| Reason | High-risk customers | 12-month revenue at risk | Action |
|---|---|---|---|
| Complaints / service | 1,796 | ₹60 L | Priority resolution queue, tickets closed in 48h, apology credit |
| Billing & payment | 1,686 | ₹50 L | Plan right-sizing, overage cap, auto-pay cashback, EMI on dues |
| Network quality | 1,475 | ₹47 L | Network Ops escalation, data top-up, Wi-Fi calling, 5G upgrade |
| Competitor pressure | 1,307 | ₹45 L | Price-match / OTT + data loyalty bundle |
| Poor experience (NPS) | 1,236 | ₹40 L | Proactive care call + service credit |

**Structural recommendations**
1. Migrate prepaid and month-to-month users to 1-year plans with a joining bonus.
2. First-year onboarding: welcome call, 30-day check-in, first-recharge bonus.
3. Close the loop on every detractor within 48 hours.
4. Pre-emptive loyalty bundles for customers exposed to competitor offers.
5. Score monthly; A/B test offers on P2 to measure real uplift and replace the assumptions above.

## 6. KPIs to track
Monthly churn rate by segment, churn among contacted vs control group, cost per saved customer, revenue retained, P1 contact rate within 24h, and model lift in the top decile.
