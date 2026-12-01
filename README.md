# SaaS Cost Optimization Report (Power BI)

**Can a company cut 15% of its software spend in 2027 without hurting critical services, and which strategy gets there?**

A Power BI decision model that analyses 50 SaaS subscriptions, 35 vendor contracts and seat-level usage data. It tests three cost-saving strategies against real-world contract constraints and recommends the one that meets the target.

![Page 3: Which plan to choose](images/page3_which_plan_to_choose.png)

---

## The result

| Strategy | What it does | 2027 saving (CAD) | % of spend | Meets 15% target? |
|---|---|---|---|---|
| Plan A | Remove unused seats, cancel barely-used apps | 76,820 | 12.8% | ❌ |
| Plan B | Negotiate renewal discounts, drop duplicate tools | 88,470 | 14.7% | ❌ just short |
| **Plan C** | **Both, sequenced so nothing is counted twice** | **141,240** | **23.5%** | ✅ **by 51,115** |

**Recommendation: Plan C.** It costs only CAD 1,444 in exit fees, never removes a Mission-Critical or High-criticality app, and still meets the target if only 65% of the savings are realised.

---

## The business problem

The company spends **CAD 600,835 a year** on software and needs to save **CAD 90,125 (15%)** in 2027. About 1 in 4 paid seats is unused, but cutting them is not straightforward:

- **Timing:** most changes can only happen at each contract's renewal date, so a contract renewing in November saves just one month in 2027.
- **Contract minimums:** some contracts force the company to keep a minimum number of seats, shared across several products.
- **Exit fees:** cancelling early costs a penalty, which is only worth paying when renewal is far away.
- **Business continuity:** Mission-Critical and High apps (70% of spend) can be trimmed or discounted, but never switched off.

A simple "remove every unused seat" view overstates the savings. This model only counts savings that can **actually land in 2027**.

---

## The report

### Page 1: Where the money goes
Spend vs budget by department, spend by criticality, overall seat usage and the cost of spare seats.

![Page 1](images/page1_where_the_money_goes.png)

### Page 2: What holds savings back
Spend by renewal month (coloured by months left to save), notice deadlines, unused seats by efficiency class, and a contract-limits table with status flags (Act now / On track / Late renewal / Locked).

![Page 2](images/page2_what_holds_savings_back.png)

### Page 3: Which plan to choose
The three plans against the 15% target, the Plan C action list (what to do with each app) and the recommendation.

---

## How it's built

### 1. Data
Four sheets of synthetic data in [`data/SaaS_Cost_Optimization_Dataset.xlsx`](data/SaaS_Cost_Optimization_Dataset.xlsx):

| Table | Grain (one row =) | Rows |
|---|---|---|
| Subscriptions | one software subscription | 50 |
| Vendor Contracts | one contract (can cover several subscriptions) | 35 |
| License Usage | one user group of one subscription | 140 |
| Department Budgets | one department's FY2027 budget | 15 |

### 2. Cleaning in Power Query
- Removed a summary row from each sheet that would otherwise become a fake record.
- **Rebuilt Excel formula columns that loaded empty** (annual spend, inactive seats, utilisation). Without this fix, every total would be 0.
- Converted text dates to real dates, set data types, trimmed text, and validated unique keys and usage ≤ seats.

### 3. Data model
A star-style model with Subscriptions at the centre: three one-to-many, single-direction relationships. Contracts stay a separate dimension because one contract's minimum is shared across multiple subscriptions.

![Data model](images/data_model.png)

### 4. Business logic (DAX)
Calculated columns apply the rules to each subscription. Measures aggregate them for any filter. Key rules:

- **Timing rule:** savings count only for the months of 2027 after renewal, and only if the notice deadline hasn't passed. Contracts that allow mid-term reductions can cut seats from January.
- **Seat floor:** each subscription's share of a shared contract minimum: `minimum × its seats ÷ all seats on the contract`.
- **Seats to keep:** the larger of *active users + 10% buffer* and the seat floor.
- **Cancel vs wait:** for low-value apps, compare *cancel now and pay the exit fee* with *wait for renewal*, and take the better option.
- **No double counting:** Plan C applies the discount only to the bill remaining **after** seat cuts.

```dax
Saving C =
VAR Annual   = Subscriptions[Annual_Spend_CAD]
VAR Discount = RELATED ( 'Vendor Contracts'[Est_Renegotiation_Discount_Pct] )
VAR Spare    = Subscriptions[Spare Seat Value]           -- yearly cost of seats above need
VAR Left     = Annual - Spare                            -- the bill after cutting them
RETURN
    SWITCH ( TRUE (),
        Subscriptions[Cancel Flag],    Subscriptions[Cancel Saving],
        Subscriptions[Redundant Flag], Annual * Subscriptions[Months Seat Cut] / 12,
        Spare * Subscriptions[Months Seat Cut] / 12
            + Left * Discount * Subscriptions[Months After Renewal] / 12 )
```

All DAX, with every formula explained step by step: [`dax/SaaS_Cost_Optimization_DAX_Explained.dax`](dax/SaaS_Cost_Optimization_DAX_Explained.dax)

### 5. Validation
- Total spend reconciles to the source Excel (CAD 600,835).
- Plan totals were independently recalculated outside Power BI and match.
- Plan C < Plan A + Plan B, which confirms there is no double counting.
- No Mission-Critical or High app is flagged to cancel or drop.

---

## Skills demonstrated

**Power BI:** Power Query (M) · data modelling · DAX (calculated columns, measures, `CALCULATE`, `SWITCH`, `RELATED`, `RELATEDTABLE`, `SUMX`) · conditional formatting by measure · reference lines · page navigation · custom theme (JSON) · report design

**Analysis:** scenario modelling · contract and timing constraints · data quality validation · turning analysis into an action list and a recommendation

---

## Repository contents

| Folder | What's inside |
|---|---|
| `images/` | Report screenshots and the data model diagram |
| `data/` | The source dataset (synthetic) |
| `powerbi/` | The Power BI file (`SaaS_Cost_Optimization_Report.pbix`) and the custom theme (`SaaS_Cost_Optimization_Theme.json`) |
| `dax/` | All DAX and Power Query formulas, explained |
| `docs/` | Report guide (PDF): every visual and every calculation in plain English |
| `icons/` | KPI card icons (Tabler Icons, MIT licence) |

**To explore:** open `powerbi/SaaS_Cost_Optimization_Report.pbix` in Power BI Desktop (free). If the data source path is different on your machine, go to *Transform data › Data source settings* and point it to `data/SaaS_Cost_Optimization_Dataset.xlsx`.

---

> **Note:** all data is **synthetic**, created for demonstration. The method applies to real data, but the figures do not describe a real company. All amounts are in Canadian dollars (CAD).

**Afeez Laguda**: Senior BI Developer · Data Analyst · Microsoft Certified Power BI Data Analyst (PL-300) · Databricks Certified Data Engineer Professional
[LinkedIn](https://www.linkedin.com/in/afeez-laguda-7b2256150/) · [Email](mailto:lagudaadeyemi@gmail.com)
