# datax-data-analyst-internship-task3
# Task 3: Interactive Sales & Profit Dashboard

An executive-ready, 2-page interactive **Tableau Public** dashboard analyzing multi-year Global Superstore sales, profitability, YoY growth, and regional performance to support data-driven business decisions.

🔗 **Live Dashboard:** [View on Tableau Public](https://public.tableau.com/app/profile/nareshwar.perer.s/viz/GlobalSuperstoreDataset_17976099297570/DeepDiveDashboard)  
📊 **Dataset:** Global Superstore Dataset (`superstore.csv`, sourced from Kaggle)  
🛠️ **Tools Used:** Tableau Public, PowerPoint / Google Slides, GitHub

---

## Executive KPI Summary

| KPI | Value | Calculation / Context |
| :--- | :---: | :--- |
| **Total Sales** | `[e.g., $12.6M]` | `SUM([Sales])` |
| **Total Profit** | `[e.g., $1.47M]` | `SUM([Profit])` |
| **Profit Margin %** | `[e.g., 11.6%]` | `SUM([Profit]) / SUM([Sales])` |
| **YoY Sales Growth %** | `[e.g., +X.X%]` | `([Latest Year Sales] - [Prior Year Sales]) / [Prior Year Sales]` |

---

## Dashboard Previews

### Page 1: Executive Overview
![Overview Dashboard](Dashboard_Overview.png)
*Includes headline KPI cards, continuous monthly sales & profit trend, top/bottom categories (cross-filtering enabled), shared dropdown filters (`Year`, `Region`, `Category`), and a top navigation bar.*

### Page 2: Product & Regional Deep Dive
![Deep Dive Dashboard](Dashboard_DeepDive.png)
*Includes regional performance comparison, sales-vs-profit scatter plot to identify high-revenue/low-margin outliers, and actionable stakeholder takeaways.*

---

## Key Insights & Recommendations
1. **Focus on Margin, Not Just Volume:** High-revenue categories do not always yield the strongest profit margins—review pricing and discount policies on loss-making sub-categories.
2. **Double Down on High-Growth Regions:** Replicate best-performing regional and segment strategies in lagging markets identified in the Deep Dive view.
3. **Track Seasonality Proactively:** Align inventory and promotional spend ahead of recurring monthly peaks visible in the continuous time-series trend.

---

## Repository Contents
* `superstore.csv` — Raw Kaggle dataset
* `Dashboard_Overview.png` — Exported Overview dashboard view
* `Dashboard_DeepDive.png` — Exported Deep Dive dashboard view
* `Task3_Executive_Summary.pptx` / `.pdf` — 5-slide executive summary presentation
* `README.md` — Project documentation & live Tableau link
* `Interview_Questions.md` — Answers to all 7 Task 3 interview questions
