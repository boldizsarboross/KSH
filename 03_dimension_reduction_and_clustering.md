# Dimension reduction and clustering

[← Back to index](README.md)

PCA summarises total variance; factor analysis models only the shared variance behind a latent construct. These methods have no y: they work on the x variables only.

| Method | Use |
| --- | --- |
| [PCA](#pca) | compress correlated variables into fewer uncorrelated components |
| [Factor analysis](#factor-analysis) | find latent factors behind observed variables |
| [k-means clustering](#k-means-clustering) | split units into k groups |
| [Hierarchical clustering (Ward)](#hierarchical-clustering-ward) | nested grouping shown as a dendrogram |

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
