# Final Project Proposal

## NCHS Birth Database

How does maternal cigarette smoking relate to infant birthweight? To
analyze this we will use the NCHS birth data and the population will
include all live births in 2025. Exposure variables include maternal
smoking during pregnancy through the recorded cigarette counts. Unknown
or missing responses will be excluded from the analysis. The outcome is
infant birth weight in grams which we can compare to another systematic
review that found that maternal smoking during pregnancy is linked to a
birth weight reduction of approximately 250 grams ([Abraham et al.
2017](#ref-Abraham2017)). Some confounders include maternal age, race,
education (a common proxy for socioeconomic status), pre-existing
hypertenstion and pre-existing diabetes. Agrawal et al.
([2010](#ref-Agrawal2010)) provides strong justification for treating
maternal education as a key socioeconomic confounder.

## NBA Stats

How well does an NBA player’s individual performance and their team’s
record predict whether or not they will be selected as an All-Star. The
dataset will include player and team record data from the 1979-1980 NBA
season through the 2025-2026 season. Mandić et al.
([2019](#ref-Mandic2019)) model long-term longitudinal trends in the
NBA, documenting how 3-point shot frequency, assist rates, and foul
distributions have evolved over time. Because of the introduction of the
3-point shot, we are limiting to after the 1979 season, when it was
introduced. Exposure variables include player individual per-game
statistics such as points, 3-point shots made, field-goal percentage,
rebounds, assists, steals, blocks, personal fouls and turnovers as well
as their team’s total wins. Ibáñez et al. ([2008](#ref-Ibanez2008))
specifically argue for evaluating cumulative, season-long success using
season-aggregated box-score metrics normalized across playing time.
Hence, These will be calculated as averages over all games played by
each player, As a result, there should be no missing values for the
aggregates once data is cleaned. The outcome variable will be All-Star
Selection at the end of the year. This is a binary outcome variable so
we will likely use logistic regression for the final model. The team’s
win record, the previous year’s win record and team fanbase size may be
confounders for this dataset, since all-star selection has an element of
popularity and familiarity.

Abraham, Miriam, Salem Alramadhan, Carmen Iniguez, et al. 2017. “A
Systematic Review of Maternal Smoking During Pregnancy and Fetal
Measurements with Meta-Analysis.” *PLoS ONE* (United States) 12 (2):
e0170946. <https://doi.org/10.1371/journal.pone.0170946>.

Agrawal, Arpana, Jeffrey Scherrer, Julia D. Grant, et al. 2010. “The
Effects of Maternal Smoking During Pregnancy on Offspring Outcomes.”
*Preventive Medicine* 50 (1-2): 13.
<https://doi.org/10.1016/j.ypmed.2009.12.009>.

Ibáñez, Sergio J., Jaime Sampaio, Sebastian Feu, Alberto Lorenzo, Miguel
A. Gómez, and Enrique Ortega. 2008. “Basketball Game-Related Statistics
That Discriminate Between Teams’ Season-Long Success.” *European Journal
of Sport Science* 8 (6): 369–72.
<https://doi.org/10.1080/17461390802261470>.

Mandić, Radivoj, Saša Jakovljević, Frane Erčulj, and Erik Štrumbelj.
2019. “Trends in NBA and Euroleague Basketball: Analysis and Comparison
of Statistical Data from 2000 to 2017.” *PLoS ONE* (United States) 14
(10): e0223524. <https://doi.org/10.1371/journal.pone.0223524>.
