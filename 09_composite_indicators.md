# Composite indicators

[← Back to index](README.md)

Order of work: pick indicators → fix direction → normalise → weight → aggregate → test robustness of the ranking.

| Method | Use |
| --- | --- |
| [Normalisation (min-max vs z-score)](#normalisation-min-max-vs-z-score) | bring indicators in different units onto one scale before combining |
| [Weighting and aggregation](#weighting-and-aggregation) | combine normalised indicators into one index and rank the units |

### Normalisation (min-max vs z-score)

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| bring indicators in different units onto one scale before combining | – | every indicator pointing the same way (higher = better) before normalising | min-max: 0 to 1, keeps ranks, sensitive to outliers; z-score: mean 0, SD 1, outliers keep their weight |

<details>
<summary><b>R skeleton</b></summary>

```r
ind <- df[, c("x1", "x2", "x3")]                           # << indicators, one row per unit
ind$x3 <- -ind$x3                                          # << flip indicators where higher = worse

minmax <- as.data.frame(lapply(ind, function(v) (v - min(v)) / (max(v) - min(v))))
zscore <- as.data.frame(scale(ind))
summary(minmax)
summary(zscore)
```

</details>

[↑ top](#composite-indicators)

### Weighting and aggregation

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| combine normalised indicators into one index and rank the units | – | normalised indicators, same direction; weights sum to 1 | arithmetic = full compensation (a strong indicator offsets a weak one); geometric = partial compensation, needs values > 0; check that rankings survive other weights |

<details>
<summary><b>R skeleton</b></summary>

```r
# minmax from Normalisation
w <- c(x1 = 0.4, x2 = 0.3, x3 = 0.3)                       # << weights, sum to 1
M <- as.matrix(minmax[, names(w)])
df$ci_arith <- as.numeric(M %*% w)                         # arithmetic (linear) aggregation
df$ci_geom  <- as.numeric(exp(log(M + 0.01) %*% w))        # geometric; +0.01 avoids log(0)
df$rank     <- rank(-df$ci_arith)                          # 1 = best

# robustness: equal weights vs PCA-based weights
w_eq  <- rep(1 / ncol(M), ncol(M))
ld    <- abs(prcomp(M, scale. = TRUE)$rotation[, 1])
w_pca <- ld / sum(ld)
cor(rank(-M %*% w_eq), rank(-M %*% w_pca), method = "spearman")   # near 1 = ranking is robust
```

</details>

[↑ top](#composite-indicators)
