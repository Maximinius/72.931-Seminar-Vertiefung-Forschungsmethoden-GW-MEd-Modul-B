# Practical seminar worksheets: PD-MUSIC

All worksheets use one dataset, `pd-music-crossover/`: 80 people with Parkinson's disease from six hospitals who listened to music for four weeks and to audiobooks for four weeks, in random order. The dataset is simulated. Its results must not be cited as evidence.

Every session asks one research question and names the table to open in JASP. The worksheets tell you what to look at, not where to click. You will never need a filter: every table is already shaped for the analysis.

All JASP-ready tables live in `pd-music-crossover/derivatives/jasp-ready/`, in two versions:

- `as_collected/`: the data as they were entered
- `cleaned/`: the same data after checking

Use `cleaned/` unless the worksheet says otherwise.

| Session | Date | Question | Table | Method |
|---|---|---|---|---|
| Intro | 19 Oct | What was measured, on whom and when? | `as_collected/clinical_long.csv`, `as_collected/clinical_wide_by_session.csv` | The study, BIDS, codebooks, long vs wide, scales of measurement, research designs |
| 1 | 26 Oct | Are there impossible values, and do they matter? | `as_collected/clinical_wide_by_session.csv` | Descriptives, plots, data checking, outliers |
| 2 | 02 Nov | Who is missing, and does it matter? | `cleaned/clinical_wide_by_session.csv` | Missing data |
| 3 | 09 Nov | Do patients with more non-motor symptoms sleep less? | `cleaned/clinical_wide_by_session.csv` | Correlation (Pearson, Spearman, Kendall), reliability |
| 4 | 16 Nov | Does music improve motor symptoms more than audiobooks? | `cleaned/clinical_wide_by_condition.csv` | Paired vs independent t-tests, p values, effect size, power |
| 5 | 23 Nov | Does TMT-B time change with age? | `cleaned/` and `as_collected/clinical_wide_by_session.csv` | Correlation vs regression, multiple regression, log transformation, influential cases |
| 6 | 30 Nov | Does levodopa make motor symptoms worse? Who comes back for follow-up? | `cleaned/clinical_wide_by_session.csv` | Confounding, hierarchical regression, VIF, logistic regression |
| 7 | 07 Dec | Do the hospitals differ, and why? | `cleaned/clinical_wide_by_session.csv` | One-way ANOVA, mean squares and F, multiple testing, post hoc tests |
| 8 | 14 Dec | Does mood after the first listening period differ between the two groups, and does that change once depression and anxiety are taken into account? | `cleaned/clinical_wide_by_session.csv` | ANCOVA, explained and unexplained variance |

## Before the first session

- Install JASP (jasp-stats.org). Enable the Mixed Models module, which you will need later.
- JASP needs to know that `n/a` means missing. Find out where JASP keeps its missing value codes and check that `n/a` is one of them. The raw BIDS files use `n/a`. The JASP-ready tables use empty cells, which JASP reads as missing anyway.

The next worksheet appears on Friday 01 January at 08:00.

The data live one folder up, in `../pd-music-crossover/`.

## Getting each week's materials

New worksheets and data appear here a few days before each session. The solutions to each worksheet appear in `solutions/` one week after the worksheet. You never need a terminal.

**Option A: GitHub Desktop (recommended, once set up it is one click per week)**

1. Install GitHub Desktop (desktop.github.com). You do not need a GitHub account to download.
2. File, Clone repository, URL tab, paste this page's address, choose a folder, click Clone.
3. Every week: open GitHub Desktop, click **Fetch origin**, then **Pull origin**.

**Option B: download a zip**

On this page, click the green **Code** button, then **Download ZIP**, and unzip it. Do this again each week. Keep your own files somewhere else, or they will end up in an old copy.

**Where to save your work**

Save your JASP files in `my_work/`. That folder is never overwritten, so pulling the next week is always safe. Do not edit the files in `pd-music-crossover/`. If you change one by accident and GitHub Desktop complains when you pull, right-click the file under Changes and choose Discard changes.
