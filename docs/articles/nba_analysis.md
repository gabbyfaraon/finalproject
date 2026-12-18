# Predicting NBA All-Star Selection from Player Performance and Team Record

## Objective

**How well do an NBA player’s individual performance and team’s record
predict All-Star selection?** The main covariates of interest are a
player’s per-season performance statistics and their team’s win-loss
record and the binary outcome is selection for that season’s All-Star
Game. We compare fit across different logistic regression models
incorporating various covariates and mixed effects.

## Data and provenance

The analysis uses Sumitro Datta’s [NBA Stats
(1947–present)](https://www.kaggle.com/datasets/sumitrodatta/nba-aba-baa-stats)
dataset on Kaggle. Its documentation describes regular-season data from
Basketball-Reference that includes player information and statistics in
a variety of categories. It also includes detailed team and match
information across seasons and including leagues before the NBA was
consolidated.

Three local CSVs in `data/NBA Stats Data/` are read directly by this
vignette:

- `Player Per Game.csv`: player-season per-game statistics, age,
  position, and games played.
- `All-Star Selections.csv`: selected players and season, including
  replacement selections.
- `Team Summaries.csv`: team records, arena, and attendance.

Player tables join by `(player_id, season)`; team stints join by
`(team abbreviation, season)`. The All-Star table’s `team` identifies
the All-Star squad, which includes all players selected into that
All-Star team.`season` denotes the season-ending year.

## Data cleaning

We retain seasons ending in 1980–2026 except 1999, wherein the NBA
lockdown occurred and no All-Stars were selected. The partial 2027
season is also excluded because its All-Star Game has not occurred and
games are still ongoing.

`2TM`/`3TM` statistics are used for season totals where players play for
multiple teams. Even if they are traded, we are still able to track
their seasons. Current and previous-season team winning percentages are
games-weighted across stints within each team. Winning percentage is
used to accommodate unequal number of games across some seasons. The
attendance proxy is games-weighted across observed stints, with
all-missing stints retained as missing rather than zero.

| Decision | Handling |
|----|----|
| Outcome | Match selection on `(player_id, season)`; include replacement selections |
| Traded players | Keep season-total statistics; games-weight team context across stints |
| Previous-season record | Team history with consecutive years required; no gap-filling or zero substitution |
| Uneven seasons | Winning percentage rather than raw wins |
| Percentages | Undefined at zero attempts; no mean imputation |
| Names and teams | Latest spelling per `player_id`; remove League Average rows |
| Attendance | Attendance per game is an imperfect fan-support proxy, not capacity or fanbase size |

Table 1: Data-construction decisions for the player-season analysis.

[Table 1](#tbl-cleaning) summarizes the main reproducibility decisions.

We note that Magic Johnson’s 1992 selection has no per-game row because
he retired before that season, so the player-statistics cohort cannot
include it. Percentage fields can be undefined when no shot was
attempted. The descriptive cohort has 20,110 player-seasons from 3,803
players and 1,182 selections; team-winning percentage is complete.

## Exploratory analysis

[Table 2](#tbl-descriptive) summarizes the proposed performance
variables and player/team context. These pooled comparisons are
descriptive and unadjusted for other covariates. The shown per-game
statistics are also not adjusted for within-game playing time or pace
([Ibáñez et al. 2008](#ref-Ibanez2008)).

| Variable | Not selected mean | All-Star mean | Missing (n) |
|:---|---:|---:|---:|
| Points/game | 7.705 | 21.754 | 0 |
| 3-pointers made/game | 0.498 | 1.002 | 0 |
| Field-goal percentage (%) | 44.223 | 49.112 | 69 |
| Rebounds/game | 3.379 | 7.213 | 0 |
| Assists/game | 1.770 | 4.734 | 0 |
| Steals/game | 0.633 | 1.298 | 0 |
| Blocks/game | 0.390 | 0.908 | 0 |
| Fouls/game | 1.858 | 2.578 | 0 |
| Turnovers/game | 1.149 | 2.758 | 0 |
| Current team win proportion | 0.488 | 0.602 | 0 |
| Previous-season team win proportion | 0.494 | 0.576 | 346 |
| Attendance/game | 15811.649 | 16451.869 | 154 |
| Age (years) | 26.450 | 27.547 | 0 |
| Teams played for | 1.128 | 1.018 | 0 |
| Games played | 52.136 | 72.919 | 0 |
| Minutes/game | 19.390 | 35.722 | 0 |

Table 2: Unadjusted means by All-Star status in the cleaned
player-season cohort. Missing counts apply to the entire cohort.

[Table 2](#tbl-descriptive) shows substantial mean differences in
scoring, rebounding, assists, minutes, and current team record between
players selected to be All-Stars and players that were not selected.
Attendance and previous-season records do not indicate as large of a
difference between the groups.

![Faceted boxplots show higher scoring and overlapping distributions of
other performance statistics for All-Stars and unselected
player-seasons.](nba_analysis_files/figure-html/fig-performance-comparison-1.png)

Figure 1: Performance distributions by selection status. Boxplot hinges
are quartiles; y-scales differ among panels. Field-goal percentage
ranges from 0 to 100; other panels are counts per game.

As expected, the boxplots show that All-Stars generally perform better
and have higher performance statistics compared to those not selected.
Scoring separates the groups most visibly in
[Figure 1](#fig-performance-comparison), but all distributions overlap,
meaning there is no clear predictor that separates these groups,
according to these plots.

| Variable / cohort step | Not selected (n) | All-Star (n) | Total (n) | Total NA (%) |
|:---|---:|---:|---:|:---|
| Attendance/game | 139 | 15 | 154 | 0.8% |
| Field-goal percentage (%) | 69 | 0 | 69 | 0.3% |
| Previous-season team win proportion | 339 | 7 | 346 | 1.7% |
| Cleaned cohort: player-seasons | 18,928 | 1,182 | 20,110 | NA |
| Complete model sample: player-seasons (3,740 players) | 18,383 | 1,160 | 19,543 | NA |
| Excluded from model sample: player-seasons | 545 | 22 | 567 | NA |

Table 3: Covariate missingness and cohort flow. Covariate rows show
unavailable counts; cohort rows show player-season counts. Missing
percentages use all cleaned player-seasons.

The only unavailable primary predictors are previous-season record,
attendance, and undefined field-goal percentage
([Table 3](#tbl-covariate-missingness)). Attendance gaps include older
seasons and COVID-restricted seasons. Model comparisons use complete
cases so that changes in estimates or fit are not caused by different
input rows. This approach comes with limitations to be discussed in a
later section.

![Correlation heatmap showing strong correlations among points,
two-pointers, and turnovers and moderate correlation between current and
previous-season winning
percentage.](nba_analysis_files/figure-html/fig-covariate-correlation-1.png)

Figure 2: Pearson correlations among complete-case continuous model
covariates. Two-pointers made is included only for the era extension.

Points, two-pointers made, and turnovers are strongly correlated in
[Figure 2](#fig-covariate-correlation) as well as
current/previous-season records.

![Faceted plots show All-Star selection rates generally increasing with
current and previous-season team winning percentage and attendance, with
overlapping uncertainty
intervals.](nba_analysis_files/figure-html/fig-team-context-rates-1.png)

Figure 3: Unadjusted All-Star proportions within quintiles of each
team-context variable. Q1 is lowest and Q5 highest; points show exact
binomial 95% intervals. Approximately 4,000 player-seasons contribute to
each point.

[Figure 3](#fig-team-context-rates) suggests increasing selection
proportions at higher team winning percentages, which makes sense as
winningness is often associated with popularity. However, attendance and
previous-season record have less regular patterns.

### Era context

League shooting volume has changed substantially, motivating the season
and era model extensions ([Mandić et al. 2019](#ref-Mandic2019)).

![Line chart of stable or declining two-point production and increasing
three-point production across seasons from 1980 through
2026.](nba_analysis_files/figure-html/fig-scoring-era-1.png)

Figure 4: Mean made two- and three-point field goals per player-game by
season. Lines stop at excluded season 1999 and resume in 2000.

[Figure 4](#fig-scoring-era) shows rising three-point production
alongside a decline in two-point production. It motivates testing
whether shooting associations vary over time but does not itself show
changing selection probabilities.

## Regression modeling

We fit a mixed logistic regression with a random intercept for
`player_id` since unique players across-season performances are
correlated. We also standardize covariates. Player performance contains
the proposed per-game statistics plus age and teams played for as
context. The main model adds current winning percentage, previous-season
winning percentage, and attendance per game. The era extension adds
season random intercepts, centered decade
(`era = (season - 2005.7) / 10`), two-pointers made, and
two-/three-point interactions with era.

All three models use 19,543 complete player-seasons from 3,740 players,
including 1,160 selections. This removes 567 rows (22 selections); the
selection rate is 5.9% among included rows and 3.9% among excluded rows.

The coefficient tables below report each model’s fixed effects.
Predictors are standardized, so continuous coefficients compare
one-standard-deviation differences. p-values come from Wald z
statistics; significance marks use `***` for p \< 0.001, `**` for p \<
0.01, and `*` for p \< 0.05.

| Predictor | Log-odds | SE | z | p | OR | OR 95% CI | Significance |
|:---|---:|---:|---:|:---|---:|:---|:---|
| Points/game | 2.826 | 0.140 | 20.165 | \<0.001 | 16.877 | 12.82–22.21 | \*\*\* |
| 3-pointers made/game | -0.113 | 0.070 | -1.616 | 0.106 | 0.893 | 0.78–1.02 |  |
| Field-goal percentage (%) | 0.680 | 0.152 | 4.458 | \<0.001 | 1.973 | 1.46–2.66 | \*\*\* |
| Rebounds/game | 0.675 | 0.092 | 7.308 | \<0.001 | 1.965 | 1.64–2.35 | \*\*\* |
| Assists/game | 0.631 | 0.093 | 6.786 | \<0.001 | 1.879 | 1.57–2.25 | \*\*\* |
| Steals/game | 0.402 | 0.082 | 4.898 | \<0.001 | 1.495 | 1.27–1.76 | \*\*\* |
| Blocks/game | 0.498 | 0.071 | 6.970 | \<0.001 | 1.645 | 1.43–1.89 | \*\*\* |
| Fouls/game | -0.542 | 0.122 | -4.458 | \<0.001 | 0.581 | 0.46–0.74 | \*\*\* |
| Turnovers/game | 0.059 | 0.125 | 0.471 | 0.638 | 1.061 | 0.83–1.36 |  |
| Age (years) | 0.572 | 0.072 | 7.979 | \<0.001 | 1.772 | 1.54–2.04 | \*\*\* |
| Teams played for | -0.444 | 0.116 | -3.824 | \<0.001 | 0.642 | 0.51–0.81 | \*\*\* |

Table 4: Player-performance mixed logistic model: conditional log-odds
coefficients per one-SD increase, standard errors, Wald z statistics,
p-values, odds ratios with 95% Wald intervals, and significance marks
(defined in the text; intercept omitted).

In [Table 4](#tbl-performance-model), points, field-goal percentage,
rebounds, assists, steals, blocks, personal fouls, age, and teams played
for are significant at the 0.05 level. Three-pointers made (p = 0.106)
and turnovers (p = 0.638) are not significant after conditioning on the
other performance statistics.

| Predictor | Log-odds | SE | z | p | OR | OR 95% CI | Significance |
|:---|---:|---:|---:|:---|---:|:---|:---|
| Points/game | 2.967 | 0.151 | 19.625 | \<0.001 | 19.425 | 14.44–26.12 | \*\*\* |
| 3-pointers made/game | -0.213 | 0.073 | -2.933 | 0.003 | 0.808 | 0.70–0.93 | \*\* |
| Field-goal percentage (%) | -0.022 | 0.173 | -0.127 | 0.899 | 0.978 | 0.70–1.37 |  |
| Rebounds/game | 0.704 | 0.095 | 7.427 | \<0.001 | 2.023 | 1.68–2.44 | \*\*\* |
| Assists/game | 0.423 | 0.096 | 4.420 | \<0.001 | 1.527 | 1.27–1.84 | \*\*\* |
| Steals/game | 0.319 | 0.084 | 3.822 | \<0.001 | 1.376 | 1.17–1.62 | \*\*\* |
| Blocks/game | 0.483 | 0.072 | 6.698 | \<0.001 | 1.621 | 1.41–1.87 | \*\*\* |
| Fouls/game | -0.506 | 0.124 | -4.073 | \<0.001 | 0.603 | 0.47–0.77 | \*\*\* |
| Turnovers/game | 0.568 | 0.133 | 4.274 | \<0.001 | 1.765 | 1.36–2.29 | \*\*\* |
| Age (years) | 0.453 | 0.077 | 5.854 | \<0.001 | 1.573 | 1.35–1.83 | \*\*\* |
| Teams played for | -0.219 | 0.123 | -1.790 | 0.074 | 0.803 | 0.63–1.02 |  |
| Current team win proportion | 1.430 | 0.097 | 14.712 | \<0.001 | 4.180 | 3.45–5.06 | \*\*\* |
| Previous-season team win proportion | 0.096 | 0.082 | 1.175 | 0.240 | 1.101 | 0.94–1.29 |  |
| Attendance/game | 0.096 | 0.069 | 1.378 | 0.168 | 1.100 | 0.96–1.26 |  |

Table 5: Primary mixed logistic model adding team context: conditional
log-odds coefficients per one-SD increase, standard errors, Wald z
statistics, p-values, odds ratios with 95% Wald intervals, and
significance marks (defined in the text; intercept omitted).

![Forest plot of primary-model odds ratios showing large positive
associations for points and current team winning percentage and
intervals spanning one for field-goal percentage, teams played for,
previous-season winning percentage, and
attendance.](nba_analysis_files/figure-html/fig-primary-model-1.png)

Figure 5: Primary-model conditional odds ratios per
one-standard-deviation increase, holding other predictors and player
random intercept constant. Labels give OR \[95% Wald interval\]; dashed
line is OR = 1.

In [Table 5](#tbl-primary-model), points (OR 19.43, p \< 0.001) and
current team winning percentage (OR 4.18, p \< 0.001) have the largest
positive associations, as also displayed in
[Figure 5](#fig-primary-model). Rebounds, assists, steals, blocks,
turnovers, age, three-pointers made, and personal fouls are also
significant at the 0.05 level. Field-goal percentage (p = 0.899), teams
played for (p = 0.074), previous-season winning percentage (p = 0.240),
and attendance (p = 0.168) are not statistically significant. However,
the intervals for the previous-season and attendance terms include 1 so
they may not be statistically significant.

### Model fit and sensitivity

| Model                  |      AIC |      BIC | Player SD | Season SD |
|:-----------------------|---------:|---------:|----------:|----------:|
| Player performance     | 2921.650 | 3024.094 |     1.399 |        NA |
| Primary + team context | 2524.910 | 2650.996 |     1.185 |        NA |
| Era extension          | 2504.673 | 2670.161 |     1.128 |     0.202 |

Table 6: In-sample information criteria and random-effect standard
deviations on the common model-data set. Lower AIC/BIC is preferred, but
neither measures out-of-sample prediction.

In [Table 6](#tbl-model-fit), team context and era terms improve fit and
lower AIC. The primary model retains substantial player-level
heterogeneity (SD 1.18 on the log-odds scale).

| Predictor | Log-odds | SE | z | p | OR | OR 95% CI | Significance |
|:---|---:|---:|---:|:---|---:|:---|:---|
| Points/game | 3.570 | 0.408 | 8.755 | \<0.001 | 35.507 | 15.97–78.96 | \*\*\* |
| 3-pointers made/game | -0.179 | 0.173 | -1.036 | 0.300 | 0.836 | 0.60–1.17 |  |
| Field-goal percentage (%) | 0.183 | 0.182 | 1.005 | 0.315 | 1.200 | 0.84–1.71 |  |
| Rebounds/game | 0.798 | 0.098 | 8.173 | \<0.001 | 2.221 | 1.83–2.69 | \*\*\* |
| Assists/game | 0.521 | 0.099 | 5.258 | \<0.001 | 1.683 | 1.39–2.04 | \*\*\* |
| Steals/game | 0.228 | 0.086 | 2.650 | 0.008 | 1.255 | 1.06–1.49 | \*\* |
| Blocks/game | 0.513 | 0.072 | 7.164 | \<0.001 | 1.670 | 1.45–1.92 | \*\*\* |
| Fouls/game | -0.572 | 0.127 | -4.503 | \<0.001 | 0.564 | 0.44–0.72 | \*\*\* |
| Turnovers/game | 0.470 | 0.136 | 3.454 | \<0.001 | 1.600 | 1.23–2.09 | \*\*\* |
| Age (years) | 0.446 | 0.078 | 5.728 | \<0.001 | 1.563 | 1.34–1.82 | \*\*\* |
| Teams played for | -0.192 | 0.124 | -1.546 | 0.122 | 0.826 | 0.65–1.05 |  |
| Current team win proportion | 1.395 | 0.099 | 14.137 | \<0.001 | 4.036 | 3.33–4.90 | \*\*\* |
| Previous-season team win proportion | 0.085 | 0.082 | 1.028 | 0.304 | 1.088 | 0.93–1.28 |  |
| Attendance/game | 0.164 | 0.085 | 1.929 | 0.054 | 1.178 | 1.00–1.39 |  |
| 2-pointers made/game | -0.559 | 0.347 | -1.610 | 0.107 | 0.572 | 0.29–1.13 |  |
| Decade (centered) | -0.314 | 0.147 | -2.136 | 0.033 | 0.731 | 0.55–0.97 | \* |
| 3-pointers made/game × decade | -0.120 | 0.053 | -2.259 | 0.024 | 0.887 | 0.80–0.98 | \* |
| 2-pointers made/game × decade | 0.003 | 0.070 | 0.049 | 0.961 | 1.003 | 0.87–1.15 |  |

Table 7: Era-extension mixed logistic model: conditional log-odds
coefficients per one-SD increase, standard errors, Wald z statistics,
p-values, odds ratios with 95% Wald intervals, and significance marks
(defined in the text; intercept omitted). Main shooting terms refer to
centered season 2005.7; interactions are changes per decade.

In [Table 7](#tbl-era-coefficients), the three-pointer interaction with
decade is negative and significant (p = 0.024), while the two-pointer
interaction is not (p = 0.961). The centered decade main effect is also
significant (p = 0.033), but the main three- and two-pointer terms are
not significant at the 0.05 level. Most other covariates retain their
direction and significance; attendance is borderline (p = 0.054).

| Predictor | Log-odds | SE | z | p | OR | OR 95% CI | Significance |
|:---|---:|---:|---:|:---|---:|:---|:---|
| Points/game | 2.971 | 0.151 | 19.733 | \<0.001 | 19.509 | 14.52–26.20 | \*\*\* |
| 3-pointers made/game | -0.221 | 0.072 | -3.070 | 0.002 | 0.802 | 0.70–0.92 | \*\* |
| Field-goal percentage (%) | -0.095 | 0.172 | -0.555 | 0.579 | 0.909 | 0.65–1.27 |  |
| Rebounds/game | 0.724 | 0.094 | 7.732 | \<0.001 | 2.062 | 1.72–2.48 | \*\*\* |
| Assists/game | 0.424 | 0.095 | 4.446 | \<0.001 | 1.528 | 1.27–1.84 | \*\*\* |
| Steals/game | 0.303 | 0.083 | 3.646 | \<0.001 | 1.354 | 1.15–1.59 | \*\*\* |
| Blocks/game | 0.477 | 0.072 | 6.640 | \<0.001 | 1.611 | 1.40–1.85 | \*\*\* |
| Fouls/game | -0.508 | 0.123 | -4.127 | \<0.001 | 0.602 | 0.47–0.77 | \*\*\* |
| Turnovers/game | 0.547 | 0.132 | 4.154 | \<0.001 | 1.728 | 1.33–2.24 | \*\*\* |
| Age (years) | 0.445 | 0.077 | 5.793 | \<0.001 | 1.561 | 1.34–1.81 | \*\*\* |
| Teams played for | -0.223 | 0.122 | -1.827 | 0.068 | 0.800 | 0.63–1.02 |  |
| Current team win proportion | 1.443 | 0.095 | 15.152 | \<0.001 | 4.234 | 3.51–5.10 | \*\*\* |
| Previous-season team win proportion | 0.115 | 0.080 | 1.435 | 0.151 | 1.122 | 0.96–1.31 |  |

Table 8: Attendance-sensitivity mixed logistic model (attendance
omitted): conditional log-odds coefficients per one-SD increase,
standard errors, Wald z statistics, p-values, odds ratios with 95% Wald
intervals, and significance marks (defined in the text; intercept
omitted).

Removing attendance recovers 19,697 player-seasons and 1,175 selections.
The current-record OR changes from 4.18 to 4.23, and the previous-record
OR from 1.10 to 1.12. In [Table 8](#tbl-sensitivity-model), current team
winning percentage remains strongly significant (OR 4.23, p \< 0.001),
while previous-season winning percentage remains non-significant (OR
1.12, p = 0.151).

## Conclusions

Individual player performances, particularly through scoring, and team
record are strongly associated with All-Star selection. Adding team
context improves fit, while the era extension adds little predictive
benefit. The remaining player-level heterogeneity indicate that these
models do not fully represent the selection process.

## Limitations

This analysis is cursory and has several limitations. Changing voter
roles, conference/position rules, injuries and replacement selections,
and popularity are incompletely measured. Relationships for repeating
players and unequal historical selection mechanisms may not have been
accurately captured by the included covariates. Attendance reflects
arena capacity and possibly a team’s recent success but true market size
and fanbase are more difficult to measure

Regarding missinginess, complete-case fitting excludes 567
player-seasons, including 22 selections. There are also several missing
values for field-goal percentage and attendance.

Model choices were informed by prior full-sample exploration, and were
not thoroughly driven by sensitivity analysis. Additional work in
feature selection and a deeper look into available data may allow us to
capture some of the other relationships mentioned above. Further
analysis could also improve our model fit and accuracy.

Ibáñez, Sergio J., Jaime Sampaio, Sebastian Feu, Alberto Lorenzo, Miguel
A. Gómez, and Enrique Ortega. 2008. “Basketball Game-Related Statistics
That Discriminate Between Teams’ Season-Long Success.” *European Journal
of Sport Science* 8 (6): 369–72.
<https://doi.org/10.1080/17461390802261470>.

Mandić, Radivoj, Saša Jakovljević, Frane Erčulj, and Erik Štrumbelj.
2019. “Trends in NBA and Euroleague Basketball: Analysis and Comparison
of Statistical Data from 2000 to 2017.” *PLoS ONE* (United States) 14
(10): e0223524. <https://doi.org/10.1371/journal.pone.0223524>.
