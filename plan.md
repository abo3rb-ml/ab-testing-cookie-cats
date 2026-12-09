# Project 13: A/B Testing: Cookie Cats — Plan

> ✍️ Write sections 1, 3 and 4 **by hand** before any code is written.

## 1. The Problem
<!-- What question are we answering? Who uses the result, and what decision does it drive? -->

## 2. Required Implementations
- Sample size and statistical power calculation before looking at the results.
- Hypothesis test on retention (gate_30 vs. gate_40): p-value and confidence interval.
- Bootstrap the difference in retention.
- Simulation showing how "peeking" at results early inflates false positives.

## 3. Success Metrics
<!-- Which metric will judge the result, and why that one? Set a target number. -->
<!-- Hint: which retention (1-day or 7-day) is the real business goal, and what is the smallest effect worth detecting? -->

## 4. Pre-Data Predictions
<!-- What do you expect to happen before seeing the data? Be specific so you can be wrong. -->

## 5. Data
- **Dataset:** Cookie Cats mobile game A/B test (Kaggle): ~90k players, gate_30 vs. gate_40, 1-day and 7-day retention.
- ⚠️ Verify the dataset is available before starting.

## 6. Understanding Check
- [ ] Why does stopping a test as soon as p < 0.05 produce fake wins?
- [ ] What does a 95% confidence interval actually mean?
