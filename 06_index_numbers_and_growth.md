# Index numbers and growth

[← Back to index](README.md)

Sort df by time first. `period` = the time column (year, or year-month).

| Method | Use |
| --- | --- |
| [Base and chain indices](#base-and-chain-indices) | compare every period with one fixed base period (base) or with the previous period (chain) |
| [YoY vs period-on-period growth](#yoy-vs-period-on-period-growth) | growth against the same period last year (YoY) or against the previous period |
| [CAGR](#cagr) | average yearly growth rate over several years |

### Base and chain indices

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| compare every period with one fixed base period (base) or with the previous period (chain) | – | same definition and coverage in every period | base: y_t / y_base · 100; chain: y_t / y_t−1 · 100; the product of chain indices gives the base index |

<details>
<summary><b>R skeleton</b></summary>

```r
# df sorted by period; period = time column
base_year <- 2015                                          # << base period
df$base_idx  <- df$y / df$y[df$period == base_year] * 100
df$chain_idx <- c(NA, df$y[-1] / df$y[-nrow(df)] * 100)
df[, c("period", "y", "base_idx", "chain_idx")]

# chain -> base: cumulative product (first period = 100)
cumprod(c(100, df$chain_idx[-1] / 100))

# rebase a published index (e.g. KSH CPI) to a new base period
df$idx_new <- df$idx / df$idx[df$period == 2020] * 100     # << published index column, new base
```

</details>

[↑ top](#index-numbers-and-growth)

### YoY vs period-on-period growth

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| growth against the same period last year (YoY) or against the previous period | – | YoY works on raw data (removes seasonality); period-on-period needs seasonally adjusted data | YoY = trend signal, lags turning points; period-on-period reacts faster; annualised = (1 + g)^f − 1 |

<details>
<summary><b>R skeleton</b></summary>

```r
y <- ts(df$y, start = c(2015, 1), frequency = 12)          # << first year, first period; 12 monthly / 4 quarterly
f <- frequency(y)
yoy <- (y / stats::lag(y, -f) - 1) * 100                   # vs same period last year
pop <- (y / stats::lag(y, -1) - 1) * 100                   # vs previous period
ann <- ((1 + pop / 100)^f - 1) * 100                       # period-on-period, annualised
cbind(y, yoy, pop, ann)

100 * diff(log(y))                                         # log approximation of pop, fine for small changes
```

</details>

[↑ top](#index-numbers-and-growth)

### CAGR

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| average yearly growth rate over several years | – | strictly positive start and end values; only the endpoints matter | CAGR = (end / start)^(1 / years) − 1 = geometric mean of yearly growth factors |

<details>
<summary><b>R skeleton</b></summary>

```r
# df sorted by year; period = year column
start <- df$y[1]; end <- df$y[nrow(df)]
years <- df$period[nrow(df)] - df$period[1]                # number of years between the two values
cagr  <- (end / start)^(1 / years) - 1
round(100 * cagr, 2)

# same from yearly growth factors
g <- df$y[-1] / df$y[-nrow(df)]
prod(g)^(1 / length(g)) - 1
```

</details>

[↑ top](#index-numbers-and-growth)
