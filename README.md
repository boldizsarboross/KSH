# KSH Final – Methods Cheatsheet

One file per topic. Each method has a one-line summary table (use, H0, key assumptions, how to read it) and a collapsible **R skeleton** under it. GitHub's copy button sits at the top right of every code block.

## Conventions

- `y` = explained variable, `x` = explanatory variable. Multi-x models use `x1`, `x2`, `x3`, …
- Every skeleton assumes the data frame is called `df`, built as in **Setup** below.
- Comments marked `# <<` are the lines to edit: parameters, levels, k, lags, thresholds.
- Extra standard columns where a method needs them: `w` = weights (population or survey weight), `period` = time column, `id` = region code for joining to a map.

## Contents

| Topic | Methods |
| --- | --- |
| [Startup](Startup.md) | [Data prep: column types, logs, histograms, correlation heatmap](Startup.md#data-prep-column-types-logs-histograms-correlation-heatmap) |
| [Tests and inference](01_tests_and_inference.md) | [Descriptive stats](01_tests_and_inference.md#descriptive-stats), [Confidence interval](01_tests_and_inference.md#confidence-interval), [One-sample t-test](01_tests_and_inference.md#one-sample-t-test), [Two-sample t-test (Welch)](01_tests_and_inference.md#two-sample-t-test-welch), [Cohen's d](01_tests_and_inference.md#cohens-d), [Mann-Whitney U](01_tests_and_inference.md#mann-whitney-u), [Paired t-test](01_tests_and_inference.md#paired-t-test), [Wilcoxon signed-rank](01_tests_and_inference.md#wilcoxon-signed-rank), [One-way ANOVA](01_tests_and_inference.md#one-way-anova), [Kruskal-Wallis](01_tests_and_inference.md#kruskal-wallis), [Chi-square test of independence](01_tests_and_inference.md#chi-square-test-of-independence), [Cramér's V](01_tests_and_inference.md#cramérs-v), [Pearson correlation](01_tests_and_inference.md#pearson-correlation), [Spearman rank correlation](01_tests_and_inference.md#spearman-rank-correlation), [Shapiro-Wilk](01_tests_and_inference.md#shapiro-wilk), [Kolmogorov-Smirnov](01_tests_and_inference.md#kolmogorov-smirnov), [Jarque-Bera](01_tests_and_inference.md#jarque-bera), [Sampling and representativeness basics](01_tests_and_inference.md#sampling-and-representativeness-basics) |
| [Regression](02_regression.md) | [Multiple linear regression (OLS)](02_regression.md#multiple-linear-regression-ols), [Adjusted R2, AIC and BIC](02_regression.md#adjusted-r2-aic-and-bic), [Log specifications](02_regression.md#log-specifications), [Elasticity interpretation (log-log)](02_regression.md#elasticity-interpretation-log-log), [Dummy variables](02_regression.md#dummy-variables), [Interaction terms](02_regression.md#interaction-terms), [Logistic regression](02_regression.md#logistic-regression), [Odds ratios and marginal effects (logit)](02_regression.md#odds-ratios-and-marginal-effects-logit), [Breusch-Pagan test](02_regression.md#breusch-pagan-test), [White test](02_regression.md#white-test), [VIF](02_regression.md#vif) |
| [Dimension reduction and clustering](03_dimension_reduction_and_clustering.md) | [PCA](03_dimension_reduction_and_clustering.md#pca), [Factor analysis](03_dimension_reduction_and_clustering.md#factor-analysis), [Choosing clustering variables](03_dimension_reduction_and_clustering.md#choosing-clustering-variables), [Standardising before clustering](03_dimension_reduction_and_clustering.md#standardising-before-clustering), [k-means clustering](03_dimension_reduction_and_clustering.md#k-means-clustering), [Hierarchical clustering (Ward)](03_dimension_reduction_and_clustering.md#hierarchical-clustering-ward), [Silhouette, GAP statistic and bootstrap stability](03_dimension_reduction_and_clustering.md#silhouette-gap-statistic-and-bootstrap-stability), [Choosing k: bootstrap stability plot (Ward + k-means)](03_dimension_reduction_and_clustering.md#choosing-k-bootstrap-stability-plot-ward--k-means) |
| [Machine learning](04_machine_learning.md) | [Ridge regression](04_machine_learning.md#ridge-regression), [Lasso regression](04_machine_learning.md#lasso-regression), [Elastic Net](04_machine_learning.md#elastic-net), [Decision tree (CART)](04_machine_learning.md#decision-tree-cart), [Random forest](04_machine_learning.md#random-forest), [Gradient boosting (XGBoost)](04_machine_learning.md#gradient-boosting-xgboost), [Feature importance, SHAP](04_machine_learning.md#feature-importance-shap), [Train / test split](04_machine_learning.md#train--test-split), [k-fold cross-validation](04_machine_learning.md#k-fold-cross-validation), [Overfitting](04_machine_learning.md#overfitting), [Regression metrics](04_machine_learning.md#regression-metrics), [Confusion matrix](04_machine_learning.md#confusion-matrix), [Accuracy](04_machine_learning.md#accuracy), [Precision, recall, F1](04_machine_learning.md#precision-recall-f1), [ROC-AUC](04_machine_learning.md#roc-auc) |
| [Time series](05_time_series.md) | [De-seasonalising](05_time_series.md#de-seasonalising), [ADF test](05_time_series.md#adf-test), [ACF](05_time_series.md#acf), [PACF](05_time_series.md#pacf), [Durbin-Watson](05_time_series.md#durbin-watson), [Chow test](05_time_series.md#chow-test), [AR(p)](05_time_series.md#arp), [MA(q)](05_time_series.md#maq), [ARIMA(p, d, q)](05_time_series.md#arimap-d-q), [Prediction intervals](05_time_series.md#prediction-intervals), [Granger causality](05_time_series.md#granger-causality), [MAE](05_time_series.md#mae), [RMSE](05_time_series.md#rmse), [MAPE](05_time_series.md#mape) |
| [Index numbers and growth](06_index_numbers_and_growth.md) | [Base and chain indices](06_index_numbers_and_growth.md#base-and-chain-indices), [YoY vs period-on-period growth](06_index_numbers_and_growth.md#yoy-vs-period-on-period-growth), [CAGR](06_index_numbers_and_growth.md#cagr) |
| [Weighted and robust descriptives](07_weighted_and_robust_descriptives.md) | [Weighted mean](07_weighted_and_robust_descriptives.md#weighted-mean), [Harmonic and geometric means](07_weighted_and_robust_descriptives.md#harmonic-and-geometric-means), [Median vs mean choice](07_weighted_and_robust_descriptives.md#median-vs-mean-choice), [Coefficient of variation](07_weighted_and_robust_descriptives.md#coefficient-of-variation), [Quantiles, skewness and kurtosis](07_weighted_and_robust_descriptives.md#quantiles-skewness-and-kurtosis), [Outlier detection and handling](07_weighted_and_robust_descriptives.md#outlier-detection-and-handling), [Lorenz curve](07_weighted_and_robust_descriptives.md#lorenz-curve), [Gini coefficient](07_weighted_and_robust_descriptives.md#gini-coefficient), [Herfindahl index](07_weighted_and_robust_descriptives.md#herfindahl-index), [Z-scores (standardisation)](07_weighted_and_robust_descriptives.md#z-scores-standardisation) |
| [Regional analysis](08_regional_analysis.md) | [Spatial weights matrix](08_regional_analysis.md#spatial-weights-matrix), [Global Moran's I](08_regional_analysis.md#global-morans-i), [Moran scatterplot](08_regional_analysis.md#moran-scatterplot), [Local Moran (LISA)](08_regional_analysis.md#local-moran-lisa), [Moran's I on OLS residuals](08_regional_analysis.md#morans-i-on-ols-residuals), [SLX regression](08_regional_analysis.md#slx-regression) |
| [Composite indicators](09_composite_indicators.md) | [Normalisation (min-max vs z-score)](09_composite_indicators.md#normalisation-min-max-vs-z-score), [Weighting and aggregation](09_composite_indicators.md#weighting-and-aggregation) |
| [Theory](Theory.md) | [Ward clustering](Theory.md#ward-clustering), [k-means clustering](Theory.md#k-means-clustering), [Silhouette](Theory.md#silhouette), [GAP statistic](Theory.md#gap-statistic), [Jaccard (bootstrap stability)](Theory.md#jaccard-bootstrap-stability), [Ridge regression](Theory.md#ridge-regression), [Lasso regression](Theory.md#lasso-regression), [Decision tree](Theory.md#decision-tree), [Random forest](Theory.md#random-forest), [XGBoost](Theory.md#xgboost), [Feature importance](Theory.md#feature-importance), [k-fold cross-validation](Theory.md#k-fold-cross-validation) |
| [KSH Final – Methods Cheatsheet](README.md) |  |

## Setup

<details>
<summary><b>R setup: packages, data loading, mapping columns to y and x</b></summary>

```r
# ---- Packages (run once) ----
pkgs <- c("readxl", "car", "lmtest", "sandwich", "tseries", "urca", "forecast",
          "psych", "cluster", "glmnet", "rpart", "rpart.plot", "randomForest",
          "xgboost", "shapviz", "caret", "pROC", "effectsize", "marginaleffects",
          "nortest", "seasonal", "sf", "spdep", "strucchange", "fpc")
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

# drop NAs

df_bp <- na.omit(df_bp)


# check where a model has large residuals, where the fit is the worst.

plot(model_2$residuals, col = df$settlement_type)
legend("topright", legend = levels(df$settlement_type), col = seq_along(levels(df$settlement_type)), pch = 16)


# if too many correlations of 1
# Take the ratios to population, large values distort the population (instead of dwellings, take % of dwellings)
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




