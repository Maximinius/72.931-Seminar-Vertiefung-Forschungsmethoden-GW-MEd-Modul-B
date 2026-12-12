# Solutions: Week 7: Comparing hospitals (one-way ANOVA)

Data file: `pd-music-crossover/derivatives/jasp-ready/cleaned/clinical_wide_by_session.csv` (80 patients, six hospitals).

The analysis follows five steps: describe the groups, test the overall difference, check the assumptions, follow up on which groups differ, and investigate why. Steps 2 to 4 all happen inside one JASP ANOVA analysis, so you only set it up once.

## Step 1: Describe

**1. What are the mean and standard deviation of `updrs3_baseline` at each hospital?**

How to do it in JASP:

1. Open the data file.
2. Click *Descriptives* in the ribbon and choose *Descriptive Statistics*.
3. Move `updrs3_baseline` into *Variables*.
4. Move `hospital` into *Split*.
5. Under *Statistics*, check that *Valid*, *Mean* and *Std. deviation* are ticked.

**Table 1**

*MDS-UPDRS Part III at Baseline by Hospital*

| Hospital | *n* | *M* | *SD* | 95% CI |
|---|---|---|---|---|
| Charite | 14 | 27.6 | 7.3 | [23.4, 31.8] |
| Beelitz | 14 | 30.4 | 8.0 | [25.8, 35.1] |
| UKE | 14 | 27.9 | 8.8 | [22.8, 33.0] |
| Leipzig | 14 | 33.4 | 13.7 | [25.5, 41.3] |
| Naumburg | 12 | 33.3 | 7.8 | [28.4, 38.3] |
| Haukeland | 12 | 40.6 | 13.2 | [32.2, 49.0] |

*Note.* CI = confidence interval of the mean.

Haukeland has the highest mean, about 13 points above Charite and UKE. Leipzig and Haukeland also have the largest spread.

**2. Plot the mean `updrs3_baseline` of each hospital with 95% confidence intervals.**

How to do it in JASP:

1. Click *ANOVA* in the ribbon and choose *ANOVA* under *Classical*.
2. Move `updrs3_baseline` into *Dependent Variable*.
3. Move `hospital` into *Fixed Factors*.
4. Open the *Descriptives Plots* section.
5. Move `hospital` into *Horizontal Axis*.
6. Tick *Display error bars* and choose *Confidence interval* with *Interval* 95%.

Keep this analysis open. Questions 3 to 12 all add options to it.

**Figure 1**

*Mean MDS-UPDRS Part III Score at Baseline by Hospital*

![Means and 95% confidence intervals of baseline motor scores for the six hospitals, with individual patients shown as grey points](figures/week07_fig1_updrs_by_hospital.png)

*Note.* Black points show means, error bars show 95% confidence intervals and grey points show individual patients.

Haukeland sits highest.

## Step 2: Test

**3. Use a one-way ANOVA to test whether the hospitals differ in `updrs3_baseline`.**

How to do it in JASP:

1. The ANOVA table appears as soon as the dependent variable and the fixed factor are in place (question 2).
2. Read the row for `hospital`: *F*, its two degrees of freedom (the `hospital` row and the `Residuals` row) and *p*.

The hospitals differ, *F*(5, 74) = 2.88, *p* = .020.

**4. Calculate the mean squares from the sums of squares and degrees of freedom in the ANOVA table.**

How to do it:

1. Take the *Sum of Squares* and *df* of each row from the ANOVA table.
2. Divide the sum of squares by its degrees of freedom.

**Table 2**

*One-Way ANOVA of Baseline MDS-UPDRS Part III by Hospital*

| Source | *SS* | *df* | *MS* | *F* | *p* |
|---|---|---|---|---|---|
| Hospital | 1472.3 | 5 | 1472.3 / 5 = 294.5 | 2.88 | .020 |
| Residual | 7554.6 | 74 | 7554.6 / 74 = 102.1 | | |

*Note.* *SS* = sum of squares; *MS* = mean square.

**5. Calculate the F ratio from your mean squares.**

How to do it:

1. Divide the mean square for `hospital` by the mean square for the residuals.

*F* = 294.5 / 102.1 = 2.88.

F compares the variation between the hospital means with the variation among patients within a hospital. If the hospitals did not differ, both would estimate the same thing and F would be close to 1.

**6. Why does `hospital` have the degrees of freedom it has?**

There are 6 hospitals, so *df* = 6 − 1 = 5. Once the grand mean and five hospital means are known, the sixth mean is fixed. The residual *df* is the number of patients minus the number of groups, 80 − 6 = 74.

**7. How large is the difference between the hospitals?**

How to do it in JASP:

1. In the same ANOVA, under *Display*, tick *Estimates of effect size*.
2. Tick *η²* and *ω²*.

η² = .16, so 16% of the variance in baseline motor scores lies between hospitals. You can check it by hand: 1472.3 / (1472.3 + 7554.6) = .16. ω² = .11 is the less biased estimate for the population. In raw points, the largest gap is Haukeland minus Charite, 13.0 points.

## Step 3: Check

**8. What are the assumptions of a one-way ANOVA?**

- **Independence.** Each patient belongs to one hospital and gives one score.
- **Normality.** The residuals (each score minus its hospital mean) are roughly normally distributed.
- **Equal variances.** The spread is similar in every hospital.

**9. Check whether each assumption holds in your data.**

How to do it in JASP:

1. Independence cannot be tested. Think about the design: does each patient appear once, in one hospital?
2. In the same ANOVA, open *Assumption Checks*.
3. Tick *Homogeneity tests* for Levene's test of equal variances.
4. Tick *Q-Q plot of residuals* for normality.
5. For a test of normality within each hospital, go back to your *Descriptive Statistics* (question 1) and tick *Shapiro-Wilk test* under *Distribution*.

Results:

- **Independence: holds** by design.
- **Normality: roughly.** The Q-Q plot (Figure 2) follows the line except for the three highest scores, which bend upwards. The residuals are a little right-skewed. Within each hospital, the Shapiro-Wilk test finds no departure from normality (all *p* > .05).
- **Equal variances: holds by the test.** Levene's test, *F*(5, 74) = 1.10, *p* = .37. The standard deviations still range from 7.3 to 13.7.

**Figure 2**

*Q-Q Plot of the ANOVA Residuals*

![Standardised residuals against theoretical normal quantiles, close to the diagonal except for the highest three points](figures/week07_fig2_qq_residuals.png)

*Note.* Points on the diagonal line would mean perfectly normal residuals.

**10. What could you do if an assumption does not hold?**

- Unequal variances: a Welch or Brown-Forsythe ANOVA, which do not assume equal variances.
- Non-normal residuals: the rank-based Kruskal-Wallis test, or a transformation of the outcome (for example the log).

**11. Run the alternative analysis you chose.**

How to do it in JASP:

- **Welch or Brown-Forsythe:** in the same ANOVA, under *Assumption Checks*, tick *Welch* or *Brown-Forsythe* under *Homogeneity corrections*. JASP adds a row for each to the ANOVA table.
- **Kruskal-Wallis:** in the same ANOVA, open *Nonparametrics* and move `hospital` to the right.
- **Log transformation:**
  1. Click the *+* in the top right corner of the data view to open *Create Computed Column*.
  2. Type a name such as `log_updrs3_baseline` into *Name*, choose *Define column through R code*, set the type to *Scale* and click *Create Column*.
  3. Type `log(updrs3_baseline)` into the R code field and click *Compute column*. The new column holds the natural log of each score.
  4. Click *ANOVA* in the ribbon and choose *ANOVA* under *Classical*. Move the new column into *Dependent Variable* and `hospital` into *Fixed Factors*.
  5. Read *F*, its degrees of freedom and *p* in the row for `hospital`.

**Table 3**

*Robustness of the Hospital Difference*

| Analysis | Result |
|---|---|
| Standard ANOVA | *F*(5, 74) = 2.88, *p* = .020 |
| Welch | *F*(5, 33.9) = 2.34, *p* = .063 |
| Brown-Forsythe | *F*(5, 55.7) = 2.86, *p* = .023 |
| Kruskal-Wallis | *H*(5) = 11.28, *p* = .046 |
| ANOVA of the log score | *F*(5, 74) = 2.62, *p* = .031 |

*Note.* *H* = Kruskal-Wallis statistic.

Four of five analyses give *p* < .05, and Welch gives *p* = .063. The pattern is stable but the evidence is borderline, so the p-value alone should not carry the conclusion.

## Step 4: Follow up

**12. Which hospitals differ from which?**

How to do it in JASP:

1. In the same ANOVA, open *Post Hoc Tests*.
2. Move `hospital` to the right.
3. Check that *Tukey* is ticked under *Correction*.
4. Tick *Confidence intervals* to see how precise each difference is.

Haukeland scores higher than Charite (+13.0, 95% CI [1.4, 24.6], *p*<sub>Tukey</sub> = .019) and UKE (+12.7, 95% CI [1.0, 24.3], *p*<sub>Tukey</sub> = .025). Haukeland does not differ significantly from Beelitz (*p* = .12), Leipzig (*p* = .46) or Naumburg (*p* = .50). No other pair differs.

## Step 5: Investigate

**13. Which variables in `data_dictionary.csv` would show whether the patients at a hospital with high motor scores are truly sicker?**

Good choices measure severity without relying on the same clinician's judgement:

- medication dose (`levodopa_mg_day`): sicker patients usually need more
- disease stage (`hoehn_yahr`)
- disease duration (`disease_duration_years`)
- cognition (`moca_total`)
- a timed test (`tmt_a_baseline`), which a stopwatch measures and a rater cannot bias

**14. Compare the hospitals on each variable you picked.**

How to do it in JASP:

1. Start a new ANOVA (or duplicate the first one) with one of your variables as the *Dependent Variable* and `hospital` as the *Fixed Factor*.
2. Add a *Descriptives Plot* with 95% confidence intervals, as in question 2.
3. Repeat for each variable.
4. For the hospital means, click *Descriptives* in the ribbon and choose *Descriptive Statistics*.
5. Move all the variables you picked into *Variables* and `hospital` into *Split*.
6. Under *Statistics*, check that *Mean* is ticked. Read the mean of each hospital for each variable.
7. Fill in Table 4. Take *F* and *p* from the row for `hospital` in each ANOVA. *M* for Haukeland is Haukeland's mean. The range of the other five is the lowest and highest mean among the other five hospitals.

**Table 4**

*Severity Markers by Hospital*

| Variable | *F*(5, 74) | *p* | Haukeland *M* | Range of the other five *M* |
|---|---|---|---|---|
| Levodopa (mg/day) | 0.20 | .962 | 529 | 532 to 593 |
| Hoehn and Yahr stage | 1.04 | .402 | 2.2 | 2.0 to 2.6 |
| Disease duration (years) | 1.09 | .375 | 6.4 | 5.2 to 8.7 |
| MoCA total | 0.85 | .521 | 26.6 | 25.4 to 26.7 |
| TMT-A at baseline (s) | 3.29 | .010 | 42.2 | 34.3 to 49.8 |

*Note.* *M* = mean. TMT-A = Trail Making Test A.

**Figure 3**

*Severity Markers by Hospital*

![Five panels showing means and 95% confidence intervals per hospital for levodopa dose, Hoehn and Yahr stage, disease duration, MoCA and TMT-A; Haukeland is within the range of the other hospitals in every panel except levodopa, where it is just below](figures/week07_fig3_detective.png)

*Note.* Points show means and error bars show 95% confidence intervals. Haukeland is shown in black. A = levodopa dose; B = Hoehn and Yahr stage; C = disease duration; D = Montreal Cognitive Assessment; E = Trail Making Test A.

Medication, stage, duration and cognition do not differ between hospitals, and Haukeland sits inside the range of the others on every one, or just below it for levodopa. TMT-A does differ, but because UKE is fast and Naumburg slow. Haukeland is in the middle. No variable says that Haukeland's patients are sicker.

**15. Compare the hospitals on `updrs3_period1` and `updrs3_period2`.**

How to do it in JASP:

1. Run the same ANOVA and descriptives plot as in questions 2 and 3, once with `updrs3_period1` and once with `updrs3_period2` as the dependent variable.
2. Open your *Descriptive Statistics* from question 1 and move `updrs3_period1` and `updrs3_period2` into *Variables* as well. `hospital` stays in *Split*. Read the *Mean* of each hospital.
3. Fill in Table 5. *M* for Haukeland is Haukeland's mean. The range of the other five is the lowest and highest mean among the other five hospitals.
4. To find the gap between Haukeland and the other hospitals, add the means of the five hospitals other than Haukeland and divide by 5. For `updrs3_period1`: (26.1 + 30.7 + 26.5 + 30.9 + 32.2) / 5 = 29.3.
5. Subtract this average from Haukeland's mean: 41.2 − 29.3 = 11.9. Do the same for `updrs3_period2` (40.1 − 28.1 = 12.0) and for `updrs3_baseline`, using the means in Table 1 (40.6 − 30.5 = 10.1).

**Table 5**

*MDS-UPDRS Part III by Hospital After Period 1 and Period 2*

| Variable | *F*(5, 74) | *p* | Haukeland *M* | Range of the other five *M* |
|---|---|---|---|---|
| `updrs3_period1` | 3.47 | .007 | 41.2 | 26.1 to 32.2 |
| `updrs3_period2` | 2.84 | .021 | 40.1 | 24.3 to 30.7 |

*Note.* *M* = mean.

**Figure 4**

*Mean MDS-UPDRS Part III Score by Hospital at Three Visits*

![Three panels for baseline, period 1 and period 2, each with Haukeland highest](figures/week07_fig4_updrs_visits.png)

*Note.* Points show means and error bars show 95% confidence intervals. Haukeland is shown in black.

Haukeland is highest at every visit, and its gap to the average of the other hospitals is 10 to 12 points each time.

## Discuss

**1. How do you interpret your results?**

Motor scores differ between hospitals, and the difference comes from Haukeland. Haukeland scores high at every visit, yet its patients are ordinary on medication, stage, duration, cognition and a timed test. Only the clinician-rated score stands out, which points to the person doing the rating rather than to sicker patients.

**2. Can you see the post hoc test results in your plot?**

Mostly. In Figure 1, the two pairs that differ in the post hoc tests are the ones where the intervals barely overlap (Haukeland and UKE) or do not overlap at all (Haukeland and Charite). Where the intervals overlap clearly, as for Haukeland with Leipzig and Naumburg, the post hoc tests find no difference.

The plot is a guide, not a test. Two means can differ significantly even when their 95% intervals overlap a little, and the Tukey correction makes each comparison stricter than the plot suggests.

**3. What does a significant F tell you?**

That at least one hospital mean differs from the others. It does not say which hospitals differ, in which direction, or why. The post hoc tests answer which.

**4. How many t-tests would you need to compare every pair of hospitals?**

How to do it:

1. Pair each hospital with each of the other hospitals: 6 hospitals × 5 partners = 30.
2. Every pair is counted twice (Charite with UKE, and UKE with Charite), so divide by 2.

6 × 5 / 2 = 15.

**5. If each t-test has a 5% chance of a false positive, what is the chance of at least one false positive across all of them?**

How to do it:

1. One t-test has a 5% chance of a false positive, so the chance of no false positive is 1 − .05 = .95.
2. For all *k* tests to give no false positive, multiply the chances: .95<sup>*k*</sup>. For *k* = 15 tests, .95<sup>15</sup> = .463.
3. The chance of at least one false positive is 1 minus that: 1 − .95<sup>*k*</sup> = 1 − .463 = .537, which rounds to .54.

1 − .95<sup>15</sup> = .54. This is the family-wise error rate. One ANOVA followed by corrected post hoc tests keeps it at .05.

**Figure 5**

*Chance of at Least One False Positive by Number of Tests*

![Curve rising from .05 at one test to about .79 at 30 tests, with 15 tests marked at .54](figures/week07_fig5_familywise_error.png)

*Note.* Each test uses α = .05 and the tests are assumed to be independent. The dashed line marks .05.

**6. What kind of research design is a comparison between hospitals?**

Quasi-experimental (observational). The hospitals are existing groups and patients were not randomly assigned to them.

**7. What can this design tell you about why the hospitals differ?**

On its own, nothing. Without randomisation, a difference can come from the patients, the treatment or the measurement. The design shows that scores differ, and only extra evidence such as the comparisons in Step 5 can narrow down why.

**8. Could a difference between hospitals threaten the comparison of music and audiobook?**

Hardly. Every patient hears both music and audiobooks, so each patient is compared with themselves. A rater who scores everyone 10 points too high does so in both conditions, and the offset cancels out. Sequence is also balanced within every hospital. A hospital difference would matter for a comparison between different patients, or if a hospital changed raters halfway through the trial.
