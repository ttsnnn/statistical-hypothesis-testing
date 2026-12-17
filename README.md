# Statistical Hypothesis Testing

## Overview

This project explores statistical methods for comparing independent and paired samples. It focuses on estimating population parameters, constructing confidence intervals, testing distribution assumptions, and evaluating statistical hypotheses using parametric and non-parametric methods.

Two datasets are analyzed:
- `moisture.csv` — independent samples representing moisture measurements from two groups.
- `reaction.csv` — paired observations representing reaction times to light and sound signals.

## Technologies

- Python
- Pandas
- NumPy
- SciPy

## Features

- Analysis of independent and dependent samples.
- Calculation of confidence intervals for means and medians.
- Normality testing using the Shapiro–Wilk test.
- Comparison of variances using Bartlett's test.
- Comparison of independent sample means using the two-sample t-test.
- Non-parametric comparison of independent samples using the Wilcoxon rank-sum test.
- Analysis of paired differences.
- Comparison of paired sample means using the paired t-test.
- Non-parametric analysis of paired observations using the Wilcoxon signed-rank test.

## Datasets

### 1. Moisture Measurements (`moisture.csv`)

Contains two independent samples, `X` and `Y`, representing moisture measurements obtained from two groups of product samples stored under different conditions.

The objective is to determine whether the storage methods have a statistically significant effect on product moisture.

### 2. Reaction Times (`reaction.csv`)

Contains paired measurements, `X` and `Y`, representing reaction times to two different types of signals: light and sound.

The objective is to determine whether reaction time differs depending on the type of signal.

## Statistical Methods

### Task 1: Independent Samples

The first task compares two independent groups of observations.

The following methods are applied:

1. **Confidence intervals** — 95% confidence intervals are calculated for the means and medians of both samples.
2. **Shapiro–Wilk test** — checks whether each sample is consistent with a normal distribution.
3. **Bartlett's test** — evaluates whether the variances of the two samples can be considered equal.
4. **Independent two-sample t-test** — tests the hypothesis that the population means are equal, assuming equal variances.
5. **Wilcoxon rank-sum test** — provides a non-parametric comparison of the two independent samples.

### Task 2: Paired Samples

The second task analyzes dependent observations by calculating the difference between paired measurements:

`D = X - Y`

The following methods are applied:

1. **Confidence intervals** — 95% confidence intervals are calculated for the mean and median of the differences.
2. **Shapiro–Wilk test** — checks the normality of the paired differences.
3. **Paired t-test** — tests whether the mean difference between paired observations is statistically significant.
4. **Wilcoxon signed-rank test** — provides a non-parametric alternative for comparing paired observations.

## Results and Observations

### Independent Samples

- Both samples have mean and median values concentrated approximately around 7–8.5% moisture.
- The Shapiro–Wilk tests do not provide sufficient evidence to reject the normality assumption at the 0.05 significance level.
- Bartlett's test is used to assess the equality of variances.
- The independent t-test does not provide sufficient evidence of a statistically significant difference between the group means.
- The Wilcoxon rank-sum test also does not identify a statistically significant shift between the groups.

**Conclusion:** The analysis does not reveal a statistically significant difference in moisture measurements between the two groups.

### Paired Samples

- The differences between paired observations are concentrated approximately around -17.
- The 95% confidence interval for the mean difference does not include zero.
- The Shapiro–Wilk test does not provide sufficient evidence to reject the normality assumption for the differences.
- The paired t-test indicates a statistically significant difference between the reaction times.
- The Wilcoxon signed-rank test also indicates a statistically significant difference.

**Conclusion:** Both parametric and non-parametric tests indicate a statistically significant difference between reaction times to light and sound signals.

## Running the Project

### 1. Clone the repository

```bash
git clone https://github.com/ttsnnn/statistical-hypothesis-testing.git
cd statistical-hypothesis-testing
```

### 2. Install dependencies

```bash
pip install pandas numpy scipy
```

### 3. Prepare the datasets

Place both CSV files in the `data/` directory:

- `moisture.csv`
- `reaction.csv`

Update the file paths in the notebook if necessary.

### 4. Run the notebook

Open the Jupyter Notebook and execute the cells sequentially.

## Academic Context

This project was completed as a university laboratory assignment.

**Author:** Tetiana Matviichuk

**Topic:** Statistical Hypothesis Testing

**Objective:** To study methods of statistical inference for independent and paired samples, including confidence interval estimation and parametric and non-parametric hypothesis testing.
