# ML Problem Framing & Responsible Data Card: Customer Churn

A one-day exercise: decide whether machine learning is justified for a retention decision, and document data, harms and fallback **before** any model training.

## Verdict
**Do not train a model on this data.** The file has 12 rows (5 churn events). Simple rules (`last_login_days >= 10`, `support_tickets >= 3`, `plan_type == Basic`) already separate the classes perfectly, so ML adds nothing measurable. Use the rule as an interim, human-reviewed triage list and collect a proper dated extract.

## Contents
| Path | What |
|---|---|
| `notebooks/churn_baseline.ipynb` | Data audit, non-ML baselines, leave-one-out ML challengers, cost analysis, leakage checks |
| `data/customer-churn-training.csv` | Input file (12 rows; provenance unknown) |
| `docs/problem-framing-memo.md` | Decision, target, unit, action window, baseline, metrics, fallback |
| `docs/responsible-data-card.md` | Provenance, consent, sensitive attributes, missingness, leakage |
| `docs/risk-register.md` | 16 scored risks with mitigations and owners |

## Notes
- Cost figures (₹200 false positive, ₹3,000 false negative) are placeholders pending Finance input.
- Baseline scores are in-sample on 12 rows; they do not predict production performance.
- Unknown provenance and consent items are marked UNKNOWN in the data card, not guessed.

## Run
```bash
pip install -r requirements.txt
jupyter notebook notebooks/churn_baseline.ipynb
```
