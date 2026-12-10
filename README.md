# Sleep Analysis

Exploratory data analysis and hypothesis testing on how lifestyle habits (caffeine, alcohol, smoking, exercise) relate to sleep quality, based on the Kaggle **Sleep Efficiency Dataset**.

## Project goal

Find out whether caffeine consumption and exercise frequency are related to how efficiently people sleep, and test two specific hypotheses with statistical tests.

## Dataset

- Source: [Sleep Efficiency Dataset on Kaggle](https://www.kaggle.com/datasets/equilibriumm/sleep-efficiency)
- 452 participants, 15 columns
- Features: age, gender, bedtime, wake-up time, sleep duration, sleep efficiency, REM / deep / light sleep percentages, awakenings, caffeine and alcohol consumption, smoking status, exercise frequency
- Missing values in `Awakenings`, `Caffeine consumption`, `Alcohol consumption` and `Exercise frequency` (64 rows in total) were filled with the column median

## What is inside

| File | Description |
| --- | --- |
| `sleep_efficiency_analysis.ipynb` | Full analysis: descriptive statistics, data cleaning, plots, feature engineering, hypothesis tests, discussion |
| `sleep_efficiency.csv` | The dataset |

## Analysis steps

1. Dataset description and descriptive statistics
2. Data cleaning (missing values, duplicates, range checks)
3. Plots for numeric fields (histograms, scatter plots, boxplots)
4. Comparative plots (by smoking status, age group, exercise, alcohol level, gender)
5. Feature engineering: `high_caffeine`, `load_index` (caffeine + alcohol), age groups
6. Hypothesis testing with Welch's t-test
7. Discussion and limitations

## Hypotheses and results

**Hypothesis 1.** Caffeine consumption reduces sleep efficiency, but not sleep duration.
**Not confirmed.** Comparing people who drink any caffeine (241) with those who drink none (211) showed no significant difference in sleep efficiency (p ≈ 0.69) or sleep duration (p ≈ 0.50).

**Hypothesis 2.** Regular exercise (3 or more times per week) is associated with higher sleep efficiency in people aged 30–50, but not in people over 60.
**Confirmed.**
- Ages 30–50: active people have noticeably higher sleep efficiency (mean ≈ 0.85 vs ≈ 0.78, p ≈ 0.0001)
- Ages 60+: no significant difference (p ≈ 0.56)

## Limitations

- Some subgroups are small (for example, only 31 people aged 60+), which limits the power of the tests
- Filling missing values with medians slightly reduces natural variability
- The analysis shows associations, not causal effects

## Tech stack

Python, pandas, NumPy, Matplotlib, Seaborn, SciPy, Jupyter Notebook

## How to run

```bash
git clone https://github.com/<your-username>/sleep-analysis.git
cd sleep-analysis
pip install pandas numpy matplotlib seaborn scipy jupyter
jupyter notebook sleep_efficiency_analysis.ipynb
```

Keep `sleep_efficiency.csv` in the same folder as the notebook.
