# 🏋️‍♂️ Global Powerlifting Performance Analysis

An end-to-end Exploratory Data Analysis (EDA) project investigating hundreds of thousands of competitive powerlifting records from the [OpenPowerlifting](https://www.openpowerlifting.org/) database. This project examines human strength scaling, physiological performance peaks across age groups, the mechanical advantage of supportive equipment, and pound-for-pound relative strength normalization.

---

## 📊 Key Insights & Findings
* **Absolute Strength Scaling:** Total weight lifted correlates strongly and positively with athlete bodyweight across the competitive spectrum, though variance widens significantly in super-heavyweight divisions ($>140\text{ kg}$).
* **The Age Performance Curve:** Strength follows a non-linear (quadratic) lifecycle, peaking between **25 and 34 years of age** before entering a progressive, steady decline past age 40.
* **Equipment Advantage:** Supportive gear yields massive performance boosts; athletes competing in **Multi-ply** and **Wraps** achieve average totals **38%–46% higher** than unequipped **Raw** competitors.
* **Relative Strength Normalization (Wilks Score):** While raw totals show a wide absolute gap between divisions, the Wilks formula successfully normalizes relative strength into comparable distributions centering around **300–330 points**, enabling fair cross-division and pound-for-pound comparisons.

---

## 🛠️ Tech Stack & Libraries
* **Language:** Python 3.x
* **Data Manipulation:** `pandas`, `numpy`
* **Data Visualization:** `matplotlib`, `seaborn`
* **Environment:** Jupyter Notebooks (`.ipynb`)

---

## 📂 Project Structure
```text
├── openpowerlifting.csv.gz     # Compressed dataset (optimized for GitHub)
├── openpowerlifting.ipynb      # Complete EDA, data cleaning, and visualization code
└── README.md                   # Project documentation
