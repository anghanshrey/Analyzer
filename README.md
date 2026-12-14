<div align="center">

```
███████╗ █████╗ ██╗     ███████╗███████╗
██╔════╝██╔══██╗██║     ██╔════╝██╔════╝
███████╗███████║██║     █████╗  ███████╗
╚════██║██╔══██║██║     ██╔══╝  ╚════██║
███████║██║  ██║███████╗███████╗███████║
╚══════╝╚═╝  ╚═╝╚══════╝╚══════╝╚══════╝

 █████╗ ███╗   ██╗ █████╗ ██╗     ██╗   ██╗███████╗███████╗██████╗ 
██╔══██╗████╗  ██║██╔══██╗██║     ╚██╗ ██╔╝╚══███╔╝██╔════╝██╔══██╗
███████║██╔██╗ ██║███████║██║      ╚████╔╝   ███╔╝ █████╗  ██████╔╝
██╔══██║██║╚██╗██║██╔══██║██║       ╚██╔╝   ███╔╝  ██╔══╝  ██╔══██╗
██║  ██║██║ ╚████║██║  ██║███████╗   ██║   ███████╗███████╗██║  ██║
╚═╝  ╚═╝╚═╝  ╚═══╝╚═╝  ╚═╝╚══════╝   ╚═╝   ╚══════╝╚══════╝╚═╝  ╚═╝
```

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=20&duration=2200&pause=500&color=217346&center=true&vCenter=true&multiline=true&repeat=true&width=780&height=100&lines=PR.+2+Analyzer+%E2%80%A2+Excel+Analytics+Project;What-If+%E2%80%A2+Regression+%E2%80%A2+Histogram+%E2%80%A2+Pivot+Summary;INDEX%2FMATCH+%E2%80%A2+SUMIFS+%E2%80%A2+Conditional+Formatting+%E2%80%A2+Dashboard;Built+for+Red+%26+White+Skill+Education)](https://git.io/typing-svg)

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)
![Formulas](https://img.shields.io/badge/Formulas-959-1F4E78?style=for-the-badge)
![Errors](https://img.shields.io/badge/Formula_Errors-0-black?style=for-the-badge)
![Assignment](https://img.shields.io/badge/Assignment-PR._2_Analyzer-217346?style=for-the-badge)

</div>

## 🧭 Table of Contents

[Overview](#-project-overview) • [Objective](#-objective) • [Workbook Structure](#-workbook-structure) • [Functions](#-functions-overview) • [Features](#-features) • [Flow](#-workflow) • [Example Output](#-example-output) • [Video](#-video) • [Skills](#-skills-demonstrated) • [Notes](#-known-behaviors--notes) • [Getting Started](#-getting-started) • [Structure](#-project-structure) • [Tech Stack](#-tech-stack) • [Author](#-author)

---

## 📌 Project Overview

**PR. 2 Analyzer** is a hands-on Microsoft Excel analytics project built on a **Sales dataset of 200 orders** (10 Apr 2024 to 07 Apr 2025) covering 5 regions, 5 product categories and 30 customers. It brings together what-if analysis, linear regression, descriptive statistics, a histogram, growth arrows, high-value customer detection, a pivot-style summary and a complete dashboard.

Every number, ranking and chart is **formula-driven**. The **yellow input cell** (`Analysis!B4`) and the **blue cells** are editable parameters, so changing a discount rate or a histogram bin updates the whole workbook instantly.

<div align="center">

| 🎛 What-If | 📉 Regression | 🧮 Statistics | 🏅 Customers | 📊 Dashboard |
|:---:|:---:|:---:|:---:|:---:|
| Discount vs Profit | Profit vs Sales | Descriptive + Histogram | INDEX / MATCH / Top 10 | KPIs + 3 Charts |

</div>

> Built for **PR. 2 Analyzer — Red & White Skill Education.**
> *"Quality is our Motto."*

---

## 🎯 Objective

Complete the given worksheet by applying the required formulas, using:

- Conditional formatting to highlight the **top 10 customers** by total purchase
- **What-if analysis** to see the impact of changing the discount on total profit
- **Linear regression** (Profit vs Sales) with the full regression summary
- **Descriptive statistics** and a **histogram**, as in the Data Analysis ToolPak
- **Up/down arrows** on monthly sales growth using custom number formatting
- A **timestamp column** using `NOW()`
- High-value customers using `INDEX`, `MATCH` and `SUMIF`
- A **pivot-style summary** of total sales by region and product
- **Bar, line, pie and scatter charts**, summarised on a dashboard

---

## 🗂️ Workbook Structure

The workbook has **4 sheets**:

| Sheet | Records | Purpose |
|---|:---:|---|
| `Dashboard` | — | KPI tiles, region and product tables, key insights, 3 charts |
| `Project Instructions` | — | Topics, main tasks and deliverable |
| `Dataset` | 200 | Orders table (`SalesDataTable`) with Month, Scenario Profit and Created Timestamp |
| `Analysis` | — | All analytics blocks, charts and summaries |

### 🖥 Dashboard

| Block | What it shows |
|---|---|
| KPI tiles | Total Sales, Total Profit, Total Orders, Average Order Value |
| Sales by Region / Product | `SUMIF` tables with data bars |
| Key Insights | Top region, top product, best month, profit margin, top customer |
| Charts | Sales by Region (bar), Sales Share by Product (pie), Monthly Sales Trend (line) |

### 🗃 Dataset

| Column | What it does |
|---|---|
| `Customer_ID` … `Profit` | Source data: customer, region, product, sales, quantity, discount, order date, profit |
| `Month` | `DATE(YEAR(),MONTH(),1)` helper for monthly grouping |
| `Scenario Profit` | Profit + Sales × (current discount − scenario discount), linked to `Analysis!B4` |
| `Created Timestamp` | `NOW()` timestamp on every row |

### 🔬 Analysis

| Block | What it does |
|---|---|
| What-If Analysis | Scenario discount input, current vs scenario total profit and the change |
| Discount Sensitivity | Estimated total profit at 0%, 5%, 10%, 15%, 20% and 25% discount |
| Descriptive Statistics | 14 measures for Sales, Profit and Quantity |
| Monthly Sales & Growth | Monthly totals, previous month, growth % with ▲ ▼ ▬ arrows |
| Sales Histogram | Editable bins, frequency, percentage and chart |
| Linear Regression | Slope, intercept, R², adjusted R², standard error, F, significance F, scatter chart with trendline |
| Customer Value Analysis | Total sales, total profit and rank for 30 customers, top 10 highlighted |
| Top 10 Customers | Ranked table built with `INDEX` / `MATCH` |
| Pivot-Style Summary | Region × Product `SUMIFS` grid with totals |

---

## 🧩 Functions Overview

| Function | Concept it demonstrates | Where used |
|---|---|---|
| `SUM` / `SUMIF` / `SUMIFS` | Conditional aggregation | Dashboard tables, customer totals, pivot grid |
| `COUNT` / `COUNTA` / `COUNTIFS` | Counting records and bins | Order count, histogram frequency |
| `INDEX` + `MATCH` | Flexible lookup | Customer name, top 10 table, best month |
| `RANK` | Ranking values | Customer rank (top 10 highlight) |
| `SLOPE` / `INTERCEPT` / `RSQ` / `CORREL` / `STEYX` | Linear regression | Profit vs Sales |
| `FDIST` | Statistical significance | Significance F |
| `STDEV` / `VAR` / `MEDIAN` / `MODE` / `KURT` / `SKEW` / `CONFIDENCE` | Descriptive statistics | Statistics table |
| `SUMPRODUCT` | Array-style what-if | Discount sensitivity table |
| `IF` / `IFERROR` | Conditional logic and error handling | Trend arrows, safe lookups |
| `TEXT` | Text formatting | Histogram labels, regression equation |
| `DATE` / `YEAR` / `MONTH` / `NOW` | Date and time | Month helper, timestamp |
| Custom number format | Symbols and colours | `[Color10]"▲" 0.0%;[Red]"▼" 0.0%;"▬" 0.0%` |

---

## ✨ Features

- **Parameter-driven design:** discount input, discount steps and histogram bins are editable cells
- **Scenario modelling:** change one cell and see the profit impact across all 200 orders
- **Full regression summary** with an equation that writes itself, plus a scatter chart and trendline
- **Descriptive statistics and histogram** that mirror the Data Analysis ToolPak output
- **Growth arrows** that turn green (▲), red (▼) or grey (▬) using formatting only
- **Top 10 customers** highlighted with conditional formatting and a ranked table
- **Pivot-style summary** whose grand total ties to the Dashboard total sales
- **Dashboard with KPI tiles, data bars and 3 charts** plus auto-generated insight text
- **Works without macros:** formulas only, with 0 formula errors

---

## 🌊 Workflow

<details open>
<summary><b>Click to collapse / expand the workflow diagram</b></summary>

```mermaid
flowchart TD
    A([▶ Open Workbook]) --> B[📖 Read Project Instructions]
    B --> C{Choose a sheet}
    C -->|Data| D["Dataset<br/>200 orders → Month → Scenario Profit → Timestamp"]
    C -->|Analysis| E["Analysis<br/>What-If • Regression • Statistics • Histogram"]
    C -->|Summary| F["Dashboard<br/>KPIs • Insights • Charts"]
    D --> G["Customer block<br/>SUMIF • INDEX/MATCH • RANK"]
    E --> H["Pivot-style summary<br/>SUMIFS Region × Product"]
    F --> I["Charts<br/>Bar • Pie • Line • Scatter"]
    G --> J[🟡 Edit yellow / blue cells]
    H --> J
    I --> J
    J --> K([✅ Results update instantly])

    style A fill:#0f2027,stroke:#217346,color:#fff
    style K fill:#0f2027,stroke:#217346,color:#fff
    style B fill:#264653,stroke:#0f2027,color:#fff
    style C fill:#E9C46A,stroke:#b38f2e,color:#222
    style D fill:#16323f,stroke:#2A9D8F,color:#fff
    style E fill:#16323f,stroke:#2A9D8F,color:#fff
    style F fill:#16323f,stroke:#2A9D8F,color:#fff
    style G fill:#16323f,stroke:#217346,color:#fff
    style H fill:#16323f,stroke:#217346,color:#fff
    style I fill:#16323f,stroke:#217346,color:#fff
    style J fill:#264653,stroke:#0f2027,color:#fff
```

</details>

| Step | Stage | Description |
|:---:|---|---|
| 1 | **Read Brief** | Review topics and main tasks on `Project Instructions` |
| 2 | **Check the Data** | Open `Dataset` and review the 200 orders |
| 3 | **Explore Analysis** | Go through the what-if, regression, statistics and customer blocks |
| 4 | **Change Inputs** | Edit the yellow cell `B4` or the blue bins and discount steps |
| 5 | **Read the Dashboard** | KPIs, insights and charts recalculate automatically |

---

## 🎬 Example Output

<details open>
<summary><b>▶ Dashboard & What-If</b></summary>

```
Dashboard KPIs
------------------------------------------------------
Total Sales                        ₹195,217.76
Total Profit                       ₹68,287.01
Total Orders                       200
Average Order Value                ₹976.09
Profit Margin                      35.0%

Key Insights
Top region                         West (₹44,083.58)
Top product                        Books (₹47,002.46)
Best month                         Sep 2024 (₹20,533.50)
Top customer                       Linda Taylor (CUST015)

What-If (scenario discount = 10%)
Current total profit               ₹68,287.01
Scenario total profit              ₹68,037.99
Estimated profit change            -₹249.02
```

</details>

<details open>
<summary><b>▶ Regression, Statistics & Customers</b></summary>

```
Linear Regression (Profit vs Sales)
Profit = 0.3509 × Sales - 1.0316
Correlation (Multiple R)           0.7734
R Square                           0.5982
Standard Error                     86.2812
Significance F                     4.63E-41

Descriptive Statistics (Sales)
Mean                               976.09
Median                             976.72
Standard Deviation                 299.27
Min / Max                          258.51 / 1,923.66

Histogram (Sales)
₹750 - ₹1,000                      58 orders
₹1,000 - ₹1,250                    60 orders

Top 3 Customers (total purchase)
1  CUST015  Linda Taylor           ₹11,611.06
2  CUST028  Linda Taylor           ₹10,293.87
3  CUST007  Michael Anderson      ₹9,941.88
```

</details>

---

## 🎥 Video

Video link : https://drive.google.com/drive/folders/YOUR_FOLDER_ID?usp=sharing

---

## 🎯 Skills Demonstrated

<div align="center">

![WhatIf](https://img.shields.io/badge/What--If_Analysis-████████████-217346?style=flat-square)
![Regression](https://img.shields.io/badge/Linear_Regression-███████████-217346?style=flat-square)
![Stats](https://img.shields.io/badge/Descriptive_Stats-████████████-217346?style=flat-square)
![Lookups](https://img.shields.io/badge/INDEX_%2F_MATCH-███████████-217346?style=flat-square)
![Charts](https://img.shields.io/badge/Charts_%26_Dashboard-████████████-217346?style=flat-square)
![Format](https://img.shields.io/badge/Conditional_Formatting-██████████-217346?style=flat-square)

</div>

- Modelling scenarios with what-if analysis and sensitivity tables
- Running and interpreting a linear regression (R², significance F)
- Summarising data with descriptive statistics and histograms
- Finding high-value customers with `SUMIF`, `INDEX`, `MATCH` and `RANK`
- Highlighting data with conditional formatting and custom number formats
- Building a pivot-style summary with `SUMIFS`
- Designing bar, line, pie and scatter charts and a dashboard
- Designing parameter-driven sheets using editable input cells

---

## 📝 Known Behaviors & Notes

- **`NOW()` is volatile:** the `Created Timestamp` column changes every time the file recalculates, so timestamps in this README are a snapshot.
- **Partial month:** April 2025 contains only 4 orders (data ends on 07-Apr-2025), so its −81.8% growth is expected.
- **Customer names:** a customer ID appears with different names in the source data, so the lookup returns the first name found for that ID.
- **Mode:** shows N/A for Sales and Profit because no value repeats.
- **Fixed list size:** ranges are sized for the current 200 orders and 30 customers, so extend them if you add data.
- **Sample data:** all names, IDs and amounts are dummy data for practice.

---

## 🚀 Getting Started

### Prerequisites

- Microsoft Excel 2016 or later (also opens in LibreOffice Calc and Google Sheets)
- No macros or add-ins required

### Installation

```bash
git clone https://github.com/anghanshrey/excel-sales-analyzer.git
cd excel-sales-analyzer
```

### Usage

1. Open `PR_2_Analyzer_Final_Formatted.xlsx`
2. Start with the `Dashboard` sheet for the summary
3. Go to `Analysis` and change the **yellow cell B4** to test a new discount
4. Edit the **blue cells** (discount steps, histogram bins) to explore scenarios

---

## 📁 Project Structure

```
excel-sales-analyzer/
├── PR_2_Analyzer_Final_Formatted.xlsx   # Completed workbook (4 sheets)
└── README.md                            # Project documentation
```

---

## 🛠️ Tech Stack

- **Tool:** Microsoft Excel
- **Concepts demonstrated:** what-if analysis, linear regression, descriptive statistics, histogram, conditional formatting, custom number formats, `SUMIF`/`SUMIFS`, `COUNTIFS`, `INDEX`/`MATCH`, `RANK`, `SUMPRODUCT`, date functions, charts and dashboards

---

## 👤 Author

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=24&pause=1000&color=217346&center=true&vCenter=true&width=500&lines=Made+by+Shrey+Anghan;Red+%26+White+Skill+Education;Quality+is+our+Motto." alt="Author Typing SVG" />

**Shrey Anghan**
🎓 Red & White Skill Education — *Shaping skills for scaling higher...!!!*
🔗 GitHub: [@anghanshrey](https://github.com/anghanshrey)

![GitHub followers](https://img.shields.io/github/followers/anghanshrey?label=Follow&style=social)

</div>
