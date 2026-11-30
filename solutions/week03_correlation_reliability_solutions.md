# Solutions: Week 3: Correlation

Data: `cleaned/clinical_wide_by_session.csv` (main part) and `cleaned/tapping_wide_by_session.csv` (extension). All correlations use pairwise deletion, as in JASP.

## The question

1. > Do patients with more non-motor symptoms sleep less?

   Yes, a little. All single-night correlations are negative (-.17 to -.39), and the more reliable mean of the first three nights gives r = -.30 (p = .007, n = 79), a moderate association. Single nights are noisy, so they understate the link and vary from night to night. This is a correlation, so it shows that the two go together, not that one causes the other.

## Before you start

1. > Sleep was asked at every visit: "how many hours did you sleep last night?" How well do you think one night of sleep represents how someone usually sleeps? Think of your own last week.

   Not very well. Sleep varies from night to night (a late evening, a noisy night, a bad night before an appointment), so one night is a noisy sample of someone's usual sleep. Most students will see their own week varies by an hour or more. Seven nights would tell you much more than one. This sets up the idea of reliability: a measure that is mostly noise cannot correlate strongly with anything.

## Open in JASP

1. > Look up `nmsquest_total` and the four `sleep_` columns in `data_dictionary.csv`.

   - `nmsquest_total`: total number of non-motor symptoms on the NMS-Quest at baseline (higher = more symptoms).
   - `sleep_baseline`, `sleep_period1`, `sleep_period2`, `sleep_followup`: hours slept the night before each of the four visits.

## What to look at

1. > Does `nmsquest_total` correlate with sleep? Correlate it with each of the four sleep nights separately. Look at the scatterplots, with a regression line and its confidence band, not only the numbers.

   The correlations are all negative (more symptoms, less sleep), but only one night is clearly significant:

   | Sleep night | Pearson r | p | n | Spearman rho |
   |---|---|---|---|---|
   | baseline night | -.17 | .14 | 80 | -.12 |
   | period 1 night | -.17 | .14 | 79 | -.16 |
   | period 2 night | -.39 | < .001 | 80 | -.35 |
   | follow-up night | -.17 | .15 | 72 | -.15 |

   The scatterplots should show a weak downward slope for baseline, period 1 and follow-up, with a wide confidence band that could still contain a flat line. Period 2 shows a clearer downward slope with a narrower band. The numbers alone hide how scattered the points are.

2. > Do the four sleep nights correlate with each other? How strongly?

   Yes, moderately. All six pairs are positive and significant (n = 71 to 80):

   | Pair | Pearson r | n |
   |---|---|---|
   | baseline with period 1 | .34 | 79 |
   | baseline with period 2 | .39 | 80 |
   | baseline with follow-up | .51 | 72 |
   | period 1 with period 2 | .51 | 79 |
   | period 1 with follow-up | .43 | 71 |
   | period 2 with follow-up | .59 | 72 |

   The mean of the six correlations is about .46. One night therefore shares only about 20 percent of its variance with another night (.46 squared is about .21).

3. > If you can, compute each patient's mean of the first three nights. Does it correlate with `nmsquest_total`? Why only the first three nights?

   - Correlation: yes. Mean of the first three nights with `nmsquest_total`: r = -.30, p = .007, n = 79, Spearman rho = -.26. This is stronger than two of the three single nights it is made from (-.17 and -.17), and weaker than the lucky period 2 night (-.39).
   - Why only three: the follow-up night has the most missing values. Patients with a sleep value per night (out of 80): baseline 80, period 1 79, period 2 80, follow-up 72, so follow-up is missing for 8 patients. A mean over all four nights written as `(a + b + c + d) / 4` is missing whenever any night is missing, so it drops to n = 71 patients (r = -.27, p = .02, rho = -.25). The first three nights keep n = 79, so we lose only one patient and the sample stays almost the same as for the single nights.

4. > Do `phq9_baseline`, `gad7_baseline` and `nmsquest_total` correlate with each other?

   | Pair | Pearson r | p | n |
   |---|---|---|---|
   | PHQ-9 with GAD-7 | .56 | < .001 | 79 |
   | NMS-Quest with PHQ-9 | .42 | < .001 | 79 |
   | NMS-Quest with GAD-7 | .12 | .29 | 80 |

   One patient (sub-041) has no PHQ-9 in `cleaned`, so the PHQ-9 pairs have n = 79.

5. > Compare Pearson's r, Spearman's rho and Kendall's tau. Do they differ?

   They tell the same story, but the sizes differ. Pearson's r is largest, then Spearman's rho, then Kendall's tau (smaller in absolute value by construction). The conclusions (which correlations are significant) do not change.

   | Pair | Pearson r | Spearman rho | Kendall tau |
   |---|---|---|---|
   | NMS-Quest and sleep, baseline night | -.17 | -.12 | -.09 |
   | NMS-Quest and sleep, period 1 night | -.17 | -.16 | -.11 |
   | NMS-Quest and sleep, period 2 night | -.39 | -.35 | -.26 |
   | NMS-Quest and sleep, follow-up night | -.17 | -.15 | -.10 |
   | NMS-Quest and mean of first three nights | -.30 | -.26 | -.18 |
   | PHQ-9 and GAD-7 | .56 | .57 | .42 |
   | NMS-Quest and PHQ-9 | .42 | .42 | .30 |
   | NMS-Quest and GAD-7 | .12 | .10 | .07 |

   Note that the baseline, period 1 and follow-up sleep correlations are not significant with any of the three coefficients. The questionnaire correlations are almost identical for r and rho.

## Discuss

1. > How do you interpret the four single-night correlations? Are they the same every night?

   - Direction: all four are negative, so patients with more non-motor symptoms tend to report less sleep.
   - Size: not the same every night. Baseline, period 1 and follow-up are small (about -.17) and not significant. Period 2 is moderate (-.39) and significant.
   - Interpretation: the true relationship is the same every night, so the differences are mostly noise. Each night is a noisy sample of habitual sleep, and period 2 happened to be noisy in the helpful direction. A student who only looked at that night would report a significant result and miss that the other nights do not, which is a forking path.

2. > What do the correlations between the sleep nights tell you about one night of sleep as a measure of someone's usual sleep?

   The nights correlate only about .34 to .59 (mean about .46). If one night were a good measure of usual sleep, the nights would correlate close to 1. So one night is a rather unreliable measure of usual sleep: roughly half of what it measures is night-to-night noise. This is the reliability of a single night.

3. > How do you interpret the result for the mean of several nights, compared with the single nights?

   The mean of three nights (r = -.30, p = .007) is stronger than the typical single night (-.17) and does not depend on one lucky night. Averaging cancels part of the random noise, so the mean is more reliable and shows more of the true relationship. It is also less extreme than the best single night (-.39), which was partly luck. So: more reliable measure, more honest estimate.

4. > How do you interpret the pattern of correlations between depression, anxiety and non-motor symptoms?

   Non-motor symptoms go with depression (r = .42) but not clearly with anxiety (r = .12, p = .29). Depression and anxiety correlate with each other (r = .56). Part of the link between NMS and depression is shared content (fatigue, sleep, apathy appear on both questionnaires). PHQ-9 and GAD-7 correlate because they share a general distress factor. A correlation matrix shows association only, not the reason for it.

5. > When would you choose Spearman's rho or Kendall's tau instead of Pearson's r? Which kind of variables does each need?

   - Pearson's r needs metric variables (interval or ratio) and a roughly linear relationship. It is sensitive to outliers and skewed data.
   - Spearman's rho and Kendall's tau use ranks. Choose them for ordinal variables, skewed distributions, outliers or a monotonic but non-linear relationship.
   - Kendall's tau copes better with small samples and many tied values (such as questionnaire scores). Its values are always smaller than rho, which is a property of the calculation and not a weaker relationship, so tau and rho cannot be compared directly.

6. > Is this week's question answered with a correlational or an experimental design? What can you conclude about cause and effect, and what not?

   Correlational: nothing was manipulated, we only measured both variables. We can conclude that non-motor symptoms and sleep are associated (more symptoms, less reported sleep). We cannot conclude that non-motor symptoms cause shorter sleep, that short sleep causes more symptoms, or that a third variable such as disease severity drives both.

## If you finish early

1. > A colleague used only the baseline night to answer this week's question. What would you tell them?

   One night is a weak measure of habitual sleep: in this sample the nights correlate only .34 to .59 with each other. The baseline night gives r = -.17, p = .14, which looks like "no relationship". That null result may reflect attenuation by unreliability, not an absence of a relationship. I would tell them to average several nights, or to report a corrected estimate, before concluding that there is no relationship. Their conclusion also depends on which night they picked: with the period 2 night they would have found r = -.39 and called it significant.

2. > Then open `pd-music-crossover/derivatives/jasp-ready/cleaned/tapping_wide_by_session.csv`. Does `updrs3_baseline` correlate with `tap_sd_90bpm_baseline` (both are in `data_dictionary.csv`)? What about `disease_duration_years` and `moca_total`? How strong are these correlations compared with the sleep correlations, and how do you interpret the difference?

   | Correlation with `tap_sd_90bpm_baseline` | Pearson r | p | n | Spearman rho | Kendall tau |
   |---|---|---|---|---|---|
   | `updrs3_baseline` | .71 | < .001 | 80 | .61 | .45 |
   | `disease_duration_years` | .65 | < .001 | 80 | .57 | .41 |
   | `moca_total` | -.16 | .16 | 80 | -.03 | -.03 |

   - Yes, `updrs3_baseline` correlates strongly with tapping variability (r = .71), and so does disease duration (r = .65). MoCA does not (r = -.16, p = .16).
   - Compared with sleep: much stronger (.65 to .71 versus about -.17 to -.39).
   - Interpretation: both tapping variability and UPDRS-III are averaged over many observations (35 taps per block, many UPDRS items), so each is far more reliable than one night of self-reported sleep. Both also reflect the same underlying motor severity. Reliable measures let a strong relationship show. Pearson is higher than Spearman because a few severely affected patients sit far out on both variables, which the scatterplot shows. Cognition (MoCA) is unrelated to tapping variability here.
