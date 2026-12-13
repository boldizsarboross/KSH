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
        xlab = "log(lambda)", ylab = "Standardized coefficient",
        main = "LASSO regularization path")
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
| classification or regression by if/then splits | – | no distributional assumptions; no scaling needed | readable rules; overfits and changes a lot with small data changes |

<details>
<summary><b>R skeleton</b></summary>

```r
library(rpart); library(rpart.plot)
set.seed(42)
idx <- sample(nrow(df), floor(0.8 * nrow(df)))             # << train share
train <- df[idx, ]; test <- df[-idx, ]

fit <- rpart(y ~ ., data = train,
             method = "anova",                             # << "class" for a categorical y
             control = rpart.control(maxdepth = 4,         # << depth
                                     minbucket = 20,       # << min obs per leaf
                                     cp = 0.01))
rpart.plot(fit)
printcp(fit)                                               # cross-validated error by complexity
best_cp <- fit$cptable[which.min(fit$cptable[, "xerror"]), "CP"]
fit_pruned <- prune(fit, cp = best_cp)

pred <- predict(fit_pruned, newdata = test)                # type = "class" for classification
```

</details>

[↑ top](#machine-learning)

### Random forest

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| average of many trees on bootstrap samples with random feature subsets | – | as trees | strong default; out-of-bag error; permutation feature importance |

<details>
<summary><b>R skeleton</b></summary>

```r
library(randomForest)
set.seed(42)
idx <- sample(nrow(df), floor(0.8 * nrow(df)))             # << train share
train <- df[idx, ]; test <- df[-idx, ]
# classification: train$y <- factor(train$y)

rf <- randomForest(y ~ ., data = train,
                   ntree = 500,                            # << number of trees
                   mtry = floor((ncol(train) - 1) / 3),    # << x per split: p/3 regression, sqrt(p) classification
                   nodesize = 5,                           # << min obs per leaf
                   importance = TRUE)
rf                                                         # out-of-bag error
importance(rf)
varImpPlot(rf)

pred <- predict(rf, newdata = test)
```

</details>

[↑ top](#machine-learning)

### Gradient boosting (XGBoost)

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| trees added one by one, each fixing the previous errors | – | as trees | usually most accurate on tabular data; overfits without tuning |

<details>
<summary><b>R skeleton</b></summary>

```r
library(xgboost)
set.seed(42)
idx <- sample(nrow(df), floor(0.8 * nrow(df)))             # << train share
X <- model.matrix(y ~ ., data = df)[, -1]
dtrain <- xgb.DMatrix(X[idx, ], label = df$y[idx])         # y as 0/1 for classification

params <- list(objective = "reg:squarederror",             # << "binary:logistic" for 0/1 y
               eta = 0.05,                                 # << learning rate
               max_depth = 4,                              # << tree depth
               subsample = 0.8, colsample_bytree = 0.8)

cv <- xgb.cv(params = params, data = dtrain, nrounds = 2000, nfold = 5,
             early_stopping_rounds = 50, verbose = 0)
best_n <- which.min(cv$evaluation_log$test_rmse_mean)      # << test_logloss_mean for classification
bst <- xgb.train(params = params, data = dtrain, nrounds = best_n)

pred <- predict(bst, X[-idx, ])
sqrt(mean((df$y[-idx] - pred)^2))                          # test RMSE
xgb.importance(model = bst)
```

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
