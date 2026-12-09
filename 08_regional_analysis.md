# Regional analysis

[← Back to index](README.md)

Needs a boundary file (shapefile or GeoPackage) joined to df by region code (`id`). Everything below works on the joined `map` object. With 20 counties use the permutation versions; districts (járások) give far more units.

| Method | Use |
| --- | --- |
| [Spatial weights matrix](#spatial-weights-matrix) | define who is whose neighbour: queen contiguity, row-standardised |
| [Global Moran's I](#global-morans-i) | is y spatially clustered across the whole map |
| [Moran scatterplot](#moran-scatterplot) | see global Moran's I and spot the units that drive it |
| [Local Moran (LISA)](#local-moran-lisa) | find local hot spots, cold spots and spatial outliers |
| [Moran's I on OLS residuals](#morans-i-on-ols-residuals) | regression diagnostic: does the model leave a spatial pattern |
| [SLX regression](#slx-regression) | effect of the neighbours' x on own y, estimated with plain OLS |

### Spatial weights matrix

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| define who is whose neighbour: queen contiguity, row-standardised | – | map polygons match the data rows; check units with no neighbours (islands) | queen = shares a border or a corner; row-standardised W: each row sums to 1, so W·x = average of the neighbours |

<details>
<summary><b>R skeleton</b></summary>

```r
library(sf); library(spdep)
map <- st_read("hu_regions.shp")                           # << boundary file (e.g. Eurostat GISCO NUTS3, districts)
map <- merge(map, df, by.x = "NUTS_ID", by.y = "id")       # << join keys: map ID column, data ID column

nb <- poly2nb(map, queen = TRUE)                           # queen contiguity; queen = FALSE -> rook (border only)
summary(nb)                                                # average neighbours; units with none are flagged
lw <- nb2listw(nb, style = "W", zero.policy = TRUE)        # row-standardised weights

plot(st_geometry(map), border = "grey")
plot(nb, st_coordinates(st_centroid(st_geometry(map))), add = TRUE, col = "red")
```

</details>

[↑ top](#regional-analysis)

### Global Moran's I

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| is y spatially clustered across the whole map | no spatial autocorrelation (I = −1/(n−1)) | weights matrix defined; permutation version for small n (e.g. 20 counties) | I > 0 and significant = similar values sit next to each other; I < 0 = checkerboard pattern |

<details>
<summary><b>R skeleton</b></summary>

```r
# map, lw from Spatial weights matrix
moran.test(map$y, lw, zero.policy = TRUE)                  # z-test (randomisation)
moran.mc(map$y, lw, nsim = 999, zero.policy = TRUE)        # permutation test, better for small n
```

</details>

[↑ top](#regional-analysis)

### Moran scatterplot

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| see global Moran's I and spot the units that drive it | – | as Moran's I | slope = Moran's I; x axis = own standardised value, y axis = neighbours' average; quadrants HH, LL (clusters), HL, LH (outliers) |

<details>
<summary><b>R skeleton</b></summary>

```r
moran.plot(as.numeric(scale(map$y)), lw, zero.policy = TRUE,
           labels = map$NAME_LATN,                         # << unit name column
           xlab = "y (standardised)", ylab = "neighbours' average of y")
```

</details>

[↑ top](#regional-analysis)

### Local Moran (LISA)

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| find local hot spots, cold spots and spatial outliers | no local autocorrelation around unit i | many local tests at once: use a stricter level or adjust p-values | HH = hot spot, LL = cold spot, HL / LH = spatial outlier; only significant units get a label |

<details>
<summary><b>R skeleton</b></summary>

```r
loc <- localmoran(map$y, lw, zero.policy = TRUE)
z   <- as.numeric(scale(map$y))
wz  <- lag.listw(lw, z, zero.policy = TRUE)
p   <- loc[, 5]                                            # p-values
# p <- p.adjust(p, method = "holm")                        # stricter: adjust for multiple tests

map$quad <- ifelse(z > 0 & wz > 0, "HH",
            ifelse(z < 0 & wz < 0, "LL",
            ifelse(z > 0 & wz < 0, "HL", "LH")))
map$quad[p > 0.05] <- "not significant"                    # << significance level
table(map$quad)
plot(map["quad"], key.pos = 1)                            # map of the quadrants
```

</details>

[↑ top](#regional-analysis)

### Moran's I on OLS residuals

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| regression diagnostic: does the model leave a spatial pattern | residuals not spatially autocorrelated | OLS fitted on the same units as the weights matrix | reject → missing spatial effect; standard errors too small: add regional dummies, SLX terms or a spatial model |

<details>
<summary><b>R skeleton</b></summary>

```r
fit <- lm(y ~ x1 + x2, data = map)                         # << your model, on the map data
lm.morantest(fit, lw, zero.policy = TRUE)
```

</details>

[↑ top](#regional-analysis)

### SLX regression

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| effect of the neighbours' x on own y, estimated with plain OLS | β of W·x = 0 (t-test) | row-standardised W; usual OLS assumptions; exogenous x | β of W·x = spillover: change in y when the neighbours' average x rises by 1 |

<details>
<summary><b>R skeleton</b></summary>

```r
map$W_x1 <- lag.listw(lw, map$x1, zero.policy = TRUE)      # neighbours' average x1
map$W_x2 <- lag.listw(lw, map$x2, zero.policy = TRUE)
fit_slx <- lm(y ~ x1 + x2 + W_x1 + W_x2, data = map)
summary(fit_slx)
lm.morantest(fit_slx, lw, zero.policy = TRUE)              # residual check after adding spillovers
```

</details>

[↑ top](#regional-analysis)
