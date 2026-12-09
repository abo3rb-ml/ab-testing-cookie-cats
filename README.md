# A/B Testing: Cookie Cats

> Project 13 of my ML roadmap, Part 6: Experiments & Time

Analyse a real mobile-game A/B test: sample size and power, hypothesis testing, confidence intervals, and the danger of peeking.

## 🎯 Goals
- Sample size and statistical power calculation before looking at the results.
- Hypothesis test on retention (gate_30 vs. gate_40): p-value and confidence interval.
- Bootstrap the difference in retention.
- Simulation showing how "peeking" at results early inflates false positives.

## 🧠 Understanding Check
- Why does stopping a test as soon as p < 0.05 produce fake wins?
- What does a 95% confidence interval actually mean?

## 📂 Project Structure
- `plan.md`: problem, metric and predictions (written before any code)
- `src/`: scripts, added step by step
- `reports/`: generated charts
- `lessons.md`: what I learned

## 📊 Data
Cookie Cats mobile game A/B test (Kaggle): ~90k players, gate_30 vs. gate_40, 1-day and 7-day retention.

## 🚀 How to Run
```bash
pip install -r requirements.txt
```
_Run steps will be added as the project is built._

## 🚧 Status
Planning: `plan.md` must be completed before writing any code.
