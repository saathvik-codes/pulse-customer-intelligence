# Power BI build guide - Pulse Customer Intelligence

You build this report yourself so that you can defend every relationship, column and measure in an interview.
The data, the DAX and the expected numbers are already prepared. Budget about **90 minutes**.

| Step | What | Time |
|---|---|---:|
| 0 | Make the data files | 5 min |
| 1 | Import 3 CSVs and fix column types | 10 min |
| 2 | Create the first 2 relationships | 3 min |
| 3 | Add 4 calculated tables | 8 min |
| 4 | Add 18 calculated columns | 20 min |
| 5 | Third relationship, date table, tidy-up, theme | 7 min |
| 6 | Add the measures and set formats | 7 min |
| 7 | Validate | 5 min |
| 8 | Build the 5 pages | 30 min |

Files in this folder:

* `data/fact_sales.csv`, `dim_customer.csv`, `dim_product.csv` - the tables you load
* `data/expected_*.csv` - correct answers from the Python pipeline. **Do not load these into the report.**
* `measures.dax` - every table, column and measure, with comments
* `measures_query.dax` - all the measures in one paste (used in step 6)
* `theme.json` - colours and fonts

**What has been checked:** `analysis/check_dax_logic.py` replays the same logic in Python and matches all 5,878
customers. The DAX text itself has **not** been run inside Power BI yet. That is why each step ends with a
checkpoint: do not move on until it matches.

**Follow the step order.** The customer columns in step 4 fail if the relationships from step 2 do not exist.

---

## Step 0 - Make the data files

Skip this if `data/fact_sales.csv` already exists (about 54 MB). It is not stored in git because of its size.

```
cd analysis
python download_data.py
python export_powerbi.py
python check_dax_logic.py
```

The last line printed should be `RESULT: every customer matches`.

## Step 1 - Import the data

Close heavy programs first (browser, Docker, Android Studio). This file has 805,549 rows and needs memory.

1. Open Power BI Desktop and start a blank report. **File > Options and settings > Options > Current File > Data Load**:
   untick **Auto date/time**. Click OK.
2. **Home > Get data > Text/CSV**. Pick `data/fact_sales.csv` and click **Transform Data** (not Load).
3. In Power Query: **Home > New Source > Text/CSV**. Add `dim_customer.csv`, then `dim_product.csv`.
4. Rename the queries in the left panel. The names must match exactly, because the DAX uses them:

   | File | Rename to | Rows |
   |---|---|---:|
   | fact_sales | `FactSales` | 805,549 |
   | dim_customer | `DimCustomer` | 5,878 |
   | dim_product | `DimProduct` | 4,631 |

5. Set the column types (click the icon left of each column name). If asked, choose **Replace current**.

   | Table | Column | Type | Why |
   |---|---|---|---|
   | FactSales | `CustomerID` | **Whole number** | relationship and scoring |
   | FactSales | `InvoiceDate` | **Date/Time** | the time is needed, so not Date |
   | FactSales | `Invoice` | **Text** | it is a label, not a quantity |
   | FactSales | `StockCode` | **Text** | codes such as 79323P contain letters |
   | FactSales | `Quantity` | Whole number | |
   | FactSales | `UnitPrice`, `Revenue` | Fixed decimal number | exact money values |
   | FactSales | `Country` | Text | |
   | DimCustomer | `CustomerID` | **Whole number** | must match FactSales |
   | DimProduct | `StockCode` | **Text** | must match FactSales |

6. If `DimProduct` shows `Column1` and `Column2` as headers: **Home > Use First Row as Headers**.
7. **Home > Close & Apply**. Save now as `Pulse.pbix` in this `powerbi` folder.

**Checkpoint 1:** in Table view, click each table. The row count at the bottom matches the table above.

## Step 2 - First two relationships (Model view)

Delete any relationship Power BI created by itself. Then drag the dimension column onto the fact column:

| # | From (one side) | To (many side) |
|---|---|---|
| 1 | `DimCustomer[CustomerID]` | `FactSales[CustomerID]` |
| 2 | `DimProduct[StockCode]` | `FactSales[StockCode]` |

Both are **one to many (1:*)**, cross-filter direction **Single**, **active**.

**Checkpoint 2:** each line shows `1` at the dimension and `*` at `FactSales`. If you see `*` on both sides, a column
type from step 1 is wrong.

## Step 3 - Calculated tables

**Modeling > New table**. Paste one block from **section 1** of `measures.dax`, press Enter, then repeat:

1. `Snapshot`
2. `DimDate`
3. `'Winback Rate'`
4. `'Segment Playbook'`

Paste only the formula, from its name down to its last bracket. One formula per new table.

**Checkpoint 3:** `Snapshot` has one row: 10 December 2011, 12:50. `DimDate` has 1,095 rows. `Winback Rate` has 11 rows.
`Segment Playbook` has 9 rows.

## Step 4 - Calculated columns

### 4a. On DimCustomer (16 columns)

In Table view select **DimCustomer**, then **Table tools > New column**. Paste one block at a time from **section 3**,
in exactly this order, because later columns use earlier ones:

1. `FirstPurchase`
2. `LastPurchase`
3. `CohortMonth`
4. `Frequency`
5. `Monetary`
6. `RecencyDays`
7. `LastOrderTime`
8. `AvgOrderGapDays`
9. `RankKey_R`
10. `RankKey_F`
11. `RankKey_M`
12. `R_Score`
13. `F_Score`
14. `M_Score`
15. `Segment`
16. `ChurnRisk`

A column may take up to a minute to calculate.

**Checkpoint 4a:** filter `CustomerID` in Table view and compare these three customers:

| CustomerID | RecencyDays | Frequency | Monetary | R / F / M | Segment | ChurnRisk | AvgOrderGapDays |
|---|---:|---:|---:|---|---|---|---:|
| 12346 | 326 | 12 | 77,556.46 | 2 / 5 / 5 | At Risk | High risk | 36.37 |
| 12347 | 2 | 8 | 5,633.32 | 5 / 4 / 5 | Champions | Healthy | 57.44 |
| 12348 | 75 | 5 | 2,019.40 | 3 / 4 / 4 | Loyal Customers | Healthy | 90.73 |

### 4b. On FactSales (2 columns)

Select **FactSales**, then **New column**, and paste from **section 2**:

1. `InvoiceDay`
2. `PeriodNumber`

**Checkpoint 4b:** `PeriodNumber` is a whole number from 0 to 24, with no negative values.

Save the file.

## Step 5 - Last relationship, date table, tidy-up, theme

1. Model view: drag `DimDate[Date]` onto `FactSales[InvoiceDay]`. One to many, Single, active.
2. Select `DimDate`, then **Table tools > Mark as date table**, date column = `Date`.
3. Select `DimDate[Month]`, then **Column tools > Sort by column > Year Month**.
4. Format `DimCustomer[CohortMonth]` as `mmm yyyy` (type it in the Format box).
   Format `'Winback Rate'[Value]` as Percentage with 0 decimals.
5. Set **Summarization = Don't summarize** for `DimCustomer[CustomerID]`, `[RecencyDays]`, `[Frequency]`, `[Monetary]`,
   `[AvgOrderGapDays]`, `[R_Score]`, `[F_Score]`, `[M_Score]`, `FactSales[PeriodNumber]`, `DimDate[Year]`
   and `'Winback Rate'[Value]`.
6. Hide from report view (right-click > Hide): `RankKey_R`, `RankKey_F`, `RankKey_M`, `FirstPurchase`, `LastPurchase`,
   `LastOrderTime`, `FactSales[CustomerID]`, `FactSales[StockCode]`, `FactSales[InvoiceDay]`, `FactSales[Country]`,
   and the `Snapshot` table.
7. **View > Themes > Browse for themes** > `theme.json`. If it is rejected, skip it. It only changes the look.

The finished model:

```
     DimCustomer        DimProduct        DimDate
          |1                |1               |1
          |                 |                |
          +--------*--- FactSales ---*-------+
                            *

 No relationships, on purpose:  Snapshot   Winback Rate   Segment Playbook   _Measures
```

**Checkpoint 5:** Model view shows exactly 3 relationship lines, all starting at `FactSales`.

## Step 6 - Measures

1. **Home > Enter data**. Name the table `_Measures`, leave the one empty column, click **Load**.
2. **Fast path:** open **DAX query view** (left rail). Paste the whole of `measures_query.dax`. Click
   **Update model with changes**. All 16 measures are created in `_Measures`. Then press **Run** for your first check.
   **Learning path (do this for at least the first five):** select `_Measures`, **New measure**, and type each one
   yourself from section 4 of `measures.dax`.
3. Hide the empty `Column1` in `_Measures`.
4. Set the formats (select the measure > Measure tools):

   | Format | Measures |
   |---|---|
   | Currency £, 0 decimals | Total Revenue, Revenue Previous Month, Revenue At Risk, Recovered Revenue |
   | Currency £, 2 decimals | Avg Order Value |
   | Whole number with thousands separator | Orders, Customers, High Risk Customers, Cohort Size |
   | Percentage, 1 decimal | Repeat Rate, Revenue MoM %, Segment Revenue Share, Revenue At Risk %, Retention % |
   | Percentage, 0 decimals | Winback Rate Selected |

`Headline` is text, so it needs no format.

## Step 7 - Validate (do not skip)

On a blank page with no filters, add a **Card** for each measure:

| Measure | Must show |
|---|---:|
| Total Revenue | 17,743,429 |
| Orders | 36,969 |
| Customers | 5,878 |
| Avg Order Value | 479.95 |
| Repeat Rate | 72.4% |
| High Risk Customers | 997 |
| Revenue At Risk | 3,518,767 |
| Revenue At Risk % | 19.8% |
| Recovered Revenue | 351,877 |

Then add a **Table** with `DimCustomer[Segment]`, `[Customers]`, `[Total Revenue]`:

| Segment | Customers | Revenue |
|---|---:|---:|
| Champions | 1,293 | 12,096,578 |
| Loyal Customers | 1,409 | 2,744,498 |
| At Risk | 227 | 1,018,867 |
| Needs Attention | 598 | 616,109 |
| Hibernating | 1,463 | 487,087 |
| New Customers | 440 | 394,217 |
| Can't Lose Them | 63 | 181,241 |
| Lost | 104 | 123,776 |
| Potential Loyalists | 281 | 81,057 |

Delete this page when everything matches.

| Symptom | Likely cause |
|---|---|
| "Circular dependency" on a DimCustomer column | relationship 1 is missing, or is not one to many. Fix step 2 and paste the column again |
| "Cannot find table" or "cannot find name" | a table name differs from step 1, or columns were added out of order |
| Scores are all 1, or segments look wrong | `CustomerID` is not Whole number in both tables |
| High Risk Customers is not 997, but segments match | `AvgOrderGapDays` or `LastOrderTime`: compare with checkpoint 4a |
| Revenue MoM % is blank everywhere | relationship 3 is missing, or `DimDate` is not marked as a date table |
| Months sort alphabetically | step 5, item 3 |

## Step 8 - Build the pages

Canvas 16:9 (1280 x 720). Put a title text box at the top left of every page. Write titles as findings, not field names.

### Page 1 - Executive Summary

Question: *how big is the business, and what needs attention?*

```
+--------------------------------------------------------------------------+
| A fifth of revenue sits with customers who have gone quiet [Year slicer] |
+--------------+--------------+--------------+--------------+--------------+
| Total        | Orders       | Customers    | Avg Order    | Repeat       |
| Revenue      |              |              | Value        | Rate         |
+--------------+--------------+--------------+--------------+--------------+
|  Headline (text card, full width)                                        |
+--------------------------------------------------+-----------------------+
|  A. Area: Total Revenue by Month                 |  B. Bar: Total        |
|                                                  |     Revenue by        |
|                                                  |     Country (Top 8)   |
+--------------------------------------------------+-----------------------+
```

| Visual | Type | Fields and settings |
|---|---|---|
| Cards (5) | Card | Total Revenue, Orders, Customers, Avg Order Value, Repeat Rate |
| Headline | Card | `[Headline]`; turn off the category label, text size about 14 |
| A | Area chart | X: `DimDate[Month]`; Y: `[Total Revenue]`; sort by Month, ascending |
| B | Clustered bar | Y: `DimCustomer[Country]`; X: `[Total Revenue]`; filter Country: Top N = 8 by Total Revenue |
| Slicer | Dropdown | `DimDate[Year]` |

Check: choose 2011. Revenue 8,338,712, orders 17,132, customers 4,219. Choose 2010. Revenue 8,718,063.

Add a small note: "December 2011 is incomplete: data ends on 9 December." Otherwise the last month looks like a crash.

### Page 2 - Customer Segments

Question: *who are our customers, and what should we do with each group?*

```
+--------------------------------------------------------------------------+
| Champions are 22% of customers and 68% of revenue     [Country slicer]   |
+------------------------------------+-------------------------------------+
|  A. Bar: Total Revenue by Segment  |  B. Bar: Customers by Segment       |
+------------------------------------+-------------------------------------+
|  C. Table: Segment, Customers,     |  D. Table: Segment Playbook         |
|     Total Revenue, Segment         |     Segment, Who they are,          |
|     Revenue Share                  |     What to do, Channel             |
+------------------------------------+-------------------------------------+
```

| Visual | Type | Fields and settings |
|---|---|---|
| A | Clustered bar | Y: `DimCustomer[Segment]`; X: `[Total Revenue]`; sort descending |
| B | Clustered bar | Y: `DimCustomer[Segment]`; X: `[Customers]`; sort descending |
| C | Table | `DimCustomer[Segment]`, `[Customers]`, `[Total Revenue]`, `[Segment Revenue Share]` |
| D | Table | the four columns of `'Segment Playbook'`; turn on word wrap |
| Slicer | Dropdown | `DimCustomer[Country]` |

Check: Champions share is 68.2%. Table D does not react to the slicer; that is expected, it has no relationship.

### Page 3 - Cohort Retention

Question: *do customers come back after their first purchase?* No date slicer here: it would cut cohorts in half.

```
+--------------------------------------------------------------------------+
| The earliest cohort keeps coming back; later cohorts fade faster         |
+--------------------------------------------------------------------------+
|  A. Matrix (heatmap): Retention %                                        |
|     rows = CohortMonth, columns = PeriodNumber (0 to 6)                  |
+--------------------------------------------------------------------------+
|  B. Line: Retention % by PeriodNumber, 3 cohorts                         |
+--------------------------------------------------------------------------+
```

| Visual | Type | Fields and settings |
|---|---|---|
| A | Matrix | Rows: `DimCustomer[CohortMonth]`; Columns: `FactSales[PeriodNumber]`; Values: `[Retention %]`. Filter `PeriodNumber` <= 6. Turn off row and column subtotals. Cell elements > Background colour > On > fx > gradient, lowest `#f4eee2`, highest `#b4532a` |
| B | Line chart | X: `FactSales[PeriodNumber]`; Y: `[Retention %]`; Legend: `DimCustomer[CohortMonth]`, filtered to Dec 2009, Sep 2010 and Jan 2011; `PeriodNumber` <= 6 |

Check these rows:

| Cohort | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Dec 2009 | 100% | 35.3% | 33.4% | 42.5% | 38.0% | 35.9% | 37.7% |
| Sep 2010 | 100% | 22.6% | 23.5% | 12.3% | 9.1% | 10.3% | 13.6% |
| Jan 2011 | 100% | 16.9% | 21.1% | 19.7% | 21.1% | 15.5% | 15.5% |

Add a note: "Data starts in December 2009, so that cohort includes customers who were already buying." It explains why
the first cohort looks stronger.

### Page 4 - Churn Risk

Question: *which valuable customers have gone quiet?*

```
+--------------------------------------------------------------------------+
| 997 repeat customers are overdue, worth £3.5M so far   [Country slicer]  |
+------------------------+------------------------+------------------------+
| High Risk Customers    | Revenue At Risk        | Revenue At Risk %      |
+------------------------+------------------------+------------------------+
|  A. Donut: Customers   |  B. Table: the 15 customers to call first       |
|     by ChurnRisk       |     CustomerID, Country, Segment, Monetary,     |
|                        |     RecencyDays, AvgOrderGapDays                |
|                        |                                                 |
+------------------------+-------------------------------------------------+
|  C. Bar: Revenue At Risk by Segment                                      |
+--------------------------------------------------------------------------+
```

| Visual | Type | Fields and settings |
|---|---|---|
| Cards (3) | Card | High Risk Customers, Revenue At Risk, Revenue At Risk % |
| A | Donut | Legend: `DimCustomer[ChurnRisk]`; Values: `[Customers]` |
| B | Table | the six `DimCustomer` columns listed; filter `CustomerID`: Top N = 15 by `[Revenue At Risk]`; sort by Monetary descending |
| C | Clustered bar | Y: `DimCustomer[Segment]`; X: `[Revenue At Risk]` |
| Slicer | Dropdown | `DimCustomer[Country]` |

Check: the donut shows Healthy 3,238, Watch 1,643, High risk 997. The first row of table B is customer 14156 (EIRE),
313,946.37, quiet for 10 days with a usual gap of 4.70 days.

"Revenue at risk" means what these customers have spent **so far**. It is not a forecast of lost sales.

### Page 5 - Recommendations

Question: *what should we do, and what could it be worth?*

```
+--------------------------------------------------------------------------+
| Winning back a small share of quiet customers is worth testing           |
+------------------------+------------------------+------------------------+
| Slicer: win-back rate  | Revenue At Risk        | Assumed recovery       |
+------------------------+------------------------+------------------------+
|  1. Protect Champions: early access, no discounts                        |
|  2. Call At Risk and Can't Lose Them customers personally                |
|  3. Send Hibernating one cheap reactivation, then stop                   |
+--------------------------------------------------------------------------+
```

| Visual | Type | Fields and settings |
|---|---|---|
| Slicer | Dropdown, single select on | `'Winback Rate'[Value]`; choose 10% |
| Cards (2) | Card | `[Revenue At Risk]`; `[Recovered Revenue]` **renamed to "Assumed recovery"** |
| Actions | Text box | the three actions above, in your own words |

Check: 10% shows 351,877 and 20% shows 703,753. The rate is an assumption you choose, not a result.

---

## Finishing

1. Save `Pulse.pbix` in this folder.
2. **File > Export > Export to PDF** and save it as `Pulse.pdf` here. It is used for the README and portfolio images.
3. Do not add the CSV files to git by hand: `fact_sales.csv` is ignored on purpose.

## Questions you should be able to answer

* **Why a star schema?** One fact table filtered by small dimension tables keeps the DAX simple and the report fast.
* **Why are the scores calculated columns and not measures?** They belong to each customer and must be usable in slicers
  and legends. They are fixed at refresh and do not react to slicers.
* **Why `RELATEDTABLE` iterators instead of `CALCULATE` in the columns?** To avoid circular dependencies between columns
  that use each other.
* **How does `[Retention %]` keep the right denominator?** `[Cohort Size]` replaces the column filter with
  `PeriodNumber = 0`, so each row divides by its own first-month customers.
* **Is ChurnRisk a machine learning prediction?** No. The data has no churn label. It is a stated rule: 3 or more orders,
  and quiet for more than 1.5 times the customer's usual gap.
* **What is the weakness of that rule?** Very frequent buyers get flagged after a short gap. Customer 14156 is flagged
  after 10 days because they usually order every 4.7 days. A minimum number of quiet days would fix it.
* **Why is the win-back rate a slicer?** It is an assumption. The real rate needs an experiment with a control group.
* **How do you know the numbers are right?** You compared the totals, segments, cohorts and sample customers with an
  independent Python pipeline.
