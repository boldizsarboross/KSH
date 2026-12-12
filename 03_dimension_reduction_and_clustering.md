# Dimension reduction and clustering

[← Back to index](README.md)

PCA summarises total variance; factor analysis models only the shared variance behind a latent construct. These methods have no y: they work on the x variables only.

| Method | Use |
| --- | --- |
| [PCA](#pca) | compress correlated variables into fewer uncorrelated components |
| [Factor analysis](#factor-analysis) | find latent factors behind observed variables |
| [Choosing clustering variables](#choosing-clustering-variables) | decide which variables the clusters are built on |
| [Standardising before clustering](#standardising-before-clustering) | stop variables with big units from dominating the distances |
| [k-means clustering](#k-means-clustering) | split units into k groups |
| [Hierarchical clustering (Ward)](#hierarchical-clustering-ward) | nested grouping shown as a dendrogram |
| [Silhouette, GAP statistic and bootstrap stability](#silhouette-gap-statistic-and-bootstrap-stability) | choose k and check that clusters are real and stable |
| [Choosing k: bootstrap stability plot (Ward + k-means)](#choosing-k-bootstrap-stability-plot-ward--k-means) | choose the number of clusters by stability; Ward clusters refined with k-means |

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

### Choosing clustering variables

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| decide which variables the clusters are built on | – | variables chosen from the research question, never at random | the clusters can only show differences in the variables you put in; justify each variable in one sentence |

<details>
<summary><b>Good to know</b></summary>

1. **Start from the question.** Decide what kind of "type" you want (economic structure, labour market, demography) and pick variables that measure exactly that. Be able to justify each one in a sentence.
2. **Don't cluster on what you'll explain later.** If you plan to show that the types differ in earnings, earnings can't be a clustering variable. That's circular.
3. **Use rates and per-capita figures, not totals.** Totals mostly measure size, so Budapest and Pest would form their own cluster just for being big.
4. **Avoid redundant variables.** Two variables correlated above about 0.8 count the same dimension twice. Drop one, or cluster on PCA scores instead.
5. **Few variables for few units.** With 20 counties, 3–5 variables. More just adds noise and makes the clusters unstable.
6. **Handle skew first.** Log strongly skewed variables before standardising, so outliers don't dominate the distances.
7. **Check afterwards.**
    - Compare each variable across the clusters (an ANOVA, or just the cluster means). A variable that doesn't differ between clusters isn't contributing.
    - Drop one variable at a time and see whether the clusters stay the same.
    - If the clusters change completely when one variable goes, that variable is driving the result, and you should say so.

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

### Choosing k: bootstrap stability plot (Ward + k-means)

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| choose the number of clusters by stability; Ward clusters refined with k-means | – | standardised data; the bootstrap uses the same method as the final clustering; B ≥ 100 | pick the k where every cluster has Jaccard ≥ 0.75; no stable k = weak structure, say so; Ward vs final table shows the units k-means moved; silhouette should not drop |

<details>
<summary><b>R skeleton</b></summary>

```r
# ==== How many clusters? Bootstrap stability (Jaccard) plot ====
library(fpc); library(cluster); library(ggplot2)

##############################################################################################
######################           INPUTS: CHANGE ONLY THIS BLOCK           ####################
##############################################################################################
vars      <- c("x1", "x2", "x3")   ###### clustering variables (columns of df)
ks        <- 2:6                   ###### candidate numbers of clusters
method    <- "ward_km"             ###### "ward_km" (Ward, then k-means from the Ward centres), "kmeans" or "ward"
B         <- 200                   ###### bootstrap redraws per k (100 quick, 200 for the final plot)
threshold <- 0.75                  ###### Jaccard line: above = stable cluster
unit_name <- "regions"             ###### what one row is (for the subtitle / legend)
chosen_k  <- NULL                  ###### NULL = automatic (all clusters >= threshold), or force e.g. 4
out_png   <- "cluster_stability.png"   ###### NULL = don't save
##############################################################################################
##############################  NOTHING TO CHANGE BELOW THIS LINE  ###########################
##############################################################################################

X <- scale(df[complete.cases(df[, vars]), vars])          # standardised, complete rows only

# Ward, then k-means started from the Ward cluster centres (k-means only polishes the Ward solution)
ward_km <- function(data, k) {
  data <- as.matrix(data)
  g0 <- cutree(hclust(dist(data), method = "ward.D2"), k = k)
  centres <- do.call(rbind, lapply(split(as.data.frame(data), g0), colMeans))
  tryCatch(kmeans(data, centers = centres)$cluster, error = function(e) g0)   # empty cluster -> keep Ward
}
# same thing in the format clusterboot needs
wardkmCBI <- function(data, k, ...) {
  part <- ward_km(data, k)
  list(result = part, nc = k, clusterlist = lapply(seq_len(k), function(i) part == i),
       partition = part, clustermethod = "Ward + k-means")
}

res <- do.call(rbind, lapply(ks, function(k) {
  cb <- switch(method,
    ward_km = clusterboot(X, B = B, clustermethod = wardkmCBI, k = k, seed = 42, count = FALSE),
    kmeans  = clusterboot(X, B = B, clustermethod = kmeansCBI, krange = k, runs = 25,
                          seed = 42, count = FALSE),
    ward    = clusterboot(X, B = B, clustermethod = hclustCBI, method = "ward.D2", k = k,
                          seed = 42, count = FALSE))
  data.frame(k = k, cluster = seq_len(k), jaccard = cb$bootmean,
             size = as.numeric(table(factor(cb$partition, levels = seq_len(k)))),
             silhouette = mean(silhouette(cb$partition, dist(X))[, 3]))
}))

# summary per k: weakest cluster decides
by_k <- aggregate(cbind(min_jaccard = jaccard, silhouette) ~ k, data = res, FUN = min)
by_k$all_stable <- by_k$min_jaccard >= threshold
print(by_k, row.names = FALSE)

if (is.null(chosen_k)) {
  ok <- by_k[by_k$all_stable, ]
  chosen_k <- if (nrow(ok)) ok$k[which.max(ok$min_jaccard)] else NA
  if (is.na(chosen_k)) message("No k has all clusters above ", threshold, ": structure is weak, say so.")
}
res$chosen <- res$k == chosen_k

p <- ggplot(res, aes(x = k, y = jaccard)) +
  annotate("rect", xmin = -Inf, xmax = Inf, ymin = threshold, ymax = 1,
           fill = "#4CAF50", alpha = 0.08) +
  annotate("text", x = max(ks) + 0.3, y = 1.025, label = "stable", colour = "#2E7D32", size = 3.5, hjust = 1) +
  geom_hline(yintercept = threshold, linetype = "dashed", colour = "#4CAF50") +
  geom_point(aes(size = size, colour = chosen), alpha = 0.85) +
  scale_colour_manual(values = c(`FALSE` = "#4D4D4D", `TRUE` = "#C0392B"), guide = "none") +
  scale_size_area(max_size = 9, name = paste0(tools::toTitleCase(unit_name), "\nin group")) +
  scale_x_continuous(breaks = ks) +
  coord_cartesian(ylim = c(min(0.4, min(res$jaccard) - 0.05), 1.04)) +
  labs(x = "Number of types k", y = "Jaccard (one dot = one group)",
       title = "How many types? Stability decides",
       subtitle = paste0(nrow(X), " ", unit_name, ", ", B, " bootstrap redraws per k",
                         if (!is.na(chosen_k)) paste0("; chosen k = ", chosen_k) else "")) +
  theme_minimal(base_size = 12) +
  theme(plot.title = element_text(face = "bold", colour = "#0B2A4A"),
        panel.grid.minor = element_blank())
print(p)
if (!is.null(out_png)) ggsave(out_png, p, width = 7, height = 4.5, dpi = 300, bg = "white")

# ---- final clusters at the chosen k ----
k_final <- if (is.na(chosen_k)) 3 else chosen_k            # set by hand if no k was stable
ward    <- cutree(hclust(dist(X), method = "ward.D2"), k = k_final)
final   <- ward_km(X, k_final)
table(Ward = ward, Final = final)                          # off-diagonal = units k-means moved
sum(ward != final)                                         # number of units moved (labels match: k-means starts from Ward)
mean(silhouette(ward, dist(X))[, 3]); mean(silhouette(final, dist(X))[, 3])   # k-means step should not lower it

df_cl <- df[complete.cases(df[, vars]), ]
df_cl$cluster <- final
aggregate(df_cl[, vars], by = list(cluster = df_cl$cluster), FUN = mean)   # cluster profiles, original units
table(df_cl$cluster)
```

</details>

[↑ top](#dimension-reduction-and-clustering)
