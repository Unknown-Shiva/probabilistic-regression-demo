# Probabilistic Regression with skpro

A hands-on notebook demonstrating the difference between **standard regression** (point predictions) and **probabilistic regression** (predictions with uncertainty estimates), using [skpro](https://github.com/sktime/skpro).

---

## What This Project Covers

- Why uncertainty estimation matters in machine learning
- How to use `skpro`'s `ResidualDouble` for probabilistic regression
- Visualizing 80% and 95% prediction intervals
- Understanding high vs low confidence predictions
- Evaluating probabilistic forecasts with **CRPS** and **Pinball Loss**
- Checking if prediction intervals are well-calibrated

---

## Key Insight

Standard regression gives you **one number** per prediction:

```
Predicted house value: $320,000
```

Probabilistic regression gives you a **full distribution**:

```
Predicted house value: $320,000 ± $45,000
80% interval: [$262,000 — $378,000]
95% interval: [$232,000 — $408,000]
```

This matters enormously in real decisions — lending, insurance, risk management, and more.

---

## Visualizations

| Plot | Description |
|------|-------------|
| `01_target_distribution.png` | Distribution of target variable |
| `02_prediction_intervals.png` | Mean predictions + 80%/95% bands vs actual values |
| `03_high_vs_low_confidence.png` | Predicted distributions for high vs low confidence samples |
| `04_calibration.png` | Coverage check: are intervals well-calibrated? |

---

## Setup

```bash
git clone https://github.com/YOUR_USERNAME/probabilistic-regression-demo
cd probabilistic-regression-demo
pip install -r requirements.txt
jupyter notebook probabilistic_regression_demo.ipynb
```

---

## Requirements

```
skpro>=2.0.0
scikit-learn>=1.3.0
pandas>=1.5.0
numpy>=1.23.0
matplotlib>=3.6.0
seaborn>=0.12.0
scipy>=1.10.0
jupyter
```

---

## Dataset

Uses the **California Housing** dataset from `sklearn.datasets` — no download required.

---

## Related

- [skpro GitHub](https://github.com/sktime/skpro)
- [skpro Documentation](https://skpro.readthedocs.io)
- [European Summer of Code 2026](https://www.esoc.dev)

---

## Author

Built as part of preparation for contributing to [skpro](https://github.com/sktime/skpro) via [ESoC 2026](https://www.esoc.dev).
