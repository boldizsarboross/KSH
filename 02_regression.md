# Regression

[← Back to index](README.md)

Under the OLS assumptions the estimator is BLUE (Gauss-Markov). Heteroskedasticity leaves β unbiased but breaks the standard errors; endogeneity biases β itself.

| Method | Use |
| --- | --- |
| [Multiple linear regression (OLS)](#multiple-linear-regression-ols) | numeric y explained by several x |
| [Log specifications](#log-specifications) | nonlinear or skewed variables |
| [Dummy variables](#dummy-variables) | categorical x in a regression |
| [Interaction terms](#interaction-terms) | effect of x1 depends on x2 |
| [Logistic regression](#logistic-regression) | binary y |
| [Breusch-Pagan test](#breusch-pagan-test) | heteroskedasticity linked to the regressors |
| [White test](#white-test) | general heteroskedasticity, incl. nonlinear forms |
| [VIF](#vif) | multicollinearity |

### Multiple linear regression (OLS)

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| numeric y explained by several x | t-test: βj = 0; F-test: all slopes = 0 | linear in parameters; exogeneity E[ε \| X] = 0; homoskedastic, uncorrelated errors; no perfect multicollinearity; normal errors for small-n inference | β = change in y per unit of x, others fixed; adjusted R² to compare models |

<details>
<summary><b>R skeleton</b></summary>

```r
fit <- lm(y ~ x1 + x2 + x3, data = df)                     # << formula
summary(fit)                                               # coefficients, t-tests, R2, adj. R2, F-test
confint(fit, level = 0.95)

par(mfrow = c(2, 2)); plot(fit); par(mfrow = c(1, 1))      # residual diagnostics

# robust standard errors
lmtest::coeftest(fit, vcov = sandwich::vcovHC(fit, type = "HC1"))

# standardised coefficients (compare driver importance)
fit_std <- lm(scale(y) ~ scale(x1) + scale(x2) + scale(x3), data = df)
coef(fit_std)
```

</details>

[↑ top](#regression)

### Log specifications

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| nonlinear or skewed variables | as OLS | as OLS | ln y on x: +1 unit → ≈ 100·β %; ln y on ln x: β = elasticity |

<details>
<summary><b>R skeleton</b></summary>

```r
fit_loglin <- lm(log(y) ~ x1 + x2, data = df)              # log only strictly positive variables
fit_loglog <- lm(log(y) ~ log(x1) + x2, data = df)         # beta of log(x1) = elasticity
summary(fit_loglog)

100 * (exp(coef(fit_loglin)["x1"]) - 1)                    # exact % effect in a log-lin model
```

</details>

[↑ top](#regression)

### Dummy variables

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| categorical x in a regression | dummy β = 0 | k categories → k − 1 dummies (dummy trap otherwise) | β = difference from the reference category |

<details>
<summary><b>R skeleton</b></summary>

```r
df$x <- factor(df$x)                                       # x = categorical explanatory variable
df$x <- relevel(df$x, ref = "Budapest")                    # << reference category
fit <- lm(y ~ x1 + x, data = df)                           # R creates k - 1 dummies itself
summary(fit)

anova(lm(y ~ x1, data = df), fit)                          # joint F-test: do the dummies matter as a group?
```

</details>

[↑ top](#regression)

### Interaction terms

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| effect of x1 depends on x2 | interaction β = 0 | keep both main effects in the model | effect of x1 = β1 + β3 · x2 |

<details>
<summary><b>R skeleton</b></summary>

```r
fit <- lm(y ~ x1 * x2, data = df)                          # = x1 + x2 + x1:x2
summary(fit)

b <- coef(fit)
b["x1"] + b["x1:x2"] * c(10, 20, 30)                       # << effect of x1 at chosen x2 values
```

</details>

[↑ top](#regression)

### Logistic regression

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| binary y | βj = 0 (Wald z-test); likelihood-ratio test for the model | independent obs; linear in log-odds; no perfect separation; about 10+ events per variable | exp(β) = odds ratio; marginal effects in percentage points; pseudo R², AUC |

<details>
<summary><b>R skeleton</b></summary>

```r
df$y <- as.integer(df$y == "yes")                          # << y as 0/1
fit <- glm(y ~ x1 + x2 + x3, data = df, family = binomial)
summary(fit)

exp(cbind(OR = coef(fit), confint.default(fit)))           # odds ratios with CI

fit0 <- glm(y ~ 1, data = df, family = binomial)
anova(fit0, fit, test = "Chisq")                           # likelihood-ratio test

1 - fit$deviance / fit$null.deviance                       # McFadden pseudo R2
marginaleffects::avg_slopes(fit)                           # average marginal effects (probability points)
pROC::auc(df$y, fitted(fit))                               # AUC
```

</details>

[↑ top](#regression)

### Breusch-Pagan test

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| heteroskedasticity linked to the regressors | homoskedastic errors | OLS residuals | reject → robust (White / HC) standard errors |

<details>
<summary><b>R skeleton</b></summary>

```r
fit <- lm(y ~ x1 + x2, data = df)                          # << your model
lmtest::bptest(fit)                                        # H0: homoskedastic

# If Heteroskedastic: Use Robust SE. HC3 scales up the SE-s of those that are the most missleading
lmtest::coeftest(fit, vcov = sandwich::vcovHC(fit, type = "HC3"))  # if rejected


```

</details>

[↑ top](#regression)

### White test

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| general heteroskedasticity, incl. nonlinear forms | homoskedastic errors | uses squares and cross-products, costly with small n | reject → robust standard errors |

<details>
<summary><b>R skeleton</b></summary>

```r
fit <- lm(y ~ x1 + x2, data = df)                          # << your model
lmtest::bptest(fit, ~ x1 * x2 + I(x1^2) + I(x2^2),         # << all x, their squares and cross-products
               data = df)
```

</details>

[↑ top](#regression)

### VIF

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| multicollinearity | – | – | VIF = 1 / (1 − R² of xj on the other x); above 5–10 = problem → drop or merge variables |

<details>
<summary><b>R skeleton</b></summary>

```r
fit <- lm(y ~ x1 + x2 + x3, data = df)                     # << your model
car::vif(fit)                                              # factors give GVIF; compare GVIF^(1/(2*Df))
```

</details>

[↑ top](#regression)
