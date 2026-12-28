# Banksia Health Group: Workforce Movement Analytics

A Power BI report that explains how a 16,000-person++ health workforce changed in one month, where turnover is concentrated, and which numbers should not be trusted yet.

**Tools:** Power BI (PBIP), DAX, Power Query (M), SQL Server, Excel, Git

![Workforce Overview page](docs/images/01-workforce-overview.png)

## Business problem

Executives saw a headcount that barely moved and had no view of what was happening underneath. The report answers four questions:

1. How did headcount move from opening to closing, and does it reconcile?
2. Where are people leaving faster than the group average?
3. How dependent is the group on outsourced labour?
4. Which results are affected by data gaps?

## Key findings (February 2020)

| Finding | Evidence | Why it matters |
|---|---|---|
| Flat headcount hides churn | Net movement +9, from 208 starters, 189 leavers and -10 adjustments | A stable total can hide real hiring pressure |
| Senior nurses leave faster | Registered Nurse Level 3 turnover is 1.68%, against 1.12% for Level 1 (about 1.5 times) | Safe staffing exposure under nurse to patient ratios |
| Nearly half the workforce is outsourced | 7,511 of 16,224 people (46.3%) | Supplier concentration and Modern Slavery Act reporting |
| Group turnover is understated | Outsourced security has 3,791 people and zero recorded separations | A provider reporting gap, not a retention result |

## Report pages

| Page | Purpose |
|---|---|
| Workforce Overview | Headline KPIs, key insights and the headcount waterfall |
| Movement and Reconciliation | Starters and leavers by state and care setting, with a check of 0 on every row |
| Turnover and Retention | Turnover by classification, site, division and employment type |
| Workforce Composition and Risk | Direct and outsourced mix, and data reliability flags |
| Site and Division Detail | Filterable detail for operational managers |
| Site Detail | Drill-through page for one site (right-click a site, then Drill through) |
| Information | Definitions, assumptions and data quality disclosures |

<details>
<summary>More screenshots</summary>

**Turnover and Retention**
![Turnover and Retention page](docs/images/02-turnover-and-retention.png)

**Workforce Composition and Risk**
![Workforce Composition and Risk page](docs/images/03-workforce-composition-and-risk.png)

**Site and Division Detail**
![Site and Division Detail page](docs/images/04-site-and-division-detail.png)

</details>

## Data model

A star schema with one fact table and seven dimensions. The source stores opening, movements and closing as six columns. Power Query unpivots them into rows, so one measure pattern covers every movement type.

```mermaid
flowchart LR
    SQL[(SQL Server<br/>hr.FactHeadcountMovement)] --> STG[Staging<br/>type, validate, unpivot]
    XLS[Excel mapping workbook] --> DIM[Dimensions]
    CSV[Movement type CSV] --> DIM
    STG --> FACT[HeadcountMovement]
    FACT --- DIM
    DIM --> RPT[DAX measures and report]
    FACT --> RPT
```

| Table | Role | Key |
|---|---|---|
| HeadcountMovement | Fact, one row per workforce segment, period and movement type | |
| Location | Site, state, metro or regional | Location |
| Division | Division, care setting, segment | Bus Group |
| Grade | Classification and grade band | Grade |
| EmploymentType | Employment type, direct or outsourced | Emp Category |
| Entity | Legal entity and country | Company Code |
| MovementType | Movement name, sign and sort order | Movement Code |
| Period | Reporting month and Australian financial year | Period Key |

All measures are listed in [docs/measures.md](docs/measures.md).

## Data quality controls

- **The refresh stops on bad data.** Opening plus movements must equal closing on every source row, or Power Query raises an error.
- **Mappings are checked.** The location and division mappings must have the expected row count with no missing values in a key attribute.
- **Reconciliation is visible.** Every page shows a status: Balanced, OUT OF BALANCE or No data.
- **Unreliable turnover is flagged.** Segments with 500 or more people and zero separations are marked Review.

## Repository structure

```text
banksia-health-workforce-analytics/
├── README.md
├── docs/
│   ├── data-setup.md      expected source files and columns
│   ├── measures.md        DAX measure reference
│   └── images/            report screenshots
└── powerbi/
    ├── BHG Data Analytics.pbip
    ├── BHG Data Analytics.Report/          pages and visuals (PBIR)
    └── BHG Data Analytics.SemanticModel/   model, queries and DAX (TMDL)
```

## Open the project

1. Install a recent version of Power BI Desktop on Windows.
2. Clone the repository. File paths are long, so use a short folder such as `C:\repos`, or run `git config --global core.longpaths true` first.
3. Open `powerbi/BHG Data Analytics.pbip`.
4. Follow [docs/data-setup.md](docs/data-setup.md) to connect your own data and refresh.

The source data is not included, so the report opens without values. The screenshots show the refreshed report.

## Limitations

- The data covers one month. Annualised turnover (14.0%) is the monthly rate times 12 and assumes February is representative.
- Turnover counts standard separations plus early retirements, divided by opening headcount.
- 551 international workers have no division detail.
- Small segments can show extreme rates. One division shows 15.38% on 13 people.

## About

Portfolio project by [Muhammad Olgiano Paellorisky](https://github.com/molgianop220791), based on a training case study. The dataset and course guides belong to the training provider and are not published here.
