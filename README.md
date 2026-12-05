# Fraud-Alert Analysis: Why Precision Falls When Fraud Is Rare

A Python notebook that shows, with a synthetic dataset, why a fraud system that catches most fraud can still produce an alert queue that is mostly false alarms, and how to choose an alert threshold using costs.

It is the hands-on companion to my article *Thinking in Probabilities: A Plain-Language Guide to Monte Carlo Simulation and Bayes' Rule in Finance*, which uses a fraud-alert example to explain base rates.

> **Educational project.** All data is synthetic and all costs are illustrative assumptions. Nothing here is financial or risk advice.

## Key results

**1. Bayes' rule on a fraud queue** (illustrative: 1% fraud, 90% detection, 5% false alarms)

| Scenario | Alerts per 10,000 | Real fraud caught | Precision |
|---|---|---|---|
| Current | 585 | 90 | 15.4% |
| Better detection (99%) | 594 | 99 | 16.7% |
| Fewer false alarms (1%) | 189 | 90 | 47.6% |

When fraud is rare, cutting false alarms matters far more than raising detection.

**2. Synthetic dataset** (300,000 transactions, about 0.5% fraud, logistic regression, 70/30 split)

- ROC AUC: 0.927. Average precision: 0.206 (random guessing: 0.005).
- Reviewing the top 0.5% of alerts gives about 30% precision but catches under 30% of fraud. Reviewing the top 10% catches about 79% of fraud at about 4% precision.

**3. Thresholds and costs** (review cost per alert varies; missed fraud costs the transaction amount)

| Review cost per alert | Best alert rate | Precision | Recall |
|---|---|---|---|
| $2 | 5.58% | 6.6% | 69.2% |
| $5 | 1.62% | 15.6% | 47.5% |
| $15 | 0.58% | 28.4% | 31.0% |
| $40 | 0.29% | 39.5% | 21.5% |

The cheapest threshold is a business decision that moves with costs.

**4. Same model, different fraud rates.** Ranking quality (ROC AUC 0.927) does not change. With the operating point fixed at 80% detection and a 10% false-positive rate, precision goes from about 0.8% at a 0.1% fraud rate to about 67% at a 20% fraud rate. The reweighted-data result matches the Bayes formula.

## Files

| File | Purpose |
|---|---|
| `fraud_alert_analysis.ipynb` | The notebook, with outputs included |
| `fraud_alert_analysis.html` | A read-only copy for viewing in a browser |
| `figures/` | The four charts as PNG files |
| `requirements.txt` | Python packages |

## Run it

**In the browser (no installation):** upload `fraud_alert_analysis.ipynb` to [Google Colab](https://colab.research.google.com/), then choose Runtime, then Run all.

**On your computer:**

```bash
pip install -r requirements.txt
jupyter notebook fraud_alert_analysis.ipynb
```

The random seed is fixed, so results are reproducible. The full notebook runs in under a minute.

## Limitations

- Synthetic data with simple relationships. Real fraud is adversarial, changes over time and is harder to model.
- A single, untuned logistic regression with no time-ordered validation.
- Illustrative costs. Real costs include customer friction, chargebacks and losses larger than the transaction amount.
- Alerts are treated independently. Real teams have capacity limits.

## Next steps

- Repeat the analysis on a public card-transaction dataset (check its licence and terms first) and compare.
- Add a time-ordered train and test split and test a gradient-boosted model.
- Add a daily review capacity and a cost for blocking legitimate customers.
- Build a small interactive calculator for fraud rate, detection rate and false-alarm rate.

## Author

Deep Singh Bharaj. LinkedIn: https://www.linkedin.com/in/dsbharaj
