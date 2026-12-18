# Task 3 — Dashboard Design Interview Questions & Answers

## 1. What are the key elements of a dashboard?
A well-designed dashboard includes:
* **Clear Title & Context:** States what the dashboard measures and the time period covered.
* **KPI Cards:** Headline metrics (Sales, Profit, Profit Margin %, YoY Growth %) at the top for instant executive review.
* **Interactive Filters / Slicers:** Controls like Year, Region, and Category that let users explore subsets of the data.
* **Visual Charts & Time-Series Trends:** Bar charts, line charts, maps, and scatter plots matched to the analytical question.
* **Navigation & Visual Hierarchy:** Consistent color coding, clean spacing, and navigation buttons for multi-page views.
* **Actionable Takeaways:** Brief notes highlighting what stakeholders should actually do with the numbers.

## 2. What is a KPI?
A **KPI (Key Performance Indicator)** is a quantifiable metric used to track how effectively a business is achieving its core objectives. In a sales and financial dashboard, essential KPIs include **Total Sales**, **Total Profit**, **Profit Margin %** (`SUM(Profit) / SUM(Sales)`), and **YoY Sales Growth %**.

## 3. What are slicers in Power BI?
**Slicers** are on-canvas visual filter controls in Power BI (such as dropdowns, lists, checkboxes, or date sliders) that allow end users to interactively filter charts and KPIs on a report page without opening the hidden Filters pane.

## 4. What is the difference between Power BI and Tableau?
* **Ecosystem & Integration:** Power BI integrates tightly with Microsoft tools (Excel, Azure, Teams, Office 365), while Tableau is platform-agnostic and connects easily to a wide range of cloud and database sources.
* **Ease of Use & Pricing:** Power BI is generally more cost-effective and familiar to Excel users (DAX + Power Query). Tableau excels at flexible visual customization, storytelling, and complex ad-hoc visual exploration.
* **Performance & Scale:** Both handle large datasets well using in-memory engines (VertiPaq in Power BI, Hyper in Tableau).

## 5. How do you make a dashboard interactive?
* Add **shared filters/slicers** (`Year`, `Region`, `Category`) applied across all relevant worksheets.
* Enable **cross-filtering** (*Use as Filter*) so clicking a bar, map region, or point filters the rest of the dashboard.
* Include **Navigation buttons** to switch smoothly between `Overview` and `Deep Dive` views.
* Use **dynamic tooltips** to display extra context on hover without cluttering the visual canvas.

## 6. How do you deal with large datasets in dashboards?
* **Filter at the source:** Use extracts (Tableau Hyper) or data source filters to remove unnecessary historical rows or unused columns.
* **Aggregate early:** Pre-aggregate data to the level needed (e.g., daily/monthly instead of raw transaction logs when building trend charts).
* **Limit visual clutter:** Avoid rendering thousands of marks on a single screen—use top-N rankings, pagination, or drill-downs instead.
* **Optimize calculations:** Prefer numeric/boolean calculations over heavy string operations and minimize unnecessary LOD expressions.

## 7. What chart types do you use for trend analysis?
* **Continuous Line Chart:** Best for showing growth, declines, and seasonality over time (e.g., monthly Sales vs. Profit).
* **Area Chart:** Highlights volume magnitude over time alongside overall direction.
* **Combo Chart (Bar + Line):** Compares two metrics over time on different scales (e.g., Sales bars with a Profit Margin % line).
* **Column Chart:** Effective for comparing discrete period-over-period totals (e.g., annual or quarterly revenue).
