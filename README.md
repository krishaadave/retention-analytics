# Retention risk: what actually predicts who leaves

A risk score for attrition built on 1,470 employee records, fitted on half the data and tested on the other half, so the accuracy number is an honest one.

**In this repository**
- `retention-risk-analysis.pdf` — the method, the factor table with points and raw rates, the validation and the band table
- The analysis is reproducible from the public dataset and the integer points printed in the PDF

## The problem

Most attrition models are built and reported on the same rows, so the score looks excellent and the "high risk" list arrives with no action attached. Two questions were worth answering properly: which factors carry real signal once the others are held constant, and how much of the leaving can a short, explainable score actually catch?

## What I did

- Split 1,470 records into two halves at random, with a fixed seed. Every weight is fitted on the first half only.
- Fitted a logistic regression on eleven yes/no factors, so each weight is the effect of that factor with the others held constant, not the raw difference a cross-tab gives you.
- Scored the second half with those weights and measured the area under the ROC curve there: **0.84**, where 0.5 is a coin toss.
- Converted the weights to integer points, 0 to 52, so a manager can score a person on paper, and checked the bands across the full set.

## What I found

- Base rate: **16.1%**, 237 of 1,470 records.
- The top decile of scores holds **97 of the 237 leavers, 40.9% of all attrition**, in 147 people.
- Attrition by band: 4.2% at 0 points, 5.7% at 1 to 14, 22.5% at 15 to 24, **65.3% at 25 to 34**, 90.9% at 35 or more.
- Overtime is the largest single driver: 30.5% attrition against 10.4% for those who do not work it.
- Low job involvement is close behind at 33.7% against 15.1%, and it is the one a manager can change fastest.
- Entry job level (26.3% against 9.7%) and no stock options (24.4% against 9.4%) are the next two, which makes the first two years the risk window.
- Being single and earning under 3,000 a month carried weight in the raw data but not once the other factors were held constant, so they earn no points. That is the point of fitting rather than ranking.

## How to use it

Score monthly, work only the top decile, and act on the changeable factor rather than the number: overtime, involvement, or a promotion date that has slipped. Re-score after 90 days and check the band moved. The score tells you where to look, never what to do about a person, and it is never shown to the employee or used alone for a promotion or exit decision.

## Limitations

The dataset is IBM's public HR Analytics Employee Attrition sample, built for demonstration rather than drawn from a real workforce, so the findings demonstrate method and are not a claim about any company's people. The model is correlational: overtime predicts leaving, which does not prove that cutting overtime stops it. The file has no performance data, so the score says nothing about who is worth keeping, only who is more likely to go. A 0.84 AUC is a good screening tool, not a verdict on an individual.
