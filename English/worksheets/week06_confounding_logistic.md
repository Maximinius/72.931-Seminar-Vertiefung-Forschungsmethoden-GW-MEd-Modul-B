# Week 6: Confounding and logistic regression

In the first part we use multiple regression to ask what a patient's medication has to do with their symptoms. In the second, we meet a regression for outcomes that can only be yes or no.

## Part 1: Confounding

In this study, each patient's levodopa dose was chosen by their own neurologist.

### The question

Do patients on a higher levodopa dose have worse motor symptoms, and if so, is levodopa to blame?

### Before you start

Think about how a neurologist decides how much levodopa a patient gets. Which patients would you expect to be on a high dose?

### Open in JASP

`pd-music-crossover/derivatives/jasp-ready/cleaned/clinical_wide_by_session.csv`

### What to look at

- A scatterplot (with a regression line and its confidence band) and a simple regression of `updrs3_baseline` on `levodopa_mg_day`. What does the slope say, taken at face value?
- Correlations between `levodopa_mg_day`, `disease_duration_years`, `hoehn_yahr` and `updrs3_baseline`.
- Now take disease severity into account: predict `updrs3_baseline` from levodopa alone, and then from levodopa together with `disease_duration_years` and `hoehn_yahr` (hierarchical regression). How much more does the second model explain? What happens to the levodopa coefficient and its confidence interval?
- Are the predictors in the second model so closely related that their effects are hard to separate? How can you check, and which values would worry you?

### Discuss

- What happened to the levodopa slope? How do you interpret this?
- Is the adjusted slope significant? What does that tell you, and not tell you, about what levodopa does for motor symptoms?
- Is the levodopa question answered with an experimental or a correlational design? What does that mean for your conclusion?
- Name one variable that is not in this dataset that could still confound the levodopa estimate.
- How would you design a study to find out what levodopa really does to UPDRS scores? Is this dataset that study? It is a randomised trial, after all.

## Part 2: A yes or no outcome

In week 2 we saw that not everyone came back for the follow-up visit.

### The question

Can a patient's baseline scores predict whether they come back for follow-up?

### What to look at

- Predict `completed_followup` from `phq9_baseline`, `gad7_baseline` and `updrs3_baseline` (logistic regression). Which predictors are related to coming back, and in which direction?
- Plot the predicted probability of coming back against baseline PHQ-9, with its confidence band.

### Discuss

- Why doesn't an ordinary linear regression work for a yes or no outcome?
- What does an odds ratio below 1 or above 1 mean? Which outcome category is JASP predicting, and how can you tell?
- How many patients did not come back? What does that mean for how much you can trust these estimates?
- How does this fit with what you found in week 2?

## If you finish early

Back to Part 1: try adding only `hoehn_yahr`, or only `disease_duration_years`. What happens to the levodopa slope each time?
