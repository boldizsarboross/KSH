# Regional analysis

[← Back to index](README.md)

Input: a csv or Excel table, one row per unit (settlement, district, county, NUTS region), with **lat/lon or EOV coordinates**. No boundary file is needed: neighbours are the k nearest units. One script runs everything below and prints the interpretation. If you get a boundary file instead, see [Boundary file instead of coordinates](#boundary-file-instead-of-coordinates).

| Method | Use |
| --- | --- |
| [Full script](#full-script) | Moran's I, permutation test, scatterplot, LISA, residual check and SLX from one input block |
| [Spatial weights: k nearest neighbours](#spatial-weights-k-nearest-neighbours) | define who is whose neighbour from coordinates only |
| [Global Moran's I](#global-morans-i) | is y spatially clustered across the whole map |
| [Permutation test](#permutation-test) | p-value from reshuffling the values across locations (the simulated histogram) |
| [Moran scatterplot](#moran-scatterplot) | see global Moran's I and the units that drive it |
| [Local Moran (LISA)](#local-moran-lisa) | find hot spots, cold spots and spatial outliers |
| [Sensitivity to k](#sensitivity-to-k) | does the conclusion survive a different neighbour definition |
| [Moran's I on OLS residuals](#morans-i-on-ols-residuals) | regression diagnostic: does the model leave a spatial pattern |
| [SLX regression](#slx-regression) | effect of the neighbours' x on own y, estimated with plain OLS |
| [Boundary file instead of coordinates](#boundary-file-instead-of-coordinates) | queen contiguity from polygons |

The worked examples use simulated data: 1,500 settlements inside a rough outline of Hungary, y = average income (tested as log income), x = share of graduates (felsofoku). Income was built to be high in the west and around Budapest, low in the south and north-east, with two planted outliers.

### Full script

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| whole analysis from one input block | no spatial autocorrelation | `df` loaded; y is a rate or share, not a count; one row per unit | the script prints the tests, then an INTERPRETATION block you can read out almost word for word |

<details>
<summary><b>R skeleton</b></summary>

```r
############################## INPUTS ##############################
# expects the data already loaded as `df`, one row per unit (settlement, district, county, NUTS region)
y_col      <- "y"           # variable to test: a rate / per-capita / share, NOT a raw count
coord_cols <- NULL          # c(<lon or EOV easting>, <lat or EOV northing>); NULL = auto-detect
label_col  <- NULL          # unit name column for labels (e.g. "telepules"); NULL = row numbers
k          <- NULL          # neighbours per unit; NULL = auto (3 if n < 30, 4 if n < 100, else 6)
nsim       <- 999           # permutations for the simulated tests
alpha      <- 0.05          # LISA significance level
p_adjust   <- "fdr"         # LISA multiple testing: "none", "fdr", "holm"
log_y      <- FALSE         # TRUE = test log(y) (skewed, strictly positive y)
model_x    <- character()   # x columns for OLS residual check + SLX; character() = skip
drop_far   <- FALSE         # TRUE = drop isolated far-away units (overseas regions, typos in coordinates)
out_dir    <- NULL          # folder for PNGs + results csv; NULL = only show on screen
seed       <- 1
####################################################################

stopifnot(is.data.frame(df)); df <- as.data.frame(df)          # read_excel gives a tibble
set.seed(seed)
to_num <- function(v) {
  if (is.numeric(v)) return(v)
  s <- trimws(as.character(v)); s[s == ""] <- NA
  s <- tryCatch(gsub("[[:space:] ]", "", s), error = function(e) gsub("[[:space:]]", "", s, useBytes = TRUE))
  suppressWarnings(as.numeric(gsub(",", ".", s)))
}
if (!y_col %in% names(df)) stop("y_col '", y_col, "' not in data")

# ---- 1. find the coordinate columns ----
if (is.null(coord_cols)) {
  nm <- tolower(iconv(names(df), to = "ASCII//TRANSLIT")); nm[is.na(nm)] <- ""
  h  <- function(p) { w <- which(grepl(p, nm)); if (length(w)) w[1] else NA }
  lon <- h("^(lon|long|lng|longitude|hossz|x_?wgs|wgs_?x)"); lat <- h("^(lat|latitude|szel|y_?wgs|wgs_?y)")
  eov <- which(grepl("eov", nm))
  if (!is.na(lon) && !is.na(lat)) coord_cols <- names(df)[c(lon, lat)]
  else if (length(eov) >= 2)      coord_cols <- names(df)[eov[1:2]]
  else if (all(c("x", "y") %in% nm) && y_col != names(df)[match("y", nm)]) coord_cols <- names(df)[match(c("x", "y"), nm)]
  else {                                                        # scan numeric columns by value range
    num <- names(df)[sapply(df, function(v) mean(!is.na(to_num(v))) > 0.9)]
    rng <- lapply(num, function(v) range(to_num(df[[v]]), na.rm = TRUE))
    inr <- function(r, lo, hi) r[1] >= lo && r[2] <= hi
    for (a in seq_along(num)) for (b in seq_along(num)) if (a != b && is.null(coord_cols)) {
      if ((inr(rng[[a]], -25, 45) && inr(rng[[b]], 34, 72)) ||
          (inr(rng[[a]], 400000, 950000) && inr(rng[[b]], 20000, 400000))) coord_cols <- num[c(a, b)]
    }
  }
  if (is.null(coord_cols)) stop("no coordinate columns found: set coord_cols = c(\"<lon/easting>\", \"<lat/northing>\")")
  message("coordinates: ", paste(coord_cols, collapse = " , "), " (auto). Set coord_cols if wrong.")
}
miss <- setdiff(c(coord_cols, model_x, label_col), names(df)); if (length(miss)) stop("not in data: ", paste(miss, collapse = ", "))

# ---- 2. clean rows ----
d <- data.frame(cx = to_num(df[[coord_cols[1]]]), cy = to_num(df[[coord_cols[2]]]), y = to_num(df[[y_col]]),
                label = if (is.null(label_col)) as.character(seq_len(nrow(df))) else as.character(df[[label_col]]))
for (v in model_x) { xv <- to_num(df[[v]]); d[[make.names(v)]] <- if (mean(is.na(xv[!is.na(df[[v]])])) < 0.05) xv else factor(df[[v]]) }
xs <- make.names(model_x)
d$cx[d$cx == 0 & d$cy == 0] <- NA                              # 0/0 = missing coordinates coded as 0
n0 <- nrow(d); d <- d[complete.cases(d), , drop = FALSE]
if (nrow(d) < n0) message(n0 - nrow(d), " rows dropped (NA in y, coordinates or x)")
if (log_y) { if (any(d$y <= 0)) stop("log_y = TRUE but y has values <= 0"); d$y <- log(d$y) }
if (sd(d$y) == 0) stop("y is constant")

# ---- 3. lon/lat or projected (EOV / metres)? fix swapped columns ----
lonlat <- all(abs(d$cx) <= 180) && all(abs(d$cy) <= 180)
if (lonlat) {
  if (mean(d$cx) > mean(d$cy)) { d[c("cx", "cy")] <- d[c("cy", "cx")]; message("lon/lat looked swapped -> swapped (assumes Europe: lat > lon)") }
  if (any(abs(d$cy) > 90)) stop("latitude outside +-90: check coord_cols")
  crs_lab <- "lon/lat (WGS84), great-circle distances"
} else {
  eov_ok <- function(e, n) all(e > 400000 & e < 950000) && all(n > 20000 & n < 400000)
  if (!eov_ok(d$cx, d$cy) && eov_ok(d$cy, d$cx)) { d[c("cx", "cy")] <- d[c("cy", "cx")]; message("EOV X/Y swapped -> fixed (EOV Y = easting, EOV X = northing)") }
  crs_lab <- if (eov_ok(d$cx, d$cy)) "EOV (EPSG 23700), metres" else "projected metres (not EOV range: check the CRS)"
}
message("coordinate system: ", crs_lab)

# ---- 4. k nearest neighbours ----
n <- nrow(d)
if (n < 10) stop("n = ", n, ": too few units for Moran's I")
if (is.null(k)) k <- if (n < 30) 3 else if (n < 100) 4 else 6
k <- min(k, n - 1); kmax <- min(max(k, 12), n - 1)
hav <- function(lo1, la1, lo2, la2) { r <- pi / 180
  a <- sin((la2 - la1) * r / 2)^2 + cos(la1 * r) * cos(la2 * r) * sin((lo2 - lo1) * r / 2)^2
  2 * 6371 * asin(pmin(1, sqrt(a))) }                           # km
knn <- function(kk) {
  idx <- matrix(0L, n, kk); dk <- matrix(0, n, kk)
  for (i in seq_len(n)) {
    dd <- if (lonlat) hav(d$cx[i], d$cy[i], d$cx, d$cy) else sqrt((d$cx - d$cx[i])^2 + (d$cy - d$cy[i])^2) / 1000
    dd[i] <- Inf; o <- order(dd)[1:kk]; idx[i, ] <- o; dk[i, ] <- dd[o]
  }
  list(idx = idx, d = dk)
}
kn <- knn(kmax)
far_score <- rowMeans(kn$d[, 1:k, drop = FALSE])
far <- far_score > quantile(far_score, 0.75) + 3 * IQR(far_score)
if (any(far)) {
  message(sum(far), " isolated unit(s) (far from their neighbours): ", paste(head(d$label[far], 15), collapse = ", "))
  if (drop_far) {
    d <- d[!far, , drop = FALSE]; n <- nrow(d); kmax <- min(kmax, n - 1); k <- min(k, n - 1); kn <- knn(kmax)
    message("  -> dropped (drop_far = TRUE)")
  } else message("  -> kept; set drop_far = TRUE if they are overseas regions or coordinate errors")
}
if (any(duplicated(d[c("cx", "cy")]))) message(sum(duplicated(d[c("cx", "cy")])),
  " units share coordinates with another unit (e.g. Budapest districts with one point): they are neighbours at distance 0")
cat(sprintf("n = %d units | k = %d nearest neighbours | median distance to neighbours = %.1f km\n",
            n, k, median(kn$d[, 1:k])))

# ---- 5. Moran's I: statistic, randomisation z-test, permutation test ----
lag_w <- function(v, nbm) rowMeans(matrix(v[nbm], nrow = nrow(nbm)))   # row-standardised W: neighbour average
moran_stats <- function(v, nbm) {
  kk <- ncol(nbm); nn <- length(v); z <- v - mean(v)
  I  <- sum(z * lag_w(z, nbm)) / sum(z^2)
  i_ <- rep(seq_len(nn), kk); j_ <- as.vector(nbm)
  mutual <- ((j_ - 1) * nn + i_) %in% ((i_ - 1) * nn + j_)
  S0 <- nn; S1 <- sum(mutual) * (2 / kk)^2 / 2 + sum(!mutual) * (1 / kk)^2
  S2 <- sum((1 + tabulate(j_, nn) / kk)^2)
  b2 <- nn * sum(z^4) / sum(z^2)^2; EI <- -1 / (nn - 1)
  VI <- (nn * ((nn^2 - 3 * nn + 3) * S1 - nn * S2 + 3 * S0^2) - b2 * ((nn^2 - nn) * S1 - 2 * nn * S2 + 6 * S0^2)) /
        ((nn - 1) * (nn - 2) * (nn - 3) * S0^2) - EI^2
  zs <- (I - EI) / sqrt(VI)
  c(I = I, EI = EI, sd = sqrt(VI), z = zs, p_greater = pnorm(zs, lower.tail = FALSE), p_two = 2 * pnorm(-abs(zs)))
}
nb <- kn$idx[, 1:k, drop = FALSE]
ms <- moran_stats(d$y, nb)
zc <- d$y - mean(d$y)
sims <- replicate(nsim, { zp <- sample(zc); sum(zp * lag_w(zp, nb)) / sum(zp^2) })
p_perm_g <- (1 + sum(sims >= ms["I"])) / (nsim + 1)
p_perm_2 <- (1 + sum(abs(sims - mean(sims)) >= abs(ms["I"] - mean(sims)))) / (nsim + 1)

cat("\n==== GLOBAL MORAN'S I ====\n")
cat(sprintf("I = %.4f | E[I] under H0 = %.4f | z = %.2f | p (z-test, one-sided >) = %.3g\n",
            ms["I"], ms["EI"], ms["z"], ms["p_greater"]))
cat(sprintf("Permutation test (%d sims): p (one-sided >) = %.4f | p (two-sided) = %.4f | simulated I: mean %.4f, 95%% range [%.4f; %.4f]\n",
            nsim, p_perm_g, p_perm_2, mean(sims), quantile(sims, 0.025), quantile(sims, 0.975)))

# sensitivity to k
ks <- unique(pmin(c(4, 6, 8, 12), n - 1)); ks <- ks[ks <= kmax]
sens <- t(sapply(ks, function(kk) moran_stats(d$y, kn$idx[, 1:kk, drop = FALSE])[c("I", "z", "p_greater")]))
cat("\nSensitivity to k (same conclusion for every k = robust):\n"); print(data.frame(k = ks, round(sens, 4)), row.names = FALSE)

# ---- 6. LISA (local Moran) with conditional permutation ----
m2 <- mean(zc^2); lagz <- lag_w(zc, nb); Ii <- zc / m2 * lagz
p_loc <- numeric(n)
for (i in seq_len(n)) {
  oth <- zc[-i]
  draw <- if (n > 200) matrix(oth[sample.int(n - 1, nsim * k, replace = TRUE)], k)
          else sapply(seq_len(nsim), function(s) sample(oth, k))
  Isim <- zc[i] / m2 * colMeans(matrix(draw, nrow = k))
  p_loc[i] <- (1 + min(sum(Isim >= Ii[i]), sum(Isim <= Ii[i]))) / (nsim + 1)
}
p_adj <- p.adjust(p_loc, method = p_adjust)
quad <- ifelse(zc > 0 & lagz > 0, "HH", ifelse(zc < 0 & lagz < 0, "LL", ifelse(zc > 0, "HL", "LH")))
quad_sig <- ifelse(p_adj < alpha, quad, "ns")
res <- data.frame(label = d$label, cx = d$cx, cy = d$cy, y = d$y, z = zc / sd(d$y), lag_z = lagz / sd(d$y),
                  Ii = Ii, p = p_loc, p_adj = p_adj, quad = quad, lisa = quad_sig)
cat(sprintf("\n==== LISA (alpha = %.2f, %s-adjusted, %d sims) ====\n", alpha, p_adjust, nsim))
print(table(factor(quad_sig, c("HH", "LL", "HL", "LH", "ns"))))
top <- function(q) { r <- res[res$lisa == q, ]; r <- r[order(-abs(r$Ii)), ]; paste(head(r$label, 5), collapse = ", ") }
for (q in c("HH", "LL", "HL", "LH")) if (any(res$lisa == q)) cat(q, ":", top(q), "\n")

# ---- 7. OLS residuals + SLX (only if model_x given) ----
fit <- fit_slx <- NULL
if (length(xs)) {
  fit <- lm(reformulate(xs, "y"), data = d)
  e <- resid(fit); mr <- moran_stats(e, nb)
  es <- replicate(nsim, { ep <- sample(e); sum(ep * lag_w(ep, nb)) / sum(ep^2) })
  p_res <- (1 + sum(es >= mr["I"])) / (nsim + 1)
  cat("\n==== OLS RESIDUALS ====\n"); print(summary(fit)$coefficients, digits = 3)
  cat(sprintf("Moran's I of residuals = %.4f | permutation p (one-sided >) = %.4f\n", mr["I"], p_res))
  lw_ok <- requireNamespace("spdep", quietly = TRUE)
  if (lw_ok) {
    nbo <- lapply(seq_len(n), function(i) sort(unique(nb[i, ]))); class(nbo) <- "nb"
    attr(nbo, "region.id") <- as.character(seq_len(n))
    lt <- tryCatch(spdep::lm.morantest(fit, spdep::nb2listw(nbo, style = "W")), error = function(e) NULL)
    if (!is.null(lt)) cat(sprintf("spdep::lm.morantest (exact for OLS residuals): I = %.4f, p = %.3g\n", lt$estimate[1], lt$p.value))
  }
  numx <- xs[sapply(d[xs], is.numeric)]
  if (length(numx)) {
    for (v in numx) d[[paste0("W_", v)]] <- lag_w(d[[v]], nb)
    fit_slx <- lm(reformulate(c(xs, paste0("W_", numx)), "y"), data = d)
    ms2 <- moran_stats(resid(fit_slx), nb)
    cat("\n==== SLX: own x + neighbours' average x (W_x) ====\n"); print(summary(fit_slx)$coefficients, digits = 3)
    cat(sprintf("Moran's I of SLX residuals = %.4f (z-test p = %.3g)\n", ms2["I"], ms2["p_greater"]))
  }
}

# ---- 8. plots ----
if (!is.null(out_dir)) dir.create(out_dir, showWarnings = FALSE, recursive = TRUE)
fig <- function(file, draw) {
  if (!is.null(out_dir)) { png(file.path(out_dir, file), 1600, 1250, res = 200); draw(); dev.off() }
  draw()
}
asp <- if (lonlat) 1 / cos(mean(d$cy) * pi / 180) else 1
cex_pt <- if (n > 1500) 0.45 else if (n > 300) 0.7 else 1.1
xl <- if (lonlat) "longitude" else "easting (m)"; yl <- if (lonlat) "latitude" else "northing (m)"
ylab_v <- if (log_y) paste0("log(", y_col, ")") else y_col

fig("moran_map_y.png", function() {
  br <- unique(quantile(d$y, seq(0, 1, 0.2)))
  cl <- cut(d$y, br, include.lowest = TRUE)
  pal <- colorRampPalette(c("#E8F1F8", "#1C75BC", "#0B2A4A"))(nlevels(cl))
  par(mar = c(4, 4, 3, 1))
  plot(d$cx, d$cy, pch = 19, cex = cex_pt, col = pal[cl], asp = asp, xlab = xl, ylab = yl, las = 1,
       main = paste0(ylab_v, " by location (quintiles)"))
  legend("bottomright", legend = levels(cl), pch = 19, col = pal, bty = "n", cex = 0.75, title = ylab_v)
})

fig("moran_permutation.png", function() {
  par(mar = c(4, 4, 3, 1))
  h <- hist(sims, breaks = 40, plot = FALSE)
  plot(h, col = "#C9DDEF", border = "white", las = 1, xlim = range(c(sims, ms["I"])),
       main = sprintf("Permutation test: %d random reshuffles of %s", nsim, ylab_v),
       xlab = "Moran's I if values were placed at random", ylab = "number of simulations")
  abline(v = ms["EI"], lty = 2, col = "grey40")
  abline(v = ms["I"], col = "#C0392B", lwd = 2.5)
  legend("topright", bty = "n", cex = 0.8, lty = c(1, 2), lwd = c(2.5, 1), col = c("#C0392B", "grey40"),
         legend = c(sprintf("observed I = %.3f (p = %.3f)", ms["I"], p_perm_g), sprintf("E[I] under H0 = %.3f", ms["EI"])))
})

qcol <- c(HH = "#C0392B", LL = "#1C75BC", HL = "#F1A9A0", LH = "#9CC3E6", ns = "grey80")
fig("moran_scatterplot.png", function() {
  par(mar = c(4, 4, 3, 1))
  o <- order(res$lisa != "ns")                                   # significant points drawn on top
  plot(res$z[o], res$lag_z[o], pch = 19, cex = cex_pt, col = qcol[res$lisa[o]], las = 1,
       xlab = paste0(ylab_v, " (standardised)"), ylab = "neighbours' average (standardised)",
       main = sprintf("Moran scatterplot: slope = I = %.3f", ms["I"]))
  abline(h = 0, v = 0, col = "grey50", lty = 3); abline(0, ms["I"], col = "#0B2A4A", lwd = 2)
  lab <- head(order(-abs(res$Ii)), 5)
  text(res$z[lab], res$lag_z[lab], res$label[lab], pos = 4, cex = 0.65, col = "grey20")
  u <- par("usr")
  text(u[2], u[4], "HH", adj = c(1.2, 1.5), col = qcol["HH"], font = 2); text(u[1], u[3], "LL", adj = c(-0.3, -0.6), col = qcol["LL"], font = 2)
  text(u[2], u[3], "HL", adj = c(1.2, -0.6), col = "#D9786B", font = 2); text(u[1], u[4], "LH", adj = c(-0.3, 1.5), col = "#6FA3D1", font = 2)
})

fig("moran_lisa_map.png", function() {
  par(mar = c(4, 4, 3, 1))
  o <- order(res$lisa != "ns")
  plot(res$cx[o], res$cy[o], pch = 19, cex = cex_pt, col = qcol[res$lisa[o]], asp = asp, xlab = xl, ylab = yl, las = 1,
       main = sprintf("LISA clusters (p < %.2f, %s)", alpha, p_adjust))
  tb <- table(factor(res$lisa, names(qcol)))
  legend("bottomright", legend = sprintf("%s (%d)", c("HH hot spot", "LL cold spot", "HL outlier", "LH outlier", "not significant"), tb),
         pch = 19, col = qcol, bty = "n", cex = 0.75)
})

if (!is.null(fit)) fig("moran_residual_map.png", function() {
  e <- resid(fit); br <- unique(quantile(e, seq(0, 1, 0.2))); cl <- cut(e, br, include.lowest = TRUE)
  pal <- colorRampPalette(c("#1C75BC", "grey90", "#C0392B"))(nlevels(cl))
  par(mar = c(4, 4, 3, 1))
  plot(d$cx, d$cy, pch = 19, cex = cex_pt, col = pal[cl], asp = asp, xlab = xl, ylab = yl, las = 1,
       main = sprintf("OLS residuals (Moran's I = %.3f)", moran_stats(e, nb)["I"]))
  legend("bottomright", legend = levels(cl), pch = 19, col = pal, bty = "n", cex = 0.75, title = "residual")
})
if (!is.null(out_dir)) write.csv2(res, file.path(out_dir, "moran_lisa_results.csv"), row.names = FALSE)

# ---- 9. interpretation ----
cat("\n==== INTERPRETATION ====\n")
cat(sprintf("H0: no spatial autocorrelation - the values of %s are placed on the map at random (I = E[I] = %.4f).\n", ylab_v, ms["EI"]))
cat(sprintf("Neighbours: each unit's %d nearest units (%s), weights row-standardised (neighbour average).\n", k, crs_lab))
sig <- p_perm_2 < 0.05
if (sig && ms["I"] > ms["EI"]) {
  cat(sprintf("Moran's I = %.3f, permutation p = %.3f: reject H0. POSITIVE spatial autocorrelation: units with high %s\n  tend to have neighbours with high values, low next to low. The map shows regional clusters, not a random pattern.\n", ms["I"], p_perm_g, ylab_v))
} else if (sig) {
  cat(sprintf("Moran's I = %.3f, permutation p = %.3f: reject H0. NEGATIVE autocorrelation: high values sit next to low ones (checkerboard). Rare: check the data.\n", ms["I"], p_perm_2))
} else cat(sprintf("Moran's I = %.3f, permutation p = %.3f: cannot reject H0. No evidence that %s is spatially clustered.\n", ms["I"], p_perm_2, ylab_v))
cat(sprintf("Reading I as a slope: a unit 1 SD above the mean has neighbours %.2f SD above the mean on average.\n", ms["I"]))
cat(sprintf("Out of %d random reshufflings, %d gave an I at least as large as the observed one.\n", nsim, sum(sims >= ms["I"])))
rob <- all(sens[, "p_greater"] < 0.05) || all(sens[, "p_greater"] >= 0.05)
cat(if (rob) "Same conclusion for every k tried: robust to the neighbour definition.\n" else "Conclusion changes with k: report the sensitivity table and say the result depends on the neighbour definition.\n")
tb <- table(factor(quad_sig, c("HH", "LL", "HL", "LH")))
cat(sprintf("LISA: %d hot-spot units (HH), %d cold-spot units (LL), %d HL and %d LH spatial outliers.\n", tb["HH"], tb["LL"], tb["HL"], tb["LH"]))
if (tb["HH"] > 0) cat("  Hot spots (high and surrounded by high):", top("HH"), "\n")
if (tb["LL"] > 0) cat("  Cold spots (low and surrounded by low):", top("LL"), "\n")
if (tb["HL"] + tb["LH"] > 0) cat("  Outliers (differ from their surroundings):", paste(c(if (tb["HL"]) top("HL"), if (tb["LH"]) top("LH")), collapse = "; "), "\n")
if (!is.null(fit)) {
  cat(sprintf("Residuals: Moran's I = %.3f, p = %.3f -> %s\n", mr["I"], p_res,
              if (p_res < 0.05) "the model leaves a spatial pattern: OLS SEs are too small, something regional is missing (regional dummies, SLX terms)."
              else "no spatial pattern left in the residuals: OLS inference is fine on this front."))
  if (!is.null(fit_slx)) {
    cs <- summary(fit_slx)$coefficients
    for (v in paste0("W_", numx)) cat(sprintf("  %s = %.4g (p = %.3g): if the neighbours' average %s is 1 unit higher, %s is %.4g higher%s, own %s held fixed.\n",
      v, cs[v, 1], cs[v, 4], sub("^W_", "", v), ylab_v, cs[v, 1],
      if (log_y) sprintf(" (= %+.1f%% in %s)", 100 * (exp(cs[v, 1]) - 1), y_col) else "", sub("^W_", "", v)))
  }
}
```

</details>

<details>
<summary><b>What the script handles on its own</b></summary>

- **Coordinate columns:** found by name (lat, lon, lng, hosszúság, szélesség, EOV_X, EOV_Y, x, y), otherwise by value range. Decimal commas and spaces in numbers are fixed.
- **Coordinate system:** values within ±180 are lon/lat, with great-circle distances in km. Otherwise they are metres; EOV is recognised by its range.
- **Swapped columns:** lat/lon swapped (it assumes Europe, so lat > lon) and EOV X/Y swapped (EOV Y is the easting, EOV X the northing) are both fixed with a message.
- **Rows:** units with NA in y, coordinates or x are dropped and counted; 0/0 coordinates count as missing.
- **Isolated units** (overseas regions, coordinate typos) are listed; `drop_far = TRUE` removes them.
- **Units sharing one point** (e.g. Budapest districts): flagged; they become neighbours at distance 0.
- **No packages needed.** spdep is only used, if installed, for the exact residual test. The results match `spdep::moran.test` and `spdep::localmoran` exactly.
- **Outputs:** PNGs and a results csv (one row per unit with its LISA class) go to `out_dir` if set.

</details>

[↑ top](#regional-analysis)

### Spatial weights: k nearest neighbours

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| define who is whose neighbour from coordinates only | – | every unit gets exactly k neighbours; row-standardised, so W·y = average of the k neighbours | the script prints k and the median distance to neighbours; say both on the slide |

<details>
<summary><b>How to read it / good to know</b></summary>

- **Why k nearest instead of shared borders:** you only need one point per unit, and there are no units without neighbours (islands, enclaves). The same code works for settlements, districts, counties or NUTS regions.
- **Choosing k:** the default is 6 for n ≥ 100, 4 for 30–99 and 3 for fewer than 30 units. Use 3–4 for counties or countries.
- **Row-standardised:** each neighbour weighs 1/k, so "lag of y" = the neighbours' average y.
- **Not symmetric:** A can be among B's 6 nearest without B being among A's. That is fine; the tests account for it.
- **The result depends on the neighbour definition**, so always run the [sensitivity to k](#sensitivity-to-k) check.
- **In the example:** k = 6, and the median distance to neighbours is 7.9 km.

</details>

[↑ top](#regional-analysis)

### Global Moran's I

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| is y spatially clustered across the whole map | no spatial autocorrelation: values are placed on the map at random, I = E[I] = −1/(n−1) | weights defined; y roughly symmetric (log a skewed y); one level of units only | I > 0 and significant = similar values sit next to each other; I < 0 = checkerboard; I ≈ 0 = random |

<details>
<summary><b>How it is calculated</b></summary>

$`\displaystyle I = \frac{n}{S_0}\,\frac{\sum_i \sum_j w_{ij}\,z_i z_j}{\sum_i z_i^2}, \qquad z_i = y_i - \bar y, \qquad S_0 = \sum_i \sum_j w_{ij}`$

With row-standardised weights, S₀ = n, so

$`\displaystyle I = \frac{\sum_i z_i\,(Wz)_i}{\sum_i z_i^2}`$

This is the OLS slope of the neighbours' average on the unit's own value (see the [Moran scatterplot](#moran-scatterplot)).

Expected value under H0: $`\displaystyle E[I] = -\frac{1}{n-1}`$, which is about 0 for large n. The z-test uses the randomisation variance; the [permutation test](#permutation-test) needs no distributional assumption.

</details>

<details>
<summary><b>How to read it</b></summary>

- **The coefficient as a slope:** I is the slope of "neighbours' average" on "own value", both standardised. I = 0.48 means a unit 1 SD above the mean has neighbours about 0.48 SD above the mean on average.
- **Size:** there is no official scale. As a rule of thumb, below 0.1 is weak, 0.1–0.3 moderate and above 0.3 strong. Compare it with the simulated range (95% of random I values) rather than with 0.
- **Positive and significant:** regional clusters (rich next to rich, poor next to poor). This is the normal result for income, unemployment or education.
- **Negative:** high next to low (a checkerboard). This is rare in socio-economic data, so check for a data error.
- **Use rates, not counts:** counts (population, number of firms) mostly measure the size of the unit and give meaningless clustering.
- **Skewed y** (income, density, Budapest far out): use `log_y = TRUE`, otherwise one or two units drive I.
- **It depends on the units:** the same variable can cluster at settlement level and not at county level (the modifiable areal unit problem, MAUP). Say which level you used.
- **Association, not cause:** Moran's I says *that* there is a pattern, not *why*.

</details>

<details>
<summary><b>Worked example</b></summary>

![map of y](moran_map_y_example.png)

The map shows log income in five quintile classes, darker meaning richer. You can already see the dark west and Budapest area and the light south and north-east. Moran's I puts a number and a test on that impression:

```
I = 0.4834 | E[I] under H0 = -0.0007 | z = 34.13 | p (z-test, one-sided >) = 1.51e-255
```

I = 0.48, against an expected value of −0.0007 if the values were placed at random, so the pattern is strong and positive. A settlement 1 SD richer than average has neighbours about 0.48 SD richer than average.

</details>

[↑ top](#regional-analysis)

### Permutation test

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| p-value without distributional assumptions: reshuffle the values across locations many times and recompute I | same as Moran's I: location does not matter | values are exchangeable across locations under H0; 999 sims give p ≥ 0.001 | p = share of reshuffled maps with an I at least as large as the observed one |

<details>
<summary><b>How to read the simulated histogram</b></summary>

- **The idea:** keep the map and the neighbour links fixed, but shuffle the y values randomly across the units. This creates a world where H0 is true by construction: there is no link between where a unit is and what value it has.
- **The histogram:** each bar counts how many of the 999 random maps gave a particular value of I. It is the distribution of I *if there were no spatial pattern*. It is centred at E[I] ≈ 0 (dashed line) and is narrow when n is large.
- **The red line** is the observed I.
  - Far to the right of the histogram: no random map comes close, so reject H0.
  - Inside the histogram: the observed pattern is something chance easily produces, so you cannot reject.
- **The p-value:** (1 + number of simulated I ≥ observed) / (999 + 1). The smallest possible value is 1/1000 = 0.001, so report it as "p ≤ 0.001 (999 permutations)", not as "p = 0".
- **Why use it:**
  - With few units (20 counties) the normal approximation behind the z-test is shaky, while the permutation test is exact by construction.
  - It is also the easiest test to explain to a jury.
- **One-sided vs two-sided:** one-sided (> E[I]) asks "is there positive clustering?". The interpretation block uses the two-sided p to decide significance, and the one-sided p for the clustering statement.

</details>

<details>
<summary><b>Worked example</b></summary>

![permutation histogram](moran_permutation_example.png)

```
Permutation test (999 sims): p (one-sided >) = 0.0010 | p (two-sided) = 0.0010 | simulated I: mean -0.0006, 95% range [-0.0283; 0.0259]
```

- **Random maps:** the 999 shuffled maps give values of I between about −0.03 and +0.03 (95% range), centred on 0.
- **Observed:** I = 0.48 (red line), far outside that range. None of the 999 random maps came close, so p = 1/1000 = 0.001, the minimum possible.
- **Conclusion:** the income pattern is very unlikely to be chance. Settlements with similar income lie next to each other.

</details>

[↑ top](#regional-analysis)

### Moran scatterplot

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| see global Moran's I and the units that drive it | – | as Moran's I | x = own value (standardised), y = neighbours' average (standardised); slope of the line = I; quadrants HH, LL = clusters, HL, LH = outliers |

<details>
<summary><b>How to read it</b></summary>

- **Axes:** each point is one unit. The x axis is its own value (in SDs from the mean); the y axis is its neighbours' average (in SDs).
- **The line's slope is exactly Moran's I.** A steeper line means stronger clustering.
- **Quadrants:**
  - **HH (top right):** high, surrounded by high.
  - **LL (bottom left):** low, surrounded by low.
  - **HL (bottom right):** high, surrounded by low.
  - **LH (top left):** low, surrounded by high.
- **Reading the cloud:** points mostly in HH and LL give positive I; points mostly in HL and LH give negative I.
- **Colours:** grey points are not significant in the LISA test; coloured points are.
- **Labels:** the 5 units with the largest local contribution |I_i| are labelled. These drive the global result, so check them for data errors.
- **A point far to the right or left** pulls the slope. If the conclusion depends on one unit (Budapest), log y or rerun without it.

</details>

<details>
<summary><b>Worked example</b></summary>

![Moran scatterplot](moran_scatterplot_example.png)

- **Slope:** the line has slope 0.483 = Moran's I.
- **Clusters:** most coloured points sit in HH (red, rich settlements with rich neighbours) and LL (blue, poor settlements with poor neighbours). That is why I is clearly positive.
- **Outliers:** the pink HL points (above average, neighbours below average) and the light blue LH points (the reverse) are the spatial outliers. One LH point is the planted "Szegény agglomerációs falu": a poor village inside the rich Budapest area.
- **The far-right grey point** is the planted "Gazdag kisváros" (rich small town, z ≈ 4.7). It is *not* an HL outlier, because its neighbours are average, not poor (y ≈ −0.3). An HL outlier needs a significantly low neighbourhood, not just a high own value.

</details>

[↑ top](#regional-analysis)

### Local Moran (LISA)

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| find local hot spots, cold spots and spatial outliers | no local autocorrelation around unit i: its neighbours are a random draw of the other units | many tests at once, so p-values are adjusted (FDR by default); conditional permutation (unit i fixed, neighbours reshuffled) | HH = hot spot, LL = cold spot, HL / LH = spatial outlier; only significant units get a label |

<details>
<summary><b>How it is calculated</b></summary>

$`\displaystyle I_i = \frac{z_i}{m_2}\sum_j w_{ij} z_j, \qquad m_2 = \frac{1}{n}\sum_i z_i^2`$

The average of the I_i equals the global I, so LISA splits the global I into one contribution per unit.

- **p-value:** keep unit i's value, draw k random "neighbours" from the other units 999 times, and see how extreme the observed I_i is (folded, GeoDa-style).
- **Adjustment:** with n tests, about 5% are significant by chance at α = 0.05, so p-values are FDR-adjusted (`p_adjust`).

</details>

<details>
<summary><b>How to read it</b></summary>

- **HH (red), hot spot:** high value and high neighbours. Name the region, e.g. "the western border region and the Budapest agglomeration".
- **LL (dark blue), cold spot:** low value and low neighbours.
- **HL / LH, spatial outlier:** a unit that differs significantly from its surroundings. Check these for data errors first; if the data is fine, they are interesting cases (a county seat in a poor region, a poor village in a rich area).
- **Grey, not significant:** no evidence that this unit's neighbourhood is unusual. This does *not* mean average.
- **Talk about the clusters as regions,** not single units: LISA is noisy unit by unit.
- **Without adjustment** (`p_adjust = "none"`) you get many more coloured points, many of them false positives. Say on the slide which you used.

</details>

<details>
<summary><b>Worked example</b></summary>

![LISA cluster map](moran_lisa_map_example.png)

```
  HH   LL   HL   LH   ns
 112  168   12   13 1193
```

- **Hot spots:** along the western border and around Budapest, the high-income areas planted in the simulation, plus a small patch in central Transdanubia.
- **Cold spots:** southern Transdanubia and the north-east, plus a smaller patch in the north-west.
- **Outliers:** 25 units, mostly inside or next to the clusters. An above-average village inside a cold spot is HL; a poor village inside a hot spot is LH. One of them is the planted "Szegény agglomerációs falu" (z = −2.4, neighbours +1.5 SD).
- **Not significant:** 1,193 of 1,498 units. Global I is strong, but it is carried by a few clear regional clusters, not by every settlement.

</details>

[↑ top](#regional-analysis)

### Sensitivity to k

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| check that the conclusion does not depend on the neighbour definition | as Moran's I, for each k | same data, k = 4, 6, 8, 12 | same sign and significance for every k = robust; I usually falls slowly as k grows (wider neighbourhoods are more mixed) |

<details>
<summary><b>Worked example</b></summary>

```
  k      I       z p_greater
  4 0.4867 28.2930         0
  6 0.4834 34.1261         0
  8 0.4795 38.8853         0
 12 0.4604 45.4875         0
```

I stays between 0.46 and 0.49 for every k, and is always significant. The conclusion does not depend on how neighbours are defined. Put this table in the appendix (TARTALÉK) for the jury question "what if you define neighbours differently?".

</details>

[↑ top](#regional-analysis)

### Moran's I on OLS residuals

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| regression diagnostic: does the model leave a spatial pattern | residuals are not spatially autocorrelated | OLS on the same units as the weights (the script guarantees this); set `model_x` | reject = errors cluster on the map: SEs too small, a regional variable is missing; add regional dummies, SLX terms or a spatial model |

<details>
<summary><b>How to read it</b></summary>

- **Why it matters:** OLS assumes independent errors. If neighbouring units have similar residuals, the model over- or under-predicts whole regions. The standard errors are then too small (p-values too optimistic) and something regional is missing from the model.
- **Which test:** the script reports a permutation p-value (approximate for residuals) and, if spdep is installed, `lm.morantest`, which is exact for OLS residuals. Use the spdep one when available.
- **Read the residual map:** red areas = the model under-predicts there (actual > predicted); blue = over-predicts. A smooth regional pattern tells you what is missing (e.g. a west–east gradient = add a region variable).
- **Fixes, from simplest to most complex:**
  1. **Region or county dummies:** absorbs the regional level, easy to explain.
  2. **SLX terms:** the neighbours' x as extra regressors.
  3. **A spatial lag or spatial error model** (spatialreg): only if you have time and can explain it.

</details>

<details>
<summary><b>Worked example</b></summary>

![residual map](moran_residual_map_example.png)

```
            Estimate Std. Error t value  Pr(>|t|)
(Intercept)    6.988    0.04779   146.2  0.00e+00
felsofoku      0.107    0.00402    26.6 2.66e-128
Moran's I of residuals = 0.2402 | permutation p (one-sided >) = 0.0010
spdep::lm.morantest (exact for OLS residuals): I = 0.2402, p = 3.75e-65
```

- **The model:** log income on the share of graduates. Each extra percentage point of graduates goes with about 11% higher income (e^0.107 − 1).
- **The residuals still cluster** (I = 0.24, p < 0.001). The model under-predicts the west and the Budapest area (red) and over-predicts the north-east, the north-west and the south (blue).
- **What that means:** education alone does not explain the regional gap, the SE of 0.004 is too small, and a regional factor is missing (in the simulation: the west and Budapest effects).

</details>

[↑ top](#regional-analysis)

### SLX regression

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| effect of the neighbours' x on own y, estimated with plain OLS | β of W·x = 0 (t-test) | row-standardised W; usual OLS assumptions; x exogenous | β of W·x = spillover: change in y when the neighbours' average x rises by 1 unit, own x held fixed |

<details>
<summary><b>How to read it</b></summary>

- **W_x** is the average of x over the k nearest neighbours, computed by the script for every numeric x in `model_x`.
- **Coefficient of own x:** the effect of the unit's own x with the neighbours' x held fixed.
- **Coefficient of W_x:** the spillover. With log y, 100·(e^β − 1)% is the % change in y.
- **A significant W_x** means the surroundings matter beyond the unit itself (commuting, labour markets, agglomeration).
- **Check the residual Moran's I again afterwards.** If it is still significant, the spillover in x does not explain all of the spatial pattern.
- **It is still OLS:** use robust SEs if heteroskedasticity is a concern. It shows association, not cause.

</details>

<details>
<summary><b>Worked example</b></summary>

```
            Estimate Std. Error t value Pr(>|t|)
(Intercept)   6.0133    0.06910    87.0 0.00e+00
felsofoku     0.0737    0.00409    18.0 8.06e-66
W_felsofoku   0.1159    0.00641    18.1 2.36e-66
Moran's I of SLX residuals = 0.1472 (z-test p = 9.53e-26)
```

- **Own education:** 1 percentage point more graduates goes with 7.6% higher income (e^0.0737 − 1), the neighbours' education held fixed.
- **Neighbours' education:** if the neighbours' average share of graduates is 1 point higher, income is 12.3% higher, own education held fixed. That is a strong spillover, as large as the own effect.
- **Residual clustering** falls from I = 0.24 to 0.15, but stays significant. Part of the regional pattern is explained by education in the surroundings; the rest is a regional effect not in the model.

</details>

[↑ top](#regional-analysis)

### Boundary file instead of coordinates

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| neighbours = units sharing a border (queen contiguity) when you get a shapefile or GeoPackage | – | the map polygons match the data rows; check units with no neighbours (islands) | queen = shares a border or a corner; row-standardised W: each row sums to 1 |

<details>
<summary><b>R skeleton</b></summary>

```r
library(sf); library(spdep)
map <- st_read("hu_regions.shp")                           # << boundary file
map <- merge(map, df, by.x = "NUTS_ID", by.y = "id")       # << join keys: map ID column, data ID column

nb <- poly2nb(map, queen = TRUE)                           # queen contiguity; queen = FALSE -> rook (border only)
summary(nb)                                                # average neighbours; units with none are flagged
lw <- nb2listw(nb, style = "W", zero.policy = TRUE)        # row-standardised weights

moran.mc(map$y, lw, nsim = 999, zero.policy = TRUE)        # global Moran, permutation
loc <- localmoran(map$y, lw, zero.policy = TRUE)           # LISA; quadrants as in the script
lm.morantest(lm(y ~ x1 + x2, data = map), lw, zero.policy = TRUE)
```

Or skip the polygons: take each polygon's centre point and feed it to the full script:

```r
xy <- st_coordinates(st_centroid(st_transform(map, 4326)))
df <- data.frame(st_drop_geometry(map), lon = xy[, 1], lat = xy[, 2])
```

</details>

[↑ top](#regional-analysis)
