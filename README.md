[README.md](https://github.com/user-attachments/files/36486674/README.md)
# HDFC-Bank-Dashboard# 🏦 HDFC Bank Performance Analysis Dashboard

🎥 **Project Video:** [Watch the demo](https://drive.google.com/file/d/1rzwbQz5VM3AXpSaXKm6AA2SKsWEH27bk/view?usp=drive_link)

📂 **Project File (.pbix):** [Download the Power BI report](https://drive.google.com/file/d/1JPqjyzKuW_9b0zMMipWw5PSJ77e6uye-/view?usp=drive_link)

A three-page Power BI report for analysing HDFC Bank's **deposits vs. targets**, **loan portfolio health**, and **transaction and branch performance**. All figures are in ₹ Crore unless stated otherwise.

---

## 📑 Report Pages

### Page 1: Deposits vs. Targets
Tracks actual deposit mobilisation against branch-level targets.

| Visual | What it shows |
|---|---|
| KPI cards | Total Deposits, Deposit Target, Achievement %, YoY Deposit Growth |
| Clustered column chart | Actual Deposits vs. Deposit Target by month |
| Line chart | Actual Deposits across Financial Year → Quarter → Month |
| Donut chart | Deposit mix by product |
| Map | Deposit targets by city and region |
| Matrix | Region → Zone → City → Branch with Actual, Target, Variance, Achievement % and YoY Growth % |

### Page 2: Loan Portfolio
Monitors loan book size, repayment behaviour and asset quality.

| Visual | What it shows |
|---|---|
| KPI cards | Total Loan Book, Active Loans, NPA %, EMI Collection |
| Treemap | Loan book by product |
| Donut chart | Loan book by loan status |
| Clustered bar chart | Outstanding loans by product |
| Line chart | EMI collection trend |
| Map | Loan exposure by state |
| Matrix | Region → Zone → Branch with Loan Book, EMI, Outstanding and NPA % |

### Page 3: Transactions & Branch Performance
Summarises transaction activity and ranks branches. This is the page the report opens on.

| Visual | What it shows |
|---|---|
| KPI cards | Total Transactions (Mn), Avg Transaction Value, Total Branches, Best Performing Branch |
| Donut chart | Transactions by type |
| Clustered column chart | Deposits vs. Loans by branch type |
| Line chart | Transactions count over time |
| Clustered bar chart | Branch revenue by region, zone, city and branch |
| Map | Deposits by city, coloured by deposit tier |
| Matrix | Deposits, Loans, Transactions, Target Achievement % and Rank by region, zone and city |

---

## 🎛️ Filters & Interactivity

Every page has slicers for:

* **Time:** Financial Year, Quarter, Month
* **Geography:** Region, Zone, Branch
* **Product:** Product Name

An action button and a **Reset Filters** bookmark are included to clear selections. Slicers cross-filter the charts, maps and matrices on the same page.

---

## 🗂️ Data Model

Seven tables, shown in the model diagram:

| Type | Tables |
|---|---|
| Dimensions | `DimAccount`, `DimBranch`, `DimDate`, `DimProduct` |
| Facts | `FactTransactions`, `FactLoanRepayments` |
| Targets | `BranchDepositTargets` |

Key measures include Total Deposits, Deposit Target, Variance, Achievement %, YoY Growth %, Total Loan Book, NPA %, EMI Collection, Total Transactions, Avg Transaction Value and Branch Rank.

---

## 🎨 Design & Assets

* 1920 × 1080 canvas, fit-to-page layout
* Fluent 2 base theme
* HDFC Bank branding, custom icons (rupee, target, percentage, calendar, filter) and background images embedded in the report

---

## 🛠️ Requirements & Setup

1. Install the latest **Microsoft Power BI Desktop** (Windows).
2. Download or clone this repository.
3. Open `HDFC_Bank_Dashboard.pbix` in Power BI Desktop.
4. If Power BI prompts for credentials, check **Transform data → Data source settings** and click **Refresh**.

---

## 🚀 Usage

* Pick a **Financial Year**, **Quarter** or **Month** to change the time window.
* Filter by **Region**, **Zone**, **Branch** or **Product** to drill into a segment.
* Use the matrices on each page to compare branches against targets, loan quality or rank.
* Click **Reset Filters** to return to the default view.

---

## 📄 File

| File | Description |
|---|---|
| `HDFC_Bank_Dashboard.pbix` | Power BI report with embedded data model |

---

## 👤 Author

**Author Name:** Pankti Patel
