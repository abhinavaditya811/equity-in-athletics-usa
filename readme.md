# EADA Soccer Analytics
### IE6600 — Computation and Visualization for Analytics
**Dataset:** Equity in Athletics Data Analysis (EADA), data.gov
**Sport:** Soccer | **Years:** 2016–2024 | **Tool:** Python, Matplotlib, Google Colab

---

## 1. Introduction

This project investigates funding equity between men's and women's college soccer programs using 9 years of EADA data. The central question:

> **Is there a statistically significant funding gap between men's and women's college soccer — and if so, in which direction?**

---

## 2. Data Overview

| Property | Detail |
|---|---|
| Source | U.S. Department of Education — data.gov |
| Years covered | 2016 – 2024 (9 files) |
| Institutions per year | ~2,040 – 2,080 |
| Columns per file | 4,000+ |
| Format | Wide — one row per institution, sport data embedded as columns |
| Soccer institutions | ~1,400 per year (after filtering) |

### Core Columns Selected

| Column | Description |
|---|---|
| `PARTIC_MEN/WOMEN_Soccer` | Roster size |
| `EXP_MEN/WOMEN_Soccer` | Operating expenses per team |
| `TOTAL_EXP_MENWOMEN_Soccer` | Combined expenses |
| `OPEXPPERPART_MEN/WOMEN_Soccer` | Expense per participant |
| `HDCOACH_SALARY_MEN/WOMEN` | Head coach salary *(institution-level)* |
| `STUDENTAID_MEN/WOMEN` | Athletic student aid *(institution-level)* |

---

## 3. Data Pipeline

```
┌──────────────────────────────────────┐
│   RAW DATA — 9 xlsx files            │
│   ~2,040 institutions × 4,000+ cols  │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│   PHASE 1 — Inspection               │
│   • Load & merge all years           │
│   • Missing value audit              │
│   • Outlier analysis (IQR)           │
│   • Division breakdown               │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│   PHASE 2 — Cleaning                 │
│   • Filter to soccer institutions    │
│   • Log-transform expenses           │
│   • Cap OPEXPPERPART at p99          │
│   • Map division names               │
│   • Build long-format dataframe      │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│   PHASE 3 — EDA & Visualizations     │
│   • Roster size histogram            │
│   • Expenses by division (bar)       │
│   • Investment trend 2016–2024       │
│   • Expense per participant (bar)    │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│   PHASE 4 — Statistical Analysis     │
│   • Welch's T-test                   │
│   • Linear Regression                │
│   • 95% Confidence Intervals         │
└──────────────────────────────────────┘
```

---

## 4. Phase 1 — Data Inspection

### Missing Value Summary (consistent across all years)

| Column | Missing % | Interpretation |
|---|---|---|
| `PARTIC_MEN_Soccer` | ~30% | Institution does not field men's soccer |
| `PARTIC_WOMEN_Soccer` | ~23% | Institution does not field women's soccer |
| `EXP_MEN/WOMEN_Soccer` | ~30% / ~23% | Tracks participant missingness exactly |
| `OPEXPPERPART_MEN/WOMEN_Soccer` | ~19% | Missing when both teams absent |
| `HDCOACH_SALARY_MEN/WOMEN` | < 1.5% | Very clean |
| `STUDENTAID_MEN/WOMEN` | < 1.5% | ~33% zeros (D-III schools — legitimate) |

> **Key insight:** Missing values are *structural*, not errors. Zero actual zeros in participant columns confirm every institution that reported, reported a real number.

### 2021 COVID Anomaly

| Year | Men's Soccer Missingness | Cause |
|---|---|---|
| 2017–2020 | ~31% | Baseline — no men's team |
| **2021** | **~43%** | COVID-19 program suspensions |
| 2022–2024 | ~30–31% | Recovery to baseline |

### Outlier Analysis (IQR Method — 2024)

| Column | Outlier % | Action |
|---|---|---|
| `PARTIC_MEN/WOMEN_Soccer` | Low | Keep — real D1 programs |
| `EXP_MEN/WOMEN_Soccer` | High | Keep + log-transform for regression |
| `OPEXPPERPART_MEN/WOMEN_Soccer` | Moderate–High | Cap at 99th percentile + drop zeros |

---

## 5. Phase 2 — Data Cleaning

### Cleaning Decisions

| Issue | Decision | Reason |
|---|---|---|
| Missing participants | Filter rows | Structural absence — not bad data |
| Right-skewed expenses | `log1p` transform | Confirmed by boxplots |
| OPEXPPERPART zeros (~12% men, ~4% women) | Set to NaN | Zero per-player expense is not credible |
| OPEXPPERPART extremes | Cap at 99th percentile | Tiny rosters inflate the metric |
| 2021 data | Keep + flag `covid_year = 1` | Annotate on plots, don't discard |
| Granular division names | Map to 3 simplified labels | FBS/FCS/no-football all → Division I |

### Division Name Mapping

```
NCAA Division I-FBS                ──┐
NCAA Division I-FCS                ──┼──► NCAA Division I
NCAA Division I without football   ──┘

NCAA Division II with football     ──┐
NCAA Division II without football  ──┴──► NCAA Division II

NCAA Division III with football    ──┐
NCAA Division III without football ──┴──► NCAA Division III

NAIA Division I / II               ──────► NAIA
USCAA                              ──────► Other
```

### Feature Engineering

| New Column | Description |
|---|---|
| `log_EXP_MEN/WOMEN_Soccer` | Log-transformed expenses for regression |
| `division_simple` | Simplified division labels |
| `division_code` | Label-encoded division (numeric) |
| `gender_code` | Men = 0, Women = 1 |
| `covid_year` | Binary flag — 1 for 2021 only |

### Final Dataframe

```
Wide format  (df)      :  ~12,600 rows  ×  22 cols
Long format  (df_long) :  23,228 rows   ×  15 cols
                          └── one row per institution × gender × year
```

---

## 6. Phase 3 — EDA & Visualizations

### Plot 1 — Roster Size Distribution

```
Men's   ████████████████████░░░░  median = 30
Women's ██████████████████░░░░░░  median = 27
         0      20     40     60     80+
```

| Metric | Men | Women |
|---|---|---|
| Median roster | 30 | 27 |
| Distribution shape | Right-skewed | Right-skewed |
| Range | 1 – 140 | 1 – 130 |

> Roster sizes are nearly identical — any funding gap cannot be explained by team size.

### Plot 2 — Average Operating Expenses by Division (2024)

```
Division I    Men   ████████████████████████  $1.17M
              Women ██████████████████████████████  $1.33M  ▲ +14%

Division II   Men   ████████████  $464K
              Women ███████████   $445K

Division III  Men   ████  $156K
              Women ████  $152K
```

| Division | Men's Avg | Women's Avg | Gap | Favours |
|---|---|---|---|---|
| NCAA Division I | $1,170,000 | $1,330,000 | +$160,000 | Women |
| NCAA Division II | $464,000 | $445,000 | −$19,000 | Men |
| NCAA Division III | $156,000 | $152,000 | −$4,000 | Men |

### Plot 3 — Total Investment Trend 2016–2024

```
$1.4B ┤                                              ▲ Combined
$1.2B ┤                                  ●───●───●──●  Women's
$1.0B ┤  ▲───▲───▲───▲                ●─●
$800M ┤                    ▲ (COVID)
$600M ┤  ●───●───●───●                    ■───■───■──■
$400M ┤                    ■ (COVID)
      └──────────────────────────────────────────────►
      2017  2018  2019  2020  2021  2022  2023  2024
```

| Observation | Detail |
|---|---|
| Women's always higher | True in every year from 2016–2024 |
| COVID dip | Sharp decline in 2021 for both genders |
| Post-COVID growth | Women's recovered faster and grew steeper |
| Total growth | ~$950M (2017) → ~$1.35B (2024) |

### Plot 4 — Expense per Participant by Division (2024)

| Division | Men $/player | Women $/player | Women's Premium |
|---|---|---|---|
| NCAA Division I | $5,997 | $6,888 | +15% |
| NCAA Division II | $2,246 | $2,482 | +10% |
| NCAA Division III | $1,547 | $1,687 | +9% |

> This normalised metric removes roster size bias entirely. Women receive more per player in every division.

---

## 7. Phase 4 — Statistical Analysis

### 7.1 Welch's T-test

**Test:** Men's vs Women's operating expenses (2024)

| Parameter | Value |
|---|---|
| H₀ | Mean expenses are equal |
| H₁ | Mean expenses are not equal |
| Test type | Welch's t-test (`equal_var=False`) |
| Why Welch's | Unequal sample sizes and variances between groups |
| Significance level (α) | 0.05 |

**Results**

| Metric | Men | Women |
|---|---|---|
| Mean expenses | $386,578 | $475,992 |
| Gap (W − M) | | +$89,414 (+23.1%) |
| t-statistic | | −4.6714 |
| p-value | | 0.000003 |
| Conclusion | | ✅ Reject H₀ — statistically significant |

> The p-value of 0.000003 is far below α = 0.05. We reject the null hypothesis. Women's soccer programs receive significantly more in operating expenses than men's programs.

### 7.2 Linear Regression

**Model:** `log(Expenses) ~ Participants`

| Parameter | Men | Women |
|---|---|---|
| n | 1,421 | 1,591 |
| Slope | 0.0427 | 0.0703 |
| Intercept | 10.9261 | 10.5343 |
| R² | 0.1685 | 0.2810 |
| p-value | < 0.001 | < 0.001 |
| Std error | 0.0025 | 0.0028 |
| Result | Significant | Significant |

> **Slope comparison:** Women's slope (0.0703) is 65% steeper than men's (0.0427). Each additional player is associated with a larger budget increase in women's programs. Roster size explains 28% of budget variance for women but only 17% for men — a stronger and more consistent relationship.

### 7.3 Confidence Intervals (95%)

**Metric:** Mean expense per participant

| Group | n | Mean | 95% CI Lower | 95% CI Upper |
|---|---|---|---|---|
| Men's (overall) | 1,421 | $2,185 | $2,076 | $2,295 |
| Women's (overall) | 1,591 | $2,896 | $2,753 | $3,039 |

> The confidence intervals **do not overlap** — Women's lower bound ($2,753) is higher than Men's upper bound ($2,295). This confirms the per-participant gap is statistically notable beyond sampling uncertainty.

**Per Division**

| Division | Gender | n | Mean | 95% CI Lower | 95% CI Upper | CI Width |
|---|---|---|---|---|---|---|
| NCAA Division I | Men | 205 | $5,997 | $5,628 | $6,367 | $740 |
| NCAA Division I | Women | 340 | $6,888 | $6,484 | $7,291 | $807 |
| NCAA Division II | Men | 202 | $2,246 | $2,046 | $2,446 | $400 |
| NCAA Division II | Women | 253 | $2,482 | $2,306 | $2,658 | $351 |
| NCAA Division III | Men | 397 | $1,547 | $1,458 | $1,635 | $177 |
| NCAA Division III | Women | 403 | $1,687 | $1,592 | $1,782 | $189 |

---

## 8. Key Findings

| # | Finding |
|---|---|
| 1 | Women's soccer receives **more funding than men's** — opposite of the commonly assumed direction |
| 2 | The D-I funding gap is **$160K in women's favour** (~14% higher) |
| 3 | Women receive **~15% more per player** across all divisions (normalised metric) |
| 4 | The gap is **widening post-COVID** — women's investment grew faster in 2022–2024 |
| 5 | Roster sizes are nearly identical — the funding gap is **not a roster size artifact** |
| 6 | D-II and D-III show near-parity in total expenses, but women still lead per player |

---

## 9. Conclusion

Nine years of EADA data consistently show that women's college soccer programs receive more financial investment than men's programs across total expenses, expense per participant, and investment growth rate. This finding holds across all three major NCAA divisions and is robust to normalization by roster size.

The Division I gap — $160,000 in favour of women on average — is the most practically significant result and is a candidate for formal statistical confirmation via the t-test in Phase 4. Whether this pattern reflects Title IX compliance pressures, the growing national profile of women's soccer, or other structural factors is an open question for future research.

---

## 10. File Outputs

| File | Phase | Description |
|---|---|---|
| `eada_soccer_merged.csv` | 1 | All 9 years merged |
| `eada_soccer_clean_wide.csv` | 2 | Cleaned, wide format |
| `eada_soccer_clean_long.csv` | 2 | Cleaned, long format |
| `missing_values.png` | 1 | Missing value bar chart |
| `boxplots_soccer.png` | 1 | Diagnostic boxplots |
| `plot1_roster_histogram.png` | 3 | Roster size distributions |
| `plot2_expenses_by_division.png` | 3 | Avg expenses by division |
| `plot3_investment_trend.png` | 3 | Investment trend 2016–2024 |
| `plot4_exp_per_participant.png` | 3 | Expense per participant |
| `plot5_ttest_kde.png` | 4 | T-test KDE visualization |
| `plot6_regression.png` | 4 | Regression scatter plots |
| `plot7_confidence_intervals.png` | 4 | 95% CI visualization |

---

*IE6600 Project 1 — Spring 2026*