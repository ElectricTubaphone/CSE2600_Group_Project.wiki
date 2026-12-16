## Answering our research question

- **What matters most:** burnout risk first and exam anxiety second, in both the random forest and the linear regression. A strict AI ban is associated with slightly lower dependency.
- **How well we can predict it:** only partly. The best model explains about a quarter of the variation, so these factors identify *groups* of students who tend to rely more on AI, not individuals.

## What went well

- **Every model beat the baseline.** Always guessing the average gives a mean squared error (MSE) of about 3.31. Gradient boosting reached a test MSE of **2.55** (23% lower) and linear regression **2.70** (18% lower).
- **Different methods agreed.** The random forest ranked burnout (55% of feature importance) and anxiety (27%) on top, the same two factors with the largest effects in the linear regression (+1.73 points for high vs. low burnout; +0.22 per anxiety level).
- **The anxiety term worked.** Plots showed dependency rising faster at high anxiety; the extra term for anxiety ≥ 8 was positive and significant (t = 14.6).
- **No overfitting:** the linear model's test MSE (2.70) is within 0.06 of its training MSE (2.64).

## What could be improved

| Issue | Why it matters | Fix |
|---|---|---|
| Linear regression has **no intercept** | The line is forced through zero, so the coefficients are distorted, and the reported R² of 0.83 is inflated (the real value is about 0.20) | Add `sm.add_constant()` before fitting |
| Random forest uses **all 9 features at every split** (`max_features=9`) | This is bagging, not a true random forest: the trees end up too similar | Set `max_features` to about 3 |
| Random forest was scored with **log loss** | Log loss is for yes/no outcomes; on a 1–10 rating it gave −86.6, which is meaningless | Use MSE on the out-of-bag predictions |
| **Different random seeds** (6741 vs. 1234) | The models were tested on different students, so their errors are not strictly comparable | Use one seed for all models |
| Every winning gradient boosting setting was **at the edge of its grid** | A better model probably exists outside the range searched | Widen the ranges, or use early stopping |

Code: [repository](https://github.com/ElectricTubaphone/CSE2600_Group_Project)

## Responsible use

This model should not be used to monitor individual students. If reporting burnout could lead to penalties, students would stop reporting it honestly, and the ones who need help would go unnoticed. The right use is at the group level: directing tutoring and mental-health support where it is needed. Our results are also **associations, not causes**: burnout may lead to AI use, AI reliance may add to burnout, or something like workload may drive both.

## Future research

1. **Which comes first, burnout or dependency?** Following the same students over several semesters would show the order.
2. **Do AI bans actually reduce dependency?** Comparing students before and after a school changes its policy would test the policy's effect directly.
3. **Does it hold on real data?** Repeating the analysis on a documented survey of real students is the most important next step.