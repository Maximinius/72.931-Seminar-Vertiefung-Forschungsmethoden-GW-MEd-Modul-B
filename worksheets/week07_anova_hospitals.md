# Week 7: Comparing hospitals (one-way ANOVA)

Our patients come from six hospitals. A t-test compares two groups, but what do you do with six?

## The question

Do motor symptoms differ between the hospitals, and why?

## Open in JASP

`pd-music-crossover/derivatives/jasp-ready/cleaned/clinical_wide_by_session.csv`

## What to look at

### Describe

1. What are the mean and standard deviation of `updrs3_baseline` at each hospital?
2. Plot the mean `updrs3_baseline` of each hospital with 95% confidence intervals.

### Test

3. Use a one-way ANOVA to test whether the hospitals differ in `updrs3_baseline`.
4. Calculate the mean squares from the sums of squares and degrees of freedom in the ANOVA table.
5. Calculate the F ratio from your mean squares.
6. Why does `hospital` have the degrees of freedom it has?
7. How large is the difference between the hospitals?

### Check

8. What are the assumptions of a one-way ANOVA?
9. Check whether each assumption holds in your data.
10. What could you do if an assumption does not hold?
11. Run the alternative analysis you chose.

### Follow up

12. Which hospitals differ from which?

### Investigate

13. Which variables in `data_dictionary.csv` would show whether the patients at a hospital with high motor scores are truly sicker?
14. Compare the hospitals on each variable you picked.
15. Compare the hospitals on `updrs3_period1` and `updrs3_period2`.

## Discuss

1. How do you interpret your results?
2. Can you see the post hoc test results in your plot?
3. What does a significant F tell you?
4. How many t-tests would you need to compare every pair of hospitals?
5. If each t-test has a 5% chance of a false positive, what is the chance of at least one false positive across all of them?
6. What kind of research design is a comparison between hospitals?
7. What can this design tell you about why the hospitals differ?
8. Could a difference between hospitals threaten the comparison of music and audiobook?

## If you finish early

1. Write one sentence for the methods section of a future protocol that would make the hospitals easier to compare.
