# Solutions: First look at the data

Data: `as_collected/clinical_wide_by_session.csv` and `as_collected/clinical_long.csv` (what students open), plus the raw BIDS files. Where a number differs between the tables, both are given: the cleaned table has 79 valid ages (the sub-001 typo is set to missing), the as_collected table has 80 (sub-001 has age 7).

## An overview of the data

1. > Let's now look at the data itself. Before you open it in JASP, take a look at the study design. What data format do you expect to end up with at the end of such a study if you were to organise it yourself?

   Reasonable ideas, any of which is fine:
   - One row per patient per visit (long format): 80 patients x 4 visits = 320 rows at most, with columns for patient, visit, condition and each measure. This is the natural format for a repeated design.
   - Or one row per patient (wide format), with one column per measure and visit, such as `updrs3_baseline`, `updrs3_period1`. This is easy to read but gets very wide (11 measures x 4 visits).
   - Patient characteristics that never change (age, sex, hospital, sequence) belong in their own table, once per patient.
   - The tapping task has many beats per visit, so it needs its own table or file (one row per beat, or one summary row per tempo).
   - A codebook that says what each column means, its units and how missing values are coded.
   - The real dataset does exactly this: a participant table, one tapping file per visit, a sessions table per patient, and a `.json` codebook next to every table. JASP-ready long and wide versions are derived from them.

## What to look at

1. > In `participants.tsv`: how many patients, from which hospitals, in which sequence? Is the sequence balanced within each hospital? Use `participants.json` to find out what each column means.

   - 80 patients, 51 men and 29 women.
   - Six hospitals: Charite, Beelitz, UKE and Leipzig have 14 patients each; Naumburg and Haukeland have 12 each.
   - Sequence: 40 `music_first` and 40 `audiobook_first`.
   - Yes, it is balanced within every hospital: 7 and 7 in the 14-patient hospitals, 6 and 6 in the 12-patient hospitals. This is block randomisation within hospital.
   - Columns (from `participants.json`): `participant_id`, `age`, `sex`, `hospital`, `sequence`, `disease_duration_years`, `hoehn_yahr`, `levodopa_mg_day`.
   - Baseline characteristics (cleaned values): age 67.5 (SD 8.0, range 51 to 85, n = 79), disease duration 6.7 years (SD 4.4, range 0.9 to 25), Hoehn and Yahr 2.2 (range 1 to 4), levodopa 556 mg/day (SD 214). MoCA 26.1 (SD 2.1) and NMS-Quest 12.4 (SD 4.4) are in the clinical tables, not in `participants.tsv`.
   - The as_collected age is 66.8 (SD 10.4, range 7 to 85) because of the sub-001 typo, which students meet in week 1.

2. > In the tapping file: what does a single row describe? How many rows does one session have, and why that number? What does a negative asynchrony mean? The answer is in `task-tapping_beh.json`.

   - One row is one beat of the metronome: block, tempo, beat number, beat onset, tap onset and asynchrony (tap minus beat, in ms). It is not one person.
   - 120 rows per session: 3 blocks (one per tempo: 60, 90 and 120 bpm) of 40 beats.
   - A negative asynchrony means the tap came before the beat.
   - `n/a` in tap onset and asynchrony means a missed tap (sub-001 baseline has two).
   - Beats 1 to 5 are the synchronisation-in phase and are dropped in the derivatives (`derivatives/jasp-ready/README.md`).

3. > In `sub-001/sub-001_sessions.tsv`: what happened at each visit?

   Four visits are possible, with date, the condition in the four weeks before the visit (`none`, `music`, `audiobook`) and the sleep the night before. sub-001 is `audiobook_first`: baseline (none, 6.5 h sleep), period 1 (audiobook, 5.25 h), period 2 (music, 7.25 h). sub-001 has only three visits and no follow-up: a dropout (see week 2).

4. > Compare `clinical_wide_by_session.csv` and `clinical_long.csv`. How many rows does each have? Is that what you expected from 80 patients and 4 visits?

   - `clinical_wide_by_session.csv`: 80 rows, one per patient. Expected, since each visit is a set of columns.
   - `clinical_long.csv`: 312 rows, not the 320 we expect (80 x 4), because 8 patients have no follow-up visit. In the wide table those 8 simply have empty follow-up cells.
   - `condition` in the long table is `none` for both baseline and follow-up.

5. > Find one variable in `derivatives/jasp-ready/data_dictionary.csv` and trace it back to the raw file it came from in `phenotype/`.

   For example `phq9` in `clinical_long.csv` is the sum of `phq9_01` to `phq9_09` in `phenotype/phq9.tsv`, missing if any item is missing (`derivatives/jasp-ready/README.md`, step 1). Other examples: `moca_total` comes from `phenotype/moca.tsv`, `nmsquest_total` is a count of the yes answers in `phenotype/nmsquest.tsv`.

6. > Plot the mean disease duration for each hospital, with error bars.

   Bar or point plot of six means. Means (SD, n) from the data:

   | Hospital | n | Mean (years) | SD | 95% CI half-width |
   |---|---|---|---|---|
   | Beelitz | 14 | 5.2 | 2.8 | 1.6 |
   | Charite | 14 | 6.1 | 2.6 | 1.5 |
   | UKE | 14 | 6.2 | 3.3 | 1.9 |
   | Haukeland | 12 | 6.4 | 5.4 | 3.4 |
   | Naumburg | 12 | 7.8 | 4.5 | 2.9 |
   | Leipzig | 14 | 8.7 | 6.7 | 3.9 |

   Leipzig is highest and Beelitz lowest, but the error bars overlap heavily, and Haukeland and Leipzig have very wide bars (large SDs, a few long disease durations). Standard errors are the SD divided by the square root of n (0.7 to 1.8). Point for discussion: error bars can show SD, SE or 95% CI, and the choice changes the message, so the plot must say which one it shows.

7. > Decide for every variable in `participants.tsv` and in `clinical_wide_by_session.csv` whether it is nominal, ordinal, interval or ratio. JASP labels every column as nominal, ordinal or scale. Does JASP agree with you?

   Several are debatable, and that is worth discussing.

   | Variable | Scale | Note |
   |---|---|---|
   | `participant_id`, `sex`, `hospital`, `sequence`, `completed_followup` | nominal | categories without order |
   | `hoehn_yahr` | ordinal | ordered, but steps are not equal (1, 1.5, ... 4) |
   | `age`, `disease_duration_years`, `levodopa_mg_day`, `sleep_*`, `tmt_a_*`, `tmt_b_*` | ratio | true zero, ratios make sense |
   | `nmsquest_total` | ratio | a count of symptoms, true zero |
   | `updrs3_*`, `moca_total`, `phq9_*`, `gad7_*`, `mdbf_*` | interval (by convention) | strictly ordinal sums of ordinal items, usually treated as interval |
   | `tap_abs_*` (tapping, absolute ms) | ratio | true zero |

   In the tapping and long tables, `mean_signed_async_ms` is interval (zero means "on the beat", negative values exist), `session` is ordinal, `week` is ratio and `condition` is nominal.

   JASP only distinguishes nominal, ordinal and scale (interval and ratio together). It guesses from the content, so numeric columns such as `hoehn_yahr` start out as scale and should be set to ordinal. Text columns such as `sex` and `hospital` are read as nominal. It cannot tell interval from ratio, so we have to know that ourselves.

8. > Which measures were taken repeatedly over time, and which only once?

   Measured at all four visits: UPDRS-III, TMT-A and TMT-B, PHQ-9, GAD-7, MDBF, beat tapping and sleep. Measured once (baseline): MoCA, NMS-Quest, Hoehn and Yahr, levodopa dose and the demographics.

## Discuss

1. > Why does every `.tsv` file have a `.json` file next to it? What would you lose without it?

   The `.json` sidecar is the codebook: units, levels, ranges, what `n/a` means. Without it, `hoehn_yahr = 2.5` or `condition = none` is ambiguous, and nobody (including you in a year) knows whether higher TMT is better or worse.

2. > Why are the raw files never edited, and everything processed kept in `derivatives/`?

   Raw data are never edited so that every processing step can be redone and checked, and so that mistakes in cleaning can be undone. Derivatives can be rebuilt from raw at any time. This sets up week 1.

3. > Which table would you need for a question about change over time? Which for a question comparing music with audiobooks?

   Change over time: `clinical_wide_by_session.csv` or `clinical_long.csv`. Music versus audiobook: `clinical_wide_by_condition.csv`, where the columns are `_music` and `_audiobook`, no matter which period the condition happened in.

4. > Look at the methods table. Which methods compare the same people with themselves, and which compare different people? Why might that matter?

   The paired t-test, repeated measures ANOVA, mixed models and the crossover analysis compare people with themselves. The independent t-test, one-way ANOVA by hospital and the period 1 ANCOVA compare different people. Within-person comparisons remove stable differences between people (some patients simply have worse motor symptoms), which is why they need far fewer patients. This idea returns in weeks 3, 8, 10 and 11.

5. > What kind of research design is this study: experimental, quasi-experimental, correlational or longitudinal? Can one study be more than one of these?

   The music versus audiobook comparison is experimental (randomised crossover). The four visits over 18 weeks make it longitudinal. Questions about levodopa or about non-motor symptoms and sleep are correlational: nothing was manipulated. Comparisons between hospitals, or between dropouts and completers, are quasi-experimental: naturally existing groups that were not randomised. Yes, one study can be all of these, depending on the question.

6. > The study started from an expectation that music helps, and then collected data to test it. Is that an inductive or a deductive approach? What would the other approach look like with this dataset?

   Starting from a hypothesis (music helps) and testing it against data is deductive (hypothetico-deductive). The inductive approach would look through the data for patterns and build ideas from them, as in week 1 or when exploring correlations (for example "which variables go together?" without a prior prediction). Findings from inductive exploration need a new, deductive test on fresh data.
