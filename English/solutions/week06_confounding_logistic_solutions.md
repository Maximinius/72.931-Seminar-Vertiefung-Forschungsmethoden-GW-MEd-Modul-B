# Solutions: Week 6: Confounding and logistic regression

Data: `cleaned/clinical_wide_by_session.csv` (n = 80 patients; the logistic model uses n = 79 because one patient has a missing baseline score).

## Part 1: Confounding

### The question

1. > Do patients on a higher levodopa dose have worse motor symptoms, and if so, is levodopa to blame?

   Yes, in this sample higher doses go with worse symptoms (+2.2 UPDRS points per 100 mg, p < .001). But levodopa is not to blame: sicker patients are given more levodopa, and once disease duration and Hoehn and Yahr are in the model the slope flips to -0.7 points per 100 mg and is no longer significant (p = .18). The raw association reflects confounding by indication, and this dataset cannot tell us what levodopa itself does.

### Before you start

1. > Think about how a neurologist decides how much levodopa a patient gets. Which patients would you expect to be on a high dose?

   Neurologists raise the dose when symptoms get worse, so the patients on a high dose are the sicker ones: longer disease duration, higher Hoehn and Yahr stage, more severe motor symptoms. Severity therefore drives the dose (confounding by indication).

### What to look at

1. > A scatterplot (with a regression line and its confidence band) and a simple regression of `updrs3_baseline` on `levodopa_mg_day`. What does the slope say, taken at face value?

   - Plot: the points rise from left to right. The line slopes upwards and the band is fairly narrow.
   - Simple regression: b = +0.022 UPDRS points per mg (95% CI 0.012 to 0.033), p < .001, R2 = .20. Per 100 mg that is +2.2 points.
   - At face value: more levodopa goes with worse motor symptoms, as if levodopa made patients worse.

2. > Correlations between `levodopa_mg_day`, `disease_duration_years`, `hoehn_yahr` and `updrs3_baseline`.

   | | levodopa | duration | H&Y | UPDRS baseline |
   |---|---|---|---|---|
   | levodopa | | .68 | .54 | .45 |
   | disease duration | | | .56 | .64 |
   | Hoehn and Yahr | | | | .73 |

   Levodopa is correlated with both severity measures, and both severity measures are correlated with UPDRS. That is the pattern of a confounder.

3. > Now take disease severity into account: predict `updrs3_baseline` from levodopa alone, and then from levodopa together with `disease_duration_years` and `hoehn_yahr` (hierarchical regression). How much more does the second model explain? What happens to the levodopa coefficient and its confidence interval?

   | Model | b levodopa (per mg) | 95% CI | p | beta | R2 |
   |---|---|---|---|---|---|
   | 1: levodopa | +0.022 | 0.012 to 0.033 | < .001 | .45 | .20 |
   | 2: + duration + H&Y | -0.007 | -0.017 to 0.003 | .18 | -.14 | .61 |

   - How much more: R2 goes from .20 to .61, so R2 change = .41 (p < .001).
   - Levodopa coefficient: it changes from +0.022 to -0.007, so the sign flips. Per 100 mg, model 1 says +2.2 UPDRS points and model 2 says -0.7.
   - Confidence interval: it now includes 0 (-0.017 to 0.003).
   - Model 2 also shows: duration b = 0.98 points per year (p < .001), H&Y b = 8.36 points per stage (p < .001).

4. > Are the predictors in the second model so closely related that their effects are hard to separate? How can you check, and which values would worry you?

   - How to check: ask for the variance inflation factor (VIF) of each predictor in the regression options (collinearity diagnostics).
   - Values: levodopa 1.99, disease duration 2.06, Hoehn and Yahr 1.56.
   - What would worry you: rules of thumb flag a VIF above 5 (or above 10). None of ours is near that, so multicollinearity is not the reason the adjusted levodopa slope is imprecise. The predictors are correlated but not redundant.

### Discuss

1. > What happened to the levodopa slope? How do you interpret this?

   The slope went from clearly positive to slightly negative. Severity causes both a higher levodopa dose (the neurologist's decision) and a higher UPDRS score. Without adjustment, this path through severity dominates and makes levodopa look harmful. Once severity is held constant, the positive association disappears and the sign flips. This is confounding by indication.

2. > Is the adjusted slope significant? What does that tell you, and not tell you, about what levodopa does for motor symptoms?

   No (p = .18, CI -0.017 to 0.003). Levodopa and severity are correlated, so little independent variation in levodopa is left to estimate the effect from. Not significant does not mean no effect (week 5): the CI still allows both a helpful effect and no effect. It also cannot show that the adjusted slope is the causal effect, because adjusting only removes the confounders we measured.

3. > Is the levodopa question answered with an experimental or a correlational design? What does that mean for your conclusion?

   Correlational (observational). Each neurologist chose the dose, nobody assigned it at random. The music comparison inside the same study is experimental, but the levodopa question is not. Any levodopa effect can be confounded by indication, so we can describe associations but not claim what levodopa does.

4. > Name one variable that is not in this dataset that could still confound the levodopa estimate.

   Examples: motor fluctuations, dyskinesia, other PD drugs (dopamine agonists, MAO-B inhibitors), body weight, time since the last dose before the exam (on versus off state). Any one is fine if the student explains how it affects both dose and UPDRS.

5. > How would you design a study to find out what levodopa really does to UPDRS scores? Is this dataset that study? It is a randomised trial, after all.

   Randomise patients to different levodopa doses (ideally blinded, with a placebo or fixed-dose arm) and compare UPDRS between groups, so that severity is balanced across doses by design. This dataset is not that study: it randomised the listening condition (the music), not levodopa. Levodopa is an observational variable inside an experiment.

## Part 2: A yes or no outcome

### The question

1. > Can a patient's baseline scores predict whether they come back for follow-up?

   Partly. Baseline PHQ-9 predicts it: each extra point multiplies the odds of coming back by 0.72 (p = .03), so more depressed patients were less likely to return. GAD-7 and UPDRS-III add nothing. With only 8 dropouts, the estimates are imprecise.

### What to look at

1. > Predict `completed_followup` from `phq9_baseline`, `gad7_baseline` and `updrs3_baseline` (logistic regression). Which predictors are related to coming back, and in which direction?

   `completed_followup ~ phq9_baseline + gad7_baseline + updrs3_baseline` (n = 79, 8 dropouts), modelling the probability of coming back (`yes`):

   | Predictor | Estimate (log odds) | Odds ratio | p |
   |---|---|---|---|
   | PHQ-9 baseline | -0.33 | 0.72 | .03 |
   | GAD-7 baseline | 0.00 | 1.00 | .98 |
   | UPDRS-III baseline | 0.02 | 1.02 | .58 |

   Only PHQ-9 is related to coming back, and the direction is negative. Each extra PHQ-9 point multiplies the odds of coming back by 0.72 (about 28% lower odds). More depressed patients were less likely to return. Anxiety and motor severity show no relationship once depression is in the model.

2. > Plot the predicted probability of coming back against baseline PHQ-9, with its confidence band.

   - Direction: an S-shaped curve that falls as PHQ-9 rises.
   - Low PHQ-9: predicted probability of coming back is close to 1 (about .99 at PHQ-9 of 0 and .93 at 7, with the other predictors at their means).
   - High PHQ-9: it drops to about .41 at PHQ-9 of 16 (the highest score in the data).
   - Band: narrow where most patients are (low to middle scores) and very wide at high PHQ-9, where few patients exist. For a model with PHQ-9 alone, the 95% band at 16 runs from about .11 to .83.

### Discuss

1. > Why doesn't an ordinary linear regression work for a yes or no outcome?

   - A straight line can predict probabilities below 0 or above 1. In our data, a linear model on the yes/no outcome predicts values above 1 for 12 of 79 patients (up to 1.09).
   - The residuals can only take two values per prediction, so they are not normal and their spread is not equal across predictor values (assumptions of linear regression are violated).
   - The relationship between a predictor and the probability is S-shaped: it flattens near 0 and 1. Logistic regression models the log odds as a straight line, which gives an S-shaped curve for the probability that stays between 0 and 1.

2. > What does an odds ratio below 1 or above 1 mean? Which outcome category is JASP predicting, and how can you tell?

   An odds ratio below 1 means lower odds of the outcome category with each unit of the predictor, above 1 means higher odds (1 means no relationship). JASP notes under the coefficients table which level is coded as 1 (here `yes`, coming back). If it modelled `no` (dropping out) instead, all signs would flip: the PHQ-9 odds ratio would become 1.39.

3. > How many patients did not come back? What does that mean for how much you can trust these estimates?

   8 patients did not come back (out of 80, 72 did). With only 8 dropouts the estimates are imprecise: the PHQ-9 odds ratio has a 95% CI of about 0.53 to 0.98, and the CIs for GAD-7 and UPDRS are wide. Treat the results with caution and as exploratory.

4. > How does this fit with what you found in week 2?

   It matches week 2: the patients who did not come back had higher baseline PHQ-9 scores (mean 10.0 for dropouts versus 6.5 for completers). Logistic regression shows that depression, not anxiety or motor severity, carries that relationship.

## If you finish early

1. > Back to Part 1: try adding only `hoehn_yahr`, or only `disease_duration_years`. What happens to the levodopa slope each time?

   Levodopa + H&Y only: b = +0.004 (p = .39). Levodopa + duration only: b = +0.0015 (p = .81). Each removes the positive association, but both are needed to reveal the negative sign.
