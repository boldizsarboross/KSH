# Weighted and robust descriptives

[← Back to index](README.md)

`w` = weight column (population for regional averages, survey weight for microdata).

| Method | Use |
| --- | --- |
| [Weighted mean](#weighted-mean) | average where units count differently, e.g. county figures weighted by population, survey weights |
| [Harmonic and geometric means](#harmonic-and-geometric-means) | averaging rates, ratios and growth factors |
| [Median vs mean choice](#median-vs-mean-choice) | which centre to report |
| [Coefficient of variation](#coefficient-of-variation) | relative spread, comparable across variables and units |
| [Quantiles, skewness and kurtosis](#quantiles-skewness-and-kurtosis) | shape of a distribution |
| [Outlier detection and handling](#outlier-detection-and-handling) | find extreme values and decide what to do with them |
| [Lorenz curve](#lorenz-curve) | picture of how unequally a total is shared |
| [Gini coefficient](#gini-coefficient) | one-number summary of inequality |
| [Herfindahl index](#herfindahl-index) | concentration of shares (firms in a market, sectors in a region's employment) |
| [Z-scores (standardisation)](#z-scores-standardisation) | put variables on a common scale; spot unusual values |

### Weighted mean

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| average where units count differently, e.g. county figures weighted by population, survey weights | – | non-negative weights that reflect what each unit represents | the plain mean of county rates is not the national rate; the population-weighted mean is |

<details>
<summary><b>R skeleton</b></summary>

```r
# w = weight column (population, survey weight)
weighted.mean(df$y, w = df$w)
mean(df$y)                                                 # unweighted, for comparison

w <- df$w / sum(df$w)
sqrt(sum(w * (df$y - sum(w * df$y))^2))                    # weighted SD

sapply(split(df, df$x), function(d) weighted.mean(d$y, d$w))  # weighted mean by group x
```

</details>

[↑ top](#weighted-and-robust-descriptives)

### Harmonic and geometric means

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| averaging rates, ratios and growth factors | – | all values > 0 | geometric for growth factors and indices; harmonic for ratios where the numerator is fixed (e.g. price per unit with fixed spending); HM ≤ GM ≤ AM |

<details>
<summary><b>R skeleton</b></summary>

```r
v <- df$y                                                  # << positive values
exp(mean(log(v)))                                          # geometric mean
1 / mean(1 / v)                                            # harmonic mean
mean(v)                                                    # arithmetic, always the largest

g <- c(1.05, 0.98, 1.12)                                   # << growth factors (1.05 = +5%)
exp(mean(log(g))) - 1                                      # average growth rate

sum(df$w) / sum(df$w / df$y)                               # weighted harmonic mean; w = numerator (e.g. spending)
```

</details>

[↑ top](#weighted-and-robust-descriptives)

### Median vs mean choice

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| which centre to report | – | – | skewed data or outliers (income, wealth, prices) → median; symmetric → mean; a big gap between them is itself a finding |

<details>
<summary><b>R skeleton</b></summary>

```r
c(mean = mean(df$y), median = median(df$y))
mean(df$y) / median(df$y)                                  # well above 1 = right-skewed
mean(df$y, trim = 0.05)                                    # << trimmed mean: drops 5% in each tail

hist(df$y, breaks = 30)
abline(v = c(mean(df$y), median(df$y)), col = c("red", "blue"), lwd = 2)
```

</details>

[↑ top](#weighted-and-robust-descriptives)

### Coefficient of variation

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| relative spread, comparable across variables and units | – | ratio-scale variable with mean > 0 | CV = SD / mean, unitless; standard measure of regional disparity (higher = more unequal regions) |

<details>
<summary><b>R skeleton</b></summary>

```r
sd(df$y) / mean(df$y)
aggregate(y ~ x, data = df, FUN = function(v) sd(v) / mean(v))  # by group x

w <- df$w / sum(df$w)                                      # population-weighted CV (w = population)
m <- sum(w * df$y)
sqrt(sum(w * (df$y - m)^2)) / m
```

</details>

[↑ top](#weighted-and-robust-descriptives)

### Quantiles, skewness and kurtosis

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| shape of a distribution | – | skewness and kurtosis are themselves sensitive to outliers | skewness > 0 = long right tail; excess kurtosis > 0 = fatter tails than normal; P90/P10 = simple inequality ratio |

<details>
<summary><b>R skeleton</b></summary>

```r
quantile(df$y, c(0.10, 0.25, 0.50, 0.75, 0.90))
unname(quantile(df$y, 0.9) / quantile(df$y, 0.1))          # P90/P10 ratio
IQR(df$y)

z <- (df$y - mean(df$y)) / sd(df$y)
mean(z^3)                                                  # skewness: 0 = symmetric
mean(z^4) - 3                                              # excess kurtosis: 0 = normal
```

</details>

[↑ top](#weighted-and-robust-descriptives)

### Outlier detection and handling

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| find extreme values and decide what to do with them | – | decide on substance first: data error, or real but extreme (Budapest) | IQR rule: below Q1 − 1.5·IQR or above Q3 + 1.5·IQR; \|z\| > 3; always report results with and without |

<details>
<summary><b>R skeleton</b></summary>

```r
q  <- quantile(df$y, c(0.25, 0.75)); iqr <- diff(q)
lo <- q[1] - 1.5 * iqr; hi <- q[2] + 1.5 * iqr             # << 1.5 standard, 3 = extreme only
out <- df$y < lo | df$y > hi
df[out, ]                                                  # inspect before deciding
boxplot(df$y)

z <- (df$y - mean(df$y)) / sd(df$y)
which(abs(z) > 3)                                          # << z threshold

# handling options
df_drop <- df[!out, ]                                      # 1) drop and say so
p <- quantile(df$y, c(0.01, 0.99))                         # << winsorising limits
df$y_w <- pmin(pmax(df$y, p[1]), p[2])                     # 2) winsorise
df$y_log <- log(df$y)                                      # 3) log transform (y > 0)

# in a regression: influential observations
fit <- lm(y ~ x1 + x2, data = df)                          # << your model
which(cooks.distance(fit) > 4 / nrow(df))
```

</details>

[↑ top](#weighted-and-robust-descriptives)

### Lorenz curve

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| picture of how unequally a total is shared | – | non-negative values; weight regions by population if units differ in size | the further the curve sags below the 45° line, the more unequal |

<details>
<summary><b>R skeleton</b></summary>

```r
v <- sort(df$y)                                            # non-negative variable (income, ...)
L <- c(0, cumsum(v) / sum(v))
P <- seq(0, 1, length.out = length(L))
plot(P, L, type = "l", lwd = 2,
     xlab = "cumulative share of units", ylab = "cumulative share of y")
abline(0, 1, lty = 2)                                      # perfect equality

# weighted (e.g. counties weighted by population w)
o <- order(df$y)
cw <- c(0, cumsum(df$w[o]) / sum(df$w))
cy <- c(0, cumsum(df$y[o] * df$w[o]) / sum(df$y * df$w))
lines(cw, cy, col = "red", lwd = 2)
```

</details>

[↑ top](#weighted-and-robust-descriptives)

### Gini coefficient

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| one-number summary of inequality | – | non-negative values | 0 = perfect equality, 1 = one unit has everything; equals twice the area between the Lorenz curve and the 45° line |

<details>
<summary><b>R skeleton</b></summary>

```r
v <- sort(df$y); n <- length(v)
gini <- sum((2 * seq_len(n) - n - 1) * v) / (n * sum(v))
gini

# weighted Gini (w = population or survey weight)
o  <- order(df$y)
w  <- df$w[o] / sum(df$w)
cl <- cumsum(df$y[o] * w) / sum(df$y[o] * w)               # Lorenz ordinates
1 - sum(w * (cl + c(0, head(cl, -1))))
```

</details>

[↑ top](#weighted-and-robust-descriptives)

### Herfindahl index

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| concentration of shares (firms in a market, sectors in a region's employment) | – | shares of one total | HHI = Σ s²: from 1/n (all equal) to 1 (one unit has everything); 1 / HHI = equivalent number of equal-sized units |

<details>
<summary><b>R skeleton</b></summary>

```r
s <- df$y / sum(df$y)                                      # shares of the total
hhi <- sum(s^2)
c(HHI = hhi, HHI_10000 = hhi * 10000, equivalent_n = 1 / hhi)

# per group, e.g. sector concentration within each region x
sapply(split(df$y, df$x), function(v) sum((v / sum(v))^2))
```

</details>

[↑ top](#weighted-and-robust-descriptives)

### Z-scores (standardisation)

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| put variables on a common scale; spot unusual values | – | mean and SD are meaningful (not extremely skewed) | z = (value − mean) / SD: distance from the mean in SDs; \|z\| > 2 unusual, > 3 extreme |

<details>
<summary><b>R skeleton</b></summary>

```r
df$y_z <- as.numeric(scale(df$y))                          # (y - mean) / sd

num <- sapply(df, is.numeric)
df_z <- df
df_z[num] <- scale(df[num])                                # all numeric columns at once
round(colMeans(df_z[num]), 3)                              # check: all 0
round(apply(df_z[num], 2, sd), 3)                          # check: all 1
```

</details>

[↑ top](#weighted-and-robust-descriptives)
