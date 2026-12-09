# Dimension reduction and clustering

[← Back to index](README.md)

PCA summarises total variance; factor analysis models only the shared variance behind a latent construct. These methods have no y: they work on the x variables only.

| Method | Use |
| --- | --- |
| [PCA](#pca) | compress correlated variables into fewer uncorrelated components |
| [Factor analysis](#factor-analysis) | find latent factors behind observed variables |
| [Standardising before clustering](#standardising-before-clustering) | stop variables with big units from dominating the distances |
| [k-means clustering](#k-means-clustering) | split units into k groups |
| [Hierarchical clustering (Ward)](#hierarchical-clustering-ward) | nested grouping shown as a dendrogram |
| [Silhouette, GAP statistic and bootstrap stability](#silhouette-gap-statistic-and-bootstrap-stability) | choose k and check that clusters are real and stable |

### PCA

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| compress correlated variables into fewer uncorrelated components | – | standardise variables first; linear relationships | keep components with eigenvalue > 1 (Kaiser), by scree plot or 70–80% cumulative variance; loadings name each component |

<details>
<summary><b>R skeleton</b></summary>

```r
X <- df[, c("x1", "x2", "x3", "x4")]                       # << numeric x variables
pca <- prcomp(X, center = TRUE, scale. = TRUE)
summary(pca)                                               # variance explained, cumulative
pca$sdev^2                                                 # eigenvalues: keep > 1
screeplot(pca, type = "lines")
round(pca$rotation[, 1:2], 2)                              # << loadings of first k components
scores <- pca$x[, 1:2]                                     # << component scores for later models
biplot(pca)
```

</details>

[↑ top](#dimension-reduction-and-clustering)

### Factor analysis

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| find latent factors behind observed variables | Bartlett: correlation matrix = identity (want to reject); KMO > 0.6 | variables correlated; enough obs (5–10 per variable) | rotate (varimax) for interpretability; loadings > 0.5 matter |

<details>
<summary><b>R skeleton</b></summary>

```r
library(psych)
X <- df[, c("x1", "x2", "x3", "x4", "x5", "x6")]           # << numeric x variables
R <- cor(X)
KMO(R)                                                     # overall MSA > 0.6
cortest.bartlett(R, n = nrow(X))                           # want p < 0.05
fa.parallel(X, fa = "fa")                                  # suggested number of factors

fa_res <- fa(X, nfactors = 2,                              # << number of factors
             rotate = "varimax", fm = "ml")
print(fa_res$loadings, cutoff = 0.4)
```

</details>

[↑ top](#dimension-reduction-and-clustering)

### Standardising before clustering

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| stop variables with big units from dominating the distances | – | numeric variables; decide on logs for skewed ones before scaling | unscaled, a variable in HUF swamps one in %; z-score is the default; drop or merge highly correlated variables (they count twice) |

<details>
<summary><b>R skeleton</b></summary>

```r
X_raw <- df[, c("x1", "x2", "x3")]                         # << clustering variables
apply(X_raw, 2, sd)                                        # very different SDs -> scaling is a must

X <- scale(X_raw)                                          # z-score: mean 0, SD 1 (default choice)
# X <- scale(log(X_raw))                                   # skewed positive variables: log first
X_mm <- apply(X_raw, 2, function(v) (v - min(v)) / (max(v) - min(v)))  # min-max alternative

round(cor(X), 2)                                           # |r| > 0.8 -> drop one or use PCA scores
```

</details>

[↑ top](#dimension-reduction-and-clustering)

### k-means clustering

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| split units into k groups | – | numeric, standardised data; roughly round, similar-size clusters; k chosen in advance | pick k by elbow or silhouette; sensitive to outliers and starting points |

<details>
<summary><b>R skeleton</b></summary>

```r
library(cluster)
X <- scale(df[, c("x1", "x2", "x3")])                      # << x variables, standardised

set.seed(42)
wss <- sapply(1:10, function(k) kmeans(X, centers = k, nstart = 25)$tot.withinss)
plot(1:10, wss, type = "b")                                # elbow
sil <- sapply(2:10, function(k)
  mean(silhouette(kmeans(X, centers = k, nstart = 25)$cluster, dist(X))[, 3]))
plot(2:10, sil, type = "b")                                # highest = best k

km <- kmeans(X, centers = 3, nstart = 25)                  # << chosen k
table(km$cluster)
aggregate(as.data.frame(X), by = list(cluster = km$cluster), FUN = mean)  # cluster profiles
```

</details>

[↑ top](#dimension-reduction-and-clustering)

### Hierarchical clustering (Ward)

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| nested grouping shown as a dendrogram | – | choice of distance and linkage | cut the dendrogram at the largest jump; often used to choose k for k-means |

<details>
<summary><b>R skeleton</b></summary>

```r
X <- scale(df[, c("x1", "x2", "x3")])                      # << x variables, standardised
hc <- hclust(dist(X, method = "euclidean"), method = "ward.D2")
plot(hc, cex = 0.6)
rect.hclust(hc, k = 3)                                     # << number of clusters
groups <- cutree(hc, k = 3)                                # << same k
table(groups)
```

</details>

[↑ top](#dimension-reduction-and-clustering)

### Silhouette, GAP statistic and bootstrap stability

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| choose k and check that clusters are real and stable | GAP: no cluster structure (uniform reference data) | standardised data; same algorithm as the final clustering | silhouette > 0.5 reasonable, > 0.7 strong, < 0.25 weak; GAP: smallest k with Gap(k) ≥ Gap(k+1) − SE; bootstrap Jaccard > 0.75 stable, < 0.5 dissolves |

<details>
<summary><b>R skeleton</b></summary>

```r
library(cluster)
X <- scale(df[, c("x1", "x2", "x3")])                      # << clustering variables
set.seed(42)
km  <- kmeans(X, centers = 3, nstart = 25)                 # << k
sil <- silhouette(km$cluster, dist(X))
summary(sil)$avg.width                                     # average silhouette width
plot(sil)                                                  # negative bars = badly assigned units

gap <- clusGap(X, FUNcluster = kmeans, nstart = 25,
               K.max = 10, B = 100)                        # << max k, number of bootstrap reference sets
print(gap, method = "Tibs2001SEmax")                       # suggested k
plot(gap)

# stability: recluster bootstrap samples, Jaccard similarity per cluster
library(fpc)
cb <- clusterboot(X, B = 100, clustermethod = kmeansCBI,
                  krange = 3, seed = 42, count = FALSE)    # << k
cb$bootmean                                                # one value per cluster
```

</details>

[↑ top](#dimension-reduction-and-clustering)
