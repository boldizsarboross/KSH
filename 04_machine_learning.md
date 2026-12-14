# Machine learning

[← Back to index](README.md)

Models first, then validation and metrics. All models use y ~ x1 + x2 + ... ; `y ~ .` means every other column of df is an x.

| Method | Use |
| --- | --- |
| [Ridge regression](#ridge-regression) | linear model with L2 penalty; many or collinear predictors |
| [Lasso regression](#lasso-regression) | linear model with L1 penalty |
| [Elastic Net](#elastic-net) | L1 + L2 penalty |
| [Decision tree (CART)](#decision-tree-cart) | classification or regression by if/then splits |
| [Random forest](#random-forest) | average of many trees on bootstrap samples with random feature subsets |
| [Gradient boosting (XGBoost)](#gradient-boosting-xgboost) | trees added one by one, each fixing the previous errors |
| [Feature importance, SHAP](#feature-importance-shap) | explain what drives a black-box model |
| [Train / test split](#train--test-split) | fit on 70–80%, score once on the untouched rest |
| [k-fold cross-validation](#k-fold-cross-validation) | k = 5 or 10 folds, each used once as validation |
| [Overfitting](#overfitting) | train score far above test score |
| [Regression metrics](#regression-metrics) | R², MAE, RMSE |
| [Confusion matrix](#confusion-matrix) | counts of TP, FP, TN, FN |
| [Accuracy](#accuracy) | share classified correctly |
| [Precision, recall, F1](#precision-recall-f1) | precision = TP / (TP + FP); recall = TP / (TP + FN); F1 = their harmonic mean |
| [ROC-AUC](#roc-auc) | ranking quality across all thresholds |

### Ridge regression

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| linear model with L2 penalty; many or collinear predictors | – | standardise x (glmnet does it) | shrinks all β toward 0, none to exactly 0; stabilises collinear models |

<details>
<summary><b>R skeleton</b></summary>

```r
library(glmnet)
X <- model.matrix(y ~ x1 + x2 + x3, data = df)[, -1]       # << formula; factors become dummies

set.seed(42)
idx <- sample(nrow(X), floor(0.8 * nrow(X)))               # << train share
cv <- cv.glmnet(X[idx, ], df$y[idx], alpha = 0, nfolds = 10)  # alpha = 0 -> ridge
plot(cv)
coef(cv, s = "lambda.1se")                                 # "lambda.min" = best CV, "lambda.1se" = simpler

pred <- predict(cv, newx = X[-idx, ], s = "lambda.1se")
sqrt(mean((df$y[-idx] - pred)^2))                          # test RMSE
```

</details>

[↑ top](#machine-learning)

### Lasso regression

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| linear model with L1 penalty | – | standardise x (glmnet does it) | sets some β to exactly 0 = variable selection; picks one of a correlated group arbitrarily |

<details>
<summary><b>R skeleton</b></summary>

```r
# Lasso regression: train/test split + k-fold CV on the training set
library(glmnet)

# ---- settings: the only lines to change for new data ----
df           <- df_40
target       <- "EGYER"
drop_cols    <- c()          # e.g. c("NEME") or c("id")
interactions <- F         # TRUE = all pairwise interactions (.^2), FALSE = main effects only
holdout_frac <- 0.2          # share of rows held out for the final test, between 0 and 1
nfolds       <- 10           # folds for CV inside the training set
seed         <- 42
alpha        <- 1           # 1 for lasso, 0 for ridge
# ----------------------------------------------------------

df   <- df[, setdiff(names(df), drop_cols), drop = FALSE]
df   <- na.omit(df)
form <- as.formula(paste(target, "~", if (interactions) ".^2" else "."))

# design matrix built on all rows, so factor levels match in train and test
mm  <- model.matrix(form, data = df)
asg <- attr(mm, "assign")[-1]                         # which term each column belongs to
X   <- mm[, -1, drop = FALSE]
y   <- df[[target]]
term_labels <- attr(terms(form, data = df), "term.labels")

# split
set.seed(seed)
n       <- nrow(X)
test_id <- sample(n, size = round(holdout_frac * n))
X_tr <- X[-test_id, , drop = FALSE]; y_tr <- y[-test_id]
X_te <- X[ test_id, , drop = FALSE]; y_te <- y[ test_id]

# drop columns constant in the training set
keep <- apply(X_tr, 2, sd) > 0
X_tr <- X_tr[, keep, drop = FALSE]; X_te <- X_te[, keep, drop = FALSE]; asg <- asg[keep]

# standardize with training means/SDs only, then apply them to test
mu   <- colMeans(X_tr)
sdv  <- apply(X_tr, 2, sd)
x_tr <- scale(X_tr, center = mu, scale = sdv)
x_te <- scale(X_te, center = mu, scale = sdv)

cat("train:", nrow(x_tr), "| test:", nrow(x_te), "| predictors:", ncol(x_tr), "\n")

# choosing lambda: k-fold CV on the training set only
set.seed(seed)
cv  <- cv.glmnet(x_tr, y_tr, alpha = alpha, nfolds = nfolds, standardize = FALSE)
fit <- cv$glmnet.fit

plot(cv)                                              # CV error vs log(lambda)
print(cv)                                             # lambda.min / lambda.1se, nonzero count, CV error

# regularization path plot
B    <- as.matrix(fit$beta)
cols <- hcl.colors(nrow(B), "Dark 3")
matplot(log(fit$lambda), t(B), type = "l", lty = 1, lwd = 2, col = cols,
        xlab = "log(lambda)", ylab = "Standardizalt egyutthato",
        main = "LASSO regularizacios utvonal")
abline(h = 0, col = "grey")
abline(v = log(c(cv$lambda.min, cv$lambda.1se)), lty = 2)

# last variables to survive = the ones that enter first (nonzero at the largest lambda)
n_top <- 3                                                   # << how many to show in the legend
entry <- apply(B != 0, 1, function(z) if (any(z)) max(fit$lambda[z]) else 0)
top   <- order(entry, decreasing = TRUE)[seq_len(min(n_top, sum(entry > 0)))]
legend("topright", legend = rownames(B)[top], col = cols[top], lty = 1, lwd = 2, cex = 0.7, bty = "n")

# coefficients at a chosen lambda
coef_tab <- function(s) {
  b <- as.matrix(coef(cv, s = s))[-1, 1]
  cbind(standardized = b, original_units = b / sdv)   # original units: per unit of x; dummy = difference vs reference
}
b_min <- coef_tab("lambda.min")
b_1se <- coef_tab("lambda.1se")
round(b_min[b_min[, 1] != 0, , drop = FALSE], 3)      # nonzero coefficients at lambda.min
cat("nonzero at lambda.min:", sum(b_min[, 1] != 0), "| at lambda.1se:", sum(b_1se[, 1] != 0), "\n")

# terms dropped entirely (every dummy of the term is zero)
term_kept <- tapply(b_min[, 1] != 0, term_labels[asg], any)
cat("dropped entirely at lambda.min:\n"); print(names(term_kept)[!term_kept])

# in-sample R2 on the training set at lambda.min
fit$dev.ratio[which.min(abs(fit$lambda - cv$lambda.min))]

# ---- final evaluation on the held-out test set ----
metrics <- function(pred) c(
  RMSE = sqrt(mean((y_te - pred)^2)),
  MAE  = mean(abs(y_te - pred)),
  R2   = 1 - sum((y_te - pred)^2) / sum((y_te - mean(y_tr))^2)   # out-of-sample R2 vs training mean
)

pred_min  <- as.numeric(predict(cv, newx = x_te, s = "lambda.min"))
pred_1se  <- as.numeric(predict(cv, newx = x_te, s = "lambda.1se"))

ols       <- lm.fit(cbind(1, x_tr), y_tr)                 # unpenalized benchmark
beta_ols  <- ols$coefficients; beta_ols[is.na(beta_ols)] <- 0
pred_ols  <- as.numeric(cbind(1, x_te) %*% beta_ols)

pred_mean <- rep(mean(y_tr), length(y_te))                # naive benchmark

round(rbind(mean_baseline = metrics(pred_mean),
            OLS           = metrics(pred_ols),
            lasso_min     = metrics(pred_min),
            lasso_1se     = metrics(pred_1se)), 3)

lasso_model <- glmnet(x_tr, y_tr, alpha = alpha, lambda = cv$lambda.min, standardize = FALSE)  # final model

# coefficient table at lambda.min (already in the script)
round(b_min[b_min[, 1] != 0, , drop = FALSE], 3)

# post-lasso OLS: refit plain OLS on the columns the lasso kept (original units)
sel  <- rownames(b_min)[b_min[, 1] != 0]
post <- lm(y_tr ~ ., data = data.frame(X_tr[, sel, drop = FALSE], check.names = FALSE))
summary(post)
```

</details>

[↑ top](#machine-learning)

### Elastic Net

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| L1 + L2 penalty | – | standardise x (glmnet does it) | selection that stays stable with correlated predictors |

<details>
<summary><b>R skeleton</b></summary>

```r
library(glmnet)
X <- model.matrix(y ~ ., data = df)[, -1]

set.seed(42)
folds <- sample(rep(1:10, length.out = nrow(X)))           # same folds for every alpha
alphas <- seq(0.1, 0.9, by = 0.2)                          # << mix grid (0 = ridge, 1 = lasso)
fits <- lapply(alphas, function(a) cv.glmnet(X, df$y, alpha = a, foldid = folds))
best <- which.min(sapply(fits, function(f) min(f$cvm)))
alphas[best]
coef(fits[[best]], s = "lambda.1se")
```

</details>

[↑ top](#machine-learning)

### Decision tree (CART)

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| classification or regression by if/then splits | – | no distributional assumptions; no scaling or logging of x needed; log y if it is strongly skewed; drop columns that leak y | readable rules; the pruning plot picks the size; overfits and changes a lot with small data changes |

<details>
<summary><b>R skeleton</b></summary>

```r
# ==== Decision tree: grow, prune by cross-validation, two clean plots, test-set evaluation ====
library(rpart); library(ggplot2)

##############################################################################################
######################           INPUTS: CHANGE ONLY THIS BLOCK           ####################
##############################################################################################
target     <- "y"              ###### outcome column; numeric -> regression tree, factor/text/0-1 -> classification tree
force_type <- NULL             ###### NULL = automatic; "class" or "anova" to override
drop_cols  <- c("id")         ###### IDs and every column that leaks the answer (e.g. y in other units)
train_frac <- 0.8              ###### share of rows used to grow the tree
max_depth  <- 6                ###### deepest tree to try before pruning
min_leaf   <- 20               ###### minimum observations per leaf
prune_rule <- "min"            ###### "min" = lowest CV error, "1se" = smallest tree within 1 SE of it
max_levels <- 30               ###### text/factor columns with more levels than this are dropped (too slow)
seed       <- 42
##############################################################################################
##############################  NOTHING TO CHANGE BELOW THIS LINE  ###########################
##############################################################################################

d <- df[, setdiff(names(df), drop_cols), drop = FALSE]
d <- d[!is.na(d[[target]]), , drop = FALSE]                    # rows without the outcome are useless

# text -> factor; drop factors with too many levels (IDs, names)
for (v in names(d)) if (is.character(d[[v]]) || is.logical(d[[v]])) d[[v]] <- factor(d[[v]])
many <- setdiff(names(d)[vapply(d, function(v) is.factor(v) && nlevels(v) > max_levels, logical(1))], target)
if (length(many)) message("Dropped, too many categories: ", paste(many, collapse = ", "))
d <- d[, setdiff(names(d), many), drop = FALSE]

# regression or classification?
yv <- d[[target]]
type <- if (!is.null(force_type)) force_type else
  if (is.factor(yv) || length(unique(yv)) <= 2) "class" else "anova"
if (type == "class") d[[target]] <- factor(d[[target]])
message("Tree type: ", type, if (type == "class") " (classification)" else " (regression)")

# split
set.seed(seed)
idx   <- sample(nrow(d), floor(train_frac * nrow(d)))
train <- d[idx, , drop = FALSE]; test <- d[-idx, , drop = FALSE]

# grow a large tree (cp tiny), rpart cross-validates every size internally
form <- as.formula(paste0("`", target, "` ~ ."))
set.seed(seed)
big <- rpart(form, data = train, method = type,
             control = rpart.control(maxdepth = max_depth, minbucket = min_leaf, cp = 0.0005, xval = 10))

# ---- pruning table ----
ct <- as.data.frame(big$cptable)
root_err <- big$frame$dev[1] / big$frame$n[1]                  # class: misclassification rate; anova: MSE
pt <- data.frame(leaves = ct$nsplit + 1, cp = ct$CP,
                 train_err = ct$`rel error` * root_err,
                 cv_err = ct$xerror * root_err, cv_se = ct$xstd * root_err)
i_min  <- which.min(pt$cv_err)
i_best <- if (prune_rule == "1se") min(which(pt$cv_err <= pt$cv_err[i_min] + pt$cv_se[i_min])) else i_min
best   <- pt[i_best, ]
fit    <- prune(big, cp = best$cp)
cat("Pruned tree:", best$leaves, "leaves\n")

err_lab <- if (type == "class") "Teves osztalyozasi arany" else "Atlagos negyzetes hiba"
lab_cv <- "Keresztvalidalt hiba"; lab_tr <- "Tanito minta hibaja"
p1 <- ggplot(pt, aes(leaves)) +
  geom_ribbon(aes(ymin = cv_err - cv_se, ymax = cv_err + cv_se), fill = "#1C75BC", alpha = 0.15) +
  geom_line(aes(y = train_err, colour = lab_tr, linetype = lab_tr)) +
  geom_line(aes(y = cv_err, colour = lab_cv, linetype = lab_cv)) +
  geom_point(aes(y = cv_err), colour = "#1C75BC", size = 2) +
  geom_point(data = best, aes(y = cv_err), colour = "#C0392B", size = 4) +
  annotate("text", x = best$leaves, y = best$cv_err + best$cv_se,
           label = paste0("metszett fa: ", best$leaves, " level"),
           colour = "#C0392B", vjust = -0.8, size = 3.5) +
  scale_colour_manual(values = setNames(c("#1C75BC", "grey35"), c(lab_cv, lab_tr)), name = NULL) +
  scale_linetype_manual(values = setNames(c("solid", "dashed"), c(lab_cv, lab_tr)), name = NULL) +
  scale_x_continuous(breaks = function(l) unique(pmax(1, round(pretty(l))))) +
  labs(x = "Fa merete (levelek szama)", y = err_lab, title = "A fa metszese") +
  theme_minimal(base_size = 12) +
  theme(legend.position = c(0.98, 0.98), legend.justification = c(1, 1),
        legend.background = element_rect(fill = "white", colour = NA),
        legend.key.width = unit(1.5, "lines"),
        plot.title = element_text(face = "bold", colour = "#0B2A4A"))
print(p1)

# ---- the pruned tree ----
if (requireNamespace("rpart.plot", quietly = TRUE)) {
  rpart.plot::rpart.plot(fit, type = 2, extra = if (type == "class") 2 else 101,
                         under = TRUE, yesno = 2, faclen = 0, varlen = 0, roundint = FALSE,
                         box.palette = "auto", shadow.col = 0, tweak = 1.1,
                         main = "A metszett fa")
} else {
  plot(fit, uniform = TRUE, margin = 0.1); text(fit, use.n = TRUE, cex = 0.8)   # fallback without rpart.plot
}

# ---- test-set evaluation ----
pred <- predict(fit, newdata = test, type = if (type == "class") "class" else "vector")
if (type == "class") {
  print(table(Predicted = pred, Actual = test[[target]]))
  acc  <- mean(pred == test[[target]])
  base <- max(prop.table(table(test[[target]])))
  cat("Test accuracy:", round(acc, 3), "| majority-class baseline:", round(base, 3), "\n")
} else {
  y_te <- test[[target]]
  cat("Test RMSE:", round(sqrt(mean((y_te - pred)^2)), 4),
      "| test R2:", round(1 - sum((y_te - pred)^2) / sum((y_te - mean(train[[target]]))^2), 3), "\n")
}
round(fit$variable.importance / sum(fit$variable.importance) * 100, 1)   # importance, % of total
```

</details>

<details>
<summary><b>What it splits on and what it minimises</b></summary>

- **Split search:** tries every variable and every cutoff, keeps the one that improves the fit most.
- **anova:** minimises the **sum of squared errors** around the two child averages.
- **class:** minimises **Gini impurity** (1 − Σ class share²) in the children.
- **Greedy:** best split now, no look-ahead.
- **Size:** grown deep, then pruned back by cross-validated error (cost-complexity: error + cp × leaves).

</details>

<details>
<summary><b>anova vs class: what the method setting changes</b></summary>

| | `"anova"` (regression tree) | `"class"` (classification tree) |
| --- | --- | --- |
| y is | a number (income, children, price) | a category (employed yes/no, region type) |
| What a leaf predicts | the **average** y in the leaf, e.g. 8.3 | the **most common class**, plus each class's share |
| How it picks a split | the split that most reduces the **squared error** | the split that makes the groups most **pure in class** (Gini index) |
| Error used for pruning | mean squared error | misclassification rate |
| Test-set metric | RMSE, out-of-sample R² | accuracy vs majority-class baseline, confusion matrix |

Without `method`, rpart guesses from the type of y: factor → `"class"`, number → `"anova"`. Trap: a 0/1 outcome stored as a number becomes a regression tree whose leaves predict shares (0.83), not classes. The skeleton turns any y with two values into a factor, so it gets `"class"`.

Why "regression" with no OLS: in machine learning "regression" just means predicting a number. The tree still minimises squared errors like OLS, but fits a step function (one average per box) instead of a straight line.

</details>

<details>
<summary><b>Good to know: skewed y, skewed x</b></summary>

- **y skewed (income, prices): log it.** Splits minimise squared errors on y, so a few very large values dominate: splits get spent separating the rich outliers, and leaf averages are pulled up. On the log scale errors are relative (%), so a 10% miss counts the same everywhere. Also log y if you compare the tree with a log OLS model: RMSEs are only comparable on the same y scale.
- **x skewed: does not matter.** A split only asks "above or below a cutoff?", and logging x does not change who is above or below; it only relabels the cutoff. No logs, no standardising, outliers in x are harmless.
- **Never leave y in disguise among the x's** (raw income when y is log income, cars per 1000 when y is income): the tree will split only on it.

</details>

<details>
<summary><b>How to read the tree (anova, class, logged y)</b></summary>

**Any tree**
- Top node (root) = the whole training sample, 100%.
- Each split is a yes/no question on one variable. **Yes goes left, no goes right.**
- Every node shows its prediction and how many training units reached it (n and %).
- Leaves (bottom row) are the predictions: every unit that lands in a leaf gets that leaf's value.
- Read a path from the root to a leaf as a rule: "if A and B, then …".
- Splits near the top matter most; `variable.importance` (printed at the end of the skeleton) ranks the variables.

**anova (regression tree)**
- Node value = the **average y** of the units in the node. Darker colour = higher average.
- Below it: n and % of the training sample (`extra = 101`).
- A tree with 4 leaves can only predict 4 different values.
- Report: test RMSE and out-of-sample R², compared with your OLS model.

**class (classification tree)**
- Node label = the **predicted class** (the most common class in the node).
- Below it: **correct / total** (`extra = 2`), e.g. 83 / 127 = 65% of the units in that leaf really are that class. The higher, the purer the leaf.
- Class probabilities for each unit: `predict(fit, newdata = test, type = "prob")`.
- Report: test accuracy against the majority-class baseline (accuracy only means something above it), and the confusion matrix.

**y logged**
- Node values are averages of **log y**.
- Back to original units: **exp(value)** = the typical (geometric mean) value of the leaf. exp(8.1) ≈ 3,300.
- Difference between two leaves in %: **100 · (exp(a − b) − 1)**. Leaves 8.8 and 7.8 → 100 · (exp(1) − 1) ≈ 172% higher.

</details>

<details>
<summary><b>Worked example: reading a regression tree (and spotting leakage)</b></summary>

y = log income per taxpayer (thousand HUF), regression tree (`anova`), 1,658 training settlements.

![Regression tree on log income per taxpayer](regression_tree_example.png)

1. **Root: 8.1, n = 1658, 100%.** The average log income of all training settlements; exp(8.1) ≈ 3,294 thousand HUF.
2. **First split: income_per_taxpayer < 3587?**
    - yes (left): 1,193 settlements (72%), average 8.0 → exp ≈ 2,981
    - no (right): 465 settlements (28%), average 8.4 → exp ≈ 4,447
3. **Second level, left branch: income < 2798?** → leaf **7.8** (456 settlements, 28%; ≈ 2,441) or leaf **8.1** (737, 44%).
4. **Second level, right branch: income < 5211?** → leaf **8.3** (379, 23%; ≈ 4,024) or leaf **8.8** (86, 5%; ≈ 6,634).
5. **The leaves are the only 4 values this tree can predict.** Read a path as a rule: "income ≥ 3,587 and ≥ 5,211 → predicted log income 8.8 (≈ 6,634)".
6. Gap between the richest and poorest leaf: 100 · (exp(8.8 − 7.8) − 1) ≈ 172%.

**The lesson: this tree is useless.** Every split is on `income_per_taxpayer`, the outcome itself in other units: the target is `ln_income_per_taxpayer` and the raw column was left among the predictors. The tree only learned "high income → high log income". Whenever one variable takes every split and the fit looks too good, look for leakage. Fix: put the raw income (and anything driven by income, such as cars per 1000 or dwelling prices) into `drop_cols` and rerun; the splits then move to the real drivers (education, unemployment, distance to Budapest).

</details>

[↑ top](#machine-learning)

### Random forest

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| average of many trees on bootstrap samples with random feature subsets | – | no distributional assumptions; no logging or scaling of x; log y if strongly skewed; no NAs and factors with ≤ 53 levels (the skeleton handles both); drop columns that leak y | OOB and test R² = out-of-sample fit; importance = how much the model relies on x, not its effect; partial dependence = direction and shape |

<details>
<summary><b>R skeleton</b></summary>

```r
# ==== Random forest: robust prep, fit, test-set evaluation, importance plot ====
library(randomForest); library(ggplot2)

##############################################################################################
######################           INPUTS: CHANGE ONLY THIS BLOCK           ####################
##############################################################################################
target     <- "y"              ###### outcome column; numeric -> regression, factor/text/0-1 -> classification
force_type <- NULL             ###### NULL = automatic; "regression" or "classification" to override
drop_cols  <- c("id")          ###### IDs and every column that leaks the answer (e.g. y in other units)
max_na     <- 0.2              ###### drop predictor columns with more than this share of NAs
train_frac <- 0.8              ###### share of rows used for training
ntree      <- 500              ###### number of trees
node_size  <- 5                ###### minimum observations per leaf
top_n      <- 15               ###### variables shown in the importance plot
seed       <- 42
##############################################################################################
##############################  NOTHING TO CHANGE BELOW THIS LINE  ###########################
##############################################################################################

d <- df[, setdiff(names(df), drop_cols), drop = FALSE]
d <- d[!is.na(d[[target]]), , drop = FALSE]

# predictor columns with many NAs are dropped (randomForest refuses NAs)
na_share <- vapply(d, function(v) mean(is.na(v)), numeric(1))
too_na <- setdiff(names(na_share)[na_share > max_na], target)
if (length(too_na)) message("Dropped, more than ", 100 * max_na, "% missing: ", paste(too_na, collapse = ", "))
d <- d[, setdiff(names(d), too_na), drop = FALSE]

# text/logical -> factor; factors with > 53 levels are dropped (randomForest limit)
for (v in names(d)) if (is.character(d[[v]]) || is.logical(d[[v]])) d[[v]] <- factor(d[[v]])
big_f <- setdiff(names(d)[vapply(d, function(v) is.factor(v) && nlevels(v) > 53, logical(1))], target)
if (length(big_f)) message("Dropped, more than 53 categories: ", paste(big_f, collapse = ", "))
d <- d[, setdiff(names(d), big_f), drop = FALSE]

# remaining NAs: drop those rows
n0 <- nrow(d); d <- na.omit(d)
if (nrow(d) < n0) message("Dropped ", n0 - nrow(d), " rows with missing values (", nrow(d), " left)")

# regression or classification?
yv <- d[[target]]
type <- if (!is.null(force_type)) force_type else
  if (is.factor(yv) || length(unique(yv)) <= 2) "classification" else "regression"
if (type == "classification") d[[target]] <- factor(d[[target]])
message("Random forest type: ", type)

# split
set.seed(seed)
idx   <- sample(nrow(d), floor(train_frac * nrow(d)))
train <- d[idx, , drop = FALSE]; test <- d[-idx, , drop = FALSE]

# fit (x / y interface: no formula, so no train$ pitfalls)
p    <- ncol(train) - 1
mtry <- if (type == "regression") max(1, floor(p / 3)) else max(1, floor(sqrt(p)))
set.seed(seed)
rf <- randomForest(x = train[, setdiff(names(train), target), drop = FALSE], y = train[[target]],
                   ntree = ntree, mtry = mtry, nodesize = node_size, importance = TRUE)
print(rf)                                                  # out-of-bag error

# ---- test-set evaluation ----
pred <- predict(rf, newdata = test[, setdiff(names(test), target), drop = FALSE])
if (type == "classification") {
  print(table(Predicted = pred, Actual = test[[target]]))
  cat("Test accuracy:", round(mean(pred == test[[target]]), 3),
      "| majority-class baseline:", round(max(prop.table(table(test[[target]]))), 3), "\n")
} else {
  y_te <- test[[target]]
  r2 <- 1 - sum((y_te - pred)^2) / sum((y_te - mean(train[[target]]))^2)
  cat("Test RMSE:", round(sqrt(mean((y_te - pred)^2)), 4), "| test R2:", round(r2, 3), "\n")
}

# ---- importance plot (permutation importance: how much worse the model gets without the variable) ----
imp <- importance(rf, type = 1)                             # %IncMSE (regression) / MeanDecreaseAccuracy (class)
imp <- data.frame(variable = rownames(imp), value = imp[, 1])
imp <- imp[order(-imp$value), ][seq_len(min(top_n, nrow(imp))), ]
imp$variable <- factor(imp$variable, levels = rev(imp$variable))

if (nrow(imp) > 1 && imp$value[1] > 2.5 * max(imp$value[2], 1e-9))
  message("Warning: '", imp$variable[1], "' dominates the importance. Check it does not leak the outcome.")
if (type == "regression" && r2 > 0.98) message("Warning: test R2 above 0.98, check for leakage.")

imp_lab <- if (type == "regression") "Fontossag (MSE-novekedes keveres utan, skalazva)" else "Fontossag (pontossag-csokkenes keveres utan, skalazva)"
p_imp <- ggplot(imp, aes(x = value, y = variable)) +
  geom_col(fill = "#1C75BC", width = 0.7) +
  geom_text(aes(label = round(value, 1)), hjust = -0.2, size = 3.3, colour = "#1F2933") +
  scale_x_continuous(expand = expansion(mult = c(0, 0.12))) +
  labs(x = imp_lab, y = NULL, title = "Mely valtozok hajtjak a random forestet",
       subtitle = paste0("A ", p, " valtozobol a legfontosabb ", nrow(imp), ", permutacios fontossag")) +
  theme_minimal(base_size = 12) +
  theme(panel.grid.major.y = element_blank(), panel.grid.minor = element_blank(),
        plot.title = element_text(face = "bold", colour = "#0B2A4A"))
print(p_imp)

# ---- direction and shape: partial dependence for the top variables (the forest's "coefficients") ----
n_pd <- 3                                                    ###### how many top variables to plot
X_tr <- train[, setdiff(names(train), target), drop = FALSE]
pd_vars <- as.character(imp$variable)                 # rows already sorted, most important first
pd_vars <- head(pd_vars[vapply(X_tr[pd_vars], is.numeric, logical(1))], n_pd)
old <- par(mfrow = c(1, max(1, length(pd_vars))), mar = c(4, 4, 3, 1))
for (v in pd_vars) {
  pd <- eval(bquote(partialPlot(rf, pred.data = X_tr, x.var = .(v), plot = FALSE,
                                which.class = if (type == "classification") levels(train[[target]])[2])))
  plot(pd$x, pd$y, type = "l", lwd = 2, col = "#1C75BC", xlab = v,
       ylab = if (type == "regression") paste("becsult", target) else "a 2. osztaly logitja",
       main = v)
}
par(old)
```

</details>

<details>
<summary><b>What it splits on and what it minimises</b></summary>

- **Each tree:** a regression/classification tree, same split rule (squared error / Gini), grown deep, **not pruned**.
- **Two sources of randomness:** each tree sees a bootstrap sample of rows; each split may only choose among `mtry` random variables.
- **Why:** makes the trees different, so averaging cancels their individual errors (variance falls).
- **Forest = average** (regression) or **majority vote** (classification) of all trees.
- Nothing global is minimised; accuracy comes from averaging many noisy but different trees.

</details>

<details>
<summary><b>Regression vs classification forest</b></summary>

| | Regression forest | Classification forest |
| --- | --- | --- |
| y is | a number | a category (factor; 0/1 is turned into a factor by the skeleton) |
| Each tree predicts | the average y in its leaf | the majority class in its leaf |
| The forest predicts | the **average** of the 500 tree predictions | the **majority vote**; vote shares = class probabilities (`type = "prob"`) |
| Variables tried per split (`mtry`) | p / 3 | √p |
| `print(rf)` shows (out-of-bag) | mean of squared residuals, **% Var explained** | **OOB error rate**, confusion matrix |
| Importance in the plot | %IncMSE: how much the error grows when x is shuffled | MeanDecreaseAccuracy: how much accuracy drops when x is shuffled |
| Test-set metric | RMSE, out-of-sample R² | accuracy vs majority-class baseline, confusion matrix |

</details>

<details>
<summary><b>Good to know</b></summary>

- **No coefficients.** 500 trees each split differently and the forest averages them: there is no single "+1 unit of x → +β in y", no sign and no p-value. Importance ranks how much the forest **relies** on x; partial dependence shows the **direction and shape**.
- **Skewed y: log it; skewed x: irrelevant.** Same as for a single tree: splits minimise squared error on y, so a skewed y lets a few large values dominate; logging x never changes a split.
- **Correlated variables share importance.** Tertiary vs primary-only, unemployment vs employment measure the same thing, so the credit is split between them and each looks less important than the underlying factor. Read them as pairs.
- **Importance is not causality.** A variable can rank high because it is a symptom of y (cars per 1000, dwelling prices for income): that is leakage, not a driver.
- **Leakage alarm.** The skeleton warns if test R² > 0.98 or one variable is 2.5× more important than the next. Take the warning seriously.
- **What the skeleton does to the data:** drops `drop_cols`, drops predictor columns with more than 20% NAs (by name, before removing rows), turns text into factors, drops factors with more than 53 categories (IDs), then removes the remaining incomplete rows. Read its messages.
- **Tuning:** more trees never hurt, they only take longer; `mtry` matters most. Use the node purity measure (`IncNodePurity`) only as a second opinion: it favours variables with many distinct values.
- **vs OLS:** explain with OLS (signs, sizes, tests), use the forest as an accuracy benchmark on the same test set. Clearly better forest → OLS misses nonlinearities or interactions; partial dependence shows where.

</details>

<details>
<summary><b>How to read the output (regression, classification, logged y)</b></summary>

**`print(rf)`**
- Regression: *Mean of squared residuals* and *% Var explained* are **out-of-bag**: each row is predicted only by the trees that did not see it. % Var explained is an out-of-sample R².
- Classification: *OOB estimate of error rate* = share misclassified out of sample; the confusion matrix shows `class.error` per class (a low overall error can hide a class that is almost never caught).

**Test-set lines**
- Regression: test RMSE in units of y, test R² against the training mean.
- Classification: test accuracy and the majority-class baseline (predict the most common class for everyone). Accuracy only means something above the baseline.

**Importance chart**
- Bar = how much worse predictions get when that variable is shuffled (its link to y is broken).
- Long bar = the forest relies on it a lot. It says nothing about direction or size of the effect.

**Partial dependence plots** (last block of the skeleton)
- The forest's average prediction as one variable changes, everything else as in the data.
- Rising line = higher x goes with higher predicted y; flat line = no effect in that range; a bend or step = nonlinearity or threshold.
- Classification: y-axis is on the logit scale of the second class (e.g. `1` = declined); up = more likely.

**y logged**
- RMSE is in log points: **100 · (exp(RMSE) − 1)** = typical % error. RMSE 0.069 → predictions typically about 7% off.
- Partial dependence differences: **100 · (exp(Δ) − 1)** %. A rise from 7.95 to 8.30 → 100 · (exp(0.35) − 1) ≈ 42%.

</details>

<details>
<summary><b>How permutation importance and partial dependence are calculated</b></summary>

**Permutation importance in a few words:** break one variable's link to y by shuffling it, and see how much worse the model gets. Barely worse → the model did not need it; much worse → the model relied on it.

How `randomForest` does it:
1. For each tree, take the rows it did not train on (out-of-bag) and record its prediction error.
2. Shuffle one variable's values across those rows. The values stay realistic but no longer match their own rows, so any link to y is gone.
3. Predict again and record the new error.
4. Error after shuffling − error before = that tree's importance for the variable.
5. Average over all trees; repeat for every variable.

The number in the chart is that average increase **divided by its standard error**. Despite the name `%IncMSE` it is not literally a percent: compare variables by rank and relative size ("twice as important as"), not as "% worse".

**Partial dependence plots, how they are calculated** (for one variable, e.g. `share_tertiary`):
1. Pick a grid of values: 2%, 3%, … 43%.
2. Set `share_tertiary` = 2% for **every** row of the training data, all other columns unchanged.
3. Predict every row with the forest and average the predictions: one point of the curve.
4. Repeat for 3%, 4%, … and connect the points.

**Intuition:** each point answers "what would the model predict on average if every unit had this value of x, everything else as in the real data?". The shape of the curve is the forest's version of a coefficient: rising = positive effect, flat = none, a bend = diminishing returns or a threshold.

**Two caveats the jury may raise:**
- **Unrealistic combinations with correlated variables:** setting a remote village to 40% degree holders while keeping its high unemployment creates data points that do not exist, so the curve can be off at the extremes.
- **The average can hide differences:** if education matters a lot in the agglomeration but little elsewhere, the curve shows the average of the two. Individual curves per unit (ICE plots) show that spread.

</details>

<details>
<summary><b>Out-of-sample R²: what it is and how to report it</b></summary>

$`\displaystyle R^2_{\text{OOS}} = 1 - \frac{\sum_{i \in \text{test}} (y_i - \hat y_i)^2}{\sum_{i \in \text{test}} (y_i - \bar y_{\text{train}})^2}`$

- $`\hat y_i`$ = the model's prediction for a test unit it never saw; $`\bar y_{\text{train}}`$ = the training average, i.e. the naive forecast.
- Share of the test variation the model explains **better than just predicting the training average**.

| Measure | Out of sample? | Use |
| --- | --- | --- |
| Test R² (skeleton output) | yes: held-out 20% | the number to compare models on |
| OOB % Var explained (`print(rf)`) | yes: rows each tree did not see | free internal check; should be close to the test R² |
| In-sample R² (predict on train) | **no** | never quote it for a forest: close to 1 by construction |

- **Test and OOB close together** → no overfitting, and the result is not luck of one split.
- **Can be negative**: the model predicts new data worse than the training average.
- **Compare models on the same test rows and the same y scale** (log vs log): OLS, lasso, tree, forest. The lasso skeleton's `metrics()` computes the same out-of-sample R².

</details>

<details>
<summary><b>Worked example: reading a forest on log income (and spotting leakage)</b></summary>

y = log income per taxpayer, regression forest, 500 trees, simulated settlement data.

**Run 1, raw income left in:** % Var explained = 99.2%. Too good to be true: `income_per_taxpayer` was the top variable by far. The forest predicted log income from income. Leakage → raw income added to `drop_cols`.

**Run 2, raw income dropped:**
- OOB % Var explained = 92.7%, test R² = 0.935: close together, so no overfitting.
- Test RMSE = 0.069 log points → predictions typically 100 · (exp(0.069) − 1) ≈ **7% off**.

![Random forest importance, run 2](rf_importance_example.png)

- Still leaking: `dwelling_price_m2` (1st) and `cars_per_1000` (3rd) are driven by income, not causes of it. They also belong in `drop_cols`.
- `dwelling_price_m2` only survived the 20% NA filter because `na.omit(df)` had been run before the script, which removed every settlement without a price (about a third, mostly small villages). Do not pre-filter; let the skeleton drop the column instead of the rows.
- The real drivers behind them: `share_tertiary`, `dist_budapest_km`, `unemployment_rate`, `county`. `share_primary_only` / `employment_rate` are the mirror images of tertiary / unemployment and share their importance.

**Clean run** (income, dwelling price and cars per 1000 dropped): partial dependence of the top three variables.

![Partial dependence, clean run](rf_partial_dependence_example.png)

- **Distance to Budapest:** predicted log income falls steadily from 8.12 at 0 km to about 8.00 at 340 km → about 100 · (exp(−0.125) − 1) ≈ **−12%** across the country, steepest between 40 and 200 km.
- **Share of degree holders:** rises from 7.95 to 8.30 → about **+42%**, but flattens above roughly 30%: diminishing returns that a straight OLS line would miss.
- **Population density:** a jump at low densities, then flat → the effect is concentrated among the sparsest villages; in OLS this calls for log(density).

</details>

[↑ top](#machine-learning)

### Gradient boosting (XGBoost)

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| trees added one by one, each fixing the previous errors | – | no logging or scaling of x; NAs allowed; log y if strongly skewed; 2-class or numeric y; drop columns that leak y | usually the most accurate; read test R² / AUC, Gain chart, partial dependence; no coefficients |

<details>
<summary><b>R skeleton</b></summary>

```r
# ==== XGBoost: robust prep, CV for the number of rounds, test-set evaluation, importance + partial dependence ====
library(xgboost); library(ggplot2)

##############################################################################################
######################           INPUTS: CHANGE ONLY THIS BLOCK           ####################
##############################################################################################
target     <- "y"              ###### outcome column; numeric -> regression, 0/1 or 2-level factor -> classification
force_type <- NULL             ###### NULL = automatic; "regression" or "classification" to override
drop_cols  <- c("id")          ###### IDs and every column that leaks the answer (e.g. y in other units)
max_levels <- 30               ###### text/factor columns with more levels than this are dropped
train_frac <- 0.8              ###### share of rows used for training
eta        <- 0.05             ###### learning rate: smaller = slower but more careful
max_depth  <- 4                ###### depth of each tree
max_rounds <- 2000             ###### upper limit; CV with early stopping picks the actual number
nfold      <- 5                ###### folds for the CV
top_n      <- 15               ###### variables shown in the importance plot
n_pd       <- 3                ###### partial dependence plots for the top numeric variables
seed       <- 42
##############################################################################################
##############################  NOTHING TO CHANGE BELOW THIS LINE  ###########################
##############################################################################################

d <- df[, setdiff(names(df), drop_cols), drop = FALSE]
d <- d[!is.na(d[[target]]), , drop = FALSE]                   # rows without the outcome are useless

# text/logical -> factor; drop factors with too many levels (IDs, names)
for (v in names(d)) if (is.character(d[[v]]) || is.logical(d[[v]])) d[[v]] <- factor(d[[v]])
many <- setdiff(names(d)[vapply(d, function(v) is.factor(v) && nlevels(v) > max_levels, logical(1))], target)
if (length(many)) message("Dropped, too many categories: ", paste(many, collapse = ", "))
d <- d[, setdiff(names(d), many), drop = FALSE]

# outcome: regression or binary classification (labels must be 0/1)
yv <- d[[target]]
type <- if (!is.null(force_type)) force_type else
  if (is.factor(yv) || length(unique(yv)) <= 2) "classification" else "regression"
if (type == "classification") {
  yf <- factor(yv)
  if (nlevels(yf) != 2) stop("XGBoost skeleton handles 2 classes only; use the random forest for more.")
  y <- as.numeric(yf) - 1                                      # second level = 1
  message("Classification: 1 = '", levels(yf)[2], "', 0 = '", levels(yf)[1], "'")
} else y <- as.numeric(yv)
message("XGBoost type: ", type)

# predictors -> numeric matrix (factors become dummies); NAs are KEPT, xgboost handles them itself
x_df <- d[, setdiff(names(d), target), drop = FALSE]
mf   <- model.frame(~ ., data = x_df, na.action = na.pass)
X    <- model.matrix(~ ., data = mf)[, -1, drop = FALSE]
stopifnot(nrow(X) == length(y))                                # rows of X and y always match
cat("rows:", nrow(X), "| predictor columns:", ncol(X), "\n")

# split
set.seed(seed)
idx  <- sample(nrow(X), floor(train_frac * nrow(X)))
dtr  <- xgb.DMatrix(X[idx, , drop = FALSE], label = y[idx])

params <- list(objective = if (type == "regression") "reg:squarederror" else "binary:logistic",
               eval_metric = if (type == "regression") "rmse" else "logloss",
               eta = eta, max_depth = max_depth, subsample = 0.8, colsample_bytree = 0.8)

# number of rounds by k-fold CV with early stopping (training data only)
set.seed(seed)
cv <- xgb.cv(params = params, data = dtr, nrounds = max_rounds, nfold = nfold,
             early_stopping_rounds = 50, verbose = 0)
log_cv <- as.data.frame(cv$evaluation_log)
cv_col <- grep("^test_.*_mean$", names(log_cv), value = TRUE)[1]
best_n <- which.min(log_cv[[cv_col]])
cat("Rounds chosen by CV:", best_n, "| CV", cv_col, "=", round(log_cv[[cv_col]][best_n], 4), "\n")

set.seed(seed)
bst <- xgb.train(params = params, data = dtr, nrounds = best_n, verbose = 0)

# ---- test-set evaluation ----
pred <- predict(bst, X[-idx, , drop = FALSE])
y_te <- y[-idx]
if (type == "regression") {
  r2 <- 1 - sum((y_te - pred)^2) / sum((y_te - mean(y[idx]))^2)
  cat("Test RMSE:", round(sqrt(mean((y_te - pred)^2)), 4), "| test R2:", round(r2, 3), "\n")
  if (r2 > 0.98) message("Warning: test R2 above 0.98, check for leakage.")
} else {
  cls <- as.integer(pred > 0.5)
  print(table(Predicted = cls, Actual = y_te))
  cat("Test accuracy:", round(mean(cls == y_te), 3),
      "| majority-class baseline:", round(max(mean(y_te), 1 - mean(y_te)), 3), "\n")
  if (requireNamespace("pROC", quietly = TRUE))
    cat("Test AUC:", round(as.numeric(pROC::auc(y_te, pred, quiet = TRUE)), 3), "\n")
}

# ---- importance plot (Gain: share of the total improvement coming from splits on that variable) ----
imp <- as.data.frame(xgb.importance(model = bst))
imp <- imp[order(-imp$Gain), c("Feature", "Gain")][seq_len(min(top_n, nrow(imp))), ]
imp$Gain <- 100 * imp$Gain
imp$Feature <- factor(imp$Feature, levels = rev(imp$Feature))
if (nrow(imp) > 1 && imp$Gain[1] > 2.5 * imp$Gain[2])
  message("Warning: '", imp$Feature[1], "' dominates the importance. Check it does not leak the outcome.")

p_imp <- ggplot(imp, aes(x = Gain, y = Feature)) +
  geom_col(fill = "#1C75BC", width = 0.7) +
  geom_text(aes(label = round(Gain, 1)), hjust = -0.2, size = 3.3, colour = "#1F2933") +
  scale_x_continuous(expand = expansion(mult = c(0, 0.12))) +
  labs(x = "Reszesedes a teljes javulasbol (%)", y = NULL, title = "Mely valtozok hajtjak az XGBoostot",
       subtitle = paste0("A ", ncol(X), " oszlopbol a legfontosabb ", nrow(imp), " (a faktorok kulon dummykent jelennek meg)")) +
  theme_minimal(base_size = 12) +
  theme(panel.grid.major.y = element_blank(), panel.grid.minor = element_blank(),
        plot.title = element_text(face = "bold", colour = "#0B2A4A"))
print(p_imp)

# ---- partial dependence for the top numeric variables (set x to a value for everyone, average predictions) ----
X_tr <- X[idx, , drop = FALSE]
pd_vars <- head(as.character(rev(levels(imp$Feature)))[
  vapply(as.character(rev(levels(imp$Feature))), function(v) length(unique(X_tr[, v])) > 2, logical(1))], n_pd)
if (length(pd_vars)) {
  old <- par(mfrow = c(1, length(pd_vars)), mar = c(4, 4, 3, 1))
  for (v in pd_vars) {
    grid <- unique(quantile(X_tr[, v], probs = seq(0.02, 0.98, length.out = 30), na.rm = TRUE))
    pdv  <- vapply(grid, function(g) { Xg <- X_tr; Xg[, v] <- g; mean(predict(bst, Xg)) }, numeric(1))
    plot(grid, pdv, type = "l", lwd = 2, col = "#1C75BC", xlab = v, main = v,
         ylab = if (type == "regression") paste("becsult", target) else "az 1-es osztaly becsult valoszinusege")
  }
  par(old)
}
```

</details>

<details>
<summary><b>Intuition: how it works, what it splits on</b></summary>

- **Sequential:** tree 1 predicts y; tree 2 predicts what tree 1 got **wrong**; tree 3 fixes what is still wrong; …
- **Each tree is small** (`max_depth` 4) and only counts a little (`eta` 0.05): many small corrections.
- **Prediction** = starting value + η · (tree 1 + tree 2 + …).
- **Splits:** like a tree, every variable and cutoff is tried; the split with the largest **gain** (loss reduction) wins.
- **Minimises:** loss + penalty. Loss = squared error (regression) or log loss (0/1). Penalty on the number of leaves and their size → keeps trees simple.
- **vs random forest:** forest = many deep independent trees averaged (cuts variance); boosting = many shallow trees in sequence (cuts bias). Boosting usually wins on accuracy, but overfits if it runs too long.
- **NAs:** each split learns which side missing values go to.

</details>

<details>
<summary><b>CV and early stopping</b></summary>

- **Why:** too few rounds = underfit, too many = memorises noise. The number of rounds is the key setting.
- **How:** the training data is split into 5 folds; for each round count, the model trains on 4 folds and is scored on the 5th, rotating.
- **Early stopping:** if the CV error has not improved for 50 rounds, stop; the best round count is kept (`Rounds chosen by CV`).
- **Only training data** is used; the test set stays untouched for the final score.
- **CV error vs test error:** should be similar. Test much worse → overfitting or an unlucky split.

</details>

<details>
<summary><b>How to read the output</b></summary>

- **`Rounds chosen by CV` / CV error:** model size, and its expected error on new data.
- **Regression:** test RMSE (units of y) and test R² (out-of-sample, vs the training mean). Log y: 100 · (exp(RMSE) − 1) = typical % error.
- **Classification:** confusion matrix at threshold 0.5, accuracy vs majority-class baseline, AUC (0.5 random, 1 perfect). Predictions are **probabilities of class 1**; the script prints which class is 1.
- **Gain chart:** share of the total loss reduction from splits on that column. Ranks reliance, no direction. Factors appear as separate dummies (`countyBudapest`).
- **Partial dependence:** average prediction as one variable changes; up = positive effect, flat = none, bend = threshold. Log y: 100 · (exp(Δ) − 1) %.
- **Warnings:** test R² > 0.98 or one variable 2.5× above the rest → check for leakage.
- **Compare** with OLS, lasso, tree and forest on the same test rows and the same y scale.

</details>

[↑ top](#machine-learning)

### Feature importance, SHAP

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| explain what drives a black-box model | – | – | SHAP gives each x's contribution per observation; importance is not causality |

<details>
<summary><b>R skeleton</b></summary>

```r
library(shapviz)
# bst and X from the XGBoost skeleton
sv <- shapviz(bst, X_pred = X[-idx, ])
sv_importance(sv)                                          # mean |SHAP| per x
sv_dependence(sv, v = "x1")                                # << x variable
sv_waterfall(sv, row_id = 1)                               # << one observation explained

# random forest: permutation importance -> importance(rf, type = 1)
```

</details>

[↑ top](#machine-learning)

### Train / test split

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| fit on 70–80%, score once on the untouched rest | – | – | time series: split by time, never shuffle |

<details>
<summary><b>R skeleton</b></summary>

```r
set.seed(42)
idx <- sample(nrow(df), floor(0.8 * nrow(df)))             # << train share
train <- df[idx, ]
test  <- df[-idx, ]

# time-ordered data: cut by time (df sorted by date)
cut   <- floor(0.8 * nrow(df))
train <- df[1:cut, ]
test  <- df[(cut + 1):nrow(df), ]
```

</details>

[↑ top](#machine-learning)

### k-fold cross-validation

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| k = 5 or 10 folds, each used once as validation | – | – | tune hyperparameters on CV, report on test; time series → walk-forward |

<details>
<summary><b>R skeleton</b></summary>

```r
library(caret)
ctrl <- trainControl(method = "cv", number = 10)           # << k folds
# time series (walk-forward):
# ctrl <- trainControl(method = "timeslice", initialWindow = 60, horizon = 12, fixedWindow = FALSE)  # << window sizes

set.seed(42)
m <- train(y ~ ., data = train,
           method = "rf",                                  # << "lm", "glmnet", "rpart", "xgbTree", "glm"
           trControl = ctrl, tuneLength = 5)
m
m$bestTune
pred <- predict(m, newdata = test)
```

</details>

[↑ top](#machine-learning)

### Overfitting

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| train score far above test score | – | – | simplify, regularise, add data |

<details>
<summary><b>R skeleton</b></summary>

```r
# train, test from Train / test split
rmse <- function(a, p) sqrt(mean((a - p)^2))
rmse(train$y, predict(model, newdata = train))             # << model = any fitted model
rmse(test$y,  predict(model, newdata = test))              # much larger than train = overfitting
```

</details>

[↑ top](#machine-learning)

### Regression metrics

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| R², MAE, RMSE | – | – | RMSE punishes big misses more than MAE |

<details>
<summary><b>R skeleton</b></summary>

```r
# test from Train / test split
pred <- predict(model, newdata = test)                     # << model = any fitted model
r2   <- 1 - sum((test$y - pred)^2) / sum((test$y - mean(test$y))^2)
mae  <- mean(abs(test$y - pred))
rmse <- sqrt(mean((test$y - pred)^2))
c(R2 = r2, MAE = mae, RMSE = rmse)
```

</details>

[↑ top](#machine-learning)

### Confusion matrix

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| counts of TP, FP, TN, FN | – | – | base for accuracy, precision, recall |

<details>
<summary><b>R skeleton</b></summary>

```r
# y = 0/1; test from Train / test split
p   <- predict(fit, newdata = test, type = "response")     # << fit = classifier; probabilities of y = 1
cls <- ifelse(p > 0.5, 1, 0)                               # << threshold
table(Predicted = cls, Actual = test$y)
caret::confusionMatrix(factor(cls, levels = c(0, 1)),
                       factor(test$y, levels = c(0, 1)), positive = "1")
```

</details>

[↑ top](#machine-learning)

### Accuracy

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| share classified correctly | – | – | misleading when one class dominates |

<details>
<summary><b>R skeleton</b></summary>

```r
# cls from Confusion matrix
mean(cls == test$y)
max(mean(test$y == 1), mean(test$y == 0))                  # baseline to beat: majority-class share
```

</details>

[↑ top](#machine-learning)

### Precision, recall, F1

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| precision = TP / (TP + FP); recall = TP / (TP + FN); F1 = their harmonic mean | – | – | choose by which error costs more |

<details>
<summary><b>R skeleton</b></summary>

```r
# cls from Confusion matrix
tp <- sum(cls == 1 & test$y == 1)
fp <- sum(cls == 1 & test$y == 0)
fn <- sum(cls == 0 & test$y == 1)
precision <- tp / (tp + fp)
recall    <- tp / (tp + fn)
f1        <- 2 * precision * recall / (precision + recall)
c(precision = precision, recall = recall, F1 = f1)
```

</details>

[↑ top](#machine-learning)

### ROC-AUC

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| ranking quality across all thresholds | – | – | 0.5 = random, 1 = perfect |

<details>
<summary><b>R skeleton</b></summary>

```r
library(pROC)
roc_obj <- roc(response = test$y, predictor = p)           # p from Confusion matrix
auc(roc_obj)
plot(roc_obj)
coords(roc_obj, "best")                                    # threshold maximising Youden's J
```

</details>

[↑ top](#machine-learning)
