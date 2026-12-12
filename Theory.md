# Theory

[← Back to index](README.md)

Plain-language explanations of the methods. Each one has a short explanation you can say out loud, and a **Formula** dropdown for when the jury goes deeper.

Notation used throughout: n = number of units (rows), p = number of variables, xᵢ = the values of unit i, yᵢ = its outcome, k = number of clusters.

| Method | In one line |
| --- | --- |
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
