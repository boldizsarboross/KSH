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
# Lasso regression
library(glmnet)

# ---- settings: the only lines to change for new data ----
df        <- df_bp
target    <- "realSum" # leave the target as numeric, NEVER FACTOR
drop_cols <- c("id", "attr_index_norm", "rest_index_norm")
# ----------------------------------------------------------

df <- df[, !names(df) %in% drop_cols]
df <- na.omit(df)                                            # keeps x and y aligned

x <- model.matrix(reformulate(".", response = target), data = df)[, -1]
x <- x[, apply(x, 2, sd) > 0, drop = FALSE]                  # drop constant columns
x <- scale(x)                                                # standardize x once, here
y <- df[[target]]

# choosing lambda: 10-fold CV over a lambda grid
set.seed(42)
cv  <- cv.glmnet(x, y, alpha = 1, nfolds = 10, standardize = FALSE)
fit <- cv$glmnet.fit

plot(cv)                                          # CV error vs log(lambda); dashed lines = lambda.min, lambda.1se
cv$lambda.min                                     # lowest CV error
cv$lambda.1se                                     # sparser, within 1 SE of the minimum
print(cv)                                         # lambdas, nonzero count, CV error

# regularization path plot
B    <- as.matrix(fit$beta)
cols <- hcl.colors(nrow(B), "Dark 3")
matplot(log(fit$lambda), t(B), type = "l", lty = 1, lwd = 2, col = cols,
        xlab = "log(lambda)", ylab = "Standardized coefficient",
        main = "LASSO regularization path")
abline(h = 0, col = "grey")
abline(v = log(cv$lambda.min), lty = 2)
legend("bottomright", legend = rownames(B), col = cols, lty = 1, lwd = 2, cex = 0.6)

# final model at the chosen lambda
lasso_model <- glmnet(x, y, alpha = 1, lambda = cv$lambda.min, standardize = FALSE)

b    <- coef(lasso_model)[-1, 1]
orig <- b / attr(x, "scaled:scale")               # per unit of x; dummies = group difference vs reference
round(cbind(standardized = b, original_units = orig), 3)
lasso_model$dev.ratio                             # in-sample R2, comparable to lm's
lasso_model$df                                    # number of selected variables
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
