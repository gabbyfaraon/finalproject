# Maternal Smoking and Infant Birthweight

## Objective

Our objective is to estimate the association between reported maternal
cigarette smoking during pregnancy and infant birthweight among U.S.
live births in 2025. The unit of analysis is one live birth; the
exposure is reported smoking, and the outcome is birthweight in grams.
Prenatal smoking has been associated with lower birthweight in previous
research ([Agrawal et al. 2010](#ref-Agrawal2010)).

We selected maternal age, race/Hispanic origin, education, pre-pregnancy
hypertension, and pre-pregnancy diabetes as confounders based on
subject-matter reasoning before fitting the models. Education is
included as an imperfect measure of socioeconomic context ([Agrawal et
al. 2010](#ref-Agrawal2010)).

## Data and data provenance

The data are the 2025 U.S. public-use natality file from the Centers for
Disease Control and Prevention, National Center for Health Statistics
(NCHS), Division of Vital Statistics. The source archive is
[Nat2025us.zip](https://ftp.cdc.gov/pub/Health_Statistics/NCHS/Datasets/DVS/natality/Nat2025us.zip),
containing `Nat2025PublicUS.c20260624.r20260922.txt`; variable
definitions come from the [2025 User’s
Guide](https://ftp.cdc.gov/pub/Health_Statistics/NCHS/Dataset_Documentation/DVS/natality/UserGuide2025.pdf).

## Data Cleaning

The primary exposure is `CIG_REC`: Y is coded Yes and N is coded
No. Unknown/not-stated (U) or blank responses are excluded rather than
treated as nonsmoking. This binary field does not measure smoking dose,
timing, or duration. Birthweight is `DBWT` in grams, with 9999 treated
as missing. **?@tbl-coding** summarizes the primary variables and the
additional variables used for description.

| Variable | Role | Coding and missing-data handling |
|----|----|----|
| Smoking (`CIG_REC`) | Primary exposure | Y = Yes, N = No; exclude U/blank |
| Birthweight (`DBWT`) | Outcome | Grams; exclude 9999 |
| Maternal age (`MAGER`) | Pre-specified confounder | Years; 50 means 50+; exclude missing/out-of-range values |
| Race/Hispanic origin (`MRACEHISP`) | Pre-specified confounder | Seven groups, codes 1–7; exclude 8/blank |
| Education (`MEDUC`) | Pre-specified confounder | Eight levels, codes 1–8; exclude 9/blank |
| Pre-pregnancy conditions (`RF_PHYPE`, `RF_PDIAB`) | Pre-specified confounders | Y/N; exclude U/blank |
| Marital status, payment source, WIC, prenatal care, plurality, infant sex | Descriptive covariates | Valid documented categories; unknown codes become missing |

Variable roles, coding, and missing-data rules {.table .caption-top}

| Stage                             | Births    | Excluded at this step |
|:----------------------------------|:----------|:----------------------|
| Source records                    | 3,619,990 | NA                    |
| Recorded birthweight              | 3,616,290 | 3,700                 |
| Known CIG_REC smoking status      | 3,601,442 | 14,848                |
| Complete primary-model covariates | 3,509,939 | 91,503                |

Table 1: Included births in the primary analysis.

[Table 1](#tbl-cohort-flow) shows a breakdown of the included births in
the analysis. The final row is the complete-case cohort for the main
regression model. Subsequent descriptive tables use all births with
observed smoking and birthweight unless stated otherwise.

| Variable | Excluded responses | Percent of source records |
|:---|:---|:---|
| Smoking (CIG_REC) | 15,276 | 0.422% |
| Birthweight (DBWT) | 3,700 | 0.102% |
| Maternal age (MAGER) | 0 | 0.000% |
| Race/Hispanic origin (MRACEHISP) | 36,033 | 0.995% |
| Education (MEDUC) | 62,549 | 1.728% |
| Pre-pregnancy hypertension (RF_PHYPE) | 17,627 | 0.487% |
| Pre-pregnancy diabetes (RF_PDIAB) | 17,627 | 0.487% |

Table 2: Missing, unknown, or invalid primary-analysis fields among all
source records.

[Table 2](#tbl-missingness) reports each field separately because the
same birth can have multiple missing fields. Unknown smoking responses
are kept as missing rather than being classified as nonsmoking.

| Group | Births | Birthweight, mean (SD), g | Maternal age, mean, years | Smoking, % of known responses |
|:---|:---|:---|:---|:---|
| Included | 3,509,939 | 3249.3 (583.0) | 29.79 | 1.85 |
| Excluded | 110,051 | 3213.8 (626.4) | 30.32 | 1.73 |

Table 3: Characteristics of births included in or excluded from the
primary model.

[Table 3](#tbl-inclusion-comparison) shows lower average birthweight
among births excluded from the primary model. This is worth noting since
we proceed with complete-case selection.

## Exploratory Analysis

| Reported smoking | Births | Mean (SD), g | Median \[Q1, Q3\], g | Low birthweight (\<2500 g) | Percent of cohort |
|:---|:---|:---|:---|:---|:---|
| No | 3,534,784 | 3253.3 (582.1) | 3290 \[2950, 3620\] | 8.24% | 98.15% |
| Yes | 66,658 | 3006.1 (625.9) | 3060 \[2680, 3402\] | 17.20% | 1.85% |

Table 4: Birthweight by reported smoking among births with observed
exposure and outcome.

[Table 4](#tbl-birthweight-smoking) shows lower mean birthweight and a
higher proportion below 2500 g among births with reported smoking.

| Variable | Category | No | Yes |
|:---|:---|:---|:---|
| Maternal age | Years | 29.80 (5.78) | 30.31 (5.68) |
| Education | 8th grade or less | 112,201 (3.2%) | 1,615 (2.4%) |
| Education | Associate degree | 284,834 (8.2%) | 3,413 (5.2%) |
| Education | Bachelor’s degree | 815,942 (23.5%) | 1,802 (2.7%) |
| Education | Doctorate or professional degree | 121,231 (3.5%) | 73 (0.1%) |
| Education | Grades 9–12, no diploma | 250,258 (7.2%) | 15,112 (22.9%) |
| Education | High school graduate or GED | 933,642 (26.9%) | 30,226 (45.8%) |
| Education | Master’s degree | 394,128 (11.3%) | 406 (0.6%) |
| Education | Some college, no degree | 564,654 (16.2%) | 13,350 (20.2%) |
| Pre-pregnancy diabetes | No | 3,470,858 (98.6%) | 64,618 (97.9%) |
| Pre-pregnancy diabetes | Yes | 48,283 (1.4%) | 1,390 (2.1%) |
| Pre-pregnancy hypertension | No | 3,395,645 (96.5%) | 61,643 (93.4%) |
| Pre-pregnancy hypertension | Yes | 123,496 (3.5%) | 4,365 (6.6%) |
| Race/Hispanic origin | Hispanic | 969,096 (27.7%) | 5,247 (7.9%) |
| Race/Hispanic origin | Non-Hispanic AIAN | 21,329 (0.6%) | 1,657 (2.5%) |
| Race/Hispanic origin | Non-Hispanic Asian | 223,249 (6.4%) | 277 (0.4%) |
| Race/Hispanic origin | Non-Hispanic Black | 446,562 (12.8%) | 8,208 (12.4%) |
| Race/Hispanic origin | Non-Hispanic NHOPI | 9,969 (0.3%) | 105 (0.2%) |
| Race/Hispanic origin | Non-Hispanic White | 1,740,583 (49.7%) | 47,632 (71.9%) |
| Race/Hispanic origin | Non-Hispanic multiple races | 91,286 (2.6%) | 3,113 (4.7%) |

Table 5: Pre-specified confounders by reported smoking; categorical
entries are n (%) among non-missing responses.

[Table 5](#tbl-confounders-smoking) indicates that mean maternal age is
similar by smoking group, while educational and racial/Hispanic-origin
composition differ more. These imbalances support examining adjusted
associations.

| Variable | Role | Timing | Category | No | Yes |
|:---|:---|:---|:---|:---|:---|
| Infant sex | Descriptive context | Birth; not a confounder | Male | 1,806,057 (51.1%) | 34,037 (51.1%) |
| Infant sex | Descriptive context | Birth; not a confounder | Female | 1,728,727 (48.9%) | 32,621 (48.9%) |
| Marital status | Additional candidate | Pre-pregnancy/social context | Married | 1,960,999 (62.4%) | 16,245 (24.9%) |
| Marital status | Additional candidate | Pre-pregnancy/social context | Unmarried | 1,182,286 (37.6%) | 49,002 (75.1%) |
| Payment source for delivery | Additional candidate | Pregnancy/social context | Medicaid | 1,340,440 (38.2%) | 50,289 (76.1%) |
| Payment source for delivery | Additional candidate | Pregnancy/social context | Private insurance | 1,889,363 (53.9%) | 12,284 (18.6%) |
| Payment source for delivery | Additional candidate | Pregnancy/social context | Self pay | 158,828 (4.5%) | 1,801 (2.7%) |
| Payment source for delivery | Additional candidate | Pregnancy/social context | Other | 119,865 (3.4%) | 1,740 (2.6%) |
| Plurality | Descriptive context | Pregnancy; not a primary confounder | Single | 3,427,933 (97.0%) | 64,357 (96.5%) |
| Plurality | Descriptive context | Pregnancy; not a primary confounder | Twin | 104,563 (3.0%) | 2,270 (3.4%) |
| Plurality | Descriptive context | Pregnancy; not a primary confounder | Triplet | 2,184 (0.1%) | 31 (0.0%) |
| Plurality | Descriptive context | Pregnancy; not a primary confounder | Quadruplet or higher | 104 (0.0%) | 0 (0.0%) |
| Prenatal care began | Descriptive context | Pregnancy; possibly downstream | Months 1–3 | 2,660,554 (76.6%) | 38,897 (59.5%) |
| Prenatal care began | Descriptive context | Pregnancy; possibly downstream | Months 4–6 | 593,091 (17.1%) | 15,617 (23.9%) |
| Prenatal care began | Descriptive context | Pregnancy; possibly downstream | Months 7–final | 146,943 (4.2%) | 5,428 (8.3%) |
| Prenatal care began | Descriptive context | Pregnancy; possibly downstream | No prenatal care | 71,256 (2.1%) | 5,431 (8.3%) |
| WIC receipt | Additional candidate | Pregnancy/social context | No | 2,375,231 (69.0%) | 30,974 (48.0%) |
| WIC receipt | Additional candidate | Pregnancy/social context | Yes | 1,067,995 (31.0%) | 33,537 (52.0%) |

Table 6: Additional descriptive covariates by reported smoking; n (%)
among non-missing responses.

[Table 6](#tbl-additional-covariates) describes social and clinical
context not included in the primary adjustment set. In particular,
plurality and infant sex are determinants or descriptors of birthweight
rather than causes of maternal smoking, and prenatal care could be
downstream of smoking-related circumstances. We therefore do not add
variables solely because their distributions differ by smoking.

![Overlapping birthweight distributions for births with and without
reported maternal
smoking.](nchs_analysis_files/figure-html/fig-birthweight-distribution-1.png)

Figure 1: Birthweight distributions by reported smoking; 100-g bins
normalized within smoking group.

[Figure 1](#fig-birthweight-distribution) shows substantial overlap
between the groups, with the smoking distribution shifted toward lower
birthweights. The overlap is a useful reminder that the exposure
coefficient summarizes a difference in group means rather than an
outcome determined for every birth.

![Two lines compare mean birthweight across eight maternal education
categories by smoking
status.](nchs_analysis_files/figure-html/fig-education-birthweight-1.png)

Figure 2: Mean birthweight by maternal education and reported smoking;
unadjusted.

[Figure 2](#fig-education-birthweight) shows lower average birthweight
with reported smoking within education categories. Average birthweight
also tends to rise with education, illustrating why socioeconomic
measurement matters, although this plot alone does not demonstrate
confounding or an independent education effect.

![Mean birthweight by maternal age for each smoking group, with
variation at sparsely represented
ages.](nchs_analysis_files/figure-html/fig-age-birthweight-1.png)

Figure 3: Mean birthweight by maternal age and reported smoking;
unadjusted. Maternal age 50 includes ages 50 and older.

[Figure 3](#fig-age-birthweight) suggests a nonlinear age pattern and
generally lower mean birthweight with smoking across much of the age
range. Means at the youngest and oldest ages are based on smaller groups
and are more variable. This descriptive pattern does not by itself
justify adding a more complicated age term to the primary model.

![Paired points compare mean birthweight in seven race and
Hispanic-origin categories by smoking
status.](nchs_analysis_files/figure-html/fig-race-birthweight-1.png)

Figure 4: Mean birthweight by maternal race/Hispanic origin and reported
smoking; unadjusted.

[Figure 4](#fig-race-birthweight) shows that mean birthweight differs
across racial/Hispanic-origin categories and that smoking-group
comparisons also vary in sample size.

![Faceted bars show smoking prevalence by marital status, payment
source, and WIC
receipt.](nchs_analysis_files/figure-html/fig-candidate-smoking-1.png)

Figure 5: Reported smoking prevalence across selected social covariates;
percentages use non-missing category responses.

[Figure 5](#fig-candidate-smoking) shows that smoking prevalence varies
across marital status, payment source, and WIC categories. These
variables capture related aspects of social and economic context, but
association with smoking alone does not necessarily make them
confounders.

## Modeling (regression)

We fit two linear regressions with birthweight in grams as the outcome.
The unadjusted model includes reported smoking only; the primary
adjusted model adds the five pre-specified confounders. The smoking
coefficient is the estimated difference in mean birthweight for Yes
versus No, conditional on the other covariates in the adjusted model. We
retain all pre-specified covariates regardless of statistical
significance and do not add gestational age or other descriptive
covariates.

Each p-value tests whether a coefficient is zero, conditional on the
other terms in the model. We use p \< 0.05 as the significance
threshold, while emphasizing coefficient sizes and confidence intervals
because the large sample can make small differences statistically
significant.

#### Unadjusted model

| Term | Estimate (g) | SE (g) | Statistic | p-value | 95% CI (g) | Significant at 0.05 |
|:---|---:|---:|---:|:---|:---|:---|
| Intercept | 3253.82 | 0.31 | 10375.44 | \<0.001 | \[3253.21, 3254.44\] | Yes |
| Reported smoking: Yes vs No | -245.09 | 2.30 | -106.42 | \<0.001 | \[-249.60, -240.57\] | Yes |

Table 7: Unadjusted linear regression coefficients for birthweight in
grams.

[Table 7](#tbl-unadjusted-coefficients) shows that reported smoking is
associated with 245.1 g lower mean birthweight (p \< 0.001). The
intercept is the estimated mean among births without reported smoking.
This is the crude association without covariate adjustment.

#### Primary adjusted model

| Term | Estimate (g) | SE (g) | Statistic | p-value | 95% CI (g) | Significant at 0.05 |
|:---|---:|---:|---:|:---|:---|:---|
| Intercept | 3232.58 | 1.74 | 1859.45 | \<0.001 | \[3229.17, 3235.98\] | Yes |
| Reported smoking: Yes vs No | -235.78 | 2.30 | -102.63 | \<0.001 | \[-240.29, -231.28\] | Yes |
| Maternal age (per year) | 2.14 | 0.06 | 36.48 | \<0.001 | \[2.03, 2.26\] | Yes |
| Race/Hispanic origin: Non-Hispanic Black | -246.14 | 0.98 | -251.40 | \<0.001 | \[-248.05, -244.22\] | Yes |
| Race/Hispanic origin: Non-Hispanic AIAN | 3.07 | 3.83 | 0.80 | 0.423 | \[-4.44, 10.57\] | No |
| Race/Hispanic origin: Non-Hispanic Asian | -214.93 | 1.31 | -163.60 | \<0.001 | \[-217.51, -212.36\] | Yes |
| Race/Hispanic origin: Non-Hispanic NHOPI | -37.27 | 5.79 | -6.43 | \<0.001 | \[-48.63, -25.92\] | Yes |
| Race/Hispanic origin: Non-Hispanic multiple races | -74.73 | 1.93 | -38.79 | \<0.001 | \[-78.51, -70.95\] | Yes |
| Race/Hispanic origin: Hispanic | -67.01 | 0.77 | -87.27 | \<0.001 | \[-68.51, -65.50\] | Yes |
| Education: 8th grade or less | 19.30 | 1.82 | 10.61 | \<0.001 | \[15.74, 22.87\] | Yes |
| Education: Grades 9–12, no diploma | -34.64 | 1.27 | -27.35 | \<0.001 | \[-37.12, -32.15\] | Yes |
| Education: Some college, no degree | 25.82 | 0.96 | 26.77 | \<0.001 | \[23.93, 27.71\] | Yes |
| Education: Associate degree | 41.81 | 1.24 | 33.71 | \<0.001 | \[39.38, 44.24\] | Yes |
| Education: Bachelor’s degree | 71.33 | 0.93 | 76.38 | \<0.001 | \[69.50, 73.17\] | Yes |
| Education: Master’s degree | 61.25 | 1.18 | 52.11 | \<0.001 | \[58.94, 63.55\] | Yes |
| Education: Doctorate or professional degree | 42.46 | 1.82 | 23.29 | \<0.001 | \[38.88, 46.03\] | Yes |
| Pre-pregnancy hypertension: Yes vs No | -241.43 | 1.66 | -145.54 | \<0.001 | \[-244.69, -238.18\] | Yes |
| Pre-pregnancy diabetes: Yes vs No | 37.01 | 2.62 | 14.10 | \<0.001 | \[31.87, 42.15\] | Yes |

Table 8: Primary linear regression coefficients. Race/Hispanic origin is
compared with non-Hispanic White and education with high school
graduate/GED.

In [Table 8](#tbl-primary-coefficients), the smoking association is
-235.8 g (95% CI -240.3 to -231.3, p \< 0.001) after adjustment. The
modest improvement from the crude estimate suggests that these
covariates account for only part of the unadjusted difference.
Categorical coefficients describe contrasts with the reference groups
rather than overall tests of the full covariates. The primary model’s
$`R^2`$ is 0.039, indicating substantial unexplained individual
variation.

![Lines show root-mean-square residuals across fitted birthweight bins
for each smoking
group.](nchs_analysis_files/figure-html/fig-model-diagnostics-1.png)

Figure 6: Residual spread by fitted birthweight and reported smoking;
100 equal-count fitted-value bins per group.

[Figure 6](#fig-model-diagnostics) shows that residual spread varies
across fitted values and smoking groups. Thus, the reported conventional
standard errors rely on assumptions that may not hold exactly. However,
this diagnostic does not address residual confounding or dependence
among births to the same mother.

## Conclusions

Among 2025 U.S. live births with complete primary-model data, reported
maternal smoking was associated with lower mean birthweight before and
after adjustment for the five pre-specified confounders. The primary
adjusted difference was -235.8 g (95% CI -240.3 to -231.3).

## Limitations

This analysis is limited and does not do a thorough sensitivity
analysis. Regarding our main predictor, smoking is self-reported and may
be underreported or otherwise misclassified. `CIG_REC` does not measure
dose, intensity, timing, or duration, so the binary exposure cannot
distinguish different smoking patterns. Complete-case exclusions are
also worth noting. [Table 3](#tbl-inclusion-comparison) shows that
excluded births have lower average birthweight than included births.
These descriptive differences cannot establish that the data are missing
at random or determine how selection affects the adjusted estimate.

There may be confounding from unmeasured or imperfectly measured social,
behavioral, and clinical factors such as education and race/Hispanic
origin. The low $`R^2`$ reflects substantial unexplained variation;
therefore, while the very large sample produces narrow confidence
intervals, statistical precision does not remove systematic bias.

Agrawal, Arpana, Jeffrey Scherrer, Julia D. Grant, et al. 2010. “The
Effects of Maternal Smoking During Pregnancy on Offspring Outcomes.”
*Preventive Medicine* 50 (1-2): 13.
<https://doi.org/10.1016/j.ypmed.2009.12.009>.
