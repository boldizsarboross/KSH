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
# PCA

# ==== PCA: checks, variance plot, which columns make up each PC ====

##############################################################################################
cols  <- 2:131        ###### columns to use: positions (2:131) or names (c("a", "b"))
n_pc  <- 22           ###### how many PCs to plot and decompose
top_m <- 10           ###### how many columns to list per PC (largest loadings)
##############################################################################################

X <- df[, cols, drop = FALSE]

# ---- 1. find and drop problematic columns (these are what make prcomp fail) ----
not_num <- names(X)[!vapply(X, is.numeric, logical(1))]
if (length(not_num)) message("Dropped, not numeric: ", paste(not_num, collapse = ", "))
X <- X[, setdiff(names(X), not_num), drop = FALSE]

has_na <- names(X)[vapply(X, function(v) any(!is.finite(v)), logical(1))]
if (length(has_na)) message("Columns with NA / Inf (rows with them are dropped): ", paste(has_na, collapse = ", "))
X <- X[apply(X, 1, function(r) all(is.finite(r))), , drop = FALSE]
message("Rows used: ", nrow(X), " of ", nrow(df))

constant <- names(X)[vapply(X, function(v) !isTRUE(sd(v) > 0), logical(1))]
if (length(constant)) message("Dropped, constant (zero variance): ", paste(constant, collapse = ", "))
X <- X[, setdiff(names(X), constant), drop = FALSE]

# ---- 2. PCA ----
pca  <- prcomp(X, center = TRUE, scale. = TRUE)
n_pc <- min(n_pc, length(pca$sdev))
ve   <- 100 * pca$sdev^2 / sum(pca$sdev^2)              # % of total variance per PC

barplot(ve[1:n_pc], names.arg = paste0("PC", 1:n_pc), col = "#1C75BC", border = NA,
        ylim = c(0, max(ve) * 1.1), las = 2,
        xlab = "", ylab = "Magyarazott variancia (%)")

round(data.frame(variance_pct = ve, cumulative_pct = cumsum(ve), eigenvalue = pca$sdev^2)[1:n_pc, ], 2)

# ---- 3. which columns make up each PC (largest absolute loadings) ----
L <- pca$rotation[, 1:n_pc, drop = FALSE]
for (j in 1:n_pc) {
  o <- order(-abs(L[, j]))[1:min(top_m, nrow(L))]
  cat("\n", colnames(L)[j], " (", round(ve[j], 1), "% of variance)\n", sep = "")
  print(round(L[o, j], 2))
}

# each column -> the PC it loads on most
best <- apply(abs(L), 1, which.max)
main_pc <- data.frame(column = rownames(L), main_pc = colnames(L)[best],
                      loading = round(L[cbind(seq_len(nrow(L)), best)], 2))
main_pc[order(best, -abs(main_pc$loading)), ]

# ---- 4. plot: which columns make up each PC (one plot per PC) ----
plot_pcs <- 1:4                                            ###### which PCs to plot
for (j in plot_pcs[plot_pcs <= n_pc]) {
  o <- order(abs(L[, j]))                                  # smallest first -> largest ends on top
  o <- tail(o, min(top_m, nrow(L)))
  old <- par(mar = c(4, max(4, 0.5 * max(nchar(rownames(L)[o]))), 3, 1))
  barplot(L[o, j], horiz = TRUE, las = 1, border = NA,
          col = ifelse(L[o, j] > 0, "#1C75BC", "#C0392B"),
          main = paste0("PC", j, " (", round(ve[j], 1), "% variancia)"),
          xlab = "Toltes", xlim = c(-1, 1) * max(abs(L[o, j])) * 1.05)
  abline(v = 0, col = "grey40")
  par(old)
}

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
# ==== How many clusters? Bootstrap stability (Jaccard) plot + dendrogram + profile table ====
library(fpc); library(cluster); library(ggplot2)

##############################################################################################
######################           INPUTS: CHANGE ONLY THIS BLOCK           ####################
##############################################################################################
vars          <- c("x1", "x2", "x3")   ###### clustering variables (columns of df)
ks            <- 2:6                   ###### candidate numbers of clusters
method        <- "ward_km"             ###### "ward_km" (Ward, then k-means from the Ward centres), "kmeans" or "ward"
B             <- 200                   ###### bootstrap redraws per k (100 quick, 200 for the final plot)
threshold     <- 0.75                  ###### Jaccard line: above = stable cluster
unit_name     <- "regio"             ###### what one row is (for the subtitle / legend)
chosen_k      <- NULL                  ###### NULL = automatic (all clusters >= threshold), or force e.g. 4
out_png       <- "cluster_stability.png"   ###### NULL = don't save
# -- dendrogram --
dend_labels   <- NULL                  ###### column of df for leaf labels, e.g. "county"; NULL = row numbers
max_labels    <- 80                    ###### above this many units the leaf labels are hidden (unreadable anyway)
out_dend      <- "dendrogram.png"      ###### NULL = don't save
# -- profile table --
prof_vars     <- vars                  ###### columns of the profile table (defaults to the clustering variables)
var_labels    <- NULL                  ###### display names, e.g. c(x1 = "Income\n(th HUF)"); NULL = column names
cluster_names <- NULL                  ###### names in cluster order, e.g. c("Suburbs", "Resorts", ...); NULL = C1, C2, ...
cell_stat     <- "median"              ###### "median" (robust, recommended for skewed data) or "mean"
digits        <- 1                     ###### decimals in the cells
prof_title    <- "Mi kulonbozteti meg a tipusokat"
out_profile   <- "cluster_profile_table.png"   ###### NULL = don't save
##############################################################################################
##############################  NOTHING TO CHANGE BELOW THIS LINE  ###########################
##############################################################################################

keep <- complete.cases(df[, vars])
X    <- scale(df[keep, vars])                                  # standardised, complete rows only
if (sum(!keep)) message(sum(!keep), " rows dropped for missing values in vars: check that is intended.")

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
  annotate("text", x = max(ks) + 0.3, y = 1.025, label = "stabil", colour = "#2E7D32", size = 3.5, hjust = 1) +
  geom_hline(yintercept = threshold, linetype = "dashed", colour = "#4CAF50") +
  geom_point(aes(size = size, colour = chosen), alpha = 0.85) +
  scale_colour_manual(values = c(`FALSE` = "#4D4D4D", `TRUE` = "#C0392B"), guide = "none") +
  scale_size_area(max_size = 9, name = paste0(tools::toTitleCase(unit_name), "\na csoportban")) +
  scale_x_continuous(breaks = ks) +
  coord_cartesian(ylim = c(min(0.4, min(res$jaccard) - 0.05), 1.04)) +
  labs(x = "Tipusok szama (k)", y = "Jaccard (egy pont = egy csoport)",
       title = "Hany tipus? A stabilitas dont",
       subtitle = paste0(nrow(X), " ", unit_name, ", ", B, " bootstrap ujramintavetel k-nkent",
                         if (!is.na(chosen_k)) paste0("; valasztott k = ", chosen_k) else "")) +
  theme_minimal(base_size = 12) +
  theme(plot.title = element_text(face = "bold", colour = "#0B2A4A"),
        panel.grid.minor = element_blank())
print(p)
if (!is.null(out_png)) ggsave(out_png, p, width = 7, height = 4.5, dpi = 300, bg = "white")

# ---- final clusters at the chosen k ----
k_final <- if (is.na(chosen_k)) 3 else chosen_k            # set by hand if no k was stable
hc      <- hclust(dist(X), method = "ward.D2")
ward    <- cutree(hc, k = k_final)
final   <- ward_km(X, k_final)
table(Ward = ward, Final = final)                          # off-diagonal = units k-means moved
sum(ward != final)                                         # number of units moved (labels match: k-means starts from Ward)
mean(silhouette(ward, dist(X))[, 3]); mean(silhouette(final, dist(X))[, 3])   # k-means step should not lower it

# ---- dendrogram of the Ward tree, cut at k_final ----
leaf  <- if (is.null(dend_labels)) as.character(which(keep)) else as.character(df[keep, dend_labels])
show  <- nrow(X) <= max_labels
cut_h <- mean(rev(hc$height)[c(k_final - 1, k_final)])     # height between the k_final and k_final+1 solutions
draw_dend <- function() {
  par(mar = c(if (show) 7 else 2, 4, 4, 1))
  plot(hc, labels = if (show) leaf else FALSE, hang = -1, cex = 0.6,
       main = paste0("Ward-dendrogram: ", nrow(X), " ", unit_name, ", vagas k = ", k_final),
       sub = "", xlab = "", ylab = "Osszevonasi magassag (Ward-tavolsag)")
  rect.hclust(hc, k = k_final, border = hcl.colors(k_final, "Dark 3"))
  abline(h = cut_h, lty = 2, col = "#C0392B")
  jumps <- rev(diff(sort(hc$height)))[1:min(6, length(hc$height) - 1)]   # big gap = a natural place to cut
  mtext(paste0("Magassagkulonbseg felosztaskor ", paste0(seq_along(jumps), "\u2192", seq_along(jumps) + 1, ": ",
               round(jumps, 1), collapse = ",  ")), side = 3, line = 0.3, cex = 0.75)
}
draw_dend()
if (!is.null(out_dend)) { png(out_dend, width = 2400, height = 1400, res = 200); draw_dend(); dev.off() }

df_cl <- df[keep, ]
df_cl$cluster <- final
aggregate(df_cl[, vars], by = list(cluster = df_cl$cluster), FUN = mean)   # cluster profiles, original units
table(df_cl$cluster)

# ---- profile table: real numbers in the cells, colour = compared with the average ----
f   <- if (cell_stat == "median") median else mean
cl  <- df_cl$cluster
ids <- sort(unique(cl))
lab_cl <- if (is.null(cluster_names)) paste0("C", ids) else cluster_names
lab_cl <- paste0(lab_cl, "\n(n = ", as.numeric(table(cl)[as.character(ids)]), ")")
lab_v  <- setNames(prof_vars, prof_vars); if (!is.null(var_labels)) lab_v[names(var_labels)] <- var_labels

signed <- prof_vars[sapply(prof_vars, function(v)                # ratio makes no sense: negative values or an average of 0
  min(df_cl[[v]], na.rm = TRUE) < 0 || f(df_cl[[v]], na.rm = TRUE) <= 0)]
cells <- do.call(rbind, lapply(prof_vars, function(v) {
  x <- df_cl[[v]]; avg <- f(x, na.rm = TRUE); s <- sd(x, na.rm = TRUE)
  do.call(rbind, lapply(seq_along(ids), function(i) {
    val <- f(x[cl == ids[i]], na.rm = TRUE)
    col <- if (v %in% signed) (val - avg) / s / 1.5 else log2(val / avg)   # 1.5 SD is drawn like "double"
    data.frame(cluster = lab_cl[i], variable = lab_v[[v]], value = val, colour = col)
  }))
}))
cells$cluster  <- factor(cells$cluster, levels = rev(lab_cl))
cells$variable <- factor(cells$variable, levels = unname(lab_v))
cells$txt <- formatC(cells$value, format = "f", digits = digits, big.mark = " ")

cap <- paste0("Cella: a tipus ", if (cell_stat == "median") "median" else "atlag", " erteke. Szin: az osszes egyseg ", if (cell_stat == "median") "median" else "atlag",
              " ertekehez kepest (log skala: a fele es a duplaja egyforman messze van a feherbol).",
              if (length(signed)) paste0("\nSzorasban szinezve (\u00b11,5 szoras = teljes szin), mert az arany ertelmetlen ezeknel: ",
                                         paste(gsub("\n", " ", lab_v[signed]), collapse = ", "), ".") else "")
pt <- ggplot(cells, aes(variable, cluster, fill = colour)) +
  geom_tile(colour = "white", linewidth = 1.2) +
  geom_text(aes(label = txt), size = 3.6) +
  scale_fill_gradient2(low = "#2166AC", mid = "white", high = "#B2182B", midpoint = 0, limits = c(-1, 1),
                       oob = scales::squish, breaks = c(-1, 0, 1), labels = c("fele", "atlag", "duplaja"),
                       name = "Az atlaghoz\nkepest") +
  scale_x_discrete(position = "top") +
  labs(x = NULL, y = NULL, title = prof_title, caption = cap) +
  theme_minimal(base_size = 12) +
  theme(panel.grid = element_blank(), axis.text.x.top = element_text(lineheight = 0.9),
        axis.text.y = element_text(hjust = 1, lineheight = 0.9),
        plot.title = element_text(face = "bold", colour = "#1F3A5F", size = 16),
        plot.caption = element_text(hjust = 0.5, colour = "grey40"), plot.title.position = "plot")
print(pt)
if (!is.null(out_profile)) ggsave(out_profile, pt, width = max(7, 1.15 * length(prof_vars) + 3),
                                  height = 0.7 * length(ids) + 2.4, dpi = 300, bg = "white")
```

</details>

[↑ top](#dimension-reduction-and-clustering)
