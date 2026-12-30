*My personal project analyzing the relationship between the number of games a publisher releases and its total global sales.*

**Question:** Is there a relationship between the number of games a publisher releases and their overall global sales?


**H₀:** There is no relationship between the number of games a publisher releases and their overall global sales.

**Hₐ:** There is a relationship between the number of games a publisher releases and their overall global sales.


**Dataset Used:** PS4_GamesSales.csv

**Methods Used:** Linear Regression, EDA

**Graphs Used:** Scatterplot, Q-Q Plot, Histogram

**Results:** Both regressions found a statistically significant positive relationship, so the null hypothesis was rejected.

| Publishers included | Number of publishers | R² | p-value |
|---|---|---|---|
| All publishers | 152 | 0.539 | < 0.001 |
| More than 10 games released | 23 | 0.283 | 0.009 |

Across all publishers, the number of games released explains about 53.9% of the variation in total global sales. Among publishers with more than 10 games, it explains about 28.3%, so the relationship is weaker for larger publishers.

**Limitations:** The results cannot necessarily be generalized throughout the gaming industry, as the dataset only contains PS4 games. The residuals were also not normally distributed, so the p-values should be read with caution.

**Conclusion:** The data and analysis show that there is a significant relationship between the number of games released and global sales. However, the relationship is weaker among publishers with more than 10 games, and it does not necessarily hold true for the entire gaming industry.


