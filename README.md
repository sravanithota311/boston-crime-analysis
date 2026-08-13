# Crime Pattern Analysis in Boston

Exploratory analysis of ~53,000 Boston crime incidents, plus a leakage-free classification model that predicts **crime severity tier** (UCR Part One / Two / Three) from *when* and *where* a crime occurred.

> Course project for ALY 6140, Northeastern University.
> Team: **Sravana Lakshmi Thota** and Drashti Patel.

## Data

- **Source:** Boston Police Department crime incident reports (Analyze Boston open data)
- **Records:** 53,597 incidents, 17 fields
- **Key fields:** `OFFENSE_CODE_GROUP`, `UCR_PART`, `DISTRICT`, `DAY_OF_WEEK`, `HOUR`, `MONTH`, `Lat`, `Long`

## Exploratory analysis

**When** crimes happen — a clear late-afternoon peak (~4–6 PM) and a secondary spike around midnight; weekdays run slightly busier than Sundays.

![Crime by hour](images/crime_by_hour.png)

![Day × hour heatmap](images/heatmap_day_hour.png)

**What and where** — a handful of categories (Motor Vehicle Accident Response, Larceny, Drug Violation) dominate, and incidents cluster in specific districts and along major corridors.

![Top offenses](images/top_offenses.png)

![Crime locations](images/crime_locations.png)

## Predictive model — crime severity tier

**Task:** classify each incident's UCR severity tier (Part One / Two / Three) using only time-and-place features: `HOUR`, `MONTH`, day of week, `Lat`, `Long`, district. None of these encode the target, so there's no leakage.

**Results (held-out 20% test set):**

| Model | Accuracy | Macro-F1 |
|-------|----------|----------|
| Majority-class baseline | 0.434 | — |
| **Random Forest (200 trees)** | **0.485** | **0.449** |

The model beats the baseline by ~5 points — a **modest but real** lift. `Lat`/`Long` and `HOUR` carry the most signal.

![Confusion matrix](images/confusion_matrix.png)
![Feature importances](images/feature_importance.png)

**Honest takeaway:** crime severity is only weakly predictable from time and place alone. Reporting the baseline makes the model's genuine (small) lift transparent — richer context features would be needed to push accuracy meaningfully higher.

### A note on methodology

An earlier version of this project predicted `HOUR` while also feeding `HOUR` in as a feature — which leaks the target and produces meaningless near-perfect scores (accuracy ~0.96, MSE ~1e-26). This repo reframes the task to a leakage-free problem and benchmarks against a baseline. Catching and fixing that kind of leakage is the point.

## Repo layout

```
boston-crime-analysis/
├── notebooks/boston_crime_analysis.ipynb   Cleaning → EDA → severity model
├── data/boston_crime_data.csv              Raw incident data
├── images/                                  Figures used in this README
├── report/capstone_group06_report.docx     Original written report
├── requirements.txt
└── README.md
```

## Running

```bash
pip install -r requirements.txt
jupyter notebook notebooks/boston_crime_analysis.ipynb
```

The notebook reads `../data/boston_crime_data.csv` (relative path) and runs top to bottom.

## Tech stack

Python · pandas · scikit-learn · seaborn · matplotlib
