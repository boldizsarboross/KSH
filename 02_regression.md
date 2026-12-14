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
| [Logit: direction and significance](#logit-direction-and-significance) | does x raise or lower the chance of y = 1 |
| [Logit: strength of effect (odds ratios)](#logit-strength-of-effect-odds-ratios) | how big the effect is, on the odds scale |
| [Logit: category vs category](#logit-category-vs-category) | compare levels of a categorical x, e.g. degree vs secondary |
| [Logit: percentage-point effect](#logit-percentage-point-effect) | how many percentage points more likely y = 1 is for level B than for level A |
| [Logit: same effect in two groups (interaction)](#logit-same-effect-in-two-groups-interaction) | is the effect of x the same for, e.g., men and women |
| [Logit: model vs null (LR test)](#logit-model-vs-null-lr-test) | do the predictors explain y at all |
| [Logit: goodness of fit (pseudo R2)](#logit-goodness-of-fit-pseudo-r2) | how well the model fits |
| [Logit: discrimination (AUC)](#logit-discrimination-auc) | how well the model separates 1s from 0s |
| [Logit: classification threshold (Youden)](#logit-classification-threshold-youden) | which probability cutoff to classify with |
| [Logit: comparing models](#logit-comparing-models) | which of several logit models is better |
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
############################## INPUTS ##############################
# expects the data already loaded as `df`
y_col       <- "pop_chg_10"                # outcome column; should be a 2-level factor (converted with a warning if not)
positive    <- NULL               # level meaning y = 1, e.g. "yes", "igen", "2"; NULL = auto (prints its choice)
x_cols      <- c("dist_budapest_km", "dist_county_seat_km",
                 "pop_2011", "pop_2022", "deaths", "in_migrants", "out_migrants",            
                 "jobseekers", "taxpayers", "taxable_income_mhuf",
                 "enterprises" ,"dwellings", "dwellings_built_2001_2011",
                 "accommodation_places", "guest_nights", "gp_practices",             
                 "pharmacies", "kindergarten_places")  # predictors; character() = all other columns
factor_cols <- character()        # numeric-coded categoricals (region, sex, educ level as categories)
ref_levels  <- list()             # reference levels, e.g. list(region = "Budapest", sex = "1")
use_pkgs    <- TRUE               # FALSE = base R only (no pROC / marginaleffects needed)
####################################################################

stopifnot(is.data.frame(df))
if (!y_col %in% names(df)) stop("y_col '", y_col, "' not in data")
if (length(x_cols) == 0) x_cols <- setdiff(names(df), y_col)
miss <- setdiff(x_cols, names(df)); if (length(miss)) stop("not in data: ", paste(miss, collapse = ", "))
has_pkg <- function(p) use_pkgs && requireNamespace(p, quietly = TRUE)

# ---- y: check it is a 2-level factor, convert if not, then 0/1 ----
to01 <- function(v, positive = NULL) {
  if (is.character(v)) { v <- trimws(v); v[v == ""] <- NA }
  if (!is.factor(v)) {
    warning("y_col is ", class(v)[1], ", not a factor -> converted with factor()", call. = FALSE, immediate. = TRUE)
    v <- factor(v)
  } else {
    lv0 <- levels(v)
    s <- trimws(as.character(v)); s[s == ""] <- NA
    v <- factor(s, levels = setdiff(unique(trimws(lv0)), ""))
    v <- droplevels(v)
    if (nlevels(v) != length(lv0))
      warning("y_col factor had ", length(lv0), " levels, ", nlevels(v),
              " used/distinct after trimming -> empty levels dropped", call. = FALSE, immediate. = TRUE)
  }
  lv <- levels(v)
  if (length(lv) != 2) stop("y needs exactly 2 distinct values, found ", length(lv), ": ",
                            paste(head(lv, 10), collapse = ", "))
  if (is.null(positive)) {
    hit <- lv[tolower(lv) %in% c("yes", "igen", "true", "1", "y", "i")]
    positive <- if (length(hit) == 1) hit else lv[2]     # default: 2nd level = 1, as glm does
    message("y = 1 means '", positive, "' (auto). Set `positive` if wrong.")
  }
  if (!as.character(positive) %in% lv) stop("positive '", positive, "' not among: ", paste(lv, collapse = ", "))
  as.integer(v == as.character(positive))
}

# ---- predictors: text numbers -> numeric, text -> factor ----
clean_x <- function(v, as_fac) {
  if (as_fac) return(factor(v))
  if (is.logical(v)) return(as.integer(v))
  if (is.character(v) || is.factor(v)) {
    s <- trimws(as.character(v)); s[s == ""] <- NA
    s2 <- tryCatch(gsub("[[:space:]\u00a0]", "", s), error = function(e) gsub("[[:space:]]", "", s, useBytes = TRUE))
    num <- suppressWarnings(as.numeric(gsub(",", ".", s2)))
    if (sum(!is.na(s)) > 0 && mean(is.na(num[!is.na(s)])) < 0.05) return(num)
    return(factor(s))
  }
  v
}

d <- data.frame(y = to01(df[[y_col]], positive))
for (v in x_cols) d[[v]] <- clean_x(df[[v]], v %in% factor_cols)
names(d) <- make.names(names(d), unique = TRUE)        # spaces / accents in names can't break the formula
xs <- names(d)[-1]

n0 <- nrow(d); d <- d[complete.cases(d), , drop = FALSE]
if (nrow(d) < n0) message(n0 - nrow(d), " rows dropped for NA (", round(100 * (n0 - nrow(d)) / n0, 1),
                          "%). Check: colSums(is.na(df[, x_cols]))")
for (v in xs) if (is.factor(d[[v]])) {
  d[[v]] <- droplevels(d[[v]])
  r <- ref_levels[[v]]; if (is.null(r)) r <- ref_levels[[x_cols[match(v, xs)]]]
  if (!is.null(r)) {
    if (r %in% levels(d[[v]])) d[[v]] <- relevel(d[[v]], ref = as.character(r))
    else warning("ref level '", r, "' not in ", v)
  }
  if (nlevels(d[[v]]) > 30) warning(v, " has ", nlevels(d[[v]]), " levels - meant to be numeric?")
  if (any(table(d[[v]], d$y) == 0)) warning(v, ": some level has only y = 0 or only y = 1 -> separation; merge levels")
}
const <- xs[sapply(xs, function(v) length(unique(d[[v]])) < 2)]
if (length(const)) { message("dropped (constant after NA removal): ", paste(const, collapse = ", ")); xs <- setdiff(xs, const) }
if (!length(xs)) stop("no usable predictors")

n1 <- sum(d$y == 1); nn0 <- sum(d$y == 0)
cat(sprintf("N = %d | y=1: %d (%.1f%%) | y=0: %d\n", nrow(d), n1, 100 * mean(d$y), nn0))

# ---- fit ----
f <- reformulate(xs, response = "y")
warns <- character()
fit <- withCallingHandlers(glm(f, data = d, family = binomial),
                           warning = function(w) { warns <<- c(warns, conditionMessage(w)); invokeRestart("muffleWarning") })
if (length(warns)) message("glm warnings: ", paste(unique(warns), collapse = " | "),
                           "\n -> 'fitted probabilities 0 or 1' = (quasi-)separation; 'did not converge' = same or bad scaling")
print(summary(fit))

aliased <- names(coef(fit))[is.na(coef(fit))]
if (length(aliased)) message("dropped by glm (perfect collinearity): ", paste(aliased, collapse = ", "))
k <- length(coef(fit)) - 1 - length(aliased)
if (min(n1, nn0) / k < 10) message(sprintf("events per parameter = %.1f (< 10): too many x for the data", min(n1, nn0) / k))

# ---- odds ratios (Wald CI; built from summary so aliased coefs can't misalign rows) ----
cf <- coef(summary(fit))
or_tab <- data.frame(OR = exp(cf[, 1]), lo95 = exp(cf[, 1] - 1.96 * cf[, 2]),
                     hi95 = exp(cf[, 1] + 1.96 * cf[, 2]), p = cf[, 4])
big <- rownames(cf)[abs(cf[, 1]) > 10 | cf[, 2] > 10]
if (length(big)) message("huge coef/SE (separation?): ", paste(big, collapse = ", "))
cat("\nOdds ratios:\n"); print(round(or_tab, 4))

# ---- whole model ----
LR <- fit$null.deviance - fit$deviance; LRdf <- fit$df.null - fit$df.residual
cat(sprintf("\nLR test vs null: chi2 = %.2f, df = %d, p = %.3g\n", LR, LRdf, pchisq(LR, LRdf, lower.tail = FALSE)))
cat(sprintf("McFadden pseudo R2 = %.3f | AIC = %.1f\n", 1 - fit$deviance / fit$null.deviance, AIC(fit)))

# ---- average marginal effects (probability points) ----
ame_base <- function(fit, d, xs) {
  p0 <- predict(fit, d, type = "response"); out <- list()
  for (v in xs) {
    if (is.factor(d[[v]])) {
      lv <- levels(d[[v]]); dr <- d; dr[[v]] <- factor(lv[1], levels = lv)
      pr <- predict(fit, dr, type = "response")
      for (l in lv[-1]) { dl <- d; dl[[v]] <- factor(l, levels = lv)
      out[[length(out) + 1]] <- data.frame(term = v, contrast = paste(l, "-", lv[1]),
                                           AME = mean(predict(fit, dl, type = "response") - pr)) }
    } else {
      h <- 1e-4 * max(sd(d[[v]]), 1e-8); dh <- d; dh[[v]] <- d[[v]] + h
      out[[length(out) + 1]] <- data.frame(term = v, contrast = "dY/dX",
                                           AME = mean((predict(fit, dh, type = "response") - p0) / h))
    }
  }
  do.call(rbind, out)
}
cat("\nAverage marginal effects (0.05 = +5 percentage points):\n")
ame <- if (has_pkg("marginaleffects")) tryCatch(as.data.frame(marginaleffects::avg_slopes(fit))[,
                                                                                                c("term", "contrast", "estimate", "std.error", "p.value")], error = function(e) NULL) else NULL
if (is.null(ame)) ame <- ame_base(fit, d, xs)
print(ame, digits = 3, row.names = FALSE)

# ---- ROC / AUC (base R; fit$y and fitted() are always aligned, NAs already gone) ----
yy <- fit$y; pp <- fitted(fit)
o <- order(pp, decreasing = TRUE); ps <- pp[o]; ys <- yy[o]
last <- c(diff(ps) != 0, TRUE)                          # end of each tie group
sens <- c(0, cumsum(ys)[last] / n1); fpr <- c(0, cumsum(1 - ys)[last] / nn0); th <- c(Inf, ps[last])
auc <- sum(diff(fpr) * (head(sens, -1) + tail(sens, -1)) / 2)
q1 <- auc / (2 - auc); q2 <- 2 * auc^2 / (1 + auc)
se_auc <- sqrt((auc * (1 - auc) + (n1 - 1) * (q1 - auc^2) + (nn0 - 1) * (q2 - auc^2)) / (n1 * nn0))
ci <- c(auc - 1.96 * se_auc, auc + 1.96 * se_auc); ci_lab <- "Hanley-McNeil"
if (has_pkg("pROC")) {
  r <- tryCatch(pROC::ci.auc(pROC::roc(yy, pp, levels = c(0, 1), direction = "<", quiet = TRUE)),
                error = function(e) NULL)
  if (!is.null(r)) { ci <- as.numeric(r)[c(1, 3)]; ci_lab <- "DeLong" }
}
cat(sprintf("\nAUC = %.3f, 95%% CI [%.3f; %.3f] (%s)%s\n", auc, ci[1], ci[2], ci_lab,
            if (ci[1] <= 0.5) "  <- CI includes 0.5: no better than chance" else ""))

j <- sens - fpr; b <- which.max(j)
cat(sprintf("Youden cutoff: predict 1 if p >= %.3f | sensitivity %.3f | specificity %.3f\n",
            th[b], sens[b], 1 - fpr[b]))

cm <- function(cut) { pred <- as.integer(pp >= cut)
tab <- table(pred = factor(pred, 0:1), actual = factor(yy, 0:1))
cat(sprintf("\nCutoff %.3f: accuracy %.3f (majority-class share %.3f)\n", cut, mean(pred == yy), max(mean(yy), 1 - mean(yy))))
print(tab) }
cm(0.5); cm(th[b])

plot(fpr, sens, type = "l", lwd = 2, col = "#1C75BC", xlim = c(0, 1), ylim = c(0, 1), las = 1,
     xlab = "1 - specificitas (tevesen jelzett 0-k aranya)", ylab = "Szenzitivitas (eltalalt 1-esek aranya)",
     main = sprintf("ROC-gorbe, AUC = %.3f", auc))
abline(0, 1, lty = 2, col = "grey60")
points(fpr[b], sens[b], pch = 19, col = "#C0392B")
text(fpr[b], sens[b], sprintf("  Youden-kuszob %.2f", th[b]), pos = 4, cex = 0.8, col = "#C0392B")

# ---- raw shares by categorical x (ORs are conditional; show the jury the raw rates too) ----
for (v in xs) if (is.factor(d[[v]])) {
  cat("\nRaw share y = 1 by", v, ":\n"); print(round(tapply(d$y, d[[v]], mean), 3))
}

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

### Logit: direction and significance

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| does x raise or lower the chance of y = 1 | βj = 0 (Wald z-test) | formula with column names and data = df (df$x in the formula breaks predict and marginaleffects) | sign: + raises P(y = 1), − lowers it; p < 0.05 = significant, other x held fixed |

<details>
<summary><b>R skeleton</b></summary>

```r
fit <- glm(y ~ x + x1 + x2, data = df, family = binomial)  # << formula; column names, not df$...
summary(fit)
round(coef(summary(fit))[, c("Estimate", "Pr(>|z|)")], 4)  # sign and p-value per x
```

</details>

[↑ top](#regression)

### Logit: strength of effect (odds ratios)

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| how big the effect is, on the odds scale | OR = 1 | from a fitted logit | OR 2.44 = odds × 2.44 (+144% odds); OR 0.61 = odds 39% lower; CI containing 1 = not significant |

<details>
<summary><b>R skeleton</b></summary>

```r
or <- exp(cbind(OR = coef(fit), confint.default(fit)))     # fit from Logit: direction and significance
round(or, 3)
round(100 * (or[, "OR"] - 1), 1)                           # % change in odds per +1 unit (or vs reference level)
```

</details>

[↑ top](#regression)

### Logit: category vs category

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| compare levels of a categorical x, e.g. degree vs secondary | level β = 0; LR test: x has no effect at all | ordinal codes entered as a factor (no equal-step assumption); the reference level is the comparison group | each OR = odds of that level relative to the reference level, other x held fixed |

<details>
<summary><b>R skeleton</b></summary>

```r
df$x <- factor(df$x)                                       # codes -> categories
df$x <- relevel(df$x, ref = "secondary")                   # << reference level (the group you compare against)
fit <- glm(y ~ x + x1 + x2, data = df, family = binomial)
round(exp(cbind(OR = coef(fit), confint.default(fit))), 3) # each level vs the reference

fit_wo <- glm(y ~ x1 + x2, data = df, family = binomial)   # same model without x (same rows!)
anova(fit_wo, fit, test = "Chisq")                         # does x matter as a whole?
```

</details>

[↑ top](#regression)

### Logit: percentage-point effect

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| how many percentage points more likely y = 1 is for level B than for level A | pp difference = 0 | x as a factor; average over the real sample (counterfactual: everyone set to A, then to B) | "Y pp higher probability (Z% vs W%)", other x held as they are in the data |

<details>
<summary><b>R skeleton</b></summary>

```r
# fit with x as a factor (see Logit: category vs category)
lv <- c("secondary", "degree")                             # << compare: from level, to level
d0 <- df; d0$x <- factor(lv[1], levels = levels(df$x))     # everyone set to level A
d1 <- df; d1$x <- factor(lv[2], levels = levels(df$x))     # everyone set to level B
p0 <- mean(predict(fit, newdata = d0, type = "response"), na.rm = TRUE)
p1 <- mean(predict(fit, newdata = d1, type = "response"), na.rm = TRUE)
round(100 * c(p_A = p0, p_B = p1, pp_difference = p1 - p0), 1)

marginaleffects::avg_comparisons(fit, variables = list(x = lv))   # same number with SE and CI (probability 0-1)
```

</details>

[↑ top](#regression)

### Logit: same effect in two groups (interaction)

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| is the effect of x the same for, e.g., men and women | LR test: the effect of x is the same in every group (interaction terms = 0) | group variable g as a factor; keep both main effects; compare in percentage points too | p < 0.05 = effect differs; exp(interaction β) = ratio of odds ratios; then show the pp effect per group |

<details>
<summary><b>R skeleton</b></summary>

```r
df$g <- factor(df$g)                                       # << g = group variable, e.g. sex
fit_main <- glm(y ~ x + g + x1, data = df, family = binomial)
fit_int  <- glm(y ~ x * g + x1, data = df, family = binomial)   # adds x:g
anova(fit_main, fit_int, test = "Chisq")                   # H0: same effect of x in every group

b <- coef(fit_int)
round(exp(b[grepl(":", names(b))]), 3)                     # ratio of odds ratios, group k vs reference group

marginaleffects::avg_comparisons(fit_int,                  # pp effect of x within each group
  variables = list(x = c("secondary", "degree")), by = "g")   # << levels to compare
```

</details>

[↑ top](#regression)

### Logit: model vs null (LR test)

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| do the predictors explain y at all | all slopes = 0 | same rows in both models | p < 0.05 = model better than no predictors; report χ², df, p |

<details>
<summary><b>R skeleton</b></summary>

```r
fit0 <- glm(y ~ 1, data = df, family = binomial)           # null model
anova(fit0, fit, test = "Chisq")                           # Deviance column = chi2, Df = df
```

</details>

[↑ top](#regression)

### Logit: goodness of fit (pseudo R2)

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| how well the model fits | – | not comparable with OLS R² | McFadden 0.2–0.4 already counts as a good fit |

<details>
<summary><b>R skeleton</b></summary>

```r
1 - fit$deviance / fit$null.deviance                       # McFadden pseudo R2
```

</details>

[↑ top](#regression)

### Logit: discrimination (AUC)

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| how well the model separates 1s from 0s | AUC = 0.5 | measures ranking, not calibration; optimistic on the data the model was fitted on | 0.5 random, 0.7–0.8 acceptable, 0.8–0.9 excellent; CI including 0.5 = no better than chance |

<details>
<summary><b>R skeleton</b></summary>

```r
roc_obj <- pROC::roc(fit$y, fitted(fit))                   # fit$y = outcome on the rows the model used
pROC::auc(roc_obj)
pROC::ci.auc(roc_obj)                                      # 95% CI (DeLong)
plot(roc_obj, legacy.axes = TRUE, print.auc = TRUE)
```

</details>

[↑ top](#regression)

### Logit: classification threshold (Youden)

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| which probability cutoff to classify with | – | 0.5 is arbitrary, poor with unbalanced classes | cutoff maximising sensitivity + specificity; accuracy only means something above the majority-class share |

<details>
<summary><b>R skeleton</b></summary>

```r
best <- pROC::coords(roc_obj, "best", best.method = "youden",
                     ret = c("threshold", "sensitivity", "specificity"))
best
cls <- as.integer(fitted(fit) > best$threshold[1])
table(Predicted = cls, Actual = fit$y)                     # confusion matrix at that cutoff
c(accuracy = mean(cls == fit$y), majority_share = max(mean(fit$y), 1 - mean(fit$y)))
```

</details>

[↑ top](#regression)

### Logit: comparing models

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| which of several logit models is better | LR test (nested): extra x add nothing | same y and same rows in every model | lower AIC / BIC = better; LR p < 0.05 = the bigger model is better |

<details>
<summary><b>R skeleton</b></summary>

```r
m1 <- glm(y ~ x1, data = df, family = binomial)            # << candidate models
m2 <- glm(y ~ x1 + x2 + x, data = df, family = binomial)
AIC(m1, m2); BIC(m1, m2)
anova(m1, m2, test = "Chisq")                              # nested models only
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

# ---- If HC3 (or HC2) robust SEs give NaN ----
# Likely problem:
#   One observation has leverage (hat value) = 1: the model fits it perfectly.
#   Classic cause: a factor level with only ONE row (e.g. settlement_type = "capital" = Budapest only).
#   That level gets its own dummy, which fits that single row exactly.
#   HC2 / HC3 divide by (1 - hat value) = 0  ->  NaN.
#   The warning names the row: "hat values close to 1 ... as for observation(s) 1".
#   HC1 still runs, but its SEs for the one-row category are not trustworthy.
#   It also makes every other level of that factor be compared against a single row
#   (if that row is the reference level).

# Test it:
h <- hatvalues(model_2)                                   # << your model
which(h > 0.99)                                           # rows with leverage ~ 1
df[which(h > 0.99), ]                                     # who are they?
mf <- model.frame(model_2)
lapply(mf[sapply(mf, function(v) is.factor(v) || is.character(v))], table)   # look for levels with 1 row

# Solution (pick one, say which in the write-up):
# 1. Merge the one-row level into a similar level (e.g. capital -> county seat), and set a
#    large level as the reference:
#      df$settlement_type[df$settlement_type == "capital"] <- "county seat"
#      df$settlement_type <- relevel(factor(df$settlement_type), ref = "village")
# 2. Drop that row and report it separately (e.g. "Budapest excluded, analysed on its own"):
#      df_nobp <- df[df$settlement_type != "capital", ]
# Then refit the model and rerun:
#      lmtest::coeftest(model_2, vcov = sandwich::vcovHC(model_2, type = "HC3"))
# Bonus: leverage = 1 also means that row alone drives its coefficient. Mention it as an
# influential observation (Cook's distance) when you discuss outliers.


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
