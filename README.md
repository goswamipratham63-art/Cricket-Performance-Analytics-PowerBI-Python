# T20 Cricket World Cup Analytics & Best Playing 11 Selection (Python & Power BI)

## 📌 Project Overview
This end-to-end data analytics project evaluates T20 International player performance using **Python (Pandas, NumPy)** for data preparation and **Power BI** for interactive scouting. The dashboard segments players into five specialized match roles—**Power Hitters/Openers, Anchors/Middle Order, Finishers, All-Rounders, and Specialist Fast Bowlers**—to build a data-driven **Final 11** squad.

---

## 📊 Dashboard Preview

### 1. Power Hitters / Openers
*Scouting aggressive top-order batters based on Strike Rate (>140), Boundary %, and Batting Average.*
![Power Hitters and Openers](Openers.png.png)

### 2. Anchors / Middle Order
*Evaluating high-average, consistent run-scorers (e.g., Virat Kohli, Glenn Phillips) capable of stabilizing innings.*
![Anchors and Middle Order](anchors_middle_order.png.png)

### 3. Finishers / Lower Order Anchor
*Analyzing lower-order power hitters (e.g., Marcus Stoinis, Glenn Maxwell) balancing high strike rates with bowling utility.*
![Finishers and Lower Order](power_hitter.png.png)

### 4. All-Rounders / Lower Middle Order
*Comparing dual-threat players (e.g., Shadab Khan, Rashid Khan, Mitchell Santner) across batting strike rate and bowling economy.*
![All Rounders](all_rounders.png.png)

### 5. Specialist Fast Bowlers / Tail End
*Identifying wicket-takers with low economy rates and high dot-ball percentages (e.g., Anrich Nortje, Sam Curran, Shaheen Shah Afridi).*
![Specialist Fast Bowlers](fast_bowlers.png.png)

### 6. The Final 11 Squad Summary
*Consolidated view of the selected Best Playing 11 featuring player profiles, playing roles, batting/bowling styles, and core KPIs.*
![The Final 11](final_11.png.png)

### 7. Player Profile & Match-by-Match Drill-Through
*Interactive drill-through page displaying player bios, photos, and match-by-match batting and bowling scorecards.*
![Player Profile](player_profile.png.png)

---

## 🛠️ Tools & Workflow

### 1. Data Cleaning & Preparation (Python - Google Colab)
* **Libraries Used:** `pandas`, `numpy`
* Cleaned raw match, batting, and bowling datasets, handled missing values, and standardized player metadata.
* Exported processed tables for data modeling in Power BI.
* 📄 **View Python Notebook:** [Open Notebook](Cricket_data/data_cleaning.ipynb)

### 2. Data Modeling & DAX (Power BI)
* **Power Query:** Calculated total balls bowled from overs data and transformed batting/bowling style attributes.
* **Custom DAX Measures:** Built dynamic KPIs for **Total Runs**, **Batting Average**, **Strike Rate**, **Boundary %**, **Average Balls Faced**, **Total Wickets**, **Bowling Economy**, **Bowling Strike Rate**, and **Dot Ball %**.
* **Interactive Features:** Added tournament stage slicers (*Qualifier* vs. *Super 12*), conditional data bars, scatter plot comparisons, and player drill-through views.
* 📁 **Download Power BI Report:** [Download .pbix File](Cricket_data/cricket_analysis.pbix)

---

## 💡 Key Analytical Highlights
* **Role-Based Scouting:** Filtered players across distinct batting positions and bowling styles rather than relying on overall averages alone.
* **Efficiency vs. Consistency:** Used scatter plots (Batting Avg vs. Strike Rate, and Bowling Strike Rate vs. Economy) to spot high-impact outliers like Suryakumar Yadav, Virat Kohli, and Anrich Nortje.
* **Tournament Stage Filtering:** Enabled dynamic comparison between *Qualifier* and *Super 12* match pressure.

