# Lead Quality Decline Analysis

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green)
![SciPy](https://img.shields.io/badge/SciPy-Statistical%20Testing-orange)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

## Overview
A full-cycle analytical project examining 3,021 leads sold to a debt 
settlement advertiser over six months (April to September 2009).

The analysis answers three business questions with statistical rigor,
driver-level evidence, and concrete recommendations.

---

## Business Questions Answered

| Question | Finding |
|----------|---------|
| Is quality declining? | Yes — statistically confirmed at p=0.022, declining -0.20%/week |
| What drives quality differences? | Debt level, widget style, and traffic partner |
| Can we hit 9.6% close rate? | Yes — debt filter alone reaches 9.75% immediately |

---

## What Makes This Analysis Different

- Every finding has a confidence interval — not just a point estimate
- Logistic regression was explored, understood why it failed, and documented
- All 8 possible filter combinations tested exhaustively — nothing cherry-picked
- Counterintuitive findings front and center: branded ads hurt quality, display beats search
- Revenue trade-offs stated honestly — no assumptions hidden

---

## Key Findings

- Lead quality declining at **-0.20% per week** (chi-square p=0.022)
- **Branded ads hurt quality** — generic campaigns close at 8.3% vs 7.8% for branded
- **Display beats search** — AdKnowledge closes at 12.3% vs Google at 7.6%
- **More debt is not better** — above $100K bracket is the worst performer at 3.7%
- **Two quality signals cross the threshold** — one signal barely moves the needle, two signals jump to 12.0%

---

## Analytical Approach
Data Loading and Cleaning

↓

Trend Analysis (Chi-Square Test)

↓

Six-Dimension Driver Analysis (95% CI on every segment)

↓

Lead Quality Scoring Model (Manual + Logistic Regression explored)

↓

Exhaustive Combination Analysis (All 8 combinations)

↓

Business Recommendations with Revenue Trade-off Analysis

---

## Tools Used

| Tool | Purpose |
|------|---------|
| Pandas | Data manipulation and groupby analysis |
| Matplotlib / Seaborn | Charts and visualizations |
| SciPy | Chi-square significance testing |
| Scikit-learn | Logistic regression exploration |
| ReportLab | PDF report generation |

---

## Files

| File | Description |
|------|-------------|
| `Lead_Quality_Decline_Analysis.ipynb` | Full analysis notebook |
| `Lead_Quality_Decline_Analysis.pdf` | Final business report |

---

## How To Run

1. Clone the repo
2. Prepare a dataset with required columns (listed in notebook Cell 1.2)
3. Update the file path in Cell 1.2
4. Run all cells in order top to bottom

---

## Note
Raw dataset not included for confidentiality reasons.
