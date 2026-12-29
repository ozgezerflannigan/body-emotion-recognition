# Body Emotion Recognition (BER): Data processing and analysis pipeline

R code for two behavioural experiments on recognising emotions from static body postures, conducted at İzmir Kâtip Çelebi University, Türkiye.

> **Status:** Manuscript in preparation. [Add journal / preprint link when available.]

## The studies

Participants viewed photographs of body postures (faces not visible) expressing **anger, fear, happiness or sadness** and chose the emotion in a four-alternative forced-choice task. Each posture was shown either **briefly (300 ms)** or **for longer (1500 ms)**, posed by female and male models. Stimuli and recognition norms come from Lopez et al. (2017) [Lopez, L. D., Reschke, P. J., Knothe, J. M., & Walle, E. A. (2017). Postural communication of emotion: Perception of distinct poses of five discrete emotions. Frontiers in Psychology, 8, 710. https://doi.org/10.3389/fpsyg.2017.00710].

| | Study 1 | Study 2 |
|---|---|---|
| Trials per participant | 32 | 256 (8 repetitions of the 32-trial set) |
| Purpose | Validation of the stimuli in a Turkish sample; effect-size estimates | Confirmatory tests of the main research questions |
| N (after exclusions) | 63 | 147 |

**Main research questions (Study 2)**
1. Does longer presentation improve recognition accuracy?
2. Are threat-related postures (anger, fear) recognised differently from non-threat postures, and does the duration effect differ between them?
3. Under brief presentation, are non-threat postures more often labelled as threatening, and how does presentation time affect sensitivity (unbiased hit rate, Hu)?

Secondary questions cover confusion patterns, practice effects across repetitions and model sex. Exploratory analyses relate performance to personality (behavioural inhibition/activation, fight–flight–freeze tendencies, primary and secondary psychopathy), age and gender; these are not interpreted as hypothesis tests.

The experiment was run in PsychoPy. Questionnaires: Turkish versions of the BIS/BAS scales (Şişman, 2012), the Levenson Self-Report Psychopathy Scale (Engeler, 2005) and the Reinforcement Sensitivity Questionnaire, with BIS, BAS, fight, flight and freeze subscales (Turkish adaptation: Balaban & Bilge, 2021).

## What the code does

**`BER_data_prep.Rmd` – data extraction and scoring**
- Reads every participant's PsychoPy CSV file and handles different task versions, missing columns and Turkish characters in column names
- Separates practice and test trials; merges participants whose data were split across two files
- Scores the questionnaires (reverse-keyed items, subscale means, missing-data threshold) and computes Cronbach's α and McDonald's ω
- Summarises accuracy and response times per participant and condition
- Writes an analysis-ready Excel workbook (long and wide formats)

**`BER_analysis.Rmd` – statistical analysis**
- Pre-specified participant and trial exclusions, with a summary table
- Study 1: per-image recognition against chance (exact binomial tests, Wilson CIs, Holm correction) and comparison with published norms
- Equivalence test (TOST) between the two studies on the shared first 32 trials
- **Generalised linear mixed models** (`lme4`, binomial) with crossed random effects for participants and stimuli, including random slopes; the script falls back to simpler random-effects structures automatically if a model does not converge
- **Unbiased hit rates (Hu)** and response-bias analyses with linear mixed models
- Split-half reliability of within-person effects (Spearman–Brown corrected)
- Exploratory personality models, with participant-level regressions (VIF checks) and Bayes factors
- Sensitivity analysis excluding participants who reported a neurological or psychiatric diagnosis
- Publication-ready confusion-matrix figure (`ggplot2`, `patchwork`) and all result tables exported to Excel

## How to run

1. Put the PsychoPy CSV files in a folder called `data/` next to the scripts.
2. Knit `BER_data_prep.Rmd` → creates `BER_data.xlsx`.
3. Knit `BER_analysis.Rmd` → creates an HTML report, `BER_analyses_results.xlsx` and the figures.

Required packages are listed at the top of each script. Settings (exclusion thresholds, scale assignments, output names) are collected in the *Ayarlar* (Settings) chunk of the analysis script. `sessionInfo()` at the end of the report records the package versions used.

*Note: Comments and section headings in the scripts are in Turkish.*

## Data availability

Participant data are not included in this repository because of ethical restrictions.


If you use this code, please cite:
[Gezer Flannigan, Ö. (Year). Title. Journal / preprint. DOI]

## Author

**Özge Gezer Flannigan**, PhD – Department of Psychology, İzmir Kâtip Çelebi University
[ORCID link] · [email or OSF link]
