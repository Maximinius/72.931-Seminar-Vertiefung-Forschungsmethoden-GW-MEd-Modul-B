# Solutions: Week 8: Mood after the first period (ANCOVA)

Data file: `pd-music-crossover/derivatives/jasp-ready/cleaned/clinical_wide_by_session.csv` (80 patients in the file; 79 after removing the patient with a missing value, 40 music_first and 39 audiobook_first).

The analysis follows four steps: describe the data, the groups and the covariates, test the group difference with and without covariates, check the assumptions, and investigate what each covariate does. Questions 4 to 14 use one ANOVA and one ANCOVA, so set each up once and keep adding options.

## Step 1: Describe

**1. Does every patient have a value on each variable you need?**

How to do it in JASP:

1. Open the data file.
2. Click *Descriptives* in the ribbon and choose *Descriptive Statistics*.
3. Move `mdbf_gs_period1`, `sequence`, `phq9_baseline` and `gad7_baseline` into *Variables*.
4. Read the *Valid* and *Missing* rows of the table.
5. To find the patient, go to the data view and scroll down the `phq9_baseline` column until you reach the empty cell.

No. `mdbf_gs_period1`, `sequence` and `gad7_baseline` have 80 valid values each, but `phq9_baseline` has 79 valid values and 1 missing. The empty cell is in row 41: sub-041, an audiobook_first patient.

**2. Remove the patients with a missing value from the data.**

How to do it in JASP:

1. In the data view, right-click the row number 41 (sub-041) on the left.
2. Choose *Delete row*.
3. Check the *Descriptive Statistics* table from question 1: every variable now has 79 valid values and 0 missing.

We remove sub-041 from every analysis, rather than letting JASP drop the patient only where `phq9_baseline` is used, so that all models are fitted to the same 79 patients and can be compared directly.

**3. What are the mean and standard deviation of `mdbf_gs_period1` in each `sequence` group?**

How to do it in JASP:

1. Click *Descriptives* in the ribbon and choose *Descriptive Statistics*.
2. Move `mdbf_gs_period1` into *Variables*.
3. Move `sequence` into *Split*.
4. Under *Statistics*, check that *Valid*, *Mean* and *Std. deviation* are ticked, and tick *Confidence interval for the arithmetic mean*.

**Table 1**

*MDBF Good Mood After Period 1 by Sequence Group*

| Group | *n* | *M* | *SD* | 95% CI |
|---|---|---|---|---|
| audiobook_first | 39 | 30.38 | 4.76 | [28.84, 31.93] |
| music_first | 40 | 33.02 | 3.91 | [31.78, 34.27] |

*Note.* MDBF = Multidimensional Mood State Questionnaire, good versus bad mood (8 to 40, higher is better mood). CI = confidence interval of the mean.

The patients who had just had four weeks of music report better mood, by 2.64 points.

**4. Plot the mean `mdbf_gs_period1` of each `sequence` group with 95% confidence intervals.**

How to do it in JASP:

1. Click *ANOVA* in the ribbon and choose *ANOVA* under *Classical*.
2. Move `mdbf_gs_period1` into *Dependent Variable*.
3. Move `sequence` into *Fixed Factors*.
4. Open the *Descriptives Plots* section.
5. Move `sequence` into *Horizontal Axis*.
6. Check that *Error bars* is ticked with *Confidence interval* at 95%.

Keep this analysis open for questions 7, 8, 11 and 14.

**Figure 1**

*Mean MDBF Good Mood After Period 1 by Sequence Group*

![Means and 95% confidence intervals of mood after period 1 for the two sequence groups, music first higher, with individual patients shown as grey points](figures/week08_fig1_mood_by_group.png)

*Note.* Black points show means, error bars show 95% confidence intervals and grey points show individual patients.

The music_first group sits higher and the intervals overlap only slightly, but the individual scores of the two groups overlap a lot.

**5. Are `phq9_baseline` and `gad7_baseline` correlated with `mdbf_gs_period1`?**

How to do it in JASP:

1. Click *Regression* in the ribbon and choose *Correlation* under *Classical*.
2. Move `mdbf_gs_period1`, `phq9_baseline` and `gad7_baseline` into *Variables*.
3. Check that *Pearson's r* and *Report significance* are ticked.
4. Under *Additional Options*, tick *Confidence intervals* and *Sample size*.
5. Under *Plots*, tick *Scatter plots* to see each relation.

**Table 2**

*Correlations of Depression and Anxiety at Baseline With Mood After Period 1*

| Pair | *r* | 95% CI | *p* |
|---|---|---|---|
| PHQ-9 and MDBF | −.33 | [−.51, −.12] | .003 |
| GAD-7 and MDBF | −.37 | [−.54, −.16] | < .001 |
| PHQ-9 and GAD-7 | .56 | [.39, .69] | < .001 |

*Note.* *N* = 79. PHQ-9 = Patient Health Questionnaire (depression); GAD-7 = Generalized Anxiety Disorder scale.

Yes. Patients who were more depressed or more anxious at baseline report worse mood after period 1. The two covariates also correlate strongly with each other.

**6. Compare the two `sequence` groups on `phq9_baseline` and `gad7_baseline`.**

How to do it in JASP:

1. Click *T-Tests* in the ribbon and choose *Independent Samples T-Test* under *Classical*.
2. Move `phq9_baseline` and `gad7_baseline` into *Dependent Variables*.
3. Move `sequence` into *Grouping Variable*.
4. Under *Additional Statistics*, tick *Descriptives* and *Effect size*.

**Table 3**

*Depression and Anxiety at Baseline by Sequence Group*

| Variable | audiobook_first *M* (*SD*) | music_first *M* (*SD*) | *t* | *p* | *d* |
|---|---|---|---|---|---|
| PHQ-9 | 6.77 (3.72) | 7.00 (3.35) | *t*(77) = −0.29 | .77 | −0.07 |
| GAD-7 | 7.15 (3.56) | 6.12 (2.95) | *t*(77) = 1.40 | .17 | 0.31 |

*Note.* *d* = Cohen's *d*.

The groups are alike on depression. The music_first group is about one point less anxious, which is not significant but is a small effect (*d* = 0.31).

## Step 2: Test

**7. Use a one-way ANOVA to test whether the `sequence` groups differ in `mdbf_gs_period1`.**

How to do it in JASP:

1. The ANOVA table appears as soon as the dependent variable and the fixed factor are in place (question 4).
2. Read the row for `sequence`: *F*, its two degrees of freedom (the `sequence` row and the `Residuals` row) and *p*.

The groups differ, *F*(1, 77) = 7.28, *p* = .009.

**8. Split the total sum of squares into the percentage explained by `sequence` and the percentage left unexplained.**

How to do it:

1. Add the *Sum of Squares* of the `sequence` row and the `Residuals` row to get the total.
2. Divide each sum of squares by the total.

**Table 4**

*One-Way ANOVA of MDBF Good Mood After Period 1 by Sequence Group*

| Source | *SS* | *df* | *MS* | *F* | *p* | % of total *SS* |
|---|---|---|---|---|---|---|
| Sequence | 137.7 | 1 | 137.7 | 7.28 | .009 | 137.7 / 1593.9 = 8.6% |
| Residual | 1456.2 | 77 | 18.9 | | | 1456.2 / 1593.9 = 91.4% |
| Total | 1593.9 | 78 | | | | 100% |

*Note.* *SS* = sum of squares; *MS* = mean square.

The group explains 8.6% of the variance in mood. The other 91.4% is unexplained: patients in the same group differ a lot.

**9. Run the analysis again as an ANCOVA with `phq9_baseline` and `gad7_baseline` as covariates.**

How to do it in JASP:

1. Click *ANOVA* in the ribbon and choose *ANCOVA* under *Classical*.
2. Move `mdbf_gs_period1` into *Dependent Variable*.
3. Move `sequence` into *Fixed Factors*.
4. Move `phq9_baseline` and `gad7_baseline` into *Covariates*.
5. Keep *Sum of squares* at *Type III* (the default, under *Model*).

Keep this analysis open for questions 10 to 16.

**Table 5**

*ANCOVA of MDBF Good Mood After Period 1 With Depression and Anxiety as Covariates*

| Source | *SS* | *df* | *MS* | *F* | *p* | η²<sub>p</sub> |
|---|---|---|---|---|---|---|
| Sequence | 111.2 | 1 | 111.2 | 6.77 | .011 | .083 |
| PHQ-9 at baseline | 55.7 | 1 | 55.7 | 3.39 | .070 | .043 |
| GAD-7 at baseline | 40.4 | 1 | 40.4 | 2.46 | .121 | .032 |
| Residual | 1232.5 | 75 | 16.4 | | | |

*Note.* Type III sums of squares. η²<sub>p</sub> = partial eta squared (question 14).

The groups still differ, *F*(1, 75) = 6.77, *p* = .011.

**10. Split the total sum of squares into the percentage each term explains and the percentage left unexplained.**

How to do it:

1. Take the total from the ANOVA table in question 8: 1593.9. Both analyses use the same 79 patients, so the total is the same.
2. Add the *Sum of Squares* of all four rows of the ANCOVA, using the unrounded values from JASP: 1439.9. The gap, 1593.9 − 1439.9 = 154.0, belongs to no row.
3. Divide each sum of squares by 1593.9.

**Table 6**

*Split of the Total Sum of Squares in the ANCOVA*

| Source | *SS* | % of total *SS* |
|---|---|---|
| Sequence | 111.2 | 7.0% |
| PHQ-9 at baseline | 55.7 | 3.5% |
| GAD-7 at baseline | 40.4 | 2.5% |
| Shared by the terms (in no row) | 154.0 | 9.7% |
| Residual | 1232.5 | 77.3% |
| Total | 1593.9 | 100% |

*Note.* Type III sums of squares.

Together the model explains 22.7% of the variance in mood, against 8.6% for the ANOVA. Each row only holds the part of the variance that this term explains on its own; the 9.7% that the terms explain jointly appears in no row.

**11. Compare the residual mean square of the ANCOVA with that of the ANOVA.**

How to do it:

1. Read the *Mean Square* of the `Residuals` row in both tables, or divide the residual sum of squares by its *df*.

ANOVA: 1456.2 / 77 = 18.9. ANCOVA: 1232.5 / 75 = 16.4. The unexplained variance per degree of freedom is 13% smaller with the covariates.

**12. What are the adjusted group means?**

How to do it in JASP:

1. In the same ANCOVA, open *Marginal Means*.
2. Move `sequence` to the right.
3. To see the raw means next to them, tick *Descriptive statistics* under *Display*.

**Table 7**

*Raw and Adjusted Mean MDBF Good Mood After Period 1*

| Group | Raw *M* | Adjusted *M* | 95% CI of adjusted *M* |
|---|---|---|---|
| audiobook_first | 30.38 | 30.49 | [29.18, 31.80] |
| music_first | 33.02 | 32.92 | [31.63, 34.21] |

*Note.* Adjusted means are the model's prediction for each group at the mean PHQ-9 (6.89) and mean GAD-7 (6.63) of the 79 patients.

The adjusted difference is 2.43 points, a little smaller than the raw 2.64.

**13. Plot the adjusted group means with 95% confidence intervals.**

How to do it in JASP:

1. The *Descriptives Plots* section of the ANCOVA shows the raw means, so use a regression with the same variables instead.
2. Click *Regression* in the ribbon and choose *Linear Regression*.
3. Move `mdbf_gs_period1` into *Dependent Variable*, `phq9_baseline` and `gad7_baseline` into *Covariates*, and `sequence` into *Factors*.
4. Open *Plots* and tick *Marginal effects plots* under *Other Plots*, with *Confidence intervals* at 95%.
5. The plot for `sequence` shows the adjusted means with the same intervals as the *Marginal Means* table from question 12 (Figure 2B).

**Figure 2**

*Raw and Adjusted Mean MDBF Good Mood After Period 1*

![Two panels: raw means from the ANOVA, 30.4 and 33.0, and adjusted means from the ANCOVA, 30.5 and 32.9, with slightly overlapping 95% confidence intervals in both panels](figures/week08_fig2_raw_vs_adjusted.png)

*Note.* Points show means and error bars show 95% confidence intervals. A = raw means from the one-way ANOVA; B = adjusted means from the ANCOVA with both covariates.

The adjusted means sit a little closer together than the raw means.

**14. Compare the F, p value and effect size of `sequence` in the ANCOVA with those in the ANOVA.**

How to do it in JASP:

1. In both the ANOVA and the ANCOVA, under *Display*, tick *Estimates of effect size*.
2. Tick *partial η²*.

ANOVA: *F*(1, 77) = 7.28, *p* = .009, η²<sub>p</sub> = .086. ANCOVA: *F*(1, 75) = 6.77, *p* = .011, η²<sub>p</sub> = .083.

With the covariates, *F* falls a little, *p* rises a little and the effect size barely changes. The covariates make the residual mean square smaller, but they also make the group difference smaller (2.64 to 2.43 points).

## Step 3: Check

**15. What are the assumptions of an ANCOVA?**

- **Independence.** Each patient belongs to one group and gives one score.
- **Normality.** The residuals are roughly normally distributed.
- **Equal variances.** The residuals spread equally in both groups.
- **Linearity.** Each covariate is related to the outcome in a straight line.
- **Homogeneity of regression slopes.** That line has the same slope in both groups (no group × covariate interaction).
- **Covariates independent of the factor.** The group cannot have changed the covariates.

**16. Check whether each assumption holds in your data.**

How to do it in JASP:

1. Independence cannot be tested. Think about the design: does each patient appear once, in one group?
2. In the same ANCOVA, open *Assumption Checks*. Tick *Q-Q plot residuals* for normality and *Homogeneity tests* for Levene's test.
3. For a test of normality, open *Export*, tick *Append residuals to data* and give the column a name. Then run *Descriptive Statistics* on that column and tick *Shapiro-Wilk test* under *Distribution*.
4. For linearity and slopes, open *Descriptives Plots*. JASP lists the covariates under *Factors* too. Move `phq9_baseline` into *Horizontal Axis* and `sequence` into *Separate Lines*, and keep *Error bars* ticked at 95%. Because a covariate is on the horizontal axis, JASP draws a scatterplot with one regression line and one confidence band per group instead of means. Repeat with `gad7_baseline`.
5. To test the slopes, open *Model*. In *Components*, select `sequence` and `phq9_baseline` together (Ctrl-click, or Cmd-click on a Mac) and move them to *Model Terms*, which adds the interaction `sequence ✻ phq9_baseline` next to the main effects already there. Do the same with `gad7_baseline`, so that both interaction terms are in the model at the same time. Read the *p* of the two interaction rows in the ANCOVA table, then remove both again.
6. For independence of the covariates, look at when they were measured and at your t-tests from question 6.

Results:

- **Independence: holds** by design. Every patient gives one mood score after period 1.
- **Normality: holds.** The Q-Q plot follows the line, and the Shapiro-Wilk test on the residuals finds no departure, *W* = .99, *p* = .83.
- **Equal variances: holds.** Levene's test, *F*(1, 77) = 1.34, *p* = .25.
- **Linearity: holds.** The clouds in Figure 3 show no curve.
- **Homogeneity of regression slopes: holds by the test.** Group × PHQ-9, *p* = .90; group × GAD-7, *p* = .21. The GAD-7 slope is flatter in the music_first group (Figure 3B), but the confidence bands overlap widely.
- **Covariates independent of the factor: holds.** Both were measured at baseline, before any listening, and the groups do not differ significantly on them (question 6).

**Figure 3**

*MDBF Good Mood After Period 1 Against Depression and Anxiety at Baseline, by Sequence Group*

![Two scatterplots of mood against PHQ-9 and GAD-7 with a falling regression line per group; the music first line lies above the audiobook first line and is flatter, especially for GAD-7](figures/week08_fig3_slopes_by_group.png)

*Note.* Lines show the regression of mood on the covariate within each group and shaded bands show their 95% confidence intervals. Filled circles and solid line = music_first; open squares and dashed line = audiobook_first. A = PHQ-9; B = GAD-7. Points are jittered slightly.

## Step 4: Investigate

**17. Run the ANCOVA with `phq9_baseline` as the only covariate.**

How to do it in JASP:

1. Duplicate the ANCOVA (click the arrow next to its title in the output and choose *Duplicate*), or start a new one as in question 9.
2. Move `gad7_baseline` out of *Covariates*, so that only `phq9_baseline` is left.
3. Under *Display*, make sure *Estimates of effect size* and *partial η²* are ticked.

Sequence, *F*(1, 76) = 8.85, *p* = .004, η²<sub>p</sub> = .104. PHQ-9, *F*(1, 76) = 10.94, *p* = .001. Residual mean square 16.7.

**18. Run the ANCOVA with `gad7_baseline` as the only covariate.**

How to do it in JASP:

1. Duplicate the ANCOVA again and keep only `gad7_baseline` in *Covariates*.
2. Under *Display*, make sure *Estimates of effect size* and *partial η²* are ticked, as in question 17.

Sequence, *F*(1, 76) = 5.38, *p* = .023, η²<sub>p</sub> = .066. GAD-7, *F*(1, 76) = 9.91, *p* = .002. Residual mean square 17.0.

**19. Compare the F, p value and effect size of `sequence` in these two ANCOVAs with your earlier results.**

How to do it:

1. Collect the `sequence` row of all four analyses in one table.
2. For the size of the difference in points, open *Marginal Means* in each ANCOVA and subtract the two adjusted means.

**Table 8**

*The Sequence Effect With Different Covariates*

| Covariates | *F* | *p* | η²<sub>p</sub> | Residual *MS* | Difference |
|---|---|---|---|---|---|
| None (ANOVA) | *F*(1, 77) = 7.28 | .009 | .086 | 18.9 | 2.64 |
| PHQ-9 only | *F*(1, 76) = 8.85 | .004 | .104 | 16.7 | 2.74 |
| GAD-7 only | *F*(1, 76) = 5.38 | .023 | .066 | 17.0 | 2.18 |
| PHQ-9 and GAD-7 | *F*(1, 75) = 6.77 | .011 | .083 | 16.4 | 2.43 |

*Note.* All four analyses use the same 79 patients. *MS* = mean square. Difference = music_first minus audiobook_first in MDBF points (adjusted means in the ANCOVAs).

**Figure 4**

*Difference in MDBF Good Mood Between the Sequence Groups With Different Covariates*

![Four estimates of the music first minus audiobook first difference with 95% confidence intervals: 2.64 without covariates, 2.74 with PHQ-9, 2.18 with GAD-7 and 2.43 with both, all intervals above zero](figures/week08_fig4_difference_by_model.png)

*Note.* Points show the difference between the (adjusted) group means and error bars show 95% confidence intervals. The dashed line marks no difference.

PHQ-9 alone makes the test of `sequence` stronger: it shrinks the residual mean square and leaves the difference almost unchanged. GAD-7 alone shrinks the residual mean square almost as much but makes the test weaker, because it pulls the difference down from 2.64 to 2.18: the music_first group was a little less anxious to begin with.

**20. Compare the F of each covariate in its single-covariate ANCOVA with its F in the ANCOVA with both covariates.**

How to do it:

1. Read the covariate rows of the three ANCOVAs.

**Table 9**

*Each Covariate Alone and Together*

| Covariate | Alone | With the other covariate |
|---|---|---|
| PHQ-9 | *SS* = 183.3, *F*(1, 76) = 10.94, *p* = .001 | *SS* = 55.7, *F*(1, 75) = 3.39, *p* = .070 |
| GAD-7 | *SS* = 167.9, *F*(1, 76) = 9.91, *p* = .002 | *SS* = 40.4, *F*(1, 75) = 2.46, *p* = .121 |

*Note.* *SS* = Type III sum of squares.

Each covariate is a strong predictor of mood on its own and loses most of its sum of squares and its significance when the other one is in the model.

## Discuss

**1. How do you interpret your results?**

After period 1, patients who had just had music report better mood than patients who had just had audiobooks, by 2.64 points (*F*(1, 77) = 7.28, *p* = .009). Depression and anxiety explain a good share of the differences between patients, but the group difference stays (adjusted 2.43 points, *F*(1, 75) = 6.77, *p* = .011). The test does not get stronger with both covariates, because the music_first group was by chance a little less anxious, so the covariates shrink the group difference as well as the residual mean square.

**2. Can you see the test result for `sequence` in your plot of the adjusted group means?**

Only roughly. In Figure 2B the two intervals overlap a little (31.63 to 31.80), yet the test is significant, *p* = .011. As last week, the plot is a guide, not a test: two intervals can overlap slightly while the difference between the means is significant. The interval of the difference itself, 0.57 to 4.29 points (Figure 4), does not include zero.

**3. Why does a smaller residual mean square make the test of `sequence` more powerful?**

*F* is the mean square of `sequence` divided by the residual mean square. If the covariates explain part of the differences between patients, the denominator shrinks, so the same group difference gives a larger *F* and a smaller *p*. In your output, PHQ-9 alone cut the residual mean square from 18.9 to 16.7 and *F* rose from 7.28 to 8.85.

**4. What are the adjusted group means adjusted for?**

For the covariates, depression and anxiety. They are the mean mood the model predicts for each group if both groups had the same depression and anxiety scores, namely the average of the 79 patients (PHQ-9 6.89, GAD-7 6.63). Because the music_first group was a little less anxious, its adjusted mean moves down (33.02 to 32.92) and that of the audiobook_first group moves up (30.38 to 30.49).

**5. What does the sum of squares of each covariate measure in the ANCOVA with both covariates?**

The part of the variance in mood that this covariate explains on its own, over and above `sequence` and the other covariate (Type III). PHQ-9 and GAD-7 correlate .56, so much of what they explain they explain together. That joint part, together with what overlaps with `sequence`, appears in no row: it is the 154.0 that was missing in question 10. This is why each covariate looks weak in the joint model but strong alone (question 20).

**6. Why use depression and anxiety measured at baseline, and not at period 1?**

A covariate must not be changed by the factor. Baseline was measured before any listening, so the groups cannot have caused differences in it. Depression after period 1 is itself an outcome of the listening (the music_first group had lower PHQ-9 after period 1, 4.78 against 7.46). Using it as a covariate would remove part of the very music effect you want to test.

**7. When does adding a covariate not help?**

- When it is unrelated to the outcome. It explains nothing, but still costs one residual degree of freedom, so the residual mean square stays the same or rises.
- When it repeats a covariate already in the model. Adding GAD-7 to PHQ-9 lowered the residual mean square only from 16.7 to 16.4.
- When the groups differ on it. Part of the group difference is then given to the covariate, as with GAD-7 alone, where *F* fell from 7.28 to 5.38.
- When the factor has changed it (Discuss question 6).
