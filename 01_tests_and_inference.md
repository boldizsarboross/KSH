# Tests and inference

[← Back to index](README.md)

With large n every normality test rejects on tiny deviations, so check the Q-Q plot alongside.

| Method | Use |
| --- | --- |
| [Descriptive stats](#descriptive-stats) | summarise a variable: mean, median, SD, quartiles, CV = SD / mean |
| [Confidence interval](#confidence-interval) | plausible range for the true parameter |
| [One-sample t-test](#one-sample-t-test) | mean vs a fixed value |
| [Two-sample t-test (Welch)](#two-sample-t-test-welch) | two independent group means |
| [Cohen's d](#cohens-d) | size of a difference between two means, in SD units |
| [Mann-Whitney U](#mann-whitney-u) | two independent groups when y is skewed or ordinal (t-test replacement) |
| [Paired t-test](#paired-t-test) | compare means among different groups (this can be before/after or male/female) |
| [Wilcoxon signed-rank](#wilcoxon-signed-rank) | same units measured twice when differences are skewed (paired t-test replacement) |
| [One-way ANOVA](#one-way-anova) | 3+ group means |
| [Kruskal-Wallis](#kruskal-wallis) | 3+ groups when y is skewed or ordinal (one-way ANOVA replacement) |
| [Chi-square test of independence](#chi-square-test-of-independence) | two categorical variables |
| [Cramér's V](#cramérs-v) | strength of the link between two categorical variables (chi-square only says if there is one) |
| [Pearson correlation](#pearson-correlation) | linear association of two numeric variables |
| [Spearman rank correlation](#spearman-rank-correlation) | monotone association using ranks; ordinal data or outliers |
| [Shapiro-Wilk](#shapiro-wilk) | normality |
| [Kolmogorov-Smirnov](#kolmogorov-smirnov) | sample vs a given distribution, or two samples vs each other |
| [Jarque-Bera](#jarque-bera) | normality via skewness and kurtosis |
| [Sampling and representativeness basics](#sampling-and-representativeness-basics) | is the sample a fair picture of the population; how precise are its shares |

### Descriptive stats

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| summarise a variable: mean, median, SD, quartiles, CV = SD / mean | – | – | mean far from median = skewed; CV compares spread across different units |

<details>
<summary><b>R skeleton</b></summary>

```r
summary(df$y)                                              # min, quartiles, median, mean, max
sd(df$y)
sd(df$y) / mean(df$y)                                      # coefficient of variation
quantile(df$y, c(0.10, 0.25, 0.50, 0.75, 0.90))

# by group x
aggregate(y ~ x, data = df,
          FUN = function(v) c(mean = mean(v), sd = sd(v), n = length(v)))
hist(df$y)
boxplot(y ~ x, data = df)
```

</details>

[↑ top](#tests-and-inference)

### Confidence interval

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| plausible range for the true parameter | – | random sample; normal sampling distribution (n > 30 via CLT) | mean: x̄ ± t · s / √n; 95% CI excluding the H0 value = significant at 5% |

<details>
<summary><b>R skeleton</b></summary>

```r
t.test(df$y, conf.level = 0.95)$conf.int                   # << confidence level

# CI for a proportion
prop.test(x = 120, n = 400, conf.level = 0.95)$conf.int    # << successes, trials
```

</details>

[↑ top](#tests-and-inference)

### One-sample t-test

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| mean vs a fixed value | μ = μ0 | independent obs; normal or n > 30 | p < 0.05 → reject H0 |

<details>
<summary><b>R skeleton</b></summary>

```r
t.test(df$y,                                               # H0: they are equal
       mu = 500000,                                        # << value under H0
       alternative = "two.sided")                          # << "less" / "greater" for one-sided
```

</details>

[↑ top](#tests-and-inference)

### Two-sample t-test (Welch)

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| two independent group means | μ1 = μ2 | independent groups; normal or n > 30 per group; Welch drops equal variances | report the difference and its CI |

<details>
<summary><b>R skeleton</b></summary>

```r
# x = grouping variable with exactly 2 levels
res <- t.test(y ~ x, data = df, var.equal = FALSE)         # FALSE = Welch
res

effectsize::cohens_d(y ~ x, data = df, pooled_sd = FALSE)  # effect size
```

</details>

[↑ top](#tests-and-inference)

### Cohen's d

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| size of a difference between two means, in SD units | – | roughly normal groups | 0.2 small, 0.5 medium, 0.8 large; report next to the t-test p-value |

<details>
<summary><b>R skeleton</b></summary>

```r
# x = grouping variable with exactly 2 levels
effectsize::cohens_d(y ~ x, data = df, pooled_sd = FALSE)  # FALSE matches Welch; TRUE = classic d

# by hand, pooled SD
g  <- split(df$y, df$x)
n1 <- length(g[[1]]); n2 <- length(g[[2]])
sp <- sqrt(((n1 - 1) * var(g[[1]]) + (n2 - 1) * var(g[[2]])) / (n1 + n2 - 2))
(mean(g[[1]]) - mean(g[[2]])) / sp
```

</details>

[↑ top](#tests-and-inference)

### Mann-Whitney U

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| two independent groups when y is skewed or ordinal (t-test replacement) | same distribution in both groups | independent groups; similar shape if you want to read it as a median difference | reject → one group tends to have higher values; report medians |

<details>
<summary><b>R skeleton</b></summary>

```r
# x = grouping variable with exactly 2 levels
wilcox.test(y ~ x, data = df, exact = FALSE)
aggregate(y ~ x, data = df, FUN = median)                  # report the medians
effectsize::rank_biserial(y ~ x, data = df)                # effect size: -1 to 1
```

</details>

[↑ top](#tests-and-inference)

### Paired t-test

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| same units measured twice | mean difference = 0 | differences roughly normal | test on the differences |

<details>
<summary><b>R skeleton</b></summary>

```r
t.test(df$y_after, df$y_before, paired = TRUE) # , alternative = "greater"             # << two measurements of y, same units, same row order

# it says: first term - second term
```

</details>

[↑ top](#tests-and-inference)

### Wilcoxon signed-rank

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| same units measured twice when differences are skewed (paired t-test replacement) | median difference = 0 | differences roughly symmetric | reject → systematic change between the two measurements |

<details>
<summary><b>R skeleton</b></summary>

```r
wilcox.test(df$y_after, df$y_before, paired = TRUE,        # << two measurements of y, same units, same row order
            exact = FALSE)
median(df$y_after - df$y_before)                           # typical change
```

</details>

[↑ top](#tests-and-inference)

### One-way ANOVA

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| 3+ group means | all means equal | normal residuals; equal variances (Levene); independence | significant F → at least one differs; Tukey post-hoc says which |

<details>
<summary><b>R skeleton</b></summary>

```r
df$x <- factor(df$x)                                       # x = grouping variable
fit <- aov(y ~ x, data = df)
summary(fit)

car::leveneTest(y ~ x, data = df)                          # H0: equal variances
shapiro.test(residuals(fit))                               # H0: normal residuals
TukeyHSD(fit)                                              # which pairs differ

oneway.test(y ~ x, data = df, var.equal = FALSE)           # Welch ANOVA if Levene rejects
```

</details>

[↑ top](#tests-and-inference)

### Kruskal-Wallis

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| 3+ groups when y is skewed or ordinal (one-way ANOVA replacement) | all groups have the same distribution | independent groups; similar shapes for a median reading | reject → at least one group differs; pairwise Wilcoxon with Holm says which |

<details>
<summary><b>R skeleton</b></summary>

```r
df$x <- factor(df$x)                                       # x = grouping variable
kruskal.test(y ~ x, data = df)
pairwise.wilcox.test(df$y, df$x, p.adjust.method = "holm", exact = FALSE)  # which pairs differ
aggregate(y ~ x, data = df, FUN = median)
effectsize::rank_epsilon_squared(y ~ x, data = df)         # effect size: 0 to 1
```

</details>

[↑ top](#tests-and-inference)

### Chi-square test of independence

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| two categorical variables | independent | expected count ≥ 5 per cell | Cramér's V gives strength (0 to 1) |

<details>
<summary><b>R skeleton</b></summary>

```r
tab <- table(df$x, df$y)                                   # both categorical
tab
res <- chisq.test(tab)
res
res$expected                                               # check: expected counts >= 5

fisher.test(tab, simulate.p.value = TRUE)                  # if expected counts are small

cramers_v <- sqrt(unname(res$statistic) / (sum(tab) * (min(dim(tab)) - 1)))
cramers_v
```

</details>

[↑ top](#tests-and-inference)

### Cramér's V

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| strength of the link between two categorical variables (chi-square only says if there is one) | – | built from the chi-square statistic of the same table | 0 = none, 1 = perfect; for a 2x2 table about 0.1 small, 0.3 medium, 0.5 large |

<details>
<summary><b>R skeleton</b></summary>

```r
tab <- table(df$x, df$y)                                   # both categorical
chi <- suppressWarnings(chisq.test(tab, correct = FALSE))$statistic
sqrt(unname(chi) / (sum(tab) * (min(dim(tab)) - 1)))       # Cramer's V

effectsize::cramers_v(tab, adjust = FALSE)                 # same, with CI; adjust = TRUE = bias-corrected
```

</details>

[↑ top](#tests-and-inference)

### Pearson correlation

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| linear association of two numeric variables | ρ = 0 | linear; no extreme outliers; roughly normal for the test | r from −1 to 1; r² = shared variance |

<details>
<summary><b>R skeleton</b></summary>

```r
# x, y numeric
cor.test(df$x, df$y, method = "pearson")
plot(df$x, df$y)                                           # always look at the scatter

round(cor(df[, c("y", "x1", "x2", "x3")]), 2)              # correlation matrix
```

</details>

[↑ top](#tests-and-inference)

### Spearman rank correlation

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| monotone association using ranks; ordinal data or outliers | ρ = 0 | monotone relationship (not necessarily linear) | −1 to 1 like Pearson; much less sensitive to outliers; big gap vs Pearson = outliers or nonlinearity |

<details>
<summary><b>R skeleton</b></summary>

```r
# x, y numeric or ordinal
cor.test(df$x, df$y, method = "spearman", exact = FALSE)
cor(df$x, df$y, method = "pearson")                        # compare with Pearson

round(cor(df[, c("y", "x1", "x2", "x3")], method = "spearman"), 2)  # rank correlation matrix
```

</details>

[↑ top](#tests-and-inference)

### Shapiro-Wilk

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| normality | data are normal | small to medium n | reject → not normal |

<details>
<summary><b>R skeleton</b></summary>

```r
shapiro.test(df$y)                                         # 3 <= n <= 5000; also use on residuals
qqnorm(df$y); qqline(df$y)
```

</details>

[↑ top](#tests-and-inference)

### Kolmogorov-Smirnov

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| sample vs a given distribution, or two samples vs each other | same distribution | continuous data; parameters fixed in advance (estimated → Lilliefors version) | reject → distributions differ; less powerful than Shapiro-Wilk for normality |

<details>
<summary><b>R skeleton</b></summary>

```r
# vs a fully specified distribution
ks.test(df$y, "pnorm", mean = 500000, sd = 150000)         # << parameters fixed in advance

# normality with mean and sd estimated from the data
nortest::lillie.test(df$y)

# two samples: y in group A vs group B of x
ks.test(df$y[df$x == "A"], df$y[df$x == "B"])              # << group levels
```

</details>

[↑ top](#tests-and-inference)

### Jarque-Bera

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| normality via skewness and kurtosis | skewness 0, excess kurtosis 0 | large n | standard check on regression residuals |

<details>
<summary><b>R skeleton</b></summary>

```r
fit <- lm(y ~ x1 + x2, data = df)                          # << your model
tseries::jarque.bera.test(residuals(fit))
```

</details>

[↑ top](#tests-and-inference)

### Sampling and representativeness basics

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| is the sample a fair picture of the population; how precise are its shares | goodness-of-fit: sample shares = population shares | random selection; known population margins (census, KSH) | reject → sample is skewed: reweight (post-stratification); margin of error = 1.96·√(p(1−p)/n) |

<details>
<summary><b>R skeleton</b></summary>

```r
# compare sample composition with known population shares
obs <- table(df$x)                                         # x = e.g. region, age group
pop_share <- c(A = 0.30, B = 0.45, Budapest = 0.25)        # << population shares (census / KSH), names = levels of x
pop_share <- pop_share[names(obs)]
chisq.test(obs, p = pop_share)                             # H0: sample matches population
round(cbind(sample = prop.table(obs), population = pop_share), 3)

# post-stratification weights = population share / sample share
df$w <- as.numeric(pop_share[as.character(df$x)] / prop.table(obs)[as.character(df$x)])
weighted.mean(df$y, df$w)                                  # reweighted estimate
mean(df$y)                                                 # unweighted, for comparison

# precision of a proportion
p <- 0.5; n <- nrow(df)                                    # << p = expected share (0.5 = worst case)
1.96 * sqrt(p * (1 - p) / n)                               # 95% margin of error
ceiling(1.96^2 * p * (1 - p) / 0.03^2)                     # << n needed for +-3 percentage points
```

</details>

[↑ top](#tests-and-inference)
