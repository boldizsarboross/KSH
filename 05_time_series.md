# Time series

[← Back to index](README.md)

Score forecasts on a held-out final period and compare against a naive forecast (last value or same period last year).

| Method | Use |
| --- | --- |
| [De-seasonalising](#de-seasonalising) | remove the seasonal pattern |
| [ADF test](#adf-test) | stationarity |
| [ACF](#acf) | correlation of the series with its own lags |
| [PACF](#pacf) | correlation at lag k net of shorter lags |
| [Durbin-Watson](#durbin-watson) | first-order autocorrelation in regression residuals |
| [AR(p)](#arp) | value driven by its own past values |
| [MA(q)](#maq) | value driven by past shocks |
| [ARIMA(p, d, q)](#arimap-d-q) | AR + MA on a series differenced d times |
| [Granger causality](#granger-causality) | does past x improve the forecast of y |
| [MAE](#mae) | mean absolute forecast error |
| [RMSE](#rmse) | square root of mean squared forecast error |

### De-seasonalising

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| remove the seasonal pattern | – | additive (constant seasonal swing) vs multiplicative (swing grows with the level) | centred moving average over one cycle → seasonal indices → subtract (additive) or divide (multiplicative); X-13 or STL in software |

<details>
<summary><b>R skeleton</b></summary>

```r
y <- ts(df$y,                                              # df sorted by date
        start = c(2010, 1),                                # << first year, first period
        frequency = 12)                                    # << 12 monthly, 4 quarterly
plot(y)

dec <- decompose(y, type = "multiplicative")               # << "additive" if the swing is constant
plot(dec)
dec$figure                                                 # seasonal indices
y_sa <- y / dec$seasonal                                   # additive: y - dec$seasonal

plot(stl(log(y), s.window = "periodic"))                   # STL, robust alternative

# X-13ARIMA-SEATS (official-statistics standard)
# y_sa <- seasonal::final(seasonal::seas(y))
```

</details>

[↑ top](#time-series)

### ADF test

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| stationarity | unit root (non-stationary) | lag length chosen by AIC; include constant / trend as the series needs | reject → stationary; otherwise difference and retest |

<details>
<summary><b>R skeleton</b></summary>

```r
# y = ts object (see De-seasonalising)
tseries::adf.test(y)                                       # constant + trend, lags automatic

summary(urca::ur.df(y, type = "trend",                     # << "none", "drift" (constant), "trend"
                    selectlags = "AIC"))

tseries::adf.test(diff(y))                                 # retest after differencing
forecast::ndiffs(y)                                        # suggested number of differences
```

</details>

[↑ top](#time-series)

### ACF

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| correlation of the series with its own lags | autocorrelation at lag k = 0 (bands ±1.96 / √n) | stationary series | MA(q): cuts off after lag q; AR: decays gradually |

<details>
<summary><b>R skeleton</b></summary>

```r
# y = ts object (see De-seasonalising)
y_st <- diff(y)                                            # << stationary version (from ADF)
acf(y_st, lag.max = 36)                                    # << number of lags
Box.test(y_st, lag = 12, type = "Ljung-Box")               # << joint H0: no autocorrelation up to lag
```

</details>

[↑ top](#time-series)

### PACF

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| correlation at lag k net of shorter lags | partial autocorrelation at lag k = 0 | stationary series | AR(p): cuts off after lag p; MA: decays gradually |

<details>
<summary><b>R skeleton</b></summary>

```r
# y = ts object (see De-seasonalising)
y_st <- diff(y)                                            # << stationary version
pacf(y_st, lag.max = 36)                                   # << number of lags
forecast::ggtsdisplay(y_st)                                # series + ACF + PACF in one view
```

</details>

[↑ top](#time-series)

### Durbin-Watson

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| first-order autocorrelation in regression residuals | no autocorrelation | invalid with lagged y among the regressors | DW ≈ 2(1 − ρ): 2 = none, toward 0 = positive, toward 4 = negative |

<details>
<summary><b>R skeleton</b></summary>

```r
fit <- lm(y ~ x1 + x2, data = df)                          # << time-ordered regression
lmtest::dwtest(fit)

lmtest::coeftest(fit, vcov = sandwich::NeweyWest(fit))     # if autocorrelated: HAC standard errors
```

</details>

[↑ top](#time-series)

### AR(p)

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| value driven by its own past values | – | stationarity (AR(1): \|φ\| < 1) | y_t = c + φ1·y_t−1 + … + φp·y_t−p + ε_t |

<details>
<summary><b>R skeleton</b></summary>

```r
# y = ts object (see De-seasonalising)
y_st <- diff(y)                                            # << stationary series
fit_ar <- arima(y_st, order = c(2, 0, 0))                  # << p
fit_ar
ar(y_st, order.max = 12, aic = TRUE)                       # picks p by AIC
```

</details>

[↑ top](#time-series)

### MA(q)

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| value driven by past shocks | – | invertibility | y_t = μ + ε_t + θ1·ε_t−1 + … + θq·ε_t−q |

<details>
<summary><b>R skeleton</b></summary>

```r
# y = ts object (see De-seasonalising)
y_st <- diff(y)                                            # << stationary series
fit_ma <- arima(y_st, order = c(0, 0, 1))                  # << q
fit_ma
```

</details>

[↑ top](#time-series)

### ARIMA(p, d, q)

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| AR + MA on a series differenced d times | – | stationary after differencing; residuals white noise (Ljung-Box) | d from ADF; p from PACF, q from ACF; pick by lowest AIC / BIC |

<details>
<summary><b>R skeleton</b></summary>

```r
# y = ts object (see De-seasonalising)
library(forecast)
h <- 12                                                    # << periods held out / forecast
train <- head(y, length(y) - h)
test  <- tail(y, h)

fit <- auto.arima(train, seasonal = TRUE)                  # automatic (p,d,q)(P,D,Q)
fit_man <- Arima(train, order = c(1, 1, 1),                # << p, d, q
                 seasonal = c(0, 1, 1))                    # << P, D, Q
summary(fit)                                               # AIC, BIC
checkresiduals(fit)                                        # Ljung-Box on residuals

fc <- forecast(fit, h = h)
plot(fc); lines(test, col = "red")
accuracy(fc, test)                                         # MAE, RMSE, MAPE on train and test
```

</details>

[↑ top](#time-series)

### Granger causality

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| does past x improve the forecast of y | x does not Granger-cause y (lags of x jointly 0) | both series stationary; lag length chosen | F-test; shows predictive lead, not true causation |

<details>
<summary><b>R skeleton</b></summary>

```r
# x, y numeric and sorted by date
dx <- diff(df$x)                                           # stationary versions of both series
dy <- diff(df$y)
lmtest::grangertest(dy ~ dx, order = 4)                    # << lags; H0: x does not Granger-cause y
lmtest::grangertest(dx ~ dy, order = 4)                    # reverse direction
```

</details>

[↑ top](#time-series)

### MAE

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| mean absolute forecast error | – | – | in units of y; less sensitive to outliers |

<details>
<summary><b>R skeleton</b></summary>

```r
# train, test, fc from the ARIMA skeleton
mean(abs(as.numeric(test) - as.numeric(fc$mean)))

forecast::accuracy(forecast::snaive(train, h = length(test)), test)  # benchmark: seasonal naive
```

</details>

[↑ top](#time-series)

### RMSE

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| square root of mean squared forecast error | – | – | penalises large misses; always ≥ MAE |

<details>
<summary><b>R skeleton</b></summary>

```r
# train, test, fc from the ARIMA skeleton
sqrt(mean((as.numeric(test) - as.numeric(fc$mean))^2))
```

</details>

[↑ top](#time-series)
