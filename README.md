# Retention risk: what actually predicts who leaves

<p>![status](https://img.shields.io/badge/status-complete-0E2A38) ![records](https://img.shields.io/badge/records-1%2C470-B4552F) ![auc](https://img.shields.io/badge/auc-0.84%20held-out-0E2A38)</p>

> ## The top decile of risk scores holds 41% of all leavers.
>
> An attrition risk score fitted on half the data and tested on the other half, converted into nine factors a manager can score by hand, so the output is a conversation list rather than a probability.

> **Data: public, and a demonstration sample.** IBM's HR Analytics Employee Attrition dataset, 1,470 records, published by IBM for analytics practice. It is not a real company's workforce, and nothing here is a claim about any employer's people.

![Attrition rate by risk band](retention-bands.png)

## The problem

Most attrition models are built and reported on the same rows. The score looks excellent, the list of "high risk" employees arrives, and nothing changes, because a probability is not a decision.

## What I did

- Split 1,470 records with `numpy.random.default_rng(7).permutation(1470)`: first 735 rows train, last 735 test, not stratified. Every weight is fitted on the training half only.
- Fitted a logistic regression on eleven yes/no factors, so each weight is the effect of that factor with the others held constant.
- Scored the held-out half, measured AUC there (0.84), and built the bands there too, so no figure mixes the two halves.
- Converted the weights to integer points, 0 to 52, so a manager can score a person on paper.

## Results

| Risk band (points) | Records (held-out) | Attrition rate |
| --- | --- | --- |
| 0 | 35 | 2.9% |
| 1-14 | 414 | 5.1% |
| 15-24 | 217 | 22.6% |
| 25-34 | 65 | 69.2% |
| 35-52 | 4 | 100% |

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
  C --> D[Score held-out half<br/>AUC 0.84]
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

The dataset is IBM's public HR Analytics Employee Attrition sample, built for demonstration rather than drawn from a real workforce, so the findings demonstrate method and are not a claim about any company's people. The model is correlational. The file has no performance data, so the score says nothing about who is worth keeping, only who is more likely to go.
