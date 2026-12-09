# Workers' Compensation Claims Reserving Analysis

## Project Overview

This project applies Python-based data analysis and actuarial reserving techniques to estimate Reserve Risk Factor for the Workers' Compensation Line of Business (LoB).

Using the CAS Workers Compensation Loss Reserving Database, the analysis implements two Chain Ladder approaches — Paid Chain Ladder and Incurred Chain Ladder — to estimate outstanding claims reserves and derive a portfolio-level reserve-to-earned-net-premium ratio.

The project demonstrates the application of financial data processing, claims development analysis, and quantitative reserving techniques using Python.

## Objectives

- Explore, clean, and validate historical insurance claims and premium data.
- Construct aggregated paid and incurred claims development triangles.
- Implement the Chain Ladder method to estimate outstanding claims reserves.
- Compare paid-based and incurred-based reserving estimates.
- Calculate the reserve-to-earned-net-premium ratio.
- Analyze reserve contributions across accident years.

## Dataset

**Source:** CAS Workers Compensation Loss Reserving Database.

The dataset contains insurer-level historical information, including:

- Accident Year and Development Year
- Development Lag
- Incurred Losses
- Cumulative Paid Losses
- Earned Direct, Ceded, and Net Premiums

The analysis aggregates insurer-level observations to construct portfolio-level claims development triangles.

*Note: The dataset is not included in this repository. Users should obtain the original dataset from its source and place the CSV file in the project directory before running the notebook.*

## Methodology

### 1. Data Exploration and Cleaning
- Examined dataset dimensions, data types, missing values, and duplicate records.
- Investigated negative and zero financial observations.
- Checked consistency between direct, ceded, and net premiums.
- Validated accident-year and development-year relationships.

### 2. Claims Development Triangle Construction

Constructed aggregated cumulative paid and incurred claims triangles using Python and pandas.

### 3. Paid Chain Ladder

- Calculated volume-weighted age-to-age development factors.
- Derived cumulative development factors (CDFs).
- Estimated ultimate paid claims and outstanding future payments.

### 4. Incurred Chain Ladder

- Calculated incurred development factors and CDFs.
- Estimated ultimate incurred claims.
- Derived outstanding claims reserves by subtracting cumulative paid claims from estimated ultimate incurred claims.

### 5. Reserve Factor Calculation

Calculated the portfolio-level reserve-to-earned-net-premium ratio:

**Reserve Factor = Estimated Outstanding Reserve / Earned Net Premium × 100%**

The incurred-based estimate was selected as the primary approach, while the paid-based estimate was retained for comparison.

### 6. Reserve Comparison and Concentration Analysis

Compared paid and incurred reserve estimates across accident years and examined each accident year's contribution to the total incurred-based reserve.

## Key Results

| Metric | Result |
|---|---:|
| Total Earned Net Premium | 30,546,756 |
| Paid-Based Outstanding Reserve | 3,792,975.54 |
| Paid-Based Reserve-to-Premium Ratio | 12.42% |
| Incurred-Based Outstanding Reserve | 7,866,359.83 |
| **Incurred-Based Reserve-to-Premium Ratio** | **25.75%** |

### Key Observations

- The incurred-based method produced a higher outstanding reserve estimate than the paid-based method across all accident years.
- Accident Years 2006 and 2007 accounted for approximately 44.82% of the total incurred-based reserve.
- More recent accident years contributed larger outstanding reserves, reflecting their shorter claims development history.

## Tools and Technologies

- Python
- Jupyter Notebook
- pandas
- NumPy
- Matplotlib

## Limitations

- The analysis does not include a separately estimated tail factor beyond development lag 10.
- Later development factors are based on fewer observed accident years, resulting in lower statistical credibility.
- Chain Ladder projections assume historical claims development patterns are informative about future development.
- The difference between paid and incurred estimates does not establish which method is more accurate.
- The reserve-to-premium ratio is a portfolio-level analytical measure, not a regulatory Risk-Based Capital (RBC) factor.

## Project Structure

```text
workers-compensation-reserving/
│
├── workers_compensation_reserving.ipynb
└── README.md
```

## How to Run

1. Obtain the CAS Workers Compensation Loss Reserving Database.
2. Place `workers_compensation.csv` in the same directory as the notebook.
3. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib
```

4. Open `workers_compensation_reserving.ipynb` in Jupyter Notebook or VS Code.
5. Run the notebook cells sequentially.

---

**Project Focus:** Insurance Financial Risk | Claims Reserving | Quantitative Analysis | Python
