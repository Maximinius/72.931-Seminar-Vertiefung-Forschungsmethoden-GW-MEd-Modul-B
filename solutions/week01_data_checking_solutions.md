# Solutions: Week 1: Checking the data

Data: `as_collected/clinical_wide_by_session.csv`, `as_collected/tapping_wide_by_condition.csv`, `phenotype/phq9.tsv`, and the same two tables in `cleaned/`. Codebooks: the `.json` files next to the data.

## The question

1. > Are there impossible or implausible values in the data as they were entered, and would they change any conclusion?

   Yes. Six patients have a problem in the as-collected data (table under "What to look at", item 7). Four are impossible values (age 7, 25 hours of sleep, UPDRS 233, a PHQ-9 item of 4), one is an implausible combination (TMT-B faster than TMT-A for sub-053) and one is a missing task (sub-006 did not tap in time in the music session).

   Would they change a conclusion? Not all of them, and it depends on the analysis. Most barely move a mean (PHQ-9, TMT). Some move a mean clearly (follow-up UPDRS 33.94 to 31.14, tapping at 90 bpm after music 24.5 to 22.6 ms). Others hardly move a mean but change a spread or a relationship (age and TMT-B). The details are under Discuss.

## Before you start

1. > Open a few of the `.json` codebooks. For three measures of your choice, write down the smallest and the largest value that is actually possible.

   Any three measures are fine. Model answers, taken from the codebooks:

   | Measure | Smallest | Largest | Where |
   |---|---|---|---|
   | Hours slept the night before testing | 0 | 24 | `sub-*_sessions.json` (a day has 24 hours) |
   | MDS-UPDRS Part III motor score | 0 | 132 | `updrs3.json` |
   | PHQ-9 single item | 0 | 3 | `phq9.json` (the total runs from 0 to 27) |

   More that students may pick: MoCA 0 to 30 (`moca.json`), Hoehn and Yahr 1 to 5 (`participants.json`), TMT-B 0 to 300 s (`tmt.json`), GAD-7 total 0 to 21 and MDBF scales 8 to 40 (`data_dictionary.csv`). Some codebooks give only a minimum (TMT-A at least 0 s, disease duration at least 0 years, levodopa at least 0 mg/day) and age has no range at all. For those the student has to use common sense: an adult patient with Parkinson's disease is not 7 years old.

   Point out the difference between possible (the codebook range) and plausible (typical for this patient group). This week we mostly look for impossible values.

## What to look at

1. > Which descriptive statistics would tell you whether a value is impossible? Check every variable.

   The minimum and the maximum, compared with the codebook range. The mean, the SD and the number of valid and missing cases help too: a strange SD points to a problem (for example an SD of 26.6 for the follow-up UPDRS, against about 11 to 12 in the other sessions). Four variables break their range in the as-collected data:

   | Variable | Statistic | Value | Possible range |
   |---|---|---|---|
   | `age` | minimum | 7 | adult patients (this patient's disease duration is 7.6 years) |
   | `sleep_period1` | maximum | 25 h | 0 to 24 h |
   | `updrs3_followup` | maximum | 233 | 0 to 132 |
   | `phq9_04` in `phq9.tsv` | maximum | 4 | 0 to 3 |

   All other clinical variables stay inside their range (for example `updrs3_baseline` 10 to 69, `moca_total` 21 to 30, `hoehn_yahr` 1 to 4, all `tmt_b_*` values 40.0 to 248.3 s, below the 300 s cut-off). The tapping table is checked in item 5. Descriptives cannot catch sub-053 (item 3), because both of that patient's TMT values are possible when each variable is looked at alone.

2. > Which plots would show you values that sit far away from all the others? Make them for every variable.

   Boxplots, with outliers labelled by participant (in JASP: Descriptives, Plots, Boxplots, "Label outliers"), and optionally histograms. With the 1.5 times IQR rule the clearest points in the as-collected data are:

   - `age`: sub-001 (7).
   - `sleep_period1`: sub-040 (25 h), far from every other value (3.5 to 9.5).
   - `updrs3_followup`: sub-036 (233) and sub-045 (82).
   - `tmt_a_period2`: sub-053 (72.8), sub-052 (66.4) and sub-045 (65.1).
   - The `_music` tapping columns: sub-006 (224.9, 177.7 and 111.7 ms at 60, 90 and 120 bpm) and the matching SD columns (263.5, 207.2 and 132.3 ms).
   - Many other flagged points belong to real patients (see the outlier question under Discuss). JASP computes quartiles slightly differently from other programs, so a borderline point may or may not be flagged.

   A boxplot shows that a point is unusual. It does not show that it is wrong. For that you need the codebook or the rest of the patient's data.

3. > Look up what TMT-A and TMT-B measure. What relationship would you expect between them? Plot TMT-A against TMT-B within each session, with a regression line and its confidence band. Does every patient fit your expectation?

   - What they measure: part A is connecting numbers in order (visual search and processing speed). Part B alternates between numbers and letters, so it adds mental flexibility (set shifting). B is the harder version.
   - Expected relationship: patients who are slow on A tend to be slow on B (positive relationship), and B takes clearly longer than A for everyone. In this data B is on average about 2.7 times A, and the smallest ratio is 1.27 (excluding sub-053).
   - The plots: a positive slope in every session. In the as-collected data r = 0.45 (baseline, n = 80), 0.37 (period1, n = 80), 0.36 (period2, n = 80) and 0.36 (follow-up, n = 72). The slopes are 1.60, 1.41, 1.30 and 1.56 s of B per second of A.
   - Does every patient fit? No. In period2 one point lies on the wrong side of the diagonal: sub-053 has A = 72.8 s and B = 46.8 s, so B is faster than A (ratio 0.64). It is the only such case in the dataset. The same patient is normal in the other sessions (for example A = 49.9 s and B = 116.9 s at baseline). The values look like swapped columns. Without sub-053 the period2 relationship is r = 0.45, slope 1.75 (n = 79).

4. > Are all the raw item scores in `phenotype/phq9.tsv` possible?

   No. Each of the 9 items is scored 0 to 3. Of the 2,808 item scores (312 session rows times 9 items) exactly one is out of range: sub-041, `ses-baseline`, `phq9_04` = 4. Students find it by taking the Descriptives of each item and looking at the maximum (3 for every other item, 4 for `phq9_04`). No value is missing in this file. The 8 dropouts simply have no follow-up row.

5. > Do the tapping values look plausible for every patient?

   Nearly. The values are mean absolute asynchronies in ms, which are smaller at faster tempos. Typical values at 60, 90 and 120 bpm are about 46, 32 and 25 ms at baseline, 42, 28 and 23 ms after the audiobook, and 41, 27 and 22 ms at follow-up. The exception is sub-006 in the music session, whose three values are several times larger than anyone else's:

   | sub-006 | 60 bpm | 90 bpm | 120 bpm |
   |---|---|---|---|
   | baseline | 39.4 | 20.1 | 18.6 |
   | music | 224.9 | 177.7 | 111.7 |
   | audiobook | 36.1 | 32.2 | 18.3 |
   | follow-up | 45.4 | 22.6 | 14.9 |

   After removing sub-006, the largest music values are 77.1, 38.7 and 50.4 ms. The SD columns show the same pattern (263.5, 207.2 and 132.3 ms). This is not a single typo: all three tempos of one whole session are off, while the same patient is normal in every other session. It looks like the task was not done as instructed, not like a patient whose tapping is truly that poor in only one session.

6. > Missing values: who is missing what?

   As collected: the only missing values are the follow-up values of the 8 dropouts (`completed_followup` = no): sub-001, sub-015, sub-016, sub-022, sub-063, sub-066, sub-072 and sub-080. Each of them is missing every follow-up variable (sleep, UPDRS, TMT-A, TMT-B, PHQ-9, GAD-7 and the three MDBF scales, so 72 of 80 cases remain), and the three follow-up tapping columns for the tapping table. Nobody else has a missing value. These are whole missing sessions (dropout), not missing single values, which matters for the analysis (week 2).

   In `cleaned/` the problem cells have been set to missing as well (see the cleaning log below): one cell each for `age` (sub-001), `sleep_period1` (sub-040), `updrs3_followup` (sub-036) and `phq9_baseline` (sub-041), two cells for sub-053 (`tmt_a_period2`, `tmt_b_period2`), and all six music tapping columns for sub-006 (three absolute asynchronies and three SDs). Note that sub-001 is both a dropout and a data error.

7. > Write a short cleaning log: participant, variable, value, why it is a problem, what you would do. Then open the same table in `cleaned/` instead of `as_collected/`. Do your findings match?

   Model cleaning log (six problems):

   | Participant | Variable and where to see it | as_collected | Why it is a problem | cleaned | What moves |
   |---|---|---|---|---|---|
   | sub-001 | `age`, Descriptives minimum | 7 | impossible for an adult patient with 7.6 years of disease | missing (true 70) | mean age 66.78 to 67.53; SD 10.43 to 7.98; age slope on TMT-B at baseline 1.55 to 2.52 s/year |
   | sub-040 | `sleep_period1`, maximum | 25 h | more than 24 h in a day | missing (meant 2.5) | mean 6.75 to 6.52 h; SD 2.39 to 1.21 |
   | sub-053 | scatterplot `tmt_a_period2` vs `tmt_b_period2` | A = 72.8 s, B = 46.8 s | B (harder) faster than A, the only such case; looks like swapped columns | both missing | TMT-A period2 maximum 72.8 to 66.4 |
   | sub-041 | `phenotype/phq9.tsv`, maximum of `phq9_04` | item = 4 (range 0 to 3) | out of range | item and total missing | total is 9, which looks normal; invisible in the derivatives |
   | sub-036 | `updrs3_followup`, maximum | 233 (scale maximum 132) | above the scale maximum; same patient has 31, 44, 37 in earlier sessions | missing (true 33) | follow-up mean 33.94 to 31.14; SD 26.64 to 12.07 |
   | sub-006 | `as_collected/tapping_wide_by_condition.csv`, maxima of the `_music` columns | 224.9, 177.7, 111.7 ms at 60, 90, 120 bpm | several times the group values, normal in all other sessions; task not done | all three missing | 90 bpm maximum 177.7 to 38.7; the whole music tapping effect (week 9) |

   Do the findings match? Yes. The `cleaned/` tables differ from `as_collected/` only in these cells, and in each case the value was set to missing, not corrected. Even for the likely typos (age 7 for 70, sleep 25 for 2.5, UPDRS 233 for 33) the cleaned data do not guess a value. Students who also logged other extreme values (for example sub-045) should notice that these are still in `cleaned/`, because they are possible values of a real patient.

   sub-006 had music in period 2 (audiobook_first, UKE). The tapping table is the only place where a whole session is removed rather than a single value.

## Discuss

1. > For each problem you found: how do you interpret it? Could it be a real but unusual patient? How can you tell?

   | Participant | Interpretation | Real but unusual? |
   |---|---|---|
   | sub-001, age 7 | typo (70 with a missing digit) | No. Age 7 is impossible, and the patient has had the diagnosis for 7.6 years. |
   | sub-040, sleep 25 h | typo (2.5 with a stray digit) | No. More than 24 h cannot be slept. Their other sessions are 6.25, 7.5 and 6.75 h. |
   | sub-036, UPDRS 233 | typo with an extra digit (33) | No. Above the scale maximum of 132, and the same patient scored 31, 44 and 37 before. |
   | sub-041, PHQ-9 item 4 | out-of-range item, true value unknown | No. The item cannot exceed 3. We cannot say what it should be. |
   | sub-053, A 72.8 s and B 46.8 s | swapped columns or wrong entry | Unlikely. Each value is possible alone, but B faster than A is unusual, and the same patient is normal in all other sessions. |
   | sub-006, music tapping | task not done as instructed | Unlikely. Three tempos in one session, and normal in all other sessions. |

   How can you tell: (1) compare with the codebook range, (2) compare with the patient's other sessions, (3) compare with related variables of the same patient, and (4) look for a simple explanation of the mistake (extra digit, swapped columns). A real but unusual patient has values that are consistent across sessions and variables (see sub-045 under the outlier question). Only the first group (typos) can be "corrected" with some confidence, and even then the cleaned data set them to missing rather than guessing. Swapped columns, an out-of-range item and a task not done cannot be repaired from the data.

2. > Who should decide what gets removed, and when should that decision be made?

   The decision should be made by the research team (ideally with the people who can check the source forms or the recordings), blind to the results, before the main analysis, and written down (a cleaning log or a pre-registered data-checking plan). The rules should depend on the data quality (impossible values, task not done), never on whether removing a patient makes a result significant. Week 9 shows why: removing sub-006 is what makes the tapping effect significant.

3. > Compare the means in `as_collected/` and `cleaned/`. Do they differ? How much does each problem matter, and how would you judge that?

   Yes, they differ, but by very different amounts:

   | Variable | Mean as_collected | Mean cleaned | SD as_collected | SD cleaned |
   |---|---|---|---|---|
   | `age` (sub-001) | 66.78 | 67.53 | 10.43 | 7.98 |
   | `sleep_period1` (sub-040) | 6.75 | 6.52 | 2.39 | 1.21 |
   | `updrs3_followup` (sub-036) | 33.94 | 31.14 | 26.64 | 12.07 |
   | `tmt_a_period2` (sub-053) | 37.75 | 37.31 | 10.57 | 9.86 |
   | `tmt_b_period2` (sub-053) | 96.51 | 97.14 | 38.52 | 38.35 |
   | `phq9_baseline` (sub-041) | 6.91 | 6.89 | 3.50 | 3.52 |
   | tapping 60 bpm music (sub-006) | 41.9 | 39.6 | 24.0 | 12.2 |
   | tapping 90 bpm music (sub-006) | 24.5 | 22.6 | 18.6 | 6.8 |
   | tapping 120 bpm music (sub-006) | 21.4 | 20.3 | 12.7 | 7.6 |

   How to judge: look at the size of the change relative to the SD and relative to the effect you want to estimate (for example the music effect in tapping is a few ms, so a shift of about 2 ms from one patient matters). Also ask which analysis uses the variable, and whether the problem changes a spread or a relationship and not just the mean. A problem can matter without moving a mean: sub-001 shifts the mean age by less than a year but changes the age slope on TMT-B at baseline from 1.55 to 2.52 s/year (the correlation from r = 0.42 to 0.52). sub-006 barely changes the music means, but the SD of the 90 bpm music values is 2.7 times larger with the error than without. The PHQ-9 and TMT problems hardly matter for the means at all, but they would still be errors in the data.

4. > What is an outlier? Which of the values you found are outliers, and which are errors? How could a single outlier change a mean, a standard deviation or a correlation?

   - What is an outlier: a value far away from the rest of the data (a statistical idea). An error is a value that is wrong (a factual idea). The two overlap but are not the same.
   - Outliers that are errors: sub-001's age of 7, sub-040's 25 hours of sleep, sub-036's UPDRS of 233 and sub-006's music tapping values.
   - Errors that are not clear outliers: sub-041's item of 4 (the next-highest item score is 3, and the total of 9 is close to the mean of 6.9) and sub-053's TMT pair (B = 46.8 s is a normal B value, and A = 72.8 s is only a moderate outlier on A). They are found by the codebook range or by the scatterplot, not by the boxplot.
   - Outliers that are real: sub-045 (Leipzig) is unusual on almost everything and consistently so in every session (25 years of disease, 1200 mg levodopa, Hoehn and Yahr 4, MoCA 21, UPDRS 69, 69, 76, 82, slowest TMT times). sub-059 has a TMT-B of 248.3 s at follow-up, still below the 300 s cut-off. sub-016 and sub-073 have high UPDRS scores (59 to 67) and high levodopa doses (1050 mg). Only errors should be corrected or removed. Real outliers stay in, but their influence should be checked.
   - Impact of one value: it pulls the mean (follow-up UPDRS 33.94 instead of 31.14 with sub-036's 233), and it inflates the SD (26.64 instead of 12.07). It can also change a correlation or a regression slope (age and TMT-B at baseline: r = 0.42 and slope 1.55 s/year with sub-001's age of 7, r = 0.52 and slope 2.52 without it).

## If you finish early

1. > Did you find any problem in the raw item data that you could not see in the totals? What does that mean for working with totals?

   Yes: sub-041's baseline item `phq9_04` = 4. The baseline PHQ-9 total is 9 (1 + 1 + 0 + 4 + 0 + 1 + 1 + 1 + 0), which is close to the group mean of 6.9 and inside the 0 to 27 range, so nothing looks wrong in the totals or in any derivative file. What it means: a total hides errors in its items. A bad item changes the total by an unknown amount (with the item at 3 the total would be 8, with an item of 0 it would be 5). So check the raw items before summing, and be aware that a clean-looking total does not prove clean items. In `cleaned/` both the item and the total are set to missing.
