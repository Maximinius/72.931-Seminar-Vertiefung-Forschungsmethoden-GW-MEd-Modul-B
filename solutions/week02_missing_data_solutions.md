# Solutions: Week 2: Dealing with missing data

Data file: `pd-music-crossover/derivatives/jasp-ready/cleaned/clinical_wide_by_session.csv`

## The question

1. > Who did not come back for the follow-up visit, and can we still trust what the follow-up data tell us?

   Eight of the 80 patients (10%) did not come back. They were spread over hospitals and both sequences, but at baseline they were more depressed (PHQ-9 10.0 versus 6.54), a little more anxious and in a worse mood. So we can only partly trust the follow-up data: the 72 patients who came back are a healthier group than the 80 who started, and the follow-up PHQ-9 mean (6.46) is probably too optimistic. We should report this openly and use methods that keep all patients (such as mixed models) instead of dropping them.

## Before you start

1. > Eight weeks after the last listening period, everyone was invited back for a follow-up visit. What reasons could someone with Parkinson's disease have for not coming back? Would any of those reasons have something to do with how they were doing?

   - Possible reasons: feeling too unwell or too tired to travel, worse motor symptoms (walking, tremor), low mood or low motivation, hospitalisation, moving away, a long journey, no transport or no carer to bring them, a busy life, losing interest in the study, illness or death unrelated to the study.
   - Yes, several reasons are linked to how the patient was doing. Patients who feel worse (more depressed, more anxious, more motor problems) are less likely to make the trip. Other reasons (moving house, a clash in the diary) have nothing to do with health. So some dropout may be harmless and some may not be.

## What to look at

1. > How many values are missing for each variable at each visit? Which visit has the most missing values?

   - Baseline: 1 (`phq9_baseline`, sub-041, an impossible item removed in cleaning).
   - Period 1: 1 (`sleep_period1`, sub-040).
   - Period 2: 2 (`tmt_a_period2` and `tmt_b_period2`, sub-053).
   - Follow-up: 8 per variable (9 for `updrs3_followup`, where sub-036's impossible value was removed).
   - Also `age` is missing for sub-001 (not tied to a visit).
   - The follow-up visit has by far the most missing values. These are the dropouts. Everything else comes from cleaning (week 1).

2. > Who did not come back (`completed_followup`)? Which hospitals and which sequence do they come from?

   8 of 80 patients have no follow-up (`completed_followup` = `no`): sub-001 (Charite), sub-015 (Naumburg), sub-016 (Haukeland), sub-022 (Naumburg), sub-063 (UKE), sub-066 (Beelitz), sub-072 (Haukeland), sub-080 (Charite).

   | | Did not come back | Came back |
   |---|---|---|
   | Beelitz | 1 | 13 |
   | Charite | 2 | 12 |
   | Haukeland | 2 | 10 |
   | Leipzig | 0 | 14 |
   | Naumburg | 2 | 10 |
   | UKE | 1 | 13 |
   | audiobook_first | 5 | 35 |
   | music_first | 3 | 37 |

   Nothing stands out. Dropouts are spread over five of the six hospitals (Leipzig has none, but with only 8 dropouts that is easily chance) and over both sequences.

3. > Compare the patients who came back with those who did not, at baseline: `phq9_baseline`, `gad7_baseline`, `mdbf_gs_baseline` and `updrs3_baseline`. Plot the baseline means of both groups with error bars.

   | Measure | Did not come back (n = 8) mean [95% CI] | Came back mean [95% CI] |
   |---|---|---|
   | PHQ-9 | 10.0 [6.5, 13.5] | 6.54 [5.8, 7.3] (n = 71) |
   | GAD-7 | 8.4 [4.9, 11.8] | 6.4 [5.7, 7.2] (n = 72) |
   | Good mood (MDBF GS) | 26.5 [22.8, 30.2] | 30.3 [29.3, 31.3] (n = 72) |
   | UPDRS-III | 31.0 [16.7, 45.3] | 32.1 [29.7, 34.4] (n = 72) |

   - The plot (one panel per measure, groups on the x-axis, 95% CI as error bars): the "did not come back" mean sits higher for PHQ-9 and GAD-7, and lower for good mood. For UPDRS-III the two means are almost equal.
   - The dropout error bars are much wider than the completer error bars, because there are only 8 dropouts. The UPDRS-III bar for dropouts is very wide (SD 17.1 versus 9.9).
   - The patients who did not come back were more depressed, a little more anxious and in a worse mood at baseline. Motor symptoms do not differ. With 8 patients the intervals overlap for GAD-7, mood and UPDRS-III, so only the PHQ-9 difference looks clear. (Formal tests come in week 4.)

4. > Suppose you only analyse patients with complete data. What is the baseline PHQ-9 mean of the patients who came back? And of everyone? Do they differ?

   - Patients who came back: 6.54 (n = 71).
   - Everyone: 6.89 (n = 79).
   - They differ by about 0.35 points. A "complete cases only" analysis quietly loses the more depressed patients, so the sample looks healthier than the people who started.

5. > Look at the PHQ-9 mean at follow-up. Which patients does that mean describe?

   The follow-up PHQ-9 mean (6.46) describes only the 72 patients who came back, not the 80 who started. We know nothing about the 8 who did not come back.

## Discuss

1. > What do "missing completely at random", "missing at random" and "missing not at random" mean? Which one describes the follow-up dropout? What evidence do you have, and what can you never check?

   - Missing completely at random (MCAR): whether a value is missing has nothing to do with anything, observed or not. Example: a sample tube is dropped in the lab. The people with data are then a random subset.
   - Missing at random (MAR): whether a value is missing depends only on things we did measure (for example baseline depression), not on the missing value itself once we account for those. Example: more depressed patients skip the visit, and we have their baseline depression.
   - Missing not at random (MNAR): whether a value is missing depends on the missing value itself. Example: patients whose depression got worse after the study did not come back because of that.
   - Which one here: MAR is the best description. The dropouts had higher baseline PHQ-9 (10.0 versus 6.54), so missingness is related to something we measured. It is not MCAR.
   - Evidence: the baseline comparison above (dropouts more depressed, more anxious, worse mood).
   - What we can never check: whether dropout also depended on the unseen follow-up scores themselves (MNAR), for example patients whose depression worsened after the study ended. Those values are missing, so the data cannot tell us.

2. > If the patients who did not come back differed from those who did, in which direction would that push the follow-up means? What would that do to a conclusion about the follow-up?

   If the most depressed patients left, the follow-up PHQ-9 mean of those who stayed is too low (too healthy). Any conclusion that "depression stayed low" at follow-up would be too optimistic.

3. > Would it be a good idea to simply delete every patient with a missing value? What would you lose?

   No. Deleting every patient with any missing value (listwise deletion) throws away their baseline and period data, which are complete and useful. It reduces power and, under MAR, biases the results. Methods that use all available data (mixed models, week 10) are better.

4. > What would you write in the limitations section about follow-up?

   For example: "Eight patients (10%) did not attend follow-up. They had higher baseline depression scores (3.5 points on the PHQ-9). Follow-up results may therefore be too optimistic, and we cannot exclude that dropout was related to unobserved post-study changes."

## If you finish early

1. > Are all missing values in this table dropouts? Look for missing values at the other visits. Where do they come from?

   No. Several missing values come from cleaning (week 1): sub-041's baseline PHQ-9, sub-040's period 1 sleep, sub-053's period 2 TMT (A and B) and sub-001's age were set to missing because the value was impossible. They are missing because the value was wrong, not because the patient was absent. Sub-036's follow-up UPDRS-III is the same kind: one extra missing value on top of the 8 dropouts.
