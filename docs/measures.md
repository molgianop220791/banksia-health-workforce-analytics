# DAX measure reference

Taken from the semantic model in `powerbi/BHG Data Analytics.SemanticModel`. Group totals in the descriptions are for February 2020.

## Headcount

### Opening Headcount

Workforce at the start of the reporting period. Group total 16,215

```dax
CALCULATE (
    SUM ( HeadcountMovement[Headcount] ),
    MovementType[Movement Type] = "Opening Headcount"
)
```

### Closing Headcount

Group total 16,224. This is the headline headcount figure.

```dax
CALCULATE (
    SUM ( HeadcountMovement[Headcount] ),
    MovementType[Movement Type] = "Closing Headcount"
)
```

### Average Headcount

Simple average of opening and closing headcount

```dax
DIVIDE ( [Opening Headcount] + [Closing Headcount], 2 )
```

### Net Movement

Change in headcount across the period. Group total +9

```dax
[Closing Headcount] - [Opening Headcount]
```

### Net Growth Rate

Net movement as a percentage of opening headcount. Group total 0.06%

```dax
DIVIDE ( [Net Movement], [Opening Headcount] )
```

## Movement

### Commencements

New starters during the period. Group total 208

```dax
CALCULATE (
    SUM ( HeadcountMovement[Headcount] ),
    MovementType[Movement Type] = "Commencements"
)
```

### Separations

All departures, reported as a positive number. Group total 189

```dax
-1 * CALCULATE (
    SUM ( HeadcountMovement[Headcount] ),
    MovementType[Movement Type] IN { "Separations", "Early Retirement" }
)
```

### Standard Separations

Group total 178

```dax
-1 * CALCULATE (
    SUM ( HeadcountMovement[Headcount] ),
    MovementType[Movement Type] = "Separations"
)
```

### Early Retirements

Group total 11

```dax
-1 * CALCULATE (
    SUM ( HeadcountMovement[Headcount] ),
    MovementType[Movement Type] = "Early Retirement"
)
```

### Adjustments

Corrections, transfers and reclassifications. Group total -10. Keeps its natural sign because it can go either way

```dax
CALCULATE (
    SUM ( HeadcountMovement[Headcount] ),
    MovementType[Movement Type] = "Adjustments"
)
```

### Total Movement

Net of all movements, keeping source signs. Group total +9.

```dax
CALCULATE (
    SUM ( HeadcountMovement[Headcount] ),
    MovementType[Movement Category] = "Movement"
)
```

## Turnover and Retention

### Turnover Rate

Separations as a share of opening workforce, for the reporting month. Group rate 1.17%.

```dax
DIVIDE ( [Separations], [Opening Headcount] )
```

### Annualised Turnover

Monthly turnover projected across twelve months. Assumes February is representative, which is an assumption, not a fact.

```dax
[Turnover Rate] * 12
```

### Commencement Rate

Commencements as a share of opening workforce. Group rate 1.28%.

```dax
DIVIDE ( [Commencements], [Opening Headcount] )
```

### Replacement Ratio

Commencements per departure. Above 1.00 means hiring is outpacing attrition. Group ratio 1.10.

```dax
DIVIDE ( [Commencements], [Separations] )
```

### Turnover vs Group

How far this segment sits above or below the 1.17% group rate. Positive is worse.

```dax
[Turnover Rate] - CALCULATE ( [Turnover Rate], REMOVEFILTERS () )
```

### Separation Concentration

Share of all group separations attributable to the current selection.

```dax
DIVIDE (
    [Separations],
    CALCULATE ( [Separations], REMOVEFILTERS () )
)
```

### Turnover Data Reliable

Flags any segment with 500 or more people reporting zero separations. See DQ-09.

```dax
VAR Hc = [Closing Headcount]
VAR Sep = [Separations]
RETURN
    IF ( Hc >= 500 && Sep = 0, "Review", "OK" )
```

## Workforce Composition

### Direct Workforce

Workers in a direct employment relationship with Banksia, based on closing headcount. Group total 8,713.

```dax
CALCULATE ( [Closing Headcount], EmploymentType[Workforce Type] = "Direct" )
```

### Outsourced Workforce

Workers engaged through labour hire providers, based on closing headcount. Group total 7,511.

```dax
CALCULATE ( [Closing Headcount], EmploymentType[Workforce Type] = "Outsourced" )
```

### Outsourced Dependency

Share of workforce engaged through labour hire providers. Group rate 46.3%. Drives Banksia's Modern Slavery Act 2018 reporting scope.

```dax
DIVIDE ( [Outsourced Workforce], [Closing Headcount] )
```

### Direct Turnover Rate

Turnover rate for the direct workforce. Group rate 1.10%.

```dax
CALCULATE ( [Turnover Rate], EmploymentType[Workforce Type] = "Direct" )
```

### Outsourced Turnover Rate

Turnover rate for the outsourced workforce. Group rate 1.25%. Read alongside Turnover Data Reliable, because outsourced security reports no separations (DQ-09).

```dax
CALCULATE ( [Turnover Rate], EmploymentType[Workforce Type] = "Outsourced" )
```

### Clinical Workforce

Closing headcount in clinical divisions. Group total 13,876.

```dax
CALCULATE ( [Closing Headcount], Division[Division Type] = "Clinical" )
```

### Clinical Share

Clinical workforce as a share of closing headcount. Group rate 85.5%.

```dax
DIVIDE ( [Clinical Workforce], [Closing Headcount] )
```

## Reconciliation

### Reconciliation Check

Opening Headcount plus Total Movement minus Closing Headcount. Must return 0 at every level of every hierarchy. Any non zero value means the model has broken the movement equation.

```dax
[Opening Headcount] + [Total Movement] - [Closing Headcount]
```

### Reconciliation Status

Plain language version of the reconciliation check. Returns No data when the model is empty. For the information page and report footers.

```dax
SWITCH (
    TRUE (),
    ISBLANK ( [Opening Headcount] ) && ISBLANK ( [Closing Headcount] ), "No data",
    [Reconciliation Check] = 0, "Balanced",
    "OUT OF BALANCE"
)
```

### Waterfall Value

Drives the workforce waterfall. Returns each movement with the sign the waterfall needs, so departures render downward.

```dax
SWITCH (
    SELECTEDVALUE ( MovementType[Movement Type] ),
    "Opening Headcount", [Opening Headcount],
    "Commencements", [Commencements],
    "Separations", -1 * [Standard Separations],
    "Early Retirement", -1 * [Early Retirements],
    "Adjustments", [Adjustments],
    "Closing Headcount", [Closing Headcount],
    BLANK ()
)
```

## Labels

### Selected Site

Name of the site the page is filtered to. Used as the heading of the Site Detail drill-through page.

```dax
SELECTEDVALUE ( Location[Site], "All sites" )
```
