# Sentinel Finance: end-to-end data warehousing solution

A full BI stack built on a synthetic banking transaction dataset: raw CSV and JSON files in, a SQL Server star schema in the middle, an SSAS Tabular model and a four-page Power BI fraud and customer analytics report on top.

I built this end to end: the Oracle Data Modeler model, the three-layer SSIS pipeline, the warehouse schema, the tabular model with its DAX, and the report.

![Sentinel Finance report cover](img/powerbi-cover.png)

## The problem

A card issuer sits on years of transaction records and knows almost nothing useful about them at a glance. Which merchant categories carry the fraud? Does fraud concentrate in one card brand or card type? Are high-credit-limit customers riskier, or does fraud track income and age instead? Answering any of those from flat files means a new query every time and no shared definition of "fraud rate".

The goal was a single warehouse with one grain of truth, a semantic layer that holds the business definitions, and a report a fraud or risk analyst can filter instead of query.

## Architecture

```
CSV / JSON source files
        │
        ▼
ODS  ── raw landing, truncate and reload, type conversion only
        │
        ▼
STG  ── cleaning, conformed dimensions, validation, surrogate key lookups
        │
        ▼
DWH  ── star schema: dw.fact + nine dimensions, foreign keys enforced
        │
        ▼
SSAS Tabular (in-memory)  ──  relationships, measures, calculated columns
        │
        ▼
Power BI  ──  Overview · Time Analysis · Fraud Analysis · Customer & Credit
```

Each layer is its own SSIS package, so a failed warehouse load never touches the landed raw data, and the raw layer can be reloaded without re-extracting.

![SSAS model and warehouse relationships](img/ssas-model-diagram.png)

## The data

Five files describing the same card portfolio across the 2010s:

| File | Contents |
| --- | --- |
| `transactions_data.csv` | Transaction level records: amount, timestamp, merchant city and state, MCC code, whether the chip/swipe/online was used, and the customer and card behind it |
| `cards_data.csv` | Card level records: brand, type, credit limit, card number, account open date |
| `users_data.json` | Customer demographics: age, gender, yearly income, total debt, per capita income, retirement status |
| `mcc_codes.json` | Merchant category code to description lookup |
| `train_fraud_labels.json` | Per-transaction fraud label, which becomes the fraud dimension in the warehouse |

The dataset is synthetic, which is what makes it useful for a portfolio piece: the fraud labels are known, so the report can show a real fraud rate instead of a guess.

## The warehouse: why a star schema

The fact table is `dw.fact` at one row per transaction. Everything that describes that transaction sits in its own dimension with a surrogate key, and the fact carries only the keys and the numbers:

| Table | Grain | Rows loaded |
| --- | --- | --- |
| `dw.fact` | one row per transaction | 100,332 |
| `dw.DimDate` | one row per calendar day | 11,323 |
| `dw.address_dim` | one row per merchant city and state pair | 6,094 |
| `ods.MCC_Code` | one row per merchant category code | 109 |
| `dw.card_type` | one row per card type | 4 |
| `dw.card_brand` | one row per card brand | 4 |
| `dw.use_chip` | one row per transaction channel | 3 |
| `dw.gender_dim` | one row per gender value | 2 |
| `dw.is_fraud` | one row per fraud label | 2 |
| `dw.Retirement_Status_dim` | one row per retirement status | 2 |

(Row counts are from the SSAS deployment log captured in `img/ssas-deployment-log.png`.)

Three reasons the model is shaped this way rather than kept flat:

1. **One grain.** Transaction rows never repeat customer or card attributes, so summing `amount` cannot double count. The dashboard's total of $5.2M is a straight `SUM` over one table.
2. **Filtering in one direction.** Every dimension relates to the fact one-to-many, so a slicer on card brand, card type, gender, channel or date filters the fact and every measure on the page follows without extra DAX.
3. **Surrogate keys.** Each dimension gets its own integer key instead of the natural business key, which is what lets the ETL reload a dimension and re-map the fact without touching report logic.

The concept and the physical build:

![Conceptual star schema](img/star-schema-conceptual.png)

![Physical model in Oracle Data Modeler](img/oracle-data-modeler-erd.png)

## ETL in SSIS

Three packages, one per layer. Each one truncates before it loads, so every run is repeatable.

**ODS package.** Reads the flat files and JSON, converts date and time strings into SQL types, casts merchant names and cities to `DT_WSTR` for Unicode safety, standardises nulls and stamps a `LoadDate` on every row for auditing. The MCC JSON goes through a script component before landing.

![ODS control flow](img/ssis-ods-control-flow.png)

![MCC code script to destination](img/ssis-mcc-code-flow.png)

**STG package.** Cleans and validates what landed: string length checks on merchant names and cities, rejection of negative amounts and credit limits, derived columns for the fraud amount and the income bands, and lookup transformations that resolve natural keys to surrogate keys. Dimensions load first, then the fact.

![STG control flow](img/ssis-stg-control-flow.png)

![STG data flow with merge joins](img/ssis-stg-data-flow.png)

**DWH package.** Two sequence containers, dimensions then fact, so referential integrity holds by the time the fact lands. Strict casting keeps `DT_TEXT` and BLOB types out of the warehouse, which matters later because the tabular model imports these columns directly.

![DWH control flow](img/ssis-dwh-control-flow.png)

![DWH data flow with lookups](img/ssis-dwh-data-flow.png)

![Warehouse tables in SQL Server](img/sql-warehouse-tables.png)

## The SSAS tabular model

`model/Model.bim` is the model source, `model/SentinelFinance.smproj` the project that deploys it. Compatibility level 1600, in-memory storage, ten tables, nine relationships, fifteen measures.

Three calculated columns do the segmenting, so the report never needs a calculated table:

```dax
Age Group =
SWITCH(
    TRUE(),
    'dw fact'[current_age] < 25, "Under 25",
    'dw fact'[current_age] <= 40, "25-40",
    'dw fact'[current_age] <= 60, "40-60",
    "60+"
)
```

```dax
Income Level =
SWITCH(
    TRUE(),
    'dw fact'[yearly_income] < 30000, "Low",
    'dw fact'[yearly_income] < 70000, "Medium",
    "High"
)
```

The fraud label comes in as an id, so two calculated columns split the amount into the fraud and legitimate halves. That is what lets the report stack fraud against normal spend in the same visual:

```dax
amoud_fraud = IF('dw fact'[is_fraud_id] = 1, 'dw fact'[amount], 0)
amount_normal = IF('dw fact'[is_fraud_id] = 2, 'dw fact'[amount], 0)
```

The measures are grouped into aggregates, fraud metrics and ratios. The ones that carry the report:

```dax
Fraud Rate % = DIVIDE([Fraud Transactions], [Total Transactions])

Fraud Transactions = CALCULATE(COUNTROWS('dw fact'), 'dw fact'[is_fraud_id] = 1)

Fraud Amount = CALCULATE(SUM('dw fact'[amount]), 'dw fact'[is_fraud_id] = 1)

Credit Usage % = DIVIDE(SUM('dw fact'[amount]), SUM('dw fact'[credit_limit]))

Debt to Income Ratio = DIVIDE(AVERAGE('dw fact'[total_debt]), AVERAGE('dw fact'[yearly_income]))
```

`DIVIDE` rather than the `/` operator everywhere, so a filter combination with no rows returns blank instead of an error. All fifteen measures, with their format strings, are in [`dax/measures.md`](dax/measures.md).

The deployment log from the last successful build shows every table processed, with the row counts above:

![SSAS deployment log](img/ssas-deployment-log.png)

## The Power BI report

Four report pages behind a cover, all fed from the tabular model, all sharing one slicer bar: date range, retirement status, transaction channel, gender, card type and card brand.

**Overview.** Headline cards and the trend. 100.3K transactions, $5.2M moved, $51.91 average ticket, 13.29% fraud rate, with total amount by year (peaking at $0.73M in 2016) and by card type (Debit $3.0M, Credit $2.0M, Debit prepaid $0.3M) underneath.

![Overview page](img/powerbi-overview.png)

**Time Analysis.** Fraud amount by month and by year, plus a weekday breakdown. December is the heaviest fraud month at $143.81K and June the lightest at $86.84K; by weekday the spend peaks on Sunday and bottoms out on Wednesday.

![Time Analysis page](img/powerbi-time-analysis.png)

**Fraud Analysis.** 13.33K fraudulent transactions worth $1.47M, the merchant categories they concentrate in, and fraud rate broken down by card type and card brand.

![Fraud Analysis page](img/powerbi-fraud-analysis.png)

**Customer & Credit Analysis.** Credit risk against fraud as a scatter of average credit limit versus fraud rate, average credit limit by age group, and debt-to-income by income level.

![Customer and credit page](img/powerbi-customer-credit.png)

## What the numbers showed

- **Fraud is 13.29% of transactions but 28% of value.** 13.33K of 100.3K transactions are fraudulent and they account for $1.47M of the $5.2M total, which puts the average fraudulent transaction around $110 against roughly $43 for a legitimate one.
- **Prepaid cards are the weak point.** Fraud rate by card type and brand runs 19.65% on Mastercard debit prepaid and 16.60% on Visa prepaid, against 12.06% on Mastercard debit and 12.19% on Visa debit. Discover is the outlier among credit products at 17.68%.
- **Fraud concentrates in a few merchant categories.** Money transfer ($0.42M), department stores ($0.39M) and wholesale clubs ($0.36M) carry the largest fraudulent amounts of the eight categories shown, with cruise lines and telecom at $0.19M each.
- **Lower credit limits carry a higher fraud rate.** In the credit risk scatter, the low income segment sits at 15.1% fraud rate, medium at 13.0% and high at 12.0%, so the rate falls as average credit limit rises.
- **Debt to income is not a straight income story.** The medium income band carries the highest debt-to-income ratio at $1.32, above the high band at $1.10 and the low band at $0.99. Average credit limit is close to flat across age groups, from $16.2K for 25-40 down to $14.6K for 60+.
- **One thing to check before trusting the yearly view.** The fraud by year line shows near-zero for 2011 and $0.02M for 2017 while neighbouring years run $0.15M to $0.31M. That looks more like a gap in how the date dimension maps those years than a real collapse in fraud, and it is the first thing I would audit.

## Tooling

| Layer | Tool |
| --- | --- |
| Modelling | Oracle SQL Developer Data Modeler (conceptual, logical, physical) |
| ETL | SQL Server Integration Services: flat file, JSON and script sources, data conversion, derived column, lookup, merge join, OLE DB destinations |
| Warehouse | SQL Server (ODS, STG, DWH schemas) |
| Semantic layer | SSAS Tabular, developed in Visual Studio, compatibility level 1600 |
| Reporting | Power BI Desktop |

## Repository layout

```
.
├── README.md
├── Sentinel-Finance-Dashboard.pbix     the report file
├── dax/
│   └── measures.md                     all 15 measures and 4 calculated columns
├── model/
│   ├── Model.bim                       SSAS tabular model source
│   └── SentinelFinance.smproj          tabular project
├── docs/
│   ├── Sentinel-Finance-Documentation.pdf
│   └── Sentinel-Finance-Documentation.docx
└── img/                                model diagrams, SSIS flows, report pages
```

## Opening it

The `.pbix` opens in Power BI Desktop and the screenshots above are its pages. The tabular project opens in Visual Studio with the SQL Server Data Tools Analysis Services extension; `Model.bim` points at a SQL Server instance and a `Financial Transactions` database, so repoint the two data sources before deploying. The SSIS packages are not in this repository, and neither are the source CSVs, so a full rebuild needs the source files and a SQL Server instance first.

## What I would do next

- Move the measures off `dw.fact` into a dedicated measures table so the fact stays purely data.
- Add a date hierarchy (year, quarter, month, day) so drill-downs work from one axis.
- Replace the flat-file extraction with an incremental load keyed on transaction date, since the current design truncates and reloads every layer on every run.
- Add row-level security on the tabular model so a risk analyst only sees their own portfolio.
