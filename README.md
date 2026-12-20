[README (1).md](https://github.com/user-attachments/files/36620619/README.1.md)
# Do Workload and Usage Explain NHL Goaltender Save Percentage?

A regression analysis of 2025–26 NHL goaltenders that tests whether **shots faced per 60 minutes** (workload) and **games played** (usage) explain differences in **save percentage**.

## Key findings

| Model | R² | F-test p-value | Takeaway |
|---|---|---|---|
| Shots/60 only | 0.047 | 0.209 | Workload alone isn't a significant predictor |
| Games played only | 0.161 | 0.017 | +10 games ≈ +0.004 SV% |
| Shots/60 + games played | 0.251 | 0.010 | Best model; significant at α = 0.01 |

- **Usage matters more than workload.** Goalies trusted with more starts post higher save percentages, though the effect partly runs in reverse, since better goalies earn more starts.
- **Backups are noisier.** Fewer shots faced means a less reliable SV%, so backups and starters shouldn't be compared on SV% alone.
- **About 75% of the variation is unexplained.** Shot quality (expected goals, GSAx) is the clear next variable to add.

## Data

A simple random sample of 35 of the 72 goaltenders with 10+ regular-season games in 2025–26, from [Hockey-Reference.com](https://www.hockey-reference.com/).

## Files

- `nhl_goalie_regression.ipynb`: Python reproduction of the analysis (scatter plots, three OLS models, residual check, confidence and prediction intervals)
- `nhl_goalie_regression_report.pdf`: full written report with hypothesis tests and recommendations
- `data/goalies_2025_26_sample.csv`: the 35-goalie sample

## Tools

Python (pandas, statsmodels, matplotlib) and Excel. The original analysis was done in Excel and reproduced in Python for this repo.

## Team

Group project with Sunggat Khami and Brian Nicolas Rivera, MSBA program, Northeastern University.
