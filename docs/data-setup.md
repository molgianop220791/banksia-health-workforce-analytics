# Data setup

The source data is not published. This page describes what the model expects, so you can connect a dataset with the same structure.

## 1. Set the parameters

In Power BI Desktop, go to **Home > Transform data > Edit parameters**.

| Parameter | Example | Meaning |
|---|---|---|
| `pLocalPath` | `C:\path\to\BHG DataSets\` | Folder with the Excel and CSV files. Keep the final backslash. |
| `pSqlServer` | `YOUR_SERVER\SQLEXPRESS` | SQL Server instance |
| `pSqlDatabase` | `BanksiaHealth` | Database name |
| `pPeriodKey` | `202002` | Reporting period as YYYYMM |

Do not commit your own path or server name. Change them back to the placeholders before you commit.

## 2. Prepare the sources

### SQL Server table `hr.FactHeadcountMovement`

| Columns | Type |
|---|---|
| `BR`, `Location`, `Bus Group`, `SET`, `Grade`, `Emp Category`, `Company Category`, `Company Name` | text |
| `Dpt`, `Company Code` | whole number (`Dpt` may be stored as text) |
| `Jan-20`, `Hiring`, `Exit`, `ERS`, `Adj`, `Feb-20` | whole number |

`Exit` and `ERS` are stored as negative values. On every row, `Jan-20 + Hiring + Exit + ERS + Adj` must equal `Feb-20`.

### Excel workbook `BHG_Workforce_Mapping.xlsx`

| Sheet | Columns |
|---|---|
| Location Mapping (26 rows) | `Location`, `BHG_SITE_NAME`, `BHG_STATE_CODE`, `BHG_STATE_NAME`, `BHG_METRO_REGIONAL`, `BHG_COUNTRY` |
| Division Mapping (37 rows) | `Bus Group`, `BHG_DIVISION_NAME`, `BHG_SET_CODE`, `BHG_DIVISION_TYPE` |
| Care Setting Mapping | `SET`, `BHG_CARE_SETTING`, `BHG_SEGMENT` |
| Grade Mapping | `Grade`, `BHG_CLASSIFICATION`, `BHG_GRADE_BAND`, `BHG_GRADE_LEVEL`, `BHG_WORKFORCE_TYPE` |
| Employment Type Mapping | `Emp Category`, `BHG_EMPLOYMENT_TYPE`, `BHG_WORKFORCE_TYPE`, `BHG_INSTRUMENT`, `BHG_EMP_SORT` |
| Entity Mapping | `Company Code`, `BHG_LEGAL_ENTITY`, `BHG_COUNTRY`, `BHG_CURRENCY`, `BHG_REPORTING_REGION`, `BHG_ENTITY_SORT` |

### CSV file `BHG_MovementType_Ref.csv`

Columns: `MOVEMENT_CODE`, `MOVEMENT_TYPE`, `MOVEMENT_CATEGORY`, `SIGN_CONVENTION`, `SORT_ORDER`, `DESCRIPTION`. One row for each of the six movement columns in the fact table.

## 3. Refresh and check

1. Select **Home > Refresh**.
2. Check that the reconciliation status at the bottom right of each page is **Balanced**.

The query `test_ReconFail` fails on purpose. It adds 1 to every closing value to prove that the reconciliation check catches errors, and it is not loaded into the model.
