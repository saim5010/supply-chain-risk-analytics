# Global Supply Chain Risk & Logistics Analytics

End-to-end analytics project predicting shipment disruptions and delivery lead times across global trade routes, using machine learning, a SQL star schema, and a 5-page Power BI dashboard.

**Dataset:** 5,000 shipments | 2024–2026 | 4 transport modes | 5 product categories | 8 ports

---

## Problem Statement

Global supply chains face constant disruption risk from weather, geopolitical instability, and carrier unreliability. This project builds a predictive system that:

1. Flags shipments at risk of disruption *before* they happen (classification)
2. Forecasts expected lead time for planning purposes (regression)
3. Surfaces the riskiest routes, carriers, and conditions through an interactive dashboard

---

## Key Results

| Model | Metric | Score |
|---|---|---|
| XGBoost Classifier (disruption risk) | ROC-AUC | **0.8156** |
| XGBoost Classifier | Cross-val ROC-AUC | 0.8074 ± 0.013 |
| XGBoost Regressor (lead time) | R² | **0.9978** |
| XGBoost Regressor | MAE | 0.76 days |

**Top disruption drivers (SHAP):** Geopolitical Risk Score, Carrier Reliability, Weather Condition, Transport Mode — confirmed via feature importance and beeswarm analysis.

**Headline insight:** Hurricane conditions carry a 100% disruption rate; the Rotterdam → Marseille corridor is the single riskiest route at 75%.

---

## Tech Stack

`Python` `Pandas` `XGBoost` `SHAP` `scikit-learn` `SQLite` `Power BI` `DAX`

---

## Pipeline

```
Raw CSV (5,000 shipments)
   ↓
Data Cleaning & Feature Engineering  →  6 engineered features
   ↓
XGBoost Classifier + Regressor  →  SHAP explainability
   ↓
SQLite Star Schema  →  Fact_Shipments + 3 dimension tables
   ↓
Power BI Dashboard  →  5 pages, 13+ DAX measures
```

---

## Dashboard

**5 pages**, dark-themed, built for risk analyst workflows.

**🔗 [View live dashboard on Power BI Service](https://app.powerbi.com/links/_xnn7MnzD2?ctid=6304c17f-8eec-4b7d-a042-5ff6e024881f&pbi_source=linkShare&bookmarkGuid=63e30e7e-4b1f-469e-b688-22774af55870)**
*(Microsoft account sign-in may be required to view)*

---

### Page 1 — Executive Command Centre
Overall disruption rate, monthly trend, transport mode comparison

![Executive Command Centre](screenshots/page1_executive_command_centre.png)

### Page 2 — Route Risk Intelligence
Origin-destination risk matrix, top 10 riskiest corridors

![Route Risk Intelligence](screenshots/page2_route_risk_intelligence.png)

### Page 3 — Lead Time Analytics
Actual vs. predicted lead time, model validation scatter

![Lead Time Analytics](screenshots/page3_lead_time_analytics.png)

### Page 4 — ML Risk Scoring Centre
Risk bucket distribution, high-risk shipment drill-down table

![ML Risk Scoring Centre](screenshots/page4_ml_risk_scoring_centre.png)

### Page 5 — Carrier & Geopolitical Risk
Reliability vs. disruption probability quadrant analysis

![Carrier & Geopolitical Risk](screenshots/page5_carrier_geopolitical_risk.png)

---

## Repository Structure

```
├── notebooks/
│   └── supply_chain_risk_analysis.ipynb     # Full EDA → ML → SQL pipeline
├── data/
│   └── global_supply_chain_risk_2026.csv    # Raw dataset
├── models/
│   ├── disruption_classifier.pkl
│   └── leadtime_regressor.pkl
├── powerbi/
│   ├── Global_Logistics_Dashboard.pbix
│   └── GlobalLogistics_DarkTheme.json
├── sql/
│   └── global_logistics.db                  # SQLite star schema
└── README.md
```

---

## Star Schema

```
Fact_Shipments (5,000 rows)
   ├── Dim_Route       (64 unique origin-destination pairs)
   ├── Dim_Product      (5 categories)
   └── Dim_Date         (731 dates)
```

---

## Author

**Saim Mulani**
Data Analyst & BI Developer | [GitHub](https://github.com/saim5010) | [LinkedIn](https://linkedin.com/in/saimmulani-data)
