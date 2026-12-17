# Indian Healthcare Analytics Dashboard (Power BI)

An interactive Power BI dashboard on 120,000 hospital admissions (2015–2024) across 33 hospitals in 15 Indian states, covering admissions, readmissions, cost and capacity. The dataset is synthetic.

**Tools:** Power BI Desktop, Power Query, DAX

![Executive Overview](images/1-executive-overview.png)

## Headline numbers

| Admissions | Patients | Avg. stay | 30-day readmission | Total cost | Avg. cost |
|---|---|---|---|---|---|
| 120,000 | 64,873 | 6.9 days | 11.8% | ₹11.5 bn | ₹95,780 |

## Dashboard pages

| Page | Focus |
|---|---|
| Executive Overview | Admissions, discharge outcomes, ward mix |
| Clinical Risk & Quality | Readmissions by diagnosis, ward and comorbidity |
| Financial Analysis | Cost by category, insurance, ward, age and tier |
| Hospital Network | State volume, cost and bed capacity |
| Decomposition Tree | Drill-down into total admissions |
| Tooltip | State-level detail on map hover |

### Clinical Risk & Quality
![Clinical Risk and Quality](images/2-clinical-risk.png)

### Financial Analysis
![Financial Analysis](images/3-financial-analysis.png)

### Hospital Network
![Hospital Network](images/4-hospital-network.png)

### Decomposition Tree
![Decomposition tree](5-decomposition-tree.png)

### Tooltip
![Tooltip page](6-tooltip.png)

## Data model

Five tables (admissions, patients, hospitals, billing, diagnoses) plus a date table and a measures table.

![Data model](data-model.png)

- Relationships use single-direction filtering.
- Diagnoses has several rows per admission, so selected measures use `CROSSFILTER(..., BOTH)` instead of making the whole model bidirectional.

```dax
Cardiovascular Admission % =
DIVIDE(
    CALCULATE(
        [Total Admissions],
        CROSSFILTER(diagnoses[admission_id], admissions[admission_id], BOTH),
        diagnoses[diag_category] = "Cardiovascular"
    ),
    [Total Admissions]
)
```

## Key findings

- Emergency cases are 55.5% of admissions, 69.4% of 30-day readmissions and 81.6% of cost.
- ICU has the highest readmission rate (23.8%).
- Cardiovascular diagnoses appear in 37.5% of admissions and 51.3% of readmissions.
- Readmission rises from 7.7% (Charlson 0–2) to 29.6% (Charlson 6–8).
- Pharmacy is the largest cost category (₹3.47 bn).
- Patients aged 40–70 account for 59.6% of spending.

## How to open

1. Install Power BI Desktop.
2. Open `Healthcare_Analytics.pbix`.

Data source: [Kaggle dataset](https://www.kaggle.com/datasets/digutlaranjithkumar/india-hospitalreadmission-dataset-20152024)

## Limitations

The data is synthetic, and the dashboard is descriptive: it does not establish cause or describe real state performance.

## Related project

The same dataset is used in my Python hospital admissions analysis.

## Author

**Soham Bhagwat** · [GitHub](https://github.com/iam-soham)

Completed during Power BI training at Seven Mentor Institute, Pune, under Aniruddha Jadhav Sir.
