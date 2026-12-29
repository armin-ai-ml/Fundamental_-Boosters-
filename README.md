# 🚀 Fundamental Boosters — Excel Analytics & Lookup Workbook Suite

A practical **Excel fundamentals & applied analytics** project covering student grading, top-performer extraction, sales discounting & lookups, and employee text/date transformations across **4 workbooks** and **8 annotated views**.

## 🎬 Project Explanation Video

> 📹 **Watch the Full Walkthrough on Google Drive:**
> [**▶️ Click Here to Watch the Fundamental Boosters Project Explanation Video**](https://drive.google.com/file/d/1b9apN0Qw2ehzkX3PteaBuBTvAYHQ9poj/view?usp=sharing)

## 🧭 Project Workflow

```
flowchart LR
    A["📥 Raw Excel Datasets<br/>Students • Sales • Employees"] --> B["🧮 Core Formulas & Logic<br/>IF • SUM • Percentage • Math"]
    B --> C["🔎 Lookup & Reference<br/>ID/Name Lookup • Position • Dynamic Totals"]
    C --> D["🧹 Text & Date Ops<br/>UPPER/LOWER • Split • Age • Tenure"]
    D --> E["📊 Filtered Extracts & Views<br/>Top Performers • Discounts • 8 Screenshots"]

```

## 📁 Repository Structure

```
Fundamental-Boosters/
├── README.md
├── Students Grade.xlsx
├── Top Performance Student.xlsx
├── Sales Data.xlsx
├── Employee Data.xlsx
└── screenshots/
    ├── Student_Grade page 1.png
    ├── Student_Grade page 2.png
    ├── Top Performance Student page 3.png
    ├── sales_data page 1.png
    ├── sales_data page 2.png
    ├── sales_data page 3.png
    ├── employees_data page 1.png
    └── employees_data page 2.png

```

## 📊 Workbooks & Key Highlights

| Workbook | Sheet | Records | Core Focus & Columns | 
| ----- | ----- | ----- | ----- | 
| `Students Grade.xlsx` | `Students Grade` | 20 (IDs 1001–1020) | Math, Science, English, Total Score, Percentage (avg **76.58%**), Grade, Performance Status, dynamic counts & lookups | 
| `Top Performance Student.xlsx` | `Top Performance Students` | 9 | Filtered high-performer extract with ID, Name, subject scores, Date, Total Marks, Maximum Marks, Percentage & Grade | 
| `Sales Data.xlsx` | `Sales Data` | 20 (IDs 2001–2020) | Product, Region, Salesperson, Amount (**₹5,07,725** total), Discount %, Eligibility, Lookups, `ROUND` / Ceiling / Floor | 
| `Employee Data.xlsx` | `Employee Data` | 20 (IDs 3001–3020) | Department, Salary, Joining Date, ID/Salary Lookups, First/UPPER/LOWER Name, Age, Date Difference | 

## 🖼️ Visual Walkthrough & Screenshots

### 1️⃣ Student Grades & Top Performers

* **Grades, Status & Counts (`Student_Grade page 1.png`):** Tracks scores, grades (`A`–`D`), `Excellent` vs. `Needs Improvement`, and threshold counts.
  

* **Dynamic References & Rankings (`Student_Grade page 2.png`):** Highlights averages above 60, ID lookups, dynamic references, and `Students Above 80`.
  

* **Top Performers Table (`Top Performance Student page 3.png`):** Clean filtered view of top students (note: check `Percentage` formatting in the source sheet, as values appear scaled by 100× in the screenshot).
  

### 2️⃣ Sales Data, Discounts & Rounding

* **Transactions & Discount Eligibility (`sales_data page 1.png`):** Covers products (`Keyboard`, `Printer`, `Mouse`, `Monitor`, `Laptop`), regions, discount flags, and regional totals.
  

* **Lookups & Positional Matching (`sales_data page 2.png`):** Pairs salesperson/amount lookups with product position tracking.
  

* **Dynamic Totals & Rounding (`sales_data page 3.png`):** Compares `Dynamic Sales Total`, `Rounded Amount`, `Ceiling Amount`, `Floor Amount`, and secondary lookups.
  

### 3️⃣ Employee Directory, Text & Date Functions

* **Core Profiles & Text Formatting (`employees_data page 1.png`):** Demonstrates `First Name`, `Uppercase Name`, `Lowercase Name`, department tags, and ID/salary lookups.
  

* **Tenure, Birthdays & Age (`employees_data page 2.png`):** Shows salary lookups, joining-day metrics, DOB, `Age`, and date differences.
  

## 🔍 Data Quality Notes (Worth Mentioning in Interviews)

* **Percentage scaling:** In `Top Performance Student.xlsx` / `Top Performance Student page 3.png`, percentage values display as `7428.57%`–`9730.77%` instead of `74.29%`–`97.31%`—a classic formatting/formula check to fix before final sign-off.

* **Future/edge dates:** `Employee Data.xlsx` includes joining dates extending to `2028` and tenure/day columns worth auditing for formula vs. static-value consistency.

## 👤 Author

**Armin Khareghat** — Excel, SQL & Python Analytics Portfolio