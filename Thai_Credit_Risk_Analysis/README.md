# Thailand Banking Credit Risk Analysis

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-367E92?style=flat-square)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

An end-to-end financial data analytics project assessing credit quality, portfolio concentration, and NPL movements across Thailand's commercial banking sector using Bank of Thailand (BOT) data.

[Explore the Notebook](notebooks/) · [Visualizations](figures/) · [Data Source](https://www.bot.or.th/)

## Executive Summary

Analyzed THB 18.38 trillion in outstanding loans across 11 economic sectors to identify credit risk concentrations, early warning indicators, and sector-level asset quality deterioration.

| Portfolio Metrics | Q3 2026 |
|---|---:|
| Total Outstanding Loans | THB 18.38T |
| Outstanding NPLs | THB 505.79B |
| Portfolio NPL Ratio | 2.75% |
| Stage 2 Loan Ratio | 6.57% |
| Reported Net NPL Flow | +THB 11.36B |
| Economic Sectors | 11 |

*Metrics are based on the notebook outputs. Reporting periods remain subject to source metadata verification.*

## Key Findings

- **Credit Quality:** Agriculture and construction recorded NPL ratios of 11.08% and 9.72%, respectively, exceeding the portfolio benchmark of 2.75%.
- **Early Warning:** Construction recorded a combined Stage 2 and Stage 3 exposure ratio of 30.26%, indicating elevated credit risk exposure.
- **Portfolio Concentration:** Personal consumption and financial and insurance activities account for approximately 55% of total loan exposure.
- **Quarterly Deterioration:** Construction's NPL ratio increased by 0.16 percentage points from Q2 to Q3.
- **Financial Reconciliation:** Reported net NPL flows exceeded observed NPL stock growth by THB 10.93 billion, indicating a need to investigate reporting periods, coverage, and potential accounting adjustments.

## Key Visualizations

### Sector-Level Credit Risk

![NPL Ratio](figures/NPL_Ratio.png)

### Portfolio Concentration

![Loan Portfolio](figures/Loan_Portfolio.png)

### Credit Risk Heatmap

![Credit Risk Heatmap](figures/Heatmap.png)

### Reported NPL Movements

![Net NPL Flow](figures/Net_NPL.png)

## Methodology

| Stage | Analytical Approach |
|---|---|
| Data Cleaning | Column standardization, missing value checks, duplicate detection, and sector alignment |
| Data Validation | Financial balance checks, unique key validation, and merge integrity |
| Data Transformation | Wide-to-long reshaping, aggregation, and multi-dataset integration |
| Feature Engineering | NPL ratios, Stage 2 exposure, concentration metrics, and quarterly changes |
| Financial Reconciliation | Comparison of observed NPL stock changes against reported net flows |
| Exploratory Analysis | Sector benchmarking, risk profiling, and quarterly comparisons |
| Business Interpretation | Risk prioritization and portfolio monitoring recommendations |

Portfolio-level risk ratios are calculated using aggregate financial balances rather than simple averages of sector-level ratios.

## NPL Stock-Flow Reconciliation

The analysis evaluates the consistency between reported NPL movements and observed outstanding balances.

| Metric | Million THB |
|---|---:|
| Opening NPL Balance | 505,366 |
| Reported NPL Inflows | 100,017 |
| Reported NPL Outflows | 88,662 |
| Expected Closing NPL | 516,721 |
| Observed Closing NPL | 505,790 |
| **Reconciliation Gap** | **-10,931** |

The reconciliation gap is treated as an analytical limitation requiring source verification, not as a confirmed reporting error.

## Technical Stack

| Category | Tools & Skills |
|---|---|
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Financial Analytics | Credit risk indicators, NPL analysis, portfolio concentration |
| Data Quality | Integrity checks, merge validation, financial reconciliation |
| Environment | Jupyter Notebook, VS Code, Git |

## Repository Structure

```text
.
├── Data/
│   ├── historical_npl.xlsx
│   ├── loan_portfolio.xlsx
│   └── npl_movement.xlsx
├── figures/
├── notebooks/
├── .gitignore
├── requirements.txt
└── README.md
```

Raw datasets are required for local execution and may be excluded from the public repository.

## Getting Started

```bash
git clone https://github.com/YOUR_USERNAME/thailand-banking-credit-risk-analysis.git

cd thailand-banking-credit-risk-analysis

python3 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt

jupyter notebook
```

Obtain the original datasets from the Bank of Thailand, place them in `Data/`, and ensure the notebook's input paths match the local directory before executing all cells.

## Data Source & Limitations

**Source:** [Bank of Thailand (BOT)](https://www.bot.or.th/)

**Scope:** Sector-level loan portfolio and NPL statistics, labeled Q2–Q3 2026 in the notebook.

- Aggregated sector-level data with a limited observation period.
- Reporting periods and dataset coverage require source verification.
- Reported NPL flows do not fully reconcile with observed stock changes.
- Risk thresholds are project-specific analytical benchmarks.
- Historical NPL data is prepared but not used for trend estimation.
- The analysis focuses on descriptive portfolio monitoring, not borrower-level default prediction.

## Future Work

- Historical NPL forecasting
- Credit risk stress testing
- Macroeconomic indicator integration
- Interactive portfolio monitoring dashboard

## Author

**Panattapong Inpradit**

Data Science and Innovation (DSI)  
College of Interdisciplinary Studies, Thammasat University

Data Science · Financial Analytics · Credit Risk · Machine Learning

---

*Independent analytics project for educational and research purposes. Not an official assessment by the Bank of Thailand or any financial institution.*