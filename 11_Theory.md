# Theory

[← Back to index](README.md)

Plain-language explanations of the methods. Each one has a short explanation you can say out loud, and a **Formula** dropdown for when the jury goes deeper.

Notation used throughout: n = number of units (rows), p = number of variables, xᵢ = the values of unit i, yᵢ = its outcome, k = number of clusters.

| Method | In one line |
| --- | --- |
| [Log regressions](#log-regressions) | logged y or x: effects in percent, elasticities |
| [Dummy regression](#dummy-regression) | categorical x as 0/1 variables against a reference category |
| [Logistic regression](#logistic-regression) | yes/no outcome: odds ratios, marginal effects, AUC |
| [Multinomial logistic regression](#multinomial-logistic-regression) | outcome with 3+ unordered categories |
| [PCA](#pca) | replace many correlated variables with a few uncorrelated components |
| [Ward clustering](#ward-clustering) | merge groups step by step, always the merge that adds the least spread |
| [k-means clustering](#k-means-clustering) | put every unit in the group with the nearest centre |
| [Silhouette](#silhouette) | is each unit closer to its own group than to the next one? |
| [GAP statistic](#gap-statistic) | are the groups tighter than in data with no groups at all? |
| [Jaccard (bootstrap stability)](#jaccard-bootstrap-stability) | does a group come back when the data are redrawn? |
| [Ridge regression](#ridge-regression) | regression that shrinks all coefficients a bit |
| [Lasso regression](#lasso-regression) | regression that shrinks, and drops useless variables |
| [Decision tree](#decision-tree) | a chain of yes/no questions |
| [Random forest](#random-forest) | many different trees, averaged |
| [XGBoost](#xgboost) | trees added one by one, each fixing the errors of the previous ones |
| [Feature importance](#feature-importance) | which variables the model relies on most |
| [k-fold cross-validation](#k-fold-cross-validation) | test the model on data it has not seen, k times |

---

### Log regressions

Taking logs changes what a coefficient means. If y is logged, effects become percentages: one more unit of x changes y by about 100·β percent. If x is logged too, β is an elasticity: a 1% rise in x goes with a β% change in y. Logs are used when a variable is skewed (income, population) or when effects are proportional rather than additive, which is the usual case for money and size variables.

<details>
<summary><b>Formula</b></summary>

Log-lin (only y logged):

$`\displaystyle \ln y_i = \beta_0 + \beta_1 x_i + \varepsilon_i \quad\Rightarrow\quad \%\Delta y \approx 100\,\beta_1, \;\; \text{exact: } 100\,(e^{\beta_1} - 1)`$

Log-log (both logged):

$`\displaystyle \ln y_i = \beta_0 + \beta_1 \ln x_i + \varepsilon_i \quad\Rightarrow\quad \beta_1 = \frac{\partial \ln y}{\partial \ln x} = \frac{\partial y / y}{\partial x / x}`$

- $\beta_1$ = elasticity: +1% in x → +β₁% in y

Lin-log (only x logged):

$`\displaystyle y_i = \beta_0 + \beta_1 \ln x_i + \varepsilon_i \quad\Rightarrow\quad \text{+1\% in } x \to \Delta y \approx \beta_1 / 100`$

</details>

<details>
<summary><b>Interpretation</b></summary>

Example run of the Log specifications skeleton (`02_regression.md`) on simulated district data: y = net income per inhabitant (thousand HUF / year), x1 = enterprises per 1,000 inhabitants, x2 = unemployment rate (%).

Log-lin model, `summary(fit_loglin)`:

```text
Call:
lm(formula = log(y) ~ x1 + x2, data = df)

Residuals:
     Min       1Q   Median       3Q      Max 
-0.56851 -0.10786 -0.00063  0.11586  0.63984 

Coefficients:
             Estimate Std. Error t value Pr(>|t|)    
(Intercept)  7.254883   0.090064  80.553  < 2e-16 ***
x1           0.017491   0.002550   6.859 1.21e-10 ***
x2          -0.068603   0.007034  -9.753  < 2e-16 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Residual standard error: 0.2014 on 171 degrees of freedom
Multiple R-squared:  0.6181,	Adjusted R-squared:  0.6136 
F-statistic: 138.4 on 2 and 171 DF,  p-value: < 2.2e-16
```

Log-log model, `summary(fit_loglog)`, then the exact % effect of x1 from the log-lin model:

```text
Call:
lm(formula = log(y) ~ log(x1) + x2, data = df)

Residuals:
    Min      1Q  Median      3Q     Max
-0.5659 -0.1133  0.0083  0.1069  0.6226

Coefficients:
             Estimate Std. Error t value Pr(>|t|)
(Intercept)  6.140102   0.236085  26.008  < 2e-16 ***
log(x1)      0.484086   0.067026   7.222 1.61e-11 ***
x2          -0.066822   0.007008  -9.534  < 2e-16 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Residual standard error: 0.1991 on 171 degrees of freedom
Multiple R-squared:  0.6268,	Adjusted R-squared:  0.6225
F-statistic: 143.6 on 2 and 171 DF,  p-value: < 2.2e-16

      x1
1.764459
```

| Model | Formula | Read β as |
| --- | --- | --- |
| lin-lin | `y ~ x` | +1 unit of x → +β units of y |
| log-lin | `log(y) ~ x` | +1 unit of x → ≈ 100·β % in y (exact: 100·(e^β − 1)) |
| lin-log | `y ~ log(x)` | +1% in x → +β / 100 units of y |
| log-log | `log(y) ~ log(x)` | +1% in x → +β % in y (elasticity) |

1. **Log-lin, x1 = 0.0175:** one more enterprise per 1,000 inhabitants goes with 1.75% higher income (exact 1.76%, the last line of the second output).
2. **Log-lin, x2 = −0.0686:** +1 percentage point of unemployment → 100·(e^−0.0686 − 1) = −6.6% income.
3. **Log-log, log(x1) = 0.484:** elasticity: 1% more enterprises → 0.48% higher income; 10% more → about 4.7%. Below 1 = inelastic. x2 stays in levels in this model, so it is still read as % per percentage point (−6.5%).
4. **Comparing the two:** R² can be compared here (0.618 vs 0.627) because y is log(y) in both. Never compare R² of a log(y) model with a y model.
5. **Residual standard error 0.199** is in log points: a typical prediction is about 100·(e^0.199 − 1) ≈ 22% off.
6. **Back to levels:** exp(predicted log y) gives the typical (median-like) value, which underestimates the mean of y.

</details>

[↑ top](#theory)

### Dummy regression

A categorical variable (region, education level) enters the regression as a set of 0/1 variables, one per category except one: the reference category. Each dummy's coefficient is the difference between that category and the reference, holding the other x fixed. The reference is a choice: change it and the individual coefficients change, but the model and its fit do not. Whether the variable matters as a whole is tested with one joint F-test on all its dummies.

<details>
<summary><b>Formula</b></summary>

With k categories and category 1 as the reference:

$`\displaystyle y_i = \beta_0 + \beta_1 x_i + \sum_{j=2}^{k} \delta_j D_{ij} + \varepsilon_i`$

- $D_{ij}$ = 1 if unit i is in category j, else 0; only k − 1 dummies (all k plus the intercept = dummy trap, perfect collinearity)
- $\delta_j = E[y \mid \text{category } j, x] - E[y \mid \text{reference}, x]$

Joint F-test (H0: all $\delta_j = 0$):

$`\displaystyle F = \frac{(\text{RSS}_{r} - \text{RSS}_{u}) / q}{\text{RSS}_{u} / (n - p_u)}`$

- r = model without the dummies, u = with them; q = k − 1 restrictions; $p_u$ = parameters in the full model

</details>

<details>
<summary><b>Interpretation</b></summary>

Example run of the Dummy variables skeleton (`02_regression.md`) on simulated district data: y = net income per inhabitant (thousand HUF / year), x1 = enterprises per 1,000 inhabitants, x = NUTS2 region (7 regions, reference = Nyugat-Dunántúl).

```text
Call:
lm(formula = y ~ x1 + x, data = df)

Residuals:
    Min      1Q  Median      3Q     Max
-861.80 -194.52    1.14  172.90 1134.53

Coefficients:
                    Estimate Std. Error t value Pr(>|t|)
(Intercept)         1186.008    130.395   9.096 2.81e-16 ***
x1                    28.479      3.838   7.420 5.78e-12 ***
xDél-Alföld         -355.143     89.199  -3.981 0.000102 ***
xDél-Dunántúl       -113.992     91.021  -1.252 0.212198
xÉszak-Alföld       -572.835     89.920  -6.371 1.78e-09 ***
xÉszak-Magyarország -588.436     91.214  -6.451 1.17e-09 ***
xKözép-Dunántúl      203.457     90.631   2.245 0.026096 *
xPest                -37.451     98.008  -0.382 0.702862
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Residual standard error: 299.3 on 166 degrees of freedom
Multiple R-squared:  0.6698,	Adjusted R-squared:  0.6559
F-statistic: 48.11 on 7 and 166 DF,  p-value: < 2.2e-16

Analysis of Variance Table

Model 1: y ~ x1
Model 2: y ~ x1 + x
  Res.Df      RSS Df Sum of Sq      F    Pr(>F)
1    172 26207278
2    166 14874465  6  11332813 21.079 < 2.2e-16 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
```

1. **Reference category:** the one missing from the list (Nyugat-Dunántúl). Every region coefficient is a difference from it, at the same x1.
2. **`xÉszak-Alföld` −572.8, p < 0.001:** districts in Észak-Alföld earn 573 thousand HUF a year less per inhabitant than Nyugat-Dunántúl districts with the same enterprise density.
3. **`xPest` −37.5, p = 0.70:** Pest does not differ from the reference. That says nothing about how Pest compares with the other regions.
4. **Two non-reference regions:** subtract their coefficients (Dél-Alföld vs Észak-Alföld: −355.1 − (−572.8) = +217.7). For a test, change the reference with `relevel()` and refit.
5. **Joint F-test (`anova`):** F = 21.08, df = 6, p < 2.2e-16 → region matters as a whole. The individual t-tests change with the reference category; the joint test does not, so report it first.
6. **`x1` 28.5:** one more enterprise per 1,000 inhabitants → 28.5 thousand HUF higher income, comparing districts within the same region.
7. **If y is logged:** a dummy's effect is 100·(e^β − 1) % versus the reference.

</details>

[↑ top](#theory)

### Logistic regression

Used when y is yes/no. A straight line would predict probabilities below 0 or above 1, so the model works on the log-odds instead and squeezes the result into 0–1 with an S-shaped curve. The sign of a coefficient says whether x makes y = 1 more or less likely. Its size is read as an odds ratio (how many times the odds change), or, more intuitively, as a marginal effect in percentage points. How well the model separates the 1s from the 0s is measured by the AUC.

<details>
<summary><b>Formula</b></summary>

$`\displaystyle P(y_i = 1 \mid x_i) = \frac{1}{1 + e^{-x_i^\top \beta}} \qquad\Longleftrightarrow\qquad \ln \frac{P}{1-P} = x_i^\top \beta`$

- $\frac{P}{1-P}$ = odds; odds ratio of $x_j$ = $e^{\beta_j}$ (odds multiply by it per +1 unit of $x_j$)

Average marginal effect (probability scale):

$`\displaystyle \text{AME}_j = \frac{1}{n} \sum_{i=1}^{n} \beta_j \, \hat p_i (1 - \hat p_i)`$

Fit: likelihood-ratio test and McFadden pseudo R²

$`\displaystyle \text{LR} = 2(\ln L - \ln L_0) \sim \chi^2_{df}, \qquad R^2_{\text{McF}} = 1 - \frac{\ln L}{\ln L_0}`$

- $L_0$ = likelihood of the model with only an intercept

Classification at cutoff c: predict 1 if $\hat p_i \ge c$. Youden's index picks c maximising

$`\displaystyle J = \text{sensitivity} + \text{specificity} - 1`$

</details>

<details>
<summary><b>Interpretation</b></summary>

Example run of the logistic regression skeleton (`02_regression.md`) on simulated settlement data: y = 1 if the settlement lost more than 10% of its population between 2011 and 2022 (`decline10`, 35% of settlements), predictors = size, ageing, migration, jobseekers, income, distance to the county seat and legal status (village / town, reference = village).

![ROC curve of the example](interp_logit_roc.png)

```text
N = 3148 | y=1: 1108 (35.2%) | y=0: 2040

Call:
glm(formula = f, family = binomial, data = d)

Coefficients:
                      Estimate Std. Error z value Pr(>|z|)
(Intercept)          8.1972950  0.7452870  10.999  < 2e-16 ***
log_pop             -1.1006014  0.0597955 -18.406  < 2e-16 ***
share_65plus         0.1191460  0.0118429  10.061  < 2e-16 ***
net_migration       -0.0028747  0.0029465  -0.976  0.32924
jobseeker_rate       0.0615729  0.0196036   3.141  0.00168 **
income_per_tp       -0.0036260  0.0003465 -10.466  < 2e-16 ***
dist_county_seat_km  0.0280263  0.0036773   7.621 2.51e-14 ***
legal_statustown     0.5762509  0.3238365   1.779  0.07517 .
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

(Dispersion parameter for binomial family taken to be 1)

    Null deviance: 4083.9  on 3147  degrees of freedom
Residual deviance: 2943.2  on 3140  degrees of freedom
AIC: 2959.2

Number of Fisher Scoring iterations: 6


Odds ratios:
                           OR     lo95       hi95      p
(Intercept)         3631.1147 842.6338 15647.3586 0.0000
log_pop                0.3327   0.2959     0.3740 0.0000
share_65plus           1.1265   1.1007     1.1530 0.0000
net_migration          0.9971   0.9914     1.0029 0.3292
jobseeker_rate         1.0635   1.0234     1.1052 0.0017
income_per_tp          0.9964   0.9957     0.9971 0.0000
dist_county_seat_km    1.0284   1.0210     1.0359 0.0000
legal_statustown       1.7794   0.9432     3.3567 0.0752

LR test vs null: chi2 = 1140.72, df = 7, p = 4.65e-242
McFadden pseudo R2 = 0.279 | AIC = 2959.2

Average marginal effects (0.05 = +5 percentage points):
                term       contrast  estimate std.error   p.value
 dist_county_seat_km          dY/dX  0.004377  5.53e-04  2.53e-15
       income_per_tp          dY/dX -0.000566  5.06e-05  4.72e-29
      jobseeker_rate          dY/dX  0.009615  3.04e-03  1.57e-03
        legal_status town - village  0.090881  5.06e-02  7.27e-02
             log_pop          dY/dX -0.171875  7.09e-03 8.72e-130
       net_migration          dY/dX -0.000449  4.60e-04  3.29e-01
        share_65plus          dY/dX  0.018606  1.74e-03  8.92e-27

AUC = 0.836, 95% CI [0.823; 0.850] (DeLong)
Youden cutoff: predict 1 if p >= 0.330 | sensitivity 0.820 | specificity 0.698

Cutoff 0.500: accuracy 0.767 (majority-class share 0.648)
    actual
pred    0    1
   0 1736  431
   1  304  677

Cutoff 0.330: accuracy 0.741 (majority-class share 0.648)
    actual
pred    0    1
   0 1424  199
   1  616  909

Raw share y = 1 by legal_status :
village    town
  0.401   0.034
```

1. **Coefficients (`Estimate`):** read the sign only. `log_pop` −1.10: bigger settlements are less likely to decline; `share_65plus` +0.119: older settlements more likely. `net_migration` p = 0.33: no effect once the other x are held fixed.
2. **Odds ratios:** `share_65plus` 1.127 = +1 percentage point of 65+ share multiplies the odds of decline by 1.127 (+12.7%). `log_pop` 0.333 = one unit more log population (about 2.7× the population) cuts the odds by 67%. `income_per_tp` 0.9964 per thousand HUF looks tiny because the unit is small: per +100 thousand HUF it is 0.9964¹⁰⁰ ≈ 0.70, i.e. 30% lower odds. Ignore the intercept's OR.
3. **`legal_statustown` OR 1.78, CI 0.94–3.36:** the CI contains 1, so not significant at 5%. Compare with the raw shares at the bottom: towns declined far less (3.4% vs 40.1%), but only because they are bigger and richer; at the same size and income, town status adds nothing. Show the jury both.
4. **Whole model:** LR test χ² = 1140.7, df = 7, p ≈ 0 → the predictors explain decline. McFadden pseudo R² = 0.279, a good fit for a logit (0.2–0.4).
5. **Average marginal effects (percentage points):** `share_65plus` 0.0186 = +1 pp 65+ share → +1.9 pp probability of decline. `dist_county_seat_km` 0.0044 = +10 km → +4.4 pp. `legal_status town - village` 0.091 = 9 pp, not significant (p = 0.07).
6. **ROC curve:** each point is one cutoff; up = more decliners caught, right = more non-decliners falsely flagged. The further the curve bows to the top left, the better; the dashed diagonal is guessing. AUC 0.836 (CI 0.823–0.850) = excellent, but measured on the fitting data, so slightly optimistic.
7. **Cutoffs:** at 0.5 accuracy is 0.767 vs a majority-class share of 0.648, but 431 decliners are missed. The Youden cutoff 0.33 (red dot) catches 909 of 1,108 decliners (sensitivity 0.82) at the cost of 616 false alarms. Choose the cutoff by which error is costlier, not by accuracy. Youden cutoff: the threshold on a diagnostic test or predictive model that maximizes Youden's J statistic (J = sensitivity + specificity - 1), giving equal weight to catching true positives and avoiding false positives

</details>

[↑ top](#theory)

### Multinomial logistic regression

The extension of logistic regression to an outcome with three or more categories that have no order, such as employed / unemployed / inactive. One category is the reference, and the model estimates a separate logistic equation for every other category against it. Coefficients are read as relative risk ratios: how many times more likely category j becomes relative to the reference when x rises by one. For percentage points, use the predicted probabilities, which sum to 1 across the categories.

<details>
<summary><b>Formula</b></summary>

With J categories and category 1 as the reference ($\beta_1 = 0$):

$`\displaystyle P(y_i = j \mid x_i) = \frac{e^{x_i^\top \beta_j}}{\sum_{m=1}^{J} e^{x_i^\top \beta_m}}, \qquad j = 1, \dots, J`$

Each equation compares one category with the reference:

$`\displaystyle \ln \frac{P(y_i = j)}{P(y_i = 1)} = x_i^\top \beta_j`$

- Relative risk ratio of $x_k$ for category j: $e^{\beta_{jk}}$
- Parameters: (J − 1) × (number of x + 1)
- IIA: the ratio of any two categories' probabilities does not depend on the other categories

</details>

<details>
<summary><b>Interpretation</b></summary>

Example `nnet::multinom` run on simulated person-level data (3,000 people aged 25–64): y = employed / unemployed / inactive (reference = employed), x = education (reference = primary), age group (reference = 25–34), sex (reference = male).

![Predicted probabilities by education](interp_multinom_probs.png)

```text
employed   inactive unemployed
      2052        629        319

Coefficients (log-odds of each category vs 'employed'):
           (Intercept) educvocational educsecondary eductertiary age35-49
inactive        -1.012         -0.516        -1.016       -1.322   -0.047
unemployed      -1.693          0.011        -0.726       -1.047    0.090
           age50-64 sexfemale
inactive      0.841     0.454
unemployed    0.342     0.232

p-values:
           (Intercept) educvocational educsecondary eductertiary age35-49
inactive             0         0.0001             0            0   0.7021
unemployed           0         0.9445             0            0   0.5418
           age50-64 sexfemale
inactive     0.0000    0.0000
unemployed   0.0253    0.0576

Relative risk ratios, exp(coef):
           (Intercept) educvocational educsecondary eductertiary age35-49
inactive         0.364          0.597         0.362        0.267    0.954
unemployed       0.184          1.011         0.484        0.351    1.094
           age50-64 sexfemale
inactive      2.318     1.575
unemployed    1.407     1.261

LR test vs null: chi2 = 239.0, df = 12, p = 2.64e-44 | McFadden pseudo R2 = 0.048
  drop educ       chi2 =   135.9, df = 6, p = 7.44e-27
  drop age        chi2 =    79.8, df = 4, p = 1.92e-16
  drop sex        chi2 =    23.9, df = 2, p = 6.53e-06

Average predicted probabilities by educ :
            category
x            employed inactive unemployed
  primary       0.545    0.328      0.128
  vocational    0.623    0.228      0.149
  secondary     0.745    0.169      0.086
  tertiary      0.798    0.135      0.067
            Actual
Predicted    employed inactive unemployed
  employed       2022      576        300
  inactive         30       53         19
  unemployed        0        0          0
Accuracy 0.692 | majority-class share 0.684
```

1. **Two equations:** one row per non-reference category. The `inactive` row compares inactive with employed; the `unemployed` row compares unemployed with employed. Nothing compares unemployed with inactive directly.
2. **Coefficients:** log-odds, read the sign only. `eductertiary` in the inactive row −1.322: graduates are less likely to be inactive rather than employed than people with primary education.
3. **Relative risk ratios (`exp(coef)`):** `eductertiary` 0.267 (inactive) = graduates have 73% lower relative risk of being inactive rather than employed, other x held fixed. `age50-64` 2.318 (inactive) = 2.3× the relative risk versus 25–34. `sexfemale` 1.575 (inactive, p < 0.001), but 1.261 (unemployed, p = 0.058): women are more often inactive, while for unemployment the difference is not significant.
4. **`educvocational` in the unemployed row: 1.011, p = 0.94:** vocational and primary education carry the same unemployment risk; vocational only helps against inactivity (0.597).
5. **RRRs are not probabilities.** For "how many percentage points", use the predicted probabilities: employment rises from 54.5% (primary) to 79.8% (tertiary), inactivity falls from 32.8% to 13.5%, other x as in the data. The plot shows the same, and each bar sums to 100%.
6. **Whole model:** LR test χ² = 239.0, df = 12, p ≈ 0. McFadden pseudo R² = 0.048 is low, as usual for individual-level data: the x explain who is more likely to be in each state, not each person's state.
7. **Each x as a whole:** dropping education costs χ² = 135.9 on 6 df (2 equations × 3 dummies), so education matters. Report these tests rather than single dummies.
8. **Confusion matrix:** the model never predicts "unemployed", because that category is never the most likely one for anybody. Accuracy 0.692 barely beats the majority share (0.684). A multinomial model with a rare category is for effects, not for classification.

</details>

[↑ top](#theory)

### PCA

PCA replaces many correlated variables with a few new ones, the principal components, that are uncorrelated and capture as much of the original variation as possible. The first component is the direction along which the units differ most, the second the next most, at right angles to the first, and so on. Each component is a weighted sum of the standardised variables; the weights (loadings) tell you what the component means. Keep the few components that explain most of the variance and give each a name.

<details>
<summary><b>Formula</b></summary>

Standardise the variables (Z), take their correlation matrix R and solve

$`\displaystyle R\, v_j = \lambda_j\, v_j`$

- $v_j$ = loadings of component j (weights, $\lVert v_j \rVert = 1$); $\lambda_j$ = eigenvalue = variance of component j
- Share of variance explained by component j: $\lambda_j / p$ (the $\lambda_j$ sum to p)
- Kaiser rule: keep components with $\lambda_j > 1$ (more variance than one original variable)

Scores (position of each unit on the components):

$`\displaystyle t_{ij} = z_i^\top v_j = \sum_{k=1}^{p} v_{kj}\, z_{ik}`$

</details>

<details>
<summary><b>Interpretation</b></summary>

Example run of the PCA skeleton (`03_dimension_reduction_and_clustering.md`) on simulated settlement data: 14 indicators (rates and shares, logged where skewed), `n_pc = 8`, `top_m = 8`. The skeleton draws the variance plot and one loading plot per PC; PC1 and PC2 are shown.

![Variance explained per PC](interp_pca_variance.png)

![Loadings of PC1](interp_pca_pc1.png)

![Loadings of PC2](interp_pca_pc2.png)

```text
variance_pct cumulative_pct eigenvalue
1        34.30          34.30       4.80
2        16.28          50.58       2.28
3         7.48          58.05       1.05
4         6.46          64.51       0.90
5         5.95          70.46       0.83
6         4.98          75.43       0.70
7         4.63          80.06       0.65
8         4.30          84.37       0.60

PC1 (34.3% of variance)
  income_per_tp  jobseeker_rate       cars_1000   net_migration     new_dw_rate
          -0.40            0.36           -0.36           -0.33           -0.32
sewer_share_pct    log_ent_1000   gas_share_pct
          -0.32           -0.28           -0.24

PC2 (16.3% of variance)
    share_0_14   share_65plus     birth_rate     death_rate        log_pop
         -0.58           0.57          -0.41           0.30          -0.23
   new_dw_rate jobseeker_rate     log_nights
         -0.12          -0.08          -0.08
```

1. **Messages first:** "Rows used: 3101 of 3154" = rows with NA were dropped. Say how many, and check they are not one kind of settlement.
2. **Variance plot:** PC1 explains 34.3%, PC2 16.3%, then the bars flatten: the elbow is after PC2 or PC3.
3. **How many PCs:** Kaiser (eigenvalue > 1) keeps 3 (4.80, 2.28, 1.05), which explain 58%. The 70–80% rule would need 5–7. The rules disagree: pick one, say why (here 3, as they are interpretable and the rest are below 1).
4. **Loading plots:** bar length = how strongly a variable shapes the PC; blue = positive, red = negative loading. Read the 3–5 longest bars.
5. **Naming PC1:** income per taxpayer −0.40, cars −0.36, net migration −0.33, new dwellings −0.32 against jobseekers +0.36 → a prosperity axis. High PC1 = poor here; the sign is arbitrary, so state the direction or flip it (`-pca$x[, 1]`) before presenting.
6. **Naming PC2:** 0–14 share −0.58 and birth rate −0.41 against 65+ share +0.57 and death rate +0.30 → an ageing axis (high = old).
7. **Scores:** `pca$x[, 1:3]` = each unit's position on the PCs, uncorrelated with each other: use them as inputs for clustering or regression instead of the correlated originals.

</details>

[↑ top](#theory)

### Ward clustering

Every unit starts as its own group. At each step, the two groups whose merge makes the groups least spread out are merged. This repeats until everything is one group. The dendrogram shows the order of merges: the higher the join, the more spread that merge added. A big jump in height means two genuinely different groups were forced together, so you cut the tree just below it.

<details>
<summary><b>Formula</b></summary>

Spread inside the groups (within-cluster sum of squares):

$`\displaystyle W = \sum_{c=1}^{k} \sum_{i \in c} \lVert x_i - \bar{x}_c \rVert^2`$

- $\bar{x}_c$ = centre (average) of group c
- $\lVert x_i - \bar{x}_c \rVert^2$ = squared distance of unit i from its group's centre

Cost of merging groups A and B (how much W grows):

$`\displaystyle \Delta(A,B) = \frac{n_A \, n_B}{n_A + n_B} \, \lVert \bar{x}_A - \bar{x}_B \rVert^2`$

- $n_A, n_B$ = group sizes
- Far-apart centres → expensive merge. Big groups → more expensive, so Ward prefers merging small groups first.
- Ward always picks the cheapest merge.

</details>

<details>
<summary><b>Interpretation</b></summary>

Example run of the bootstrap stability pipeline (Ward + k-means, `03_dimension_reduction_and_clustering.md`) on 900 simulated settlements, 6 clustering variables (65+ share, net migration, jobseeker rate, income per taxpayer, new dwellings, guest nights), `ks = 2:6`, `B = 60` (use 200 for the final plot), `var_labels` set to readable Hungarian names. The silhouette plot comes from the Silhouette skeleton: `plot(silhouette(final, dist(X)))`.

**1. Stability plot: how many types?**

![Bootstrap stability per k](interp_cluster_stability.png)

```text
k min_jaccard silhouette all_stable
 2   0.8373237  0.3219247       TRUE
 3   0.9621907  0.3287444       TRUE
 4   0.9527082  0.3376017       TRUE
 5   0.6658067  0.3389814      FALSE
 6   0.8206541  0.2465491       TRUE
    Final
Ward   1   2   3
   1 102   0   0
   2  60 560  17
   3   0   1 159
[1] 78
[1] 0.3315712
[1] 0.3287444
png
  2
```

- One dot = one cluster at that k; height = its average Jaccard over the bootstrap redraws; dot size = number of units in it.
- **Green band (Jaccard ≥ 0.75):** the cluster comes back in redrawn data. At k = 3 every cluster is above 0.96, so k = 3 is chosen automatically (red dots). k = 4 is also stable (weakest 0.95): both are defensible.
- **k = 5:** one cluster at 0.67 falls apart, so 5 is not supported. k = 6 is stable again, but its silhouette drops to 0.25: stable but poorly separated.
- **`by_k` table:** `min_jaccard` = the weakest cluster at that k, which decides; `silhouette` = average silhouette width at that k.
- **Ward vs Final table:** k-means moved 78 of 899 settlements, mostly 60 from Ward group 2 into group 1. The silhouette went from 0.332 to 0.329: practically unchanged, so the polish neither helped nor hurt.

**2. Dendrogram: where to cut**

![Ward dendrogram cut at k](interp_cluster_dendrogram.png)

- Each join is a merge; its height is the cost of that merge (the spread it adds).
- Red dashed line = cut at k = 3; the coloured boxes are the 3 Ward groups.
- Subtitle = height gaps when splitting: 2→3: 13.3 and 3→4: 12.1 are large, 4→5: 2.1 is small. Splitting beyond 4 groups adds little, which agrees with the stability plot.

**3. Silhouette: are units in the right group?**

![Silhouette plot of the final clusters](interp_cluster_silhouette.png)

```text
[1] 0.3287444
        1         2         3 
0.1988478 0.3561033 0.3611017 
final
  1   2   3 
162 561 176
```

- One horizontal bar per settlement, sorted within each cluster; right-hand column = cluster size | average width.
- **Average 0.33:** weak to moderate structure (above 0.5 reasonable, above 0.7 strong, below 0.25 hardly any). The types are real but overlap; say so.
- **Cluster 1: 0.20, with negative bars:** the loosest group. Its negative bars are settlements closer to another cluster. It mixes suburbs and resorts, which is why k = 4 also works.
- Clusters 2 and 3 (0.36) are tighter.

**4. Profile table: what each type is**

![Profile table of the clusters](interp_cluster_profile.png)

- Cell = median of the type; colour = compared with the median of all settlements: red = up to double, blue = down to half. The caption names the columns coloured in standard deviations instead (net migration, guest nights).
- **C1 (n = 162):** net migration +15.7, new dwellings 44.6, guest nights high, jobseekers 5.2 → growing, attractive settlements (suburbs and resorts).
- **C2 (n = 561):** close to average everywhere, 65+ share 22.4, slight out-migration → the typical ageing village.
- **C3 (n = 176):** young (65+ 12.7%), jobseekers 13.2%, net migration −28, almost no building → the poor young periphery.
- Name the types, put the names into `cluster_names` and rerun for the final version.

</details>

[↑ top](#theory)

### k-means clustering

You choose k. The algorithm places k centres, puts each unit in the group of its nearest centre, moves each centre to the average of its group, and repeats until nothing changes. It finds groups that are as tight as possible around their centres. The result depends on where it starts, so it is run from many starting points (`nstart`) and the best run is kept. Starting it from the Ward groups means it only fine-tunes the Ward solution.

<details>
<summary><b>Formula</b></summary>

k-means chooses the groups $C_1, \dots, C_k$ that minimise the spread inside them:

$`\displaystyle \min_{C_1,\dots,C_k} \; \sum_{c=1}^{k} \sum_{i \in C_c} \lVert x_i - \mu_c \rVert^2`$

- $\mu_c$ = centre of group c (the average of its units)
- Same quantity Ward keeps small, but k-means optimises it directly for a fixed k.

The two steps it repeats:
1. Assign: unit i goes to the group whose centre $\mu_c$ is closest.
2. Update: $\mu_c$ = average of the units now in group c.

</details>

[↑ top](#theory)

### Silhouette

For each unit: how close is it to the other units in its own group, compared with the units of the nearest other group? Values near 1 mean the unit sits clearly in its group. Values near 0 mean it is on the border between two groups. Negative values mean it would fit better in another group. The average over all units summarises the whole clustering: above 0.5 reasonable, above 0.7 strong, below 0.25 hardly any structure.

<details>
<summary><b>Formula</b></summary>

$`\displaystyle s(i) = \frac{b(i) - a(i)}{\max\{a(i),\, b(i)\}}`$

- $a(i)$ = average distance from unit i to the other units in its own group (small = tight group)
- $b(i)$ = average distance from unit i to the units of the nearest other group (large = well separated)
- $s(i)$ is between −1 and 1. The average silhouette width is the mean of $s(i)$ over all units.

</details>

[↑ top](#theory)

### GAP statistic

Groups always get tighter as you add more of them, even in data with no real groups. The GAP statistic corrects for that. It compares how tight your groups are with how tight they would be in fake data of the same shape but with no group structure. The bigger the gap, the more real structure k groups capture. The rule picks the smallest k that is about as good as k + 1. If it picks k = 1, the data show no clear groups.

<details>
<summary><b>Formula</b></summary>

$`\displaystyle \text{Gap}(k) = \frac{1}{B}\sum_{b=1}^{B} \log W_k^{*b} \; - \; \log W_k`$

- $W_k$ = spread inside the k groups in your data (within-cluster sum of squares)
- $W_k^{*b}$ = the same for fake data set b, drawn with no groups; B = number of fake data sets
- Large Gap(k) = your groups are much tighter than chance

Choice of k: the smallest k with

$`\displaystyle \text{Gap}(k) \ge \text{Gap}(k+1) - s_{k+1}`$

- $s_{k+1}$ = simulation error of Gap(k+1) (standard deviation over the fake data sets, slightly inflated)

</details>

[↑ top](#theory)

### Jaccard (bootstrap stability)

Measures whether a cluster is real or an accident of this particular sample. The units are redrawn at random many times (bootstrap) and clustered again each time. For every original cluster, we check how much of it comes back in the new clustering. 1 means it always comes back exactly, above 0.75 it is stable, below 0.5 it falls apart. Choose a k where every cluster stays above 0.75.

<details>
<summary><b>Formula</b></summary>

Overlap of two groups A and B:

$`\displaystyle J(A,B) = \frac{|A \cap B|}{|A \cup B|}`$

- $|A \cap B|$ = number of units in both groups
- $|A \cup B|$ = number of units in at least one of them
- 1 = identical groups, 0 = no overlap

Stability of cluster A: in each bootstrap redraw b, find the new cluster most similar to A and record that J. Average over the B redraws:

$`\displaystyle \bar{J}(A) = \frac{1}{B}\sum_{b=1}^{B} \max_{C \text{ in redraw } b} J(A, C)`$

</details>

[↑ top](#theory)

### Ridge regression

Ordinary regression, plus a penalty for large coefficients. All coefficients are pulled towards zero, but none becomes exactly zero. This makes the model more stable when variables are strongly correlated or when there are many of them compared with the number of observations. The penalty strength λ is chosen by cross-validation: the λ that predicts best on held-out data. Variables must be standardised first (glmnet does it), otherwise the penalty hits variables measured in small units harder.

<details>
<summary><b>Formula</b></summary>

$`\displaystyle \hat\beta^{\text{ridge}} = \arg\min_{\beta} \; \sum_{i=1}^{n} (y_i - x_i^\top \beta)^2 \; + \; \lambda \sum_{j=1}^{p} \beta_j^2`$

- First part = the usual OLS error (fit the data)
- Second part = penalty: sum of squared coefficients
- $\lambda \ge 0$ = penalty strength. λ = 0 gives plain OLS; large λ pushes all β towards 0.
- Trade-off: a little bias in exchange for much less variance (more stable estimates).

</details>

[↑ top](#theory)

### Lasso regression

Like ridge, but the penalty is on the absolute size of the coefficients. The difference matters: lasso sets the coefficients of unimportant variables to exactly zero, so it also selects variables. If several variables are strongly correlated, it tends to keep one and drop the others, somewhat arbitrarily. λ is again chosen by cross-validation; `lambda.1se` gives a simpler model that is almost as good as the best one.

<details>
<summary><b>Formula</b></summary>

$`\displaystyle \hat\beta^{\text{lasso}} = \arg\min_{\beta} \; \sum_{i=1}^{n} (y_i - x_i^\top \beta)^2 \; + \; \lambda \sum_{j=1}^{p} |\beta_j|`$

- Same as ridge, but the penalty is the sum of absolute values $|\beta_j|$
- Why exact zeros: the absolute-value penalty has a sharp corner at 0, so the best solution often lands exactly there. The squared penalty of ridge is smooth at 0, so coefficients only get small.
- Elastic Net mixes the two: $\lambda \left[ \alpha \sum |\beta_j| + (1-\alpha) \sum \beta_j^2 \right]$, α between 0 (ridge) and 1 (lasso).

</details>

<details>
<summary><b>Interpretation</b></summary>

Example run of the lasso skeleton (`04_machine_learning.md`) on simulated settlement data: target = log income per taxpayer, 34 predictor columns (county and legal-status dummies + 15 rates), `interactions = FALSE`, `alpha = 1`, 20% held out.

![Cross-validation curve](interp_lasso_cv.png)

![Regularization path](interp_lasso_path.png)

```text
train: 2488 | test: 622 | predictors: 34

Call:  cv.glmnet(x = x_tr, y = y_tr, nfolds = nfolds, alpha = alpha,      standardize = FALSE)

Measure: Mean-Squared Error

      Lambda Index Measure        SE Nonzero
min 0.000269    66 0.00685 0.0002318      32
1se 0.003635    38 0.00707 0.0002528      24
                             standardized original_units
countyBaranya                       0.002          0.007
countyBékés                        -0.003         -0.018
countyBorsod-Abaúj-Zemplén         -0.011         -0.035
countyCsongrád-Csanád              -0.004         -0.025
countyFejér                         0.003          0.018
countyGyőr-Moson-Sopron             0.005          0.022
countyHajdú-Bihar                  -0.010         -0.067
countyHeves                        -0.006         -0.032
countyJász-Nagykun-Szolnok         -0.002         -0.015
countyKomárom-Esztergom             0.002          0.011
countyNógrád                       -0.004         -0.020
countyPest                          0.006          0.024
countySomogy                        0.004          0.016
countySzabolcs-Szatmár-Bereg       -0.014         -0.052
countyVas                           0.006          0.024
countyVeszprém                      0.006          0.022
countyZala                          0.010          0.035
legal_statusvillage                -0.001         -0.004
log_pop                             0.010          0.008
share_0_14                         -0.005         -0.002
share_65plus                        0.004          0.001
birth_rate                          0.003          0.001
death_rate                         -0.005         -0.001
net_migration                       0.023          0.001
jobseeker_rate                     -0.047         -0.014
log_ent_1000                        0.017          0.026
new_dw_rate                         0.026          0.001
log_nights                          0.001          0.000
sewer_share_pct                     0.017          0.001
gas_share_pct                       0.018          0.001
dist_budapest_km                   -0.007          0.000
dist_county_seat_km                -0.007         -0.001
nonzero at lambda.min: 32 | at lambda.1se: 24
dropped entirely at lambda.min:
character(0)
[1] 0.7279169
               RMSE   MAE    R2
mean_baseline 0.158 0.123 0.000
OLS           0.080 0.065 0.742
lasso_min     0.080 0.065 0.742
lasso_1se     0.081 0.066 0.736
```

1. **CV curve (`plot(cv)`):** red dots = cross-validated error for each λ, grey bars = ±1 SE; numbers on top = how many coefficients are nonzero at that λ. Left dashed line = `lambda.min` (lowest error), right one = `lambda.1se` (simplest model within 1 SE of it).
2. **Flat left side:** the error barely changes over a wide range of small λ: the penalty is not needed for prediction here (many rows, few predictors). It rises sharply only when the penalty starts removing important variables (right side).
3. **`print(cv)`:** `lambda.min` keeps 32 of 34 columns (CV MSE 0.00685); `lambda.1se` keeps 24 (MSE 0.00707). Report 1se if you want the simpler model.
4. **Path plot:** one line per standardized coefficient; moving right = stronger penalty, the lines shrink to 0 one by one. The last ones to reach 0 matter most, here `jobseeker_rate` (the large negative line), `net_migration` and `new_dw_rate` (named in the legend).
5. **Coefficient table:** `standardized` = per 1 SD of x, for comparing importance (`jobseeker_rate` −0.047 is the largest). `original_units` = per 1 unit of x on log y: +1 pp jobseekers → −1.4% income. County dummies are differences from the reference county (Bács-Kiskun, the one missing).
6. **"dropped entirely: character(0)":** at `lambda.min` no variable is removed completely.
7. **Test table:** `lasso_min` = OLS (R² 0.742): the penalty does not improve prediction here; `lasso_1se` (0.736) gives almost the same with 24 instead of 32 columns. RMSE 0.080 log points ≈ 8% typical error. The mean baseline (R² 0) is the bar to beat.

</details>

[↑ top](#theory)

### Decision tree

The model asks a chain of yes/no questions about one variable at a time, for example "Is unemployment above 8%?". Each question splits the data in two, chosen so that the two parts are as different as possible in y. At the end of each branch (a leaf), the prediction is the average y (regression) or the most common class (classification) of the units there. Trees are easy to read but overfit easily, so their depth is limited and they are pruned back.

<details>
<summary><b>Formula</b></summary>

At each split the tree tries every variable and every cut-off, and picks the one that reduces "impurity" the most.

Regression: impurity = squared errors around the leaf averages

$`\displaystyle \text{SSE} = \sum_{i \in L} (y_i - \bar{y}_L)^2 + \sum_{i \in R} (y_i - \bar{y}_R)^2`$

- L, R = the two parts after the split; $\bar{y}_L, \bar{y}_R$ = their averages

Classification: Gini impurity of a node

$`\displaystyle G = 1 - \sum_{c} p_c^2`$

- $p_c$ = share of class c in the node. G = 0 means the node is pure (one class only).

Pruning (cost-complexity): keep the tree T that minimises

$`\displaystyle \text{Error}(T) + \alpha \cdot |T|`$

- |T| = number of leaves; α (`cp` in rpart) = price of each extra leaf, chosen by cross-validation

</details>

<details>
<summary><b>Interpretation</b></summary>

Example run of the decision tree skeleton (`04_machine_learning.md`) on simulated settlement data: target = log income per taxpayer (regression tree), income-driven columns in `drop_cols`, `max_depth = 4`, `prune_rule = "1se"`. The skeleton's second plot, the tree itself, looks like the worked example in `04_machine_learning.md`.

![Pruning plot](interp_tree_pruning.png)

```text
Pruned tree: 12 leaves
Test RMSE: 0.0976 | test R2: 0.644
     jobseeker_rate         new_dw_rate       net_migration        log_ent_1000
               27.8                13.9                11.2                 9.8
       share_65plus     sewer_share_pct          share_0_14       gas_share_pct
                8.3                 6.8                 6.2                 4.5
            log_pop          birth_rate        legal_status          log_nights
                3.9                 2.0                 1.9                 1.9
   dist_budapest_km dist_county_seat_km          death_rate
                0.9                 0.6                 0.3
```

1. **Pruning plot:** x = tree size (leaves), y = error. The dashed training error always falls as the tree grows; the blue cross-validated error flattens out. The widening gap between them is overfitting.
2. **Blue band:** ±1 SE of the CV error. With `"1se"` the red dot is the smallest tree whose CV error is within one SE of the minimum: 12 leaves here. `"min"` would pick the lowest point, usually a bigger tree.
3. **Most of the gain comes early:** error falls steeply up to about 4–6 leaves, then barely moves. A 6-leaf tree would be easier to present at almost the same accuracy.
4. **Test RMSE 0.0976:** log points, so predictions are typically 100·(e^0.0976 − 1) ≈ 10% off. Test R² 0.644 is below OLS, lasso and the forest (≈ 0.74–0.75) on the same target: one tree is readable, not accurate.
5. **Importance (% of total):** `jobseeker_rate` 27.8% does most of the work, then new dwellings and net migration. Importance ranks reliance, not the direction of the effect: read the direction from the tree's splits.

</details>

[↑ top](#theory)

### Random forest

Hundreds of decision trees, each grown on a random redraw of the data, and at each split each tree may only choose from a random subset of the variables. That makes the trees different from each other. The forest averages their predictions (or takes a majority vote). One tree is unstable; the average of many different trees is stable and accurate. Each tree never sees about a third of the data, so the forest can test itself on those rows: the out-of-bag (OOB) error.

<details>
<summary><b>Formula</b></summary>

Prediction = average of the B trees:

$`\displaystyle \hat{f}(x) = \frac{1}{B} \sum_{b=1}^{B} T_b(x)`$

Why averaging helps: if each tree has variance $\sigma^2$ and trees are correlated by ρ,

$`\displaystyle \text{Var}\big(\hat f(x)\big) = \rho\,\sigma^2 + \frac{1-\rho}{B}\,\sigma^2`$

- More trees (B) kill the second part. Random variable subsets lower ρ, which shrinks the first part.
- mtry = number of variables tried at each split (default p/3 for regression, √p for classification)

Out-of-bag share: the chance that a row is never drawn in a bootstrap sample of size n is

$`\displaystyle \left(1 - \tfrac{1}{n}\right)^n \approx e^{-1} \approx 0.37`$

</details>

<details>
<summary><b>Interpretation</b></summary>

Example run of the random forest skeleton (`04_machine_learning.md`) on simulated settlement data: target = log income per taxpayer, income-driven columns in `drop_cols`, 500 trees, 16 predictors.

![Permutation importance](interp_rf_importance.png)

![Partial dependence of the top three variables](interp_rf_partial_dependence.png)

```text
Call:
 randomForest(x = train[, setdiff(names(train), target), drop = FALSE],      y = train[[target]], ntree = ntree, mtry = mtry, nodesize = node_size,      importance = TRUE)
               Type of random forest: regression
                     Number of trees: 500
No. of variables tried at each split: 5

          Mean of squared residuals: 0.005772543
                    % Var explained: 76.58
Test RMSE: 0.0785 | test R2: 0.749
```

1. **`print(rf)`:** % Var explained 76.6 is out-of-bag (an out-of-sample R²); `mtry` 5 = variables tried per split (p / 3).
2. **Test line:** R² 0.749 is close to the OOB 0.766, so no overfitting. RMSE 0.0785 log points ≈ 8% typical error.
3. **Importance chart:** bar = how much the error grows when the variable is shuffled (scaled). `county` is first (66.7): a 19-level factor carrying regional income differences. Not leakage: county is not income in disguise, and the 2.5× warning did not fire. Compare by rank and relative size.
4. **Partial dependence, `jobseeker_rate`:** predicted log income falls from about 7.41 to 7.29 as the jobseeker rate goes from 0 to 20%, a drop of 100·(e^−0.12 − 1) ≈ −11%. Steepest between 5 and 15%, flat above 17%: a threshold that a straight OLS line misses.
5. **`share_0_14` and `share_65plus`:** a step around 15–18% each; settlements with many children earn less, older ones slightly more, at the same other values. Check the y-axis: these effects are only about 2–3%.
6. **vs OLS:** the forest's 0.749 barely beats OLS (0.742): little nonlinearity to exploit, so OLS is fine for explaining, and the forest confirms it.

</details>

[↑ top](#theory)

### XGBoost

Gradient boosting: trees are added one after another, and each new tree is trained to fix the errors the model still makes. Each tree is small and its contribution is scaled down by the learning rate, so the model improves in many small steps. It is usually the most accurate method on tabular data, but it overfits if it keeps going, so the number of trees is chosen by cross-validation with early stopping.

<details>
<summary><b>Formula</b></summary>

The model is built step by step:

$`\displaystyle F_m(x) = F_{m-1}(x) + \eta \, f_m(x)`$

- $F_{m-1}$ = the model so far; $f_m$ = the new small tree; η = learning rate (e.g. 0.05)
- With squared error, $f_m$ is fitted to the current residuals $y_i - F_{m-1}(x_i)$, literally "the errors so far". With other losses it fits their gradient, hence the name.

XGBoost adds a penalty on complex trees:

$`\displaystyle \text{Objective} = \sum_{i=1}^{n} \ell\big(y_i, \hat y_i\big) + \sum_{m} \left( \gamma\, T_m + \tfrac{1}{2}\lambda \sum_{j} w_{mj}^2 \right)`$

- ℓ = loss (squared error, log-loss for 0/1 outcomes)
- $T_m$ = number of leaves of tree m; $w_{mj}$ = its leaf values; γ, λ = penalty strengths

</details>

<details>
<summary><b>Interpretation</b></summary>

Example run of the XGBoost skeleton (`04_machine_learning.md`) on simulated settlement data: target = log income per taxpayer, the same columns as the forest (34 after dummy coding), skeleton settings (eta 0.05, depth 4, 5-fold CV with early stopping).

![Gain importance](interp_xgb_importance.png)

![Partial dependence of the top three variables](interp_xgb_partial_dependence.png)

```text
rows: 3148 | predictor columns: 34
XGBoost type: regression
Rounds chosen by CV: 157 | CV test_rmse_mean = 0.0785
Test RMSE: 0.0774 | test R2: 0.752
```

1. **Rounds chosen by CV: 157:** the CV error stopped improving after 157 trees. CV RMSE 0.0785 vs test RMSE 0.0774 are close → no overfitting.
2. **Test R² 0.752:** the best of all the models on this target (OLS and lasso 0.742, forest 0.749, tree 0.644), but only marginally. Small gains like this are not worth a black box; say so.
3. **Gain chart:** share of the total loss reduction from splits on each column. `jobseeker_rate` 42.5% dominates. Factors appear as separate dummies (`countySzabolcs-Szatmár-Bereg` 2.1%), so a factor's importance is split across its dummies and looks smaller than in the forest, where `county` was one variable.
4. **Partial dependence:** jobseeker rate falls steadily (7.44 → 7.28, about −15%), new dwellings rise, and 65+ share shows a step around 15–19%: the same shapes as in the forest, so the finding is robust across models.
5. **Steps in the lines** are normal: boosted trees produce step functions. Read the overall trend, not each wiggle.

</details>

[↑ top](#theory)

### Feature importance

Shows which variables a model relies on most for its predictions. **Permutation importance** shuffles one variable, which breaks its link with y, and measures how much worse the predictions get: the bigger the damage, the more important the variable. **SHAP** goes further and splits each single prediction into the contribution of every variable. Importance shows what the model uses, not what causes y, and correlated variables share their importance.

<details>
<summary><b>Formula</b></summary>

Permutation importance of variable j:

$`\displaystyle \text{VI}_j = \text{Error}\big(\text{data with } x_j \text{ shuffled}\big) - \text{Error}\big(\text{original data}\big)`$

- VI close to 0 = the model does not need $x_j$

Impurity (gain) importance in trees = total impurity reduction from all splits on $x_j$. Quick, but favours variables with many distinct values.

SHAP: each prediction = average prediction + one contribution per variable

$`\displaystyle \hat f(x_i) = \phi_0 + \sum_{j=1}^{p} \phi_{ij}`$

- $\phi_0$ = average prediction over the data
- $\phi_{ij}$ = how much variable j pushes unit i's prediction up (+) or down (−)
- Global importance = average of $|\phi_{ij}|$ over all units

</details>

[↑ top](#theory)

### k-fold cross-validation

A fair test of how well a model predicts new data. The data are split into k equal parts (usually 5 or 10). The model is trained on k − 1 parts and tested on the part it did not see. This is repeated k times so every part is the test part once, and the k test errors are averaged. It is used to choose settings (λ in ridge/lasso, tree depth, number of boosting rounds) and to compare models. With time series the folds must follow time order (train on the past, test on the future).

<details>
<summary><b>Formula</b></summary>

$`\displaystyle \text{CV}_{(k)} = \frac{1}{k} \sum_{f=1}^{k} \text{Error}_f`$

- $\text{Error}_f$ = error (e.g. MSE) on fold f, using the model trained on the other k − 1 folds
- e.g. $\text{MSE}_f = \frac{1}{n_f}\sum_{i \in f} (y_i - \hat y_i)^2$, with $n_f$ = number of units in fold f

Choosing a setting: compute $\text{CV}_{(k)}$ for each candidate value (e.g. each λ) and take the one with the lowest error, or the simplest one within one standard error of it (`lambda.1se`).

</details>

[↑ top](#theory)
