# Solutions: Week 5: Regression

Data: `cleaned/clinical_wide_by_session.csv` (n = 79) and `as_collected/clinical_wide_by_session.csv` (n = 80), both in `pd-music-crossover/derivatives/jasp-ready/`.

## The question

1. > Does TMT-B time change with age, for patients with the same cognitive screening score (MoCA)? If so, by how much per year?

   Yes. At the same MoCA score, each extra year of age goes with about 1.5 s more on TMT-B (b = 1.46, 95% CI 0.51 to 2.41, p = .003, cleaned data). That is smaller than the 2.5 s per year without MoCA, because part of the age effect runs through lower MoCA scores in older patients. In the as_collected data one wrong age (sub-001, age 7) pulls the slope down to 0.94, so the data check matters.

## Before you start

1. > TMT-B is a timed test: patients connect numbers and letters in alternating order, and the time in seconds is recorded. What would you expect the distribution of a time like this to look like?

   Right-skewed. A time cannot go below zero and there is a floor of what is humanly possible (about 50 s here), but a few slow patients can take much longer, so there is a long tail to the right. In the cleaned data the mean is 110.7 s, the minimum 51.7 s and the maximum 217.8 s. A normal distribution would be symmetric and unbounded, so it is a poor description of a time.

## What to look at

1. > Is `tmt_b_baseline` normally distributed? How can you check?

   No, it is right-skewed (cleaned, n = 79).
   - Histogram: a long right tail.
   - Q-Q plot: the points curve upwards away from the line at the high end.
   - Descriptives: skewness 0.69.
   - Shapiro-Wilk: W = .95, p = .006, so normality is rejected.
   - After a log transformation, skewness is -0.05 and Shapiro-Wilk p = .32 (see item 8).

2. > Correlate `age` with `tmt_b_baseline`. Then run a simple linear regression of `tmt_b_baseline` on `age`. Note the slope and R squared. Plot TMT-B against age, with the regression line and its confidence band.

   - Correlation: r = .52 (p < .001).
   - Simple regression (cleaned): TMT-B = -59.6 + 2.52 x age. The age slope is 2.52 s per year, 95% CI 1.58 to 3.47, p < .001. R squared = .27. The intercept (-59.6, 95% CI -123.8 to 4.6) has no real meaning, because no patient is 0 years old.
   - Plot: a positive, fairly loose cloud with an upward line. The confidence band is narrowest near the mean age (about 67.5 years, predicted 110.6 s, band 103.2 to 118.1) and widens towards the ends (age 55: 79.1 s, band 65.1 to 93.1; age 80: 142.2 s, band 128.2 to 156.1). The band is for the line (the average patient of that age), not for individual patients, so most points lie outside it.

3. > Then add `moca_total`. What happens to the age slope?

   The age slope drops from 2.52 to 1.46 s per year (about 42% smaller) but stays significant (p = .003). R squared rises from .27 to .43.

4. > Look at the coefficients with their confidence intervals, the standardised coefficients and R squared.

   Cleaned, n = 79:

   | Model | b age (s/year) [95% CI] | p | b MoCA (s/point) [95% CI] | p | R2 |
   |---|---|---|---|---|---|
   | `tmt_b_baseline ~ age` | 2.52 [1.58, 3.47] | < .001 | | | .27 |
   | `tmt_b_baseline ~ age + moca_total` | 1.46 [0.51, 2.41] | .003 | -8.67 [-12.33, -5.01] | < .001 | .43 (adj .42) |

   - Full model: F(2, 76) = 29.2, p < .001. Intercept 239.1 (95% CI 100.8 to 377.4).
   - Standardised coefficients: age .30, MoCA -.46.
   - Correlations: age with TMT-B .52, MoCA with TMT-B -.60, age with MoCA -.47. Older patients tend to have lower MoCA scores, which is why the age slope shrinks when MoCA is added.

5. > Write down the regression equation of the model with age and MoCA. Use it to calculate the predicted TMT-B for a 60-year-old and for an 80-year-old, both with a MoCA of 26.

   - Equation: TMT-B = 239.1 + 1.46 x age - 8.67 x MoCA.
   - Age 60, MoCA 26: 239.1 + 1.46 x 60 - 8.67 x 26 = about 101 s.
   - Age 80, MoCA 26: about 130 s.
   - Twenty years of age add about 29 s at the same MoCA.

6. > Does the model fit all patients equally well? Does any single patient have a large influence on the result? How can you tell?

   Cleaned, two-predictor model:
   - Fit across patients: not perfectly equal. The residuals are roughly normal (Shapiro-Wilk p = .24), but their spread grows with the predicted value: slower patients are predicted less precisely than faster ones (residual SD about 27 s in the faster half of predictions, 31 s in the slower half; Breusch-Pagan p = .011). In the residuals versus predicted plot you see a mild funnel shape. Two patients have studentised residuals above 2: sub-012 (2.39, TMT-B 167 s) and sub-045 (2.28, TMT-B 218 s). Both were much slower than the model predicts.
   - Influence: no. The largest Cook's distance is 0.21 (sub-045, age 68, MoCA 21, TMT-B 217.8 s). Six patients are above the rough 4/n cut-off of .05, but all are far below 1. The largest leverage is 0.11, so no patient has an unusual combination of age and MoCA.
   - How you can tell: scatterplot and residuals versus predicted plot (shape and outliers), studentised residuals (large outcome surprises), leverage (unusual predictor values) and Cook's distance (combines both: how much the coefficients change if the patient is removed).

7. > Now run the same two-predictor model on the `as_collected` version of the table. Compare the age slope, its p value and R squared.

   As collected, n = 80:

   | Model | b age [95% CI] | p | b MoCA [95% CI] | p | R2 |
   |---|---|---|---|---|---|
   | `tmt_b_baseline ~ age` | 1.55 [0.80, 2.31] | < .001 | | | .18 |
   | `tmt_b_baseline ~ age + moca_total` | 0.94 [0.27, 1.62] | .007 | -9.72 [-13.14, -6.30] | < .001 | .42 (adj .40) |

   Cleaned versus as collected:

   | | Cleaned (n = 79) | As collected (n = 80) |
   |---|---|---|
   | Age slope, simple model | 2.52 | 1.55 |
   | R2, simple model | .27 | .18 |
   | Age slope with MoCA | 1.46 | 0.94 |
   | p of age slope with MoCA | .003 | .007 |
   | R2, two-predictor model | .43 | .42 |
   | Correlation age with TMT-B | .52 | .42 |

   - The age slope drops by about a third (1.46 to 0.94) and its p value gets larger but stays below .05.
   - R squared falls clearly in the simple model (.27 to .18) but hardly changes in the two-predictor model (.43 to .42).
   - The cause is sub-001 (age 7, MoCA 25, TMT-B 97 s). Largest Cook's distance in as_collected is 0.79 (sub-001) in the two-predictor model and 3.33 in the simple model. In the cleaned data the largest is 0.21. The largest leverage is 0.51 (cleaned: 0.11).

8. > If `tmt_b_baseline` is not normally distributed, what could you do about it? Try it, and rerun the two-predictor model. What changes?

   Transform it, most commonly with the natural log (`log(tmt_b_baseline)`, in JASP a computed column). Other options are a square root, a rank-based method, or a model that does not assume normality.
   - Log distribution (cleaned): skewness -0.05, Shapiro-Wilk p = .32. The histogram is now roughly symmetric.
   - Model `log(TMT-B) ~ age + MoCA` (cleaned): b_age = 0.014 (95% CI 0.006 to 0.023, p = .001), b_MoCA = -0.075 (95% CI -0.108 to -0.043, p < .001), intercept 5.65, R squared = .44 (adj .43).
   - What changes: the slopes are now on the log scale. Raw p values and R squared barely move. The Breusch-Pagan test no longer shows unequal spread (p = .78 versus .011 for the raw model).
   - The residuals of the raw model were already acceptable for normality (Shapiro-Wilk p = .24), so the conclusions do not change. The transformation mainly makes the variable itself and the residual spread behave.

## Discuss

1. > What does the correlation between age and TMT-B tell you, and what does the regression tell you? Which one lets you predict a patient's score?

   r = .52 between age and TMT-B. The correlation is symmetric and unit-free: it says how strongly the two go together. The regression has a direction (age predicts TMT-B) and gives a slope in seconds per year. The regression lets you predict a patient's score, using the equation TMT-B = -59.6 + 2.52 x age.

2. > In plain words, what does the age slope mean in the model with MoCA? How is it different from the slope without MoCA?

   With MoCA in the model: two patients with the same MoCA score who differ by one year of age differ on average by 1.5 s on TMT-B. Without MoCA, the age slope (2.5 s) also carries the part of the age effect that runs through lower MoCA scores in older patients (age and MoCA correlate at -.47).

3. > What does R squared mean in plain words?

   The share of the differences between patients in TMT-B that the model accounts for. R squared = .43 means that age and MoCA together account for 43% of the differences in TMT-B. The other 57% comes from things not in the model (education, medication, motivation, test-day noise and so on). It does not say that the predictors cause the differences, and it does not mean that each single prediction is 43% accurate. Age alone: .27 (27%).

4. > Which predictor is stronger, age or MoCA? How can you compare them when they are measured in different units?

   MoCA is stronger. Standardised coefficients: age .30, MoCA -.46. Raw coefficients cannot be compared because a year and a MoCA point are different units. Standardising puts both in standard deviation units: one SD more MoCA goes with 0.46 SD less TMT-B time, one SD more age with 0.30 SD more.

5. > What did you do about the distribution of TMT-B, why does it help, and how does it change the meaning of the age slope?

   I log-transformed it (cleaned data). It helps because TMT-B is right-skewed and times behave multiplicatively (a slow patient is slow by a percentage, not by a fixed number of seconds), so the log makes the variable symmetric and the residual spread more even. The age slope now means a percentage change, not seconds: b_age = 0.014 means about 1.4% slower per year (95% CI about 0.6% to 2.3%). b_MoCA = -0.075 means about 7% faster per MoCA point (95% CI about 4% to 10%). R squared = .44.

6. > Compare R squared and the age slope between `cleaned` and `as_collected`. What changed? How do you interpret that?

   See the comparison table in item 7 of "What to look at". The age slope with MoCA falls from 1.46 to 0.94 (about a third). R squared falls in the simple model (.27 to .18) and is almost unchanged in the two-predictor model (.43 vs .42).
   One case can rotate a line without changing how much variance it explains overall: sub-001 sits at an extreme value of the predictor (high leverage) with an ordinary outcome, so it pulls the slope towards flat. The conclusion "age matters" would survive, but the size of the effect would be underestimated.

7. > If you found an influential patient: would you have noticed them from the regression results alone? What else could have caught them?

   No. The as_collected output still looks fine: significant slopes (age p = .007), R2 = .42. The residual for sub-001 is not even very large (the largest studentised residual in `as_collected` is 2.2), so a residual check alone would not catch it either. What catches it: Cook's distance and leverage, a scatterplot of TMT-B against age, and above all the Descriptives minimum from week 1 (an age of 7 in a clinical sample is impossible).

## If you finish early

1. > What is regression to the mean? Where might it show up in a trial with baseline measurements?

   When a measurement contains some chance (measurement error, a good or bad day), people selected for an extreme score will on average score less extreme when measured again, even if nothing real has changed. A patient with a very slow TMT-B at baseline was probably slow partly through bad luck on that day, so at follow-up they will tend to be faster. In a trial it shows up when patients are enrolled or grouped because of a high (bad) baseline score, or when change from baseline is analysed: the improvement looks like a treatment effect, but part of it is just regression to the mean. A control group, randomisation and adjusting for the baseline score (as a covariate) protect against this.
