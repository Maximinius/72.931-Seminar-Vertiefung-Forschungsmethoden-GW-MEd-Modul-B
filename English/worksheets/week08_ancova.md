# Week 8: Mood after the first period (ANCOVA)

After the first listening period, half our patients had just had four weeks of music and the other half four weeks of audiobooks. Last week's ANOVA compared groups, and this week we add covariates.

## The question

Does mood after the first listening period differ between the two groups, and does that change once depression and anxiety are taken into account?

## Open in JASP

`pd-music-crossover/derivatives/jasp-ready/cleaned/clinical_wide_by_session.csv`

## What to look at

### Describe

1. Does every patient have a value on each variable you need?
2. Remove the patients with a missing value from the data.
3. What are the mean and standard deviation of `mdbf_gs_period1` in each `sequence` group?
4. Plot the mean `mdbf_gs_period1` of each `sequence` group with 95% confidence intervals.
5. Are `phq9_baseline` and `gad7_baseline` correlated with `mdbf_gs_period1`?
6. Compare the two `sequence` groups on `phq9_baseline` and `gad7_baseline`.

### Test

7. Use a one-way ANOVA to test whether the `sequence` groups differ in `mdbf_gs_period1`.
8. Split the total sum of squares into the percentage explained by `sequence` and the percentage left unexplained.
9. Run the analysis again as an ANCOVA with `phq9_baseline` and `gad7_baseline` as covariates.
10. Split the total sum of squares into the percentage each term explains and the percentage left unexplained.
11. Compare the residual mean square of the ANCOVA with that of the ANOVA.
12. What are the adjusted group means?
13. Plot the adjusted group means with 95% confidence intervals.
14. Compare the F, p value and effect size of `sequence` in the ANCOVA with those in the ANOVA.

### Check

15. What are the assumptions of an ANCOVA?
16. Check whether each assumption holds in your data.

### Investigate

17. Run the ANCOVA with `phq9_baseline` as the only covariate.
18. Run the ANCOVA with `gad7_baseline` as the only covariate.
19. Compare the F, p value and effect size of `sequence` in these two ANCOVAs with your earlier results.
20. Compare the F of each covariate in its single-covariate ANCOVA with its F in the ANCOVA with both covariates.

## Discuss

1. How do you interpret your results?
2. Can you see the test result for `sequence` in your plot of the adjusted group means?
3. Why does a smaller residual mean square make the test of `sequence` more powerful?
4. What are the adjusted group means adjusted for?
5. What does the sum of squares of each covariate measure in the ANCOVA with both covariates?
6. Why use depression and anxiety measured at baseline, and not at period 1?
7. When does adding a covariate not help?

## If you finish early

1. Repeat items 7 to 14 with `updrs3_period1` as the outcome.
