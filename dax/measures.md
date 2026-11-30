# DAX measures

Extracted from `model/Model.bim` (compatibility level 1600, SSAS Tabular).

Every measure in the model lives on the `dw fact` table, which is the usual place for
measures in a tabular model: they are defined once and then filtered by whichever
slicer or visual is on the canvas.

The model contains **15 measures** across 10 tables.


## Table: `dw fact`

### Measures (15)

#### Total Transactions

Format string: `0.00`

```dax
COUNTROWS('dw fact')
```

#### Total Amount

Format string: `\$#,0.00;(\$#,0.00);\$#,0.00`

```dax
SUM('dw fact'[amount])
```

#### Average Transaction

Format string: `\$#,0.00;(\$#,0.00);\$#,0.00`

```dax
AVERAGE('dw fact'[amount])
```

#### Fraud Transactions

Format string: `0.00`

```dax
CALCULATE(COUNTROWS('dw fact'),    'dw fact'[is_fraud_id] = 1)
```

#### Fraud Amount

Format string: `\$#,0.00;(\$#,0.00);\$#,0.00`

```dax
CALCULATE(SUM('dw fact'[amount]),    'dw fact'[is_fraud_id] = 1)
```

#### Fraud Rate %

Format string: `0.00%;-0.00%;0.00%`

```dax
DIVIDE(
    [Fraud Transactions],
    [Total Transactions]
)
```

#### Avg Credit Limit

Format string: `\$#,0.00;(\$#,0.00);\$#,0.00`

```dax
AVERAGE('dw fact'[credit_limit])
```

#### Avg Total Debt

Format string: `\$#,0.00;(\$#,0.00);\$#,0.00`

```dax
AVERAGE('dw fact'[total_debt])
```

#### Debt to Income Ratio

Format string: `\$#,0.00;(\$#,0.00);\$#,0.00`

```dax
DIVIDE(
    AVERAGE('dw fact'[total_debt]),
    AVERAGE('dw fact'[yearly_income])
)
```

#### Avg Cards Issued

Format string: `0.00`

```dax
AVERAGE('dw fact'[num_cards_issued])
```

#### Credit Usage %

Format string: `0.00%;-0.00%;0.00%`

```dax
DIVIDE(
    SUM('dw fact'[amount]),
    SUM('dw fact'[credit_limit])
)
```

#### Fraud per Card

Format string: `\$#,0.00;(\$#,0.00);\$#,0.00`

```dax
DIVIDE(    [Fraud Transactions],    SUM('dw fact'[num_cards_issued]))
```

#### Min_income

Format string: `0.00`

```dax
MIN('dw fact'[yearly_income])
```

#### Max_income

Format string: `0.00`

```dax
MAX('dw fact'[yearly_income])
```

#### AVG_income

Format string: `\$#,0.00;(\$#,0.00);\$#,0.00`

```dax
AVERAGE('dw fact'[yearly_income])
```

### Calculated columns (4)

#### amoud_fraud

Data type: `double`

Format string: `\$#,0.00;(\$#,0.00);\$#,0.00`

```dax
IF(
    'dw fact'[is_fraud_id] = 1,
    'dw fact'[amount],
    0
)
```

#### amount_normal

Data type: `double`

```dax
IF(
    'dw fact'[is_fraud_id] = 2,
    'dw fact'[amount],
    0
)
```

#### Age Group

Data type: `string`

```dax
SWITCH(
    TRUE(),
    'dw fact'[current_age] < 25, "Under 25",
    'dw fact'[current_age] <= 40, "25-40",
    'dw fact'[current_age] <= 60, "40-60",
    "60+"
)
```

#### Income Level

Data type: `string`

```dax
SWITCH(
    TRUE(),
    'dw fact'[yearly_income] < 30000, "Low",
    'dw fact'[yearly_income] < 70000, "Medium",
    "High"
)
```
