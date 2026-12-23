# Power BI Dashboard Plan: Churn & Retention

**Data source:** `outputs/customer_risk_scores.csv` joined to `data/telecom_churn.csv` on `customer_id`.

## Page 1: Executive overview
- KPI cards: Total customers, Churn rate %, High-risk customers, 12-month revenue at risk (₹), P1 count
- Bar: churn rate by plan type, contract type, value segment
- Line/column: churn rate by tenure bucket
- Slicers: region, plan type, connection type, segment

## Page 2: Churn drivers
- Churn rate by NPS band, service rating band, network issues, complaints, payment delay
- Competitor offer vs no offer
- Silent churners card: % of churners with 0 complaints

## Page 3: Retention action list (for the retention team)
- Table: customer_id, segment, ARPU, churn probability, risk band, primary reason, recommended action, priority (conditional formatting on probability)
- Donut/bar: high-risk customers by primary reason; revenue at risk by reason
- Matrix: value segment x risk band (customer count)
- Drill-through from a customer row to their profile

## Page 4: Network & region (for Network Ops)
- Map / bar by region: churn rate, avg network issues, dropped call rate, data speed
- Scatter: network pain score vs churn probability

## Key DAX measures
```DAX
Churn Rate = DIVIDE(SUM(churn[is_churn]), COUNTROWS(churn))
High Risk Customers = CALCULATE(COUNTROWS(scores), scores[risk_band] = "High")
Revenue At Risk 12M = SUM(scores[value_at_risk_12m])
P1 Customers = CALCULATE(COUNTROWS(scores), LEFT(scores[priority], 2) = "P1")
```
