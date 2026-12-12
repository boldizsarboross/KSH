# Regression

[← Back to index](README.md)

Under the OLS assumptions the estimator is BLUE (Gauss-Markov). Heteroskedasticity leaves β unbiased but breaks the standard errors; endogeneity biases β itself.

| Method | Use |
| --- | --- |
| [Multiple linear regression (OLS)](#multiple-linear-regression-ols) | numeric y explained by several x |
| [Adjusted R2, AIC and BIC](#adjusted-r2-aic-and-bic) | compare models with different numbers of x |
| [Log specifications](#log-specifications) | nonlinear or skewed variables |
| [Elasticity interpretation (log-log)](#elasticity-interpretation-log-log) | percentage effect of a percentage change in x |
| [Dummy variables](#dummy-variables) | categorical x in a regression |
| [Interaction terms](#interaction-terms) | effect of x1 depends on x2 |
| [Logistic regression](#logistic-regression) | binary y |
| [Odds ratios and marginal effects (logit)](#odds-ratios-and-marginal-effects-logit) | translate logit coefficients into readable effects |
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

# Plotting
plot(x, y)
abline(lm(y ~ x), col = "red")
```

</details>

[↑ top](#regression)

### Adjusted R2, AIC and BIC

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| compare models with different numbers of x | – | AIC and BIC only compare models with the same y and the same rows | adjusted R² higher = better; AIC / BIC lower = better; BIC penalises extra x more and prefers smaller models |

<details>
<summary><b>R skeleton</b></summary>

```r
m1 <- lm(y ~ x1, data = df)                                # << candidate models: same y, same rows
m2 <- lm(y ~ x1 + x2 + x3, data = df)
c(m1 = summary(m1)$adj.r.squared, m2 = summary(m2)$adj.r.squared)
AIC(m1, m2)
BIC(m1, m2)
anova(m1, m2)                                              # nested models: F-test for the extra x

step(m2, direction = "backward", k = log(nrow(df)))        # BIC-based backward selection (k = 2 -> AIC)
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

### Elasticity interpretation (log-log)

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| percentage effect of a percentage change in x | elasticity = 0 (t-test) | y and x strictly positive; constant elasticity across the range | β = 0.8 → +1% in x gives +0.8% in y; \|β\| > 1 elastic, < 1 inelastic |

<details>
<summary><b>R skeleton</b></summary>

```r
fit <- lm(log(y) ~ log(x1) + x2, data = df)                # y, x1 > 0
coef(fit)["log(x1)"]                                       # elasticity of y with respect to x1
confint(fit)["log(x1)", ]

100 * (exp(coef(fit)["x2"]) - 1)                           # x2 in levels: % change in y per +1 unit of x2

# elasticity at the means from a plain linear model
fit_lin <- lm(y ~ x1, data = df)
coef(fit_lin)["x1"] * mean(df$x1) / mean(df$y)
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

# ---- ROC curve ----
roc_obj <- pROC::roc(df$y, fitted(fit))
pROC::auc(roc_obj)                                         # AUC
pROC::ci.auc(roc_obj)                                      # 95% CI for AUC (DeLong)
plot(roc_obj, legacy.axes = TRUE, print.auc = TRUE,
     main = "ROC curve")                                   # x = 1 - specificity, y = sensitivity
pROC::coords(roc_obj, "best", best.method = "youden",
             ret = c("threshold", "sensitivity", "specificity"))  # best cutoff

# How to read it:
# - Each point on the curve is one classification cutoff p*: predict "yes" if fitted prob > p*.
#   y-axis = sensitivity (share of true 1s caught), x-axis = 1 - specificity (share of 0s falsely flagged).
# - Diagonal line = random guessing. The further the curve bows toward the top-left corner, the better.
# - AUC = probability that a randomly chosen 1 gets a higher predicted prob than a randomly chosen 0.
#   0.5 none | 0.6-0.7 poor | 0.7-0.8 acceptable | 0.8-0.9 excellent | >0.9 outstanding (Hosmer-Lemeshow)
#   If the CI includes 0.5, the model does not discriminate better than chance.
# - Youden cutoff maximises sensitivity + specificity - 1. Use it instead of the default 0.5
#   when classes are unbalanced. 0.5 often predicts almost everything as the majority class.
# - Caveats: AUC measures ranking (discrimination), not whether the probabilities are correct (calibration).
#   AUC computed on the same data the model was fitted on is optimistic.


# ==== HOW TO READ A LOGISTIC REGRESSION (glm, family = binomial) ====
# y = 0/1 outcome; the model explains the log-odds of y = 1. Check in the codebook what 1 means.

# ---- coefficients (summary(fit)) ----
# Estimate     = change in the log-odds of y = 1 for +1 unit of x, other x held fixed.
#                Sign is all you read directly: + raises the probability of y = 1, - lowers it.
# Pr(>|z|)     = Wald test, H0: beta = 0. p < 0.05 -> x is related to y, given the other x.
# (Intercept)  = log-odds when every x = 0. Usually meaningless (codes rarely start at 0); don't interpret.

# ---- odds ratios: exp(coef), with CI (exp(cbind(OR = coef(fit), confint.default(fit)))) ----
# OR is odds ratio -> probability / (1 - probability)
# OR > 1 -> higher odds of y = 1; OR < 1 -> lower odds; OR = 1 -> no effect. 
# % change in odds = (OR - 1) * 100:  OR 2.44 -> odds x 2.44 (+144%);  OR 0.61 -> odds 39% lower.
# Binary x (e.g. sex 1/2):      "group 2 has (OR - 1)*100 % higher/lower odds than group 1, ceteris paribus."
# Numeric x:                    "each +1 unit of x multiplies the odds by OR."
# Categorical x (factor):       each level vs the REFERENCE level (the one missing from the output):
#                               "level k has OR times the odds of the reference level."
# CI contains 1                 -> not significant at 5% (matches p > 0.05).

# ---- whole-model tests ----
# Likelihood-ratio test (anova(fit0, fit, test = "Chisq")): H0 = predictors add nothing vs the null model.
#   p < 0.05 -> the model explains y better than no predictors. Report chi2, df, p.
# McFadden pseudo R2 = 1 - deviance / null deviance. NOT an OLS R2: 0.2-0.4 already counts as a good fit.
# AIC: lower = better; compare only models with the same y and the same rows.

# ---- prediction quality ----
# AUC (pROC::auc): probability that a random y = 1 case gets a higher predicted p than a random y = 0 case.
#   0.5 = coin flip, 0.7-0.8 acceptable, 0.8-0.9 excellent, > 0.9 outstanding (Hosmer-Lemeshow).
#   Report with its CI (pROC::ci.auc).
# Best cutoff (coords(..., "best", best.method = "youden")): threshold maximising sensitivity + specificity.
#   Sensitivity = share of y = 1 cases correctly predicted; specificity = share of y = 0 correctly predicted.
#   Default 0.5 is arbitrary; choose by which error costs more.
# Confusion matrix / accuracy: compare accuracy with the majority-class share, otherwise it means nothing.

# ---- odds vs probability ----
# OR is about ODDS, not probability: "39% lower odds" is NOT "39 percentage points less likely".
# Percentage points -> average marginal effects (marginaleffects::avg_slopes):
#   AME 0.05 = +1 unit of x raises the probability of y = 1 by 5 percentage points on average.

# ---- what to check / what the jury asks ----
# 1. Ordinal codes entered as numbers (age group, education level) assume equal steps and a linear
#    effect in log-odds. If the effect is likely non-linear (age vs employment), use factor(x).
# 2. Effects are CONDITIONAL: "at the same <other x>". A region with a lower OR does not have a lower
#    raw rate; compare with the raw shares (tapply(y, region, mean)) when you present it.
# 3. Who is in the sample? (e.g. 18+ incl. pensioners and students changes what y = 1 vs 0 means.)
# 4. Perfect separation: huge coefficients / SEs and a warning "fitted probabilities 0 or 1" -> merge
#    categories or drop the x that separates.
# 5. Rare outcome (few y = 1): about 10+ events per predictor needed; otherwise too many x for the data.
# 6. Association, not causation.
```

</details>

[↑ top](#regression)

### Odds ratios and marginal effects (logit)

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| translate logit coefficients into readable effects | OR = 1 / AME = 0 | from a fitted logistic regression | OR 1.20 = odds 20% higher per +1 unit of x; AME 0.03 = probability up 3 percentage points per +1 unit of x |

<details>
<summary><b>R skeleton</b></summary>

```r
fit <- glm(y ~ x1 + x2, data = df, family = binomial)      # y = 0/1
round(exp(cbind(OR = coef(fit), confint.default(fit))), 3) # odds ratios with CI

library(marginaleffects)
avg_slopes(fit)                                            # average marginal effects (probability scale 0-1)
predictions(fit, newdata = datagrid(x1 = c(30, 50)))       # << predicted probabilities at chosen x values
# avg_predictions(fit, by = "x")                           # << average probability by a categorical x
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
