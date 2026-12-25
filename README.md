# Retention risk: what actually predicts who leaves

<p>![status](https://img.shields.io/badge/status-complete-0E2A38) ![records](https://img.shields.io/badge/records-1%2C470-B4552F) ![auc](https://img.shields.io/badge/auc-0.81%20five-fold-0E2A38)</p>

> ## The top decile of risk scores holds 41% of all leavers.
>
> An attrition risk score fitted on half the data and tested on the other half, converted into nine factors a manager can score by hand, so the output is a conversation list rather than a probability.

> **Data: public, and a demonstration sample.** IBM's HR Analytics Employee Attrition dataset, 1,470 records, published by IBM for analytics practice. It is not a real company's workforce, and nothing here is a claim about any employer's people.

![Attrition rate by risk band](retention-bands.png)

## The problem

Most attrition models are built and reported on the same rows. The score looks excellent, the list of "high risk" employees arrives, and nothing changes, because a probability is not a decision.

## What I did

- Validated with five-fold stratified cross-validation at seed 7: the 1,470 records are split by outcome first, each class shuffled with `numpy.random.RandomState(7)` and dealt into five folds, so every fold holds the same share of leavers. Each fit sees four folds and is scored on the fifth.
- Fitted a logistic regression on eleven yes/no factors, refitted inside every fold on its training folds only, so each weight is the effect of that factor with the others held constant. The coefficients published below are the full-data fit used for the scorecard.
- Measured AUC on each held-out fold: 0.792, 0.832, 0.804, 0.843, 0.780, a mean of 0.81 with a standard deviation of 0.027. The spread is reported, not hidden: on 294 held-out records a fold can land three points either side of the mean.
- Converted the weights to integer points, 0 to 52, so a manager can score a person on paper.

## Results

| Risk band (points) | Records | Attrition rate |
| --- | --- | --- |
| 0 | 71 | 4.2% |
| 1-14 | 831 | 5.7% |
| 15-24 | 436 | 22.5% |
| 25-34 | 121 | 65.3% |
| 35-52 | 11 | 90.9% |

Calibration, every record scored by a model that never saw it, grouped into ten equal bands:

![Predicted vs actual attrition](retention-calibration.png)

| Decile | Records | Predicted | Actual |
| --- | --- | --- | --- |
| 1 | 156 | 1.4% | 4.5% |
| 2 | 140 | 2.5% | 5.0% |
| 3 | 148 | 3.9% | 4.1% |
| 4 | 146 | 5.5% | 6.2% |
| 5 | 145 | 7.7% | 4.8% |
| 6 | 147 | 10.5% | 8.2% |
| 7 | 148 | 14.6% | 13.5% |
| 8 | 146 | 21.4% | 19.9% |
| 9 | 147 | 33.2% | 34.7% |
| 10 | 147 | 61.2% | 60.5% |

At the top the model is close: the highest decile is predicted at 61.2% and observed at 60.5%. In the middle it over-predicts, which is the safe direction for a screening tool. Read the score as a ranking with a rough probability attached, not a precise chance for one person.

| Factor | Points | Left when true | Left when false |
| --- | --- | --- | --- |
| Works overtime | 9 | 30.5% | 10.4% |
| Low job involvement | 9 | 33.7% | 15.1% |
| Job level 1 (entry) | 7 | 26.3% | 10.1% |
| No stock options | 7 | 24.4% | 9.4% |
| Under 2 years at company | 6 | 34.9% | 12.9% |

## How it works

```mermaid
flowchart LR
  A[1,470 employee records] --> B[Split 50/50<br/>fixed seed]
  B --> C[Fit logistic regression<br/>11 factors, train half only]
  C --> D[Score held-out fold<br/>mean AUC 0.81]
  C --> E[Weights to integer points<br/>0 to 52]
  E --> F[Risk bands]
  F --> G[Top decile:<br/>147 people, 41% of leavers]
  G --> H[Manager acts on the<br/>changeable factor]
classDef data fill:#0B1F2A,color:#FFFFFF,stroke:none
classDef proc fill:#1B9AAA,color:#FFFFFF,stroke:none
classDef out fill:#FF4D2E,color:#FFFFFF,stroke:none
classDef alt fill:#7B2FF7,color:#FFFFFF,stroke:none
class A data
class B,C,E,F proc
class D,G,H out
```

## What's in the repo

| File | What it is |
| --- | --- |
| `retention-risk-analysis.pdf` | Method, factor table with points and raw rates, validation, band table |
| `retention-bands.png` | Attrition by risk band |

## Limitations

The dataset is IBM's public HR Analytics Employee Attrition sample, built for demonstration rather than drawn from a real workforce, so the findings demonstrate method and are not a claim about any company's people. The model is correlational, and the AUC is a mean over five folds, not a single result. The file has no performance data, so the score says nothing about who is worth keeping, only who is more likely to go.
