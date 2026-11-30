# Solutions: Week 4: Paired and independent t-tests

Data: `clinical_wide_by_condition.csv` and `clinical_wide_by_session.csv` (both in `pd-music-crossover/derivatives/jasp-ready/cleaned/`).

## The question

1. > Does music listening improve motor symptoms (MDS-UPDRS Part III) more than audiobook listening?

   Yes, in the paired analysis: UPDRS-III is 2.19 points lower after music than after audiobooks (95% CI -3.30 to -1.08, t(79) = -3.91, p < .001, dz = -0.44), a small-to-medium effect. A two-group analysis of period 1 alone would have missed it (difference +0.15, p = .95), because between-patient differences swamp a 2-point effect. The crossover design, which compares each patient with themselves, is what makes the effect visible. Music is not better on everything: anxiety (GAD-7) is higher after music than after audiobooks.

## Before you start

1. > Imagine two ways of running this study. In the first, every patient gets both music and audiobooks. In the second, half the patients only get music and the other half only get audiobooks. Which one would you trust more with 80 patients, and why?

   The first design (everyone gets both), because each patient is their own control.
   - Patients differ a lot from each other in motor symptoms (UPDRS SD about 11.7), far more than music could change a score (about 2 points). In the second design this between-patient noise sits inside the comparison. In the first design it cancels out, because we compare each patient with themselves.
   - So the first design has much more power with the same 80 patients. The second design would need many more patients for the same power.
   - The first design needs care: order and carryover could matter, which is why half the patients start with music and half with audiobooks (sequence is counterbalanced). The second design relies on random assignment to make the groups comparable.

## What to look at

1. > Compare `updrs3_music` with `updrs3_audiobook` within the same patients (paired t-test). How big is the difference, and how big is the effect? Plot the means of both conditions with error bars.

   - Difference (music minus audiobook): -2.19 points (music 29.35, audiobook 31.54). 95% CI of the difference: -3.30 to -1.08.
   - Test: t(79) = -3.91, p < .001 (p = .0002).
   - Effect size: dz = -0.44 (mean difference divided by the SD of the differences, 5.00), a small-to-medium effect.
   - Plot: two means, 29.35 for music and 31.54 for audiobook. Error bars (SE about 1.30 and 1.32, or SD about 11.7 and 11.8) overlap almost completely, because they show between-patient spread. The paired test is significant anyway, because it looks at within-patient differences (SE of the difference only 0.56). In JASP, tick descriptives plots with the CI of the difference, or plot the differences, to show this honestly.

2. > Now pretend you ran an ordinary two-group trial and stopped after the first period. In `clinical_wide_by_session.csv`, compare `updrs3_period1` between the two `sequence` groups (independent t-test).

   | Analysis | Table | Difference (music minus audiobook) | Test | p |
   |---|---|---|---|---|
   | Independent t-test, `updrs3_period1` by `sequence` | `clinical_wide_by_session.csv` | +0.15 (music_first 31.10, audiobook_first 30.95), n = 40 per group | t(78) = 0.06, d = 0.01 | .95 |

   JASP lists `audiobook_first` first, so check the sign of the difference in the output (audiobook_first minus music_first would be -0.15).

3. > Do the two analyses agree? Compare the estimated difference, its standard error and the p value.

   | | Paired (all 80, both periods) | Independent (period 1 only) |
   |---|---|---|
   | Estimated difference | -2.19 | +0.15 |
   | Standard error | 0.56 | 2.53 |
   | p | < .001 | .95 |

   - They do not agree. The paired analysis finds a clear effect in the expected direction. The independent analysis finds nothing, and its point estimate is even on the wrong side of zero.
   - The standard error of the independent test is more than four times larger. With an SE of about 2.5 points, a true effect of 2.2 points can easily vanish.

4. > Do `updrs3_music` and `updrs3_audiobook` correlate? How strongly?

   Yes, very strongly: r = .91. Patients with high UPDRS scores after music also have high scores after audiobooks. Most of the variation in UPDRS is between patients, and the paired test removes it.

5. > Repeat the paired test for `mdbf_gs` (good mood), `phq9` (depression) and `gad7` (anxiety). Which direction does each effect go?

   Paired, n = 80 each.

   | Outcome | Music mean | Audiobook mean | Difference | SE of difference | dz | p | Direction |
   |---|---|---|---|---|---|---|---|
   | MDBF good mood (`mdbf_gs`, higher = better) | 33.0 | 31.0 | +2.00 | 0.47 | 0.47 | < .001 | Music better |
   | PHQ-9 (depression, lower = better) | 5.39 | 6.31 | -0.93 | 0.34 | -0.30 | .008 | Music better |
   | GAD-7 (anxiety, lower = better) | 5.71 | 4.34 | +1.38 | 0.31 | 0.50 | < .001 | Audiobook better |

   Mood and depression favour music. Anxiety goes the other way: it is higher after music than after audiobooks.

6. > What are the assumptions of the paired t-test? Are they met? What do you do if they are violated?

   - Assumptions:
     - The pairs are independent of each other (one pair per patient, patients do not influence each other).
     - The differences (music minus audiobook) are approximately normally distributed. It is about the differences, not the raw scores.
     - The scores are on an interval scale (the outcome is measured on a numeric scale).
   - How to check: Shapiro-Wilk test and a Q-Q plot of the differences (in JASP, tick them under Assumption Checks of the paired t-test).
   - Are they met?
     - Independence: yes, each patient contributes one pair and was tested separately.
     - Normality of the differences (Shapiro-Wilk): UPDRS p = .44, PHQ-9 p = .46, GAD-7 p = .08, so no sign of a problem. Good mood p = .03 (slight right skew, 0.6). In the Q-Q plots, the points follow the line closely for UPDRS, PHQ-9 and GAD-7, with a slight bend in the upper tail for good mood.
     - With n = 80 the t-test is robust to such mild deviations.
   - If violated: use the Wilcoxon signed-rank test (tick it in JASP). Here it agrees with the t-test for every outcome: UPDRS p < .001, and all p < .01.

7. > What are the assumptions of the independent t-test, and how do you check them? What do you do if one is violated?

   - Assumptions:
     - Observations are independent, within and between groups (each patient appears once, in one group only).
     - The outcome is approximately normal within each group.
     - The two groups have equal variances (for Student's t-test).
   - How to check: independence comes from the design. Normality: Shapiro-Wilk and Q-Q plot per group. Equal variances: Levene's test (and compare the SDs).
   - Are they met (UPDRS period 1, music_first versus audiobook_first, n = 40 each)?
     - Independence: yes, in period 1 every patient is in one group only.
     - Normality: Shapiro-Wilk p = .03 for audiobook_first and p = .07 for music_first. One is borderline significant, but with 40 per group the t-test tolerates it, and the Q-Q plots show only mild deviations.
     - Equal variances: Levene's test p = .14 (SDs 12.6 and 9.8). No clear evidence of unequal variances, although the SDs differ somewhat.
   - If violated:
     - Unequal variances: use Welch's t-test. Here Welch gives t(73.7) = 0.06, p = .95, the same conclusion.
     - Non-normality: use the Mann-Whitney U test. Here p = .82, the same conclusion.
     - Non-independence: neither test is valid, a different model is needed (for example the paired test or a mixed model).

## Discuss

1. > Write down the null hypothesis (H0) for the paired test. What does the p value tell you about H0, and what does it not tell you?

   - H0: the mean within-patient difference between music and audiobook UPDRS is zero (mean of music minus audiobook = 0).
   - p (< .001) is the probability of a difference at least this large (or larger) if H0 were true.
   - It is not the probability that H0 is true. It also says nothing about the size or importance of the effect, or whether the effect would replicate.

2. > How do you interpret the difference between the paired and the independent analysis? How does the correlation you found fit in?

   - Same patients, same effect, but one analysis compares each patient with themselves and the other compares different people. Between-person differences in UPDRS (about 11 points SD) dwarf the 2.2-point music effect.
   - The correlation of r = .91 is the link. The SD of the within-patient differences is 5.00, much smaller than the SD of the scores (about 11.7), because music and audiobook scores are so alike within a patient. The paired test divides by the small SD of the differences, the independent test by the large SD of the scores. The higher the correlation, the bigger the gain from pairing.
   - The same logic applies to good mood. There the correlation is lower (r = .52), so pairing helps less: the period 1 independent test is also significant (difference 2.90, d = 0.65, p = .005). UPDRS is the clearest demonstration because between-person variation is huge (r = .91).

3. > What does Cohen's d mean in the paired test? Is the effect small, medium or large? Is d the same as in the independent test?

   - In a paired test, dz is the mean difference divided by the SD of the differences: dz = -0.44, i.e. the average patient scores 0.44 SDs of the differences lower after music. By the usual benchmarks (0.2 small, 0.5 medium, 0.8 large) this is a small-to-medium effect.
   - No, it is not the same as in the independent test (d = 0.01). dz depends on the correlation between conditions and is not comparable with d from an independent test, which divides by the pooled SD of the scores. Report which one you used.

4. > What is statistical power? Which of your two analyses had more power, and why? What would happen to the power of each with 20 patients instead of 80?

   - Power is the probability of finding a significant effect when a real effect exists (1 minus the Type II error rate).
   - The paired analysis had far more power: the same 2.2 points are compared against the small SD of the differences, not the large SD between patients. The paired design removes the between-patient variance.
   - With the observed effect, the paired test has power of about .97 with 80 patients and .46 with 20. The independent comparison of the same 2.2 points (d about 0.19) has power of about .14 with 40 per group and .07 with 10 per group.
   - Power rises with sample size and effect size and falls with variance. Both analyses lose power with fewer patients, but the independent one starts so low that it has almost nothing left.

5. > What would a Type I error be in this study? And a Type II error?

   - Type I error: concluding that music improves motor symptoms when it does not (a false positive).
   - Type II error: missing a real effect (a false negative), as the period 1 independent test does here.

6. > Do all outcomes favour music? How do you interpret any that do not?

   No. Anxiety (GAD-7) is higher after music (5.71) than after audiobooks (4.34), difference +1.38, dz = 0.50, p < .001.
   - It is a finding, not a failure: the "control" condition is an active intervention. Audiobooks reduce anxiety (audiobook vs baseline -2.29, dz = -0.80, p < .001), music much less (-0.91).
   - Choosing the comparison condition determines what "the effect of music" means. Music is better than audiobooks on UPDRS, mood and depression, and worse on anxiety.

## If you finish early

1. > Back to week 2. Compare `phq9_baseline` between the patients who came back for follow-up and those who did not (`completed_followup`, independent t-test). How many patients are in each group? Are the assumptions met? If not, what do you do?

   - Groups: 8 dropouts (`no`) and 71 completers (`yes`) with a PHQ-9 baseline. JASP puts `no` first, so differences are dropouts minus completers.
   - Result: dropouts 10.0, completers 6.54, Student t(77) = 2.75, p = .007, Cohen's d = 1.03.
   - Assumptions:
     - Independence: yes, each patient is in one group.
     - Normality per group: Shapiro-Wilk p = .88 (dropouts) and p = .29 (completers). Fine, though with 8 patients the test has little power to detect anything.
     - Equal variances: SDs 4.1 (dropouts) and 3.3 (completers). Levene's test p = .43 does not flag it, but it has little power with 8 patients. The group sizes are very unequal (8 versus 71), which makes unequal variances matter more.
   - What to do: use Welch's t-test, which does not assume equal variances. It gives p = .05 (borderline). Mann-Whitney gives p = .02. The conclusion is that dropouts were more depressed at baseline, but eight dropouts are thin evidence and the result is less certain than Student's p = .007 suggests.
