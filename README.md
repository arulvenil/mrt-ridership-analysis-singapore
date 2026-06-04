# mrt-ridership-analysis-singapore
Statistical analysis of 30 years of Singapore LTA data to investigate MRT  reliability issues uncovered Simpson's Paradox and identified infrastructure  age as the true driver of fault differences across lines.
## MRT Ridership & Reliability Analysis (Singapore LTA Data)

## Problem Statement
Investigated whether ridership growth was the true cause of MRT 
reliability issues using 30 years of LTA data.

## Tools Used
- Python (Pandas, Matplotlib, Seaborn, Scipy, Statsmodels)
- Jupyter Notebook

## Approach
- Hypothesis testing, correlation analysis, OLS regression
- Variables: ridership, network density, infrastructure age
- Statistical tests: Pearson, Spearman correlation, Kruskal-Wallis

## Key Findings
- Uncovered Simpson's Paradox in aggregate reliability trends
- System-wide MKBF decline masked that 4 out of 5 lines were improving
- Infrastructure age (not ridership) identified as true driver 
  of fault differences across lines
- Recommendations aligned to Singapore's LTMP 2040 transport policy

## Visualisations
- Time-series plots
- Correlation heatmaps
- OLS regression dashboards
- Boxplots by line and infrastructure age group

## Files
- mrt_analysis.ipynb        → Full analysis notebook
- data/                     → Sample/anonymised dataset
- charts/                   → Exported visualisation images
- report.pdf                → Final findings report
