# KSH Final – Methods Cheatsheet

One file per topic. Each method has a one-line summary table (use, H0, key assumptions, how to read it) and a collapsible **R skeleton** under it. GitHub's copy button sits at the top right of every code block.

## Conventions

- `y` = explained variable, `x` = explanatory variable. Multi-x models use `x1`, `x2`, `x3`, …
- Every skeleton assumes the data frame is called `df`, built as in **Setup** below.
- Comments marked `# <<` are the lines to edit: parameters, levels, k, lags, thresholds.

## Contents

| Topic | Methods |
| --- | --- |
| [Tests and inference](01_tests_and_inference.md) | [Descriptive stats](01_tests_and_inference.md#descriptive-stats), [Confidence interval](01_tests_and_inference.md#confidence-interval), [One-sample t-test](01_tests_and_inference.md#one-sample-t-test), [Two-sample t-test (Welch)](01_tests_and_inference.md#two-sample-t-test-welch), [Paired t-test](01_tests_and_inference.md#paired-t-test), [One-way ANOVA](01_tests_and_inference.md#one-way-anova), [Chi-square test of independence](01_tests_and_inference.md#chi-square-test-of-independence), [Pearson correlation](01_tests_and_inference.md#pearson-correlation), [Shapiro-Wilk](01_tests_and_inference.md#shapiro-wilk), [Kolmogorov-Smirnov](01_tests_and_inference.md#kolmogorov-smirnov), [Jarque-Bera](01_tests_and_inference.md#jarque-bera) |
| [Regression](02_regression.md) | [Multiple linear regression (OLS)](02_regression.md#multiple-linear-regression-ols), [Log specifications](02_regression.md#log-specifications), [Dummy variables](02_regression.md#dummy-variables), [Interaction terms](02_regression.md#interaction-terms), [Logistic regression](02_regression.md#logistic-regression), [Breusch-Pagan test](02_regression.md#breusch-pagan-test), [White test](02_regression.md#white-test), [VIF](02_regression.md#vif) |
| [Dimension reduction and clustering](03_dimension_reduction_and_clustering.md) | [PCA](03_dimension_reduction_and_clustering.md#pca), [Factor analysis](03_dimension_reduction_and_clustering.md#factor-analysis), [k-means clustering](03_dimension_reduction_and_clustering.md#k-means-clustering), [Hierarchical clustering (Ward)](03_dimension_reduction_and_clustering.md#hierarchical-clustering-ward) |
| [Machine learning](04_machine_learning.md) | [Ridge regression](04_machine_learning.md#ridge-regression), [Lasso regression](04_machine_learning.md#lasso-regression), [Elastic Net](04_machine_learning.md#elastic-net), [Decision tree (CART)](04_machine_learning.md#decision-tree-cart), [Random forest](04_machine_learning.md#random-forest), [Gradient boosting (XGBoost)](04_machine_learning.md#gradient-boosting-xgboost), [Feature importance, SHAP](04_machine_learning.md#feature-importance-shap), [Train / test split](04_machine_learning.md#train--test-split), [k-fold cross-validation](04_machine_learning.md#k-fold-cross-validation), [Overfitting](04_machine_learning.md#overfitting), [Regression metrics](04_machine_learning.md#regression-metrics), [Confusion matrix](04_machine_learning.md#confusion-matrix), [Accuracy](04_machine_learning.md#accuracy), [Precision, recall, F1](04_machine_learning.md#precision-recall-f1), [ROC-AUC](04_machine_learning.md#roc-auc) |
| [Time series](05_time_series.md) | [De-seasonalising](05_time_series.md#de-seasonalising), [ADF test](05_time_series.md#adf-test), [ACF](05_time_series.md#acf), [PACF](05_time_series.md#pacf), [Durbin-Watson](05_time_series.md#durbin-watson), [AR(p)](05_time_series.md#arp), [MA(q)](05_time_series.md#maq), [ARIMA(p, d, q)](05_time_series.md#arimap-d-q), [Granger causality](05_time_series.md#granger-causality), [MAE](05_time_series.md#mae), [RMSE](05_time_series.md#rmse) |

## Setup

<details>
<summary><b>R setup: packages, data loading, mapping columns to y and x</b></summary>

```r
# ---- Packages (run once) ----
pkgs <- c("readxl", "car", "lmtest", "sandwich", "tseries", "urca", "forecast",
          "psych", "cluster", "glmnet", "rpart", "rpart.plot", "randomForest",
          "xgboost", "shapviz", "caret", "pROC", "effectsize", "marginaleffects",
          "nortest", "seasonal")
install.packages(setdiff(pkgs, rownames(installed.packages())))

# ---- Load data ----
raw <- read.csv("data.csv", sep = ";", dec = ",", fileEncoding = "UTF-8")  # << file; KSH STADAT csv often uses ; and decimal comma
# raw <- readxl::read_excel("data.xlsx", sheet = 1)                       # << Excel alternative
str(raw)

# ---- Map your columns to the standard names: y = explained, x = explanatory ----
df <- data.frame(
  y  = raw$income,                                         # << explained variable
  x  = raw$region,                                         # << single explanatory / grouping variable
  x1 = raw$age,                                            # << explanatory variables for multi-x models
  x2 = raw$education,                                      # <<
  x3 = raw$unemployment                                    # <<
)
df <- na.omit(df)                                          # complete rows only
summary(df)


# aggregating true-false into a common factor

df_bp$room_type_2 = factor(ifelse(df_bp$room_shared == "True", "Shared room",
                                  ifelse(df_bp$room_private == "True", "Private room", "Entire home/apt")) )


# deleting a column

df_bp$room_private = NULL

# Descriptive statistics with filtering
summary(df_bp[df_bp$room_type == "Entire home/apt",]$realSum)

# Boxplot with filter plot only 1
boxplot(df_bp[df_bp$room_type == "Entire home/apt",]$realSum)

# Boxplot with filter (by room_type) plot all
boxplot(realSum ~ room_type, data = df_bp)

# Excluding outliers
df_bp = df_bp[df_bp$realSum <= 1500,]

# Histogram 
hist(df_bp[df_bp$room_type == "Shared room",]$realSum, breaks = 25, col = "#E8F1F8", 
     main = "Prices", xlab = "prices of houses", ylab = "frequency")

# Standardize (note that glmnet already standardises, no need to do it)
num <- sapply(df_bp, is.numeric)
df_bp[num] <- scale(df_bp[num])

# standardize one column
df_bp$realSum_z <- as.numeric(scale(df_bp$realSum))

```

</details>

## Stat Wars Uni 2026 – slide colours

| Role | Hex | Where it's used |
|---|---|---|
| Navy (main colour) | `#0B2A4A` | Titles, title and section blocks, key-number cards, table headers |
| Mid blue | `#1C75BC` | Numbered circles, main chart series, highlighted numbers |
| Light blue | `#E8F1F8` | Panels and alternating table rows |
| Sky blue | `#6BAED6` | Small labels on navy backgrounds |
| Red | `#C0392B` | The small labels above titles, "nem"/"részben" warnings |
| Grey | `#8A9BAE` | Subtitles, sources, footer, second chart series |
| Body text | `#1F2933` | All running text |
| Amber (spare) | `#E39B2B` | In the theme but unused; for a third chart series or one highlight |
| White | `#FFFFFF` | Background |

Not in the theme:
- `#D6E6F4` – selected row in the method table
- `#E3E8EE` – chart gridlines

Fonts: Cambria Bold for titles, Calibri for everything else.




