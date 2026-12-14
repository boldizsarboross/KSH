# Time series

[← Back to index](README.md)

Score forecasts on a held-out final period and compare against a naive forecast (last value or same period last year).

Run the **Series setup** block once per session; every R skeleton below calls its helpers. The Secondary Code blocks are the short original versions.

| Method | Use |
| --- | --- |
| [Series setup](#series-setup) | run first: clean ts from any date + value columns |
| [De-seasonalising](#de-seasonalising) | remove the seasonal pattern |
| [ADF test](#adf-test) | stationarity |
| [ACF](#acf) | correlation of the series with its own lags |
| [PACF](#pacf) | correlation at lag k net of shorter lags |
| [Durbin-Watson](#durbin-watson) | first-order autocorrelation in regression residuals |
| [Chow test](#chow-test) | structural break at a known date (or between two groups) |
| [AR(p)](#arp) | value driven by its own past values |
| [MA(q)](#maq) | value driven by past shocks |
| [ARIMA(p, d, q)](#arimap-d-q) | AR + MA on a series differenced d times |
| [Prediction intervals](#prediction-intervals) | range a future value will fall in with a given probability |
| [Granger causality](#granger-causality) | does past x improve the forecast of y |
| [MAE](#mae) | mean absolute forecast error |
| [RMSE](#rmse) | square root of mean squared forecast error |
| [MAPE](#mape) | mean absolute forecast error in % |

### Series setup

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| turn any date + value columns into a clean ts; run once before the other skeletons | – | one series (filter panel data to one unit first) | prints the period range, frequency and n; messages say what was converted, dropped or interpolated |

<details>
<summary><b>R skeleton</b></summary>

```r
# ==== Series setup: run this block ONCE before any skeleton below ====
# make_ts()      any date + value columns (or a vector / ts) -> clean, sorted, gap-free ts object
# prep_time_df() data frame for time-ordered regressions -> sorted by time, numeric columns, no NA rows
# Packages used by the skeletons: forecast, tseries, urca, lmtest, sandwich, strucchange
for (pk in c("forecast", "tseries", "urca", "lmtest", "sandwich", "strucchange"))
  if (!requireNamespace(pk, quietly = TRUE)) message("Package missing: install.packages(\"", pk, "\")")

# ---- text -> number: decimal commas, spaces, thousands separators, KSH missing markers ----
to_num <- function(v) {
  if (is.numeric(v) || is.logical(v)) return(as.numeric(v))
  s <- trimws(as.character(v))
  s[s %in% c("", "..", "...", "-", "\u2013", "\u2014", "x", "X", "NA", "n.a.", "#N/A", "#HI\u00c1NYZIK")] <- NA
  for (ch in c("\u00a0", "\u202f", "'")) s <- gsub(ch, "", s, fixed = TRUE, useBytes = TRUE)
  s <- gsub("\u2212", "-", s, fixed = TRUE, useBytes = TRUE); s <- gsub("[[:space:]]", "", s); s <- sub("%$", "", s)
  both <- !is.na(s) & grepl(".", s, fixed = TRUE) & grepl(",", s, fixed = TRUE)
  com_last <- both & regexpr(",[^,]*$", s) > regexpr("\\.[^.]*$", s)
  s[which(com_last)] <- gsub(".", "", s[which(com_last)], fixed = TRUE)                 # 1.234,5
  s[which(both & !com_last)] <- gsub(",", "", s[which(both & !com_last)], fixed = TRUE)  # 1,234.5
  multi <- !is.na(s) & !both & nchar(gsub("[^.]", "", s)) > 1
  s[which(multi)] <- gsub(".", "", s[which(multi)], fixed = TRUE)                        # 1.234.567
  s <- sub(",", ".", s, fixed = TRUE)
  n <- suppressWarnings(as.numeric(s))
  bad <- !is.na(s) & is.na(n)
  if (sum(!is.na(s)) && mean(bad[!is.na(s)]) > 0.05)
    stop("Column is not numeric: ", paste(head(unique(v[bad]), 5), collapse = " | "), call. = FALSE)
  if (any(bad)) message(sum(bad), " value(s) not readable as numbers -> NA: ", paste(head(unique(v[bad]), 3), collapse = " | "))
  n
}

# ---- find a column even with stray spaces / different case in the Excel header ----
find_col <- function(nm, d) {
  if (nm %in% names(d)) return(nm)
  hit <- names(d)[tolower(trimws(names(d))) == tolower(trimws(nm))]
  if (length(hit) == 1) return(hit)
  stop("Column '", nm, "' not found. Available: ", paste(names(d), collapse = ", "), call. = FALSE)
}

# ---- time column(s) -> year, sub-period, frequency ----
.unaccent <- function(s) {                          # works whatever the file / locale encoding
  acc <- c("\u00e1", "\u00e9", "\u00ed", "\u00f3", "\u00f6", "\u0151", "\u00fa", "\u00fc", "\u0171",
           "\u00c1", "\u00c9", "\u00cd", "\u00d3", "\u00d6", "\u0150", "\u00da", "\u00dc", "\u0170")
  s <- as.character(s); lat <- which(Encoding(s) == "latin1"); s[lat] <- enc2utf8(s[lat])
  for (i in seq_along(acc)) s <- gsub(acc[i], c("a", "e", "i", "o", "o", "o", "u", "u", "u")[(i - 1) %% 9 + 1], s, fixed = TRUE, useBytes = TRUE)
  tolower(s)
}
.sub_from_text <- function(r) {                     # text after the year -> quarter or month number
  r <- trimws(gsub("[^a-z0-9]+", " ", .unaccent(r)))
  mon <- c(jan = 1, feb = 2, mar = 3, apr = 4, maj = 5, may = 5, jun = 6, jul = 7, aug = 8, sze = 9, sep = 9,
           okt = 10, oct = 10, nov = 11, dec = 12)
  rom <- c(i = 1, ii = 2, iii = 3, iv = 4)
  q <- rep(NA_real_, length(r)); m <- q
  is_q <- grepl("negyed|^q ?[1-4]\\b|\\b[1-4] ?q$|\\bn ?ev\\b|^(i|ii|iii|iv)( |$)", r)
  qd <- suppressWarnings(as.numeric(sub("^[^1-4]*([1-4]).*$", "\\1", r)))
  qr <- rom[sub("^(i|ii|iii|iv)\\b.*", "\\1", r)]
  q[is_q] <- ifelse(grepl("[1-4]", r[is_q]), qd[is_q], qr[is_q])
  w3 <- substr(r, 1, 3)
  m[!is_q & w3 %in% names(mon)] <- mon[w3[!is_q & w3 %in% names(mon)]]
  dig <- !is_q & grepl("^m? ?[0-9]{1,2}$", r)
  m[dig] <- as.numeric(sub("^m? ?", "", r[dig]))
  list(q = q, m = m, empty = r == "" | is.na(r))
}
parse_time <- function(tdat, freq = "auto") {
  tdat <- as.data.frame(tdat)
  if (ncol(tdat) == 2) {                             # c("year", "period") columns
    yr <- to_num(tdat[[1]]); p <- tdat[[2]]
    if (is.numeric(p) || !anyNA(suppressWarnings(as.numeric(as.character(p))))) {
      sub <- as.numeric(as.character(p))
      f <- if (freq != "auto") as.numeric(freq) else if (max(sub, na.rm = TRUE) <= 4) 4 else 12
      if (freq == "auto" && f == 4) message("Period column holds 1-4 only -> quarterly. Set freq <- 12 if these are months.")
    } else { st <- .sub_from_text(as.character(p))
      f <- if (freq != "auto") as.numeric(freq) else if (any(!is.na(st$q))) 4 else 12
      sub <- if (f == 4) st$q else st$m }
    if (any(sub < 1 | sub > f, na.rm = TRUE)) stop("Period values outside 1..", f, call. = FALSE)
    return(list(year = yr, sub = sub, freq = f))
  }
  t <- tdat[[1]]
  if (inherits(t, "POSIXt")) t <- as.Date(t)
  if (is.factor(t)) t <- as.character(t)
  if (is.character(t)) {                             # full dates written as text
    tt <- gsub(" ", "", sub("\\.$", "", trimws(t)))
    for (fm in c("%Y-%m-%d", "%Y.%m.%d", "%Y/%m/%d", "%d.%m.%Y", "%d/%m/%Y", "%m/%d/%Y")) {
      dd <- as.Date(tt, format = fm); yy <- as.numeric(format(dd, "%Y"))
      if (all(!is.na(dd[!is.na(tt)])) && all(yy > 1800 & yy < 2200, na.rm = TRUE)) { t <- dd; break }
    }
  }
  if (is.numeric(t)) {
    if (all(t > 20000 & t < 80000, na.rm = TRUE)) { t <- as.Date(t, origin = "1899-12-30")       # Excel serial dates
      message("Time column holds Excel date serials -> converted to dates.")
    } else if (all(t > 1800 & t < 2200, na.rm = TRUE)) {
      fr <- round((t - floor(t)) * 100, 6)
      if (all(fr == 0, na.rm = TRUE)) return(list(year = t, sub = rep(1, length(t)), freq = if (freq == "auto") 1 else as.numeric(freq)))
      f <- if (freq != "auto") as.numeric(freq) else if (all(fr %% 10 == 0, na.rm = TRUE) && max(fr / 10, na.rm = TRUE) <= 4) 4 else 12
      sub <- if (f == 4 && all(fr %% 10 == 0, na.rm = TRUE)) fr / 10 else fr
      message("Time column is a decimal number like 2010.01 (Excel turned text into a number) -> read as ",
              if (f == 4) "year.quarter" else "year.month", ". Check: first value ", t[1], " = year ", floor(t[1]), ", period ", sub[1])
      return(list(year = floor(t), sub = sub, freq = f))
    } else stop("Cannot read the time column (numbers that are neither years nor Excel dates): ",
                paste(head(t, 3), collapse = ", "), call. = FALSE)
  }
  if (inherits(t, "Date")) {
    u <- sort(unique(t)); gap <- if (length(u) > 1) median(as.numeric(diff(u))) else 365
    f <- if (freq != "auto") as.numeric(freq) else if (gap < 25) 12 else if (gap < 45) 12 else if (gap < 120) 4 else 1
    if (freq == "auto" && gap < 25) message("Daily/weekly dates -> aggregated to months (set freq <- 4 or 1 for quarters / years).")
    m <- as.numeric(format(t, "%m"))
    return(list(year = as.numeric(format(t, "%Y")), sub = if (f == 12) m else if (f == 4) (m - 1) %/% 3 + 1 else rep(1, length(t)),
                freq = f, aggregate = length(u) > 1 && gap < 0.8 * 365 / f))
  }
  s <- as.character(t)                               # "2010 Q1", "2010. I. negyedev", "2010-01", "2010M01", "2010. januar"
  mt <- regexpr("(18|19|20|21)[0-9]{2}", s); yr <- rep(NA_real_, length(s)); yr[mt > 0] <- as.numeric(regmatches(s, mt))
  if (all(is.na(yr))) stop("No 4-digit year found in the time column: ", paste(head(s, 3), collapse = ", "), call. = FALSE)
  st <- .sub_from_text(sub("(18|19|20|21)[0-9]{2}", "", s))
  f <- if (freq != "auto") as.numeric(freq) else if (any(!is.na(st$q))) 4 else if (any(!is.na(st$m))) 12 else 1
  sub <- if (f == 4) st$q else if (f == 12) st$m else rep(1, length(s))
  if (f > 1 && anyNA(sub[!is.na(yr)])) stop("Could not read the period in: ", paste(head(s[is.na(sub)], 3), collapse = ", "),
                                           "\nSplit year and period into two columns and use time_col <- c(\"year\", \"period\").", call. = FALSE)
  list(year = yr, sub = sub, freq = f)
}
time_label <- function(key, f) { yr <- key %/% f; p <- key %% f + 1
  if (f == 12) sprintf("%d-%02d", yr, p) else if (f == 4) sprintf("%d Q%d", yr, p) else as.character(yr) }

# ---- interpolate inner gaps (seasonal-aware when forecast is installed) ----
.fill <- function(y) {
  if (!anyNA(y)) return(y)
  k <- sum(is.na(y))
  y <- if (requireNamespace("forecast", quietly = TRUE)) forecast::na.interp(y) else
    ts(approx(seq_along(y), y, seq_along(y))$y, start = start(y), frequency = frequency(y))
  message(k, " missing period(s) inside the series -> interpolated."); y
}

# ---- make_ts: the one entry point every skeleton uses ----
make_ts <- function(data, time_col = NULL, value_col = NULL, freq = "auto", agg = mean, start = NULL) {
  if (is.character(data) && length(data) == 1 && exists(data)) data <- get(data)
  if (inherits(data, c("tbl_df", "data.table"))) data <- as.data.frame(data)
  if (inherits(data, "zoo") && requireNamespace("zoo", quietly = TRUE)) data <- stats::as.ts(data)
  if (is.ts(data)) {                                 # already a ts
    if (!is.null(dim(data))) data <- data[, if (is.null(value_col)) 1 else value_col]
    y <- ts(to_num(as.numeric(data)), start = start(data), frequency = frequency(data))
    if (freq != "auto" && frequency(y) != as.numeric(freq)) stop("ts has frequency ", frequency(y), ", not ", freq, ".", call. = FALSE)
  } else if (is.null(dim(data))) {                   # plain vector
    if (is.null(start) || freq == "auto") stop("A plain vector needs start = c(year, period) and freq = 12 / 4 / 1.", call. = FALSE)
    y <- ts(to_num(data), start = start, frequency = as.numeric(freq))
  } else {                                           # data frame
    data <- as.data.frame(data)
    if (is.null(time_col) || is.null(value_col)) stop("Set time_col and value_col.", call. = FALSE)
    tc <- vapply(time_col, find_col, "", d = data); vc <- find_col(value_col, data)
    v <- to_num(data[[vc]]); tm <- parse_time(data[tc], freq); f <- tm$freq
    key <- tm$year * f + tm$sub - 1
    if (any(is.na(key))) { message(sum(is.na(key)), " row(s) with unreadable time dropped."); v <- v[!is.na(key)]; key <- key[!is.na(key)] }
    if (anyDuplicated(key)) {
      dup <- sum(duplicated(key))
      if (dup > length(key) / 3 && !isTRUE(tm$aggregate)) stop("Each time point appears several times (", length(key), " rows, ", length(unique(key)),
                                      " periods): this is panel data. Filter one unit, e.g. df[df$county == \"Pest\", ].", call. = FALSE)
      if (!isTRUE(tm$aggregate)) message(dup, " repeated time point(s) -> averaged (duplicates in the sheet?).")
      a <- tapply(v, key, function(z) if (all(is.na(z))) NA else agg(z[!is.na(z)])); key <- as.numeric(names(a)); v <- as.numeric(a)
    }
    o <- order(key); key <- key[o]; v <- v[o]
    full <- seq(min(key), max(key)); vv <- v[match(full, key)]
    if (length(full) > length(key)) message(length(full) - length(key), " period(s) absent from the data -> added as missing.")
    y <- ts(vv, start = c(min(key) %/% f, min(key) %% f + 1), frequency = f)
  }
  ok <- which(!is.na(y)); if (!length(ok)) stop("The series has no numeric values.", call. = FALSE)
  if (min(ok) > 1 || max(ok) < length(y)) {          # trim leading / trailing NA
    tt <- time(y); y <- window(y, start = tt[min(ok)] - 1e-6, end = tt[max(ok)] + 1e-6)
  }
  y <- .fill(y)
  f <- frequency(y); k0 <- round(tsp(y)[1] * f)
  message("ts: ", time_label(k0, f), " to ", time_label(k0 + length(y) - 1, f), ", frequency ", f, ", n = ", length(y))
  y
}

# ---- prep_time_df: regression data sorted by time (Durbin-Watson, Chow, Granger, intervals) ----
prep_time_df <- function(data, time_col, cols, freq = "auto") {
  data <- as.data.frame(data)
  cols <- unique(cols[!is.null(cols)])
  if ("trend" %in% cols && !"trend" %in% names(data)) data$trend <- NA          # filled after sorting
  tc <- vapply(time_col, find_col, "", d = data); cc <- vapply(cols, find_col, "", d = data)
  tm <- parse_time(data[tc], freq)
  d <- data; d$.key <- tm$year * tm$freq + tm$sub - 1
  for (c in cc) if (c != "trend") d[[c]] <- tryCatch(to_num(d[[c]]), error = function(e) {
    message("'", c, "' is not numeric -> used as a categorical variable."); factor(d[[c]]) })
  keep <- complete.cases(d[, c(setdiff(cc, "trend"), ".key"), drop = FALSE])
  if (any(!keep)) message(sum(!keep), " row(s) with missing values dropped.")
  d <- d[keep, , drop = FALSE]; d <- d[order(d$.key), , drop = FALSE]
  if (anyDuplicated(d$.key)) stop("Time values repeat (panel data?). Filter one unit or aggregate first.", call. = FALSE)
  if (any(diff(d$.key) != 1)) message(sum(diff(d$.key) != 1), " gap(s) in time: neighbouring rows are not always consecutive periods.")
  if ("trend" %in% cols && all(is.na(d$trend))) d$trend <- d$.key - min(d$.key) + 1
  names(d)[match(cc, names(d))] <- cols
  d$.label <- time_label(d$.key, tm$freq); attr(d, "freq") <- tm$freq; rownames(d) <- NULL
  message("data: ", d$.label[1], " to ", d$.label[nrow(d)], ", n = ", nrow(d))
  d
}

# ---- ARIMA fit that does not die on optimiser errors ----
safe_arima <- function(x, order, seasonal = c(0, 0, 0), ...) {
  for (m in c("CSS-ML", "ML", "CSS")) {
    fit <- tryCatch(forecast::Arima(x, order = order, seasonal = list(order = seasonal, period = frequency(x)), method = m, ...),
                    error = function(e) NULL)
    if (!is.null(fit)) { if (m != "CSS-ML") message("Estimated with method = '", m, "'."); return(fit) }
  }
  stop("ARIMA(", paste(order, collapse = ","), ") could not be estimated: try a smaller order.", call. = FALSE)
}

# ---- actual vs forecast as two aligned numeric vectors (error metrics) ----
as_values <- function(o) {
  if (is.character(o) && length(o) == 1) o <- eval(parse(text = o), envir = globalenv())
  if (inherits(o, "forecast")) o <- o$mean
  if (is.data.frame(o)) { num <- names(o)[vapply(o, function(z) is.numeric(z) || !anyNA(suppressWarnings(to_num(z))), TRUE)]
    if (length(num) != 1) stop("Data frame given: name the column, e.g. \"df$y\".", call. = FALSE); o <- o[[num]] }
  o
}
align_fc <- function(actual, pred) {
  a <- as_values(actual); p <- as_values(pred)
  if (is.ts(a) && is.ts(p) && frequency(a) == frequency(p)) { ab <- ts.intersect(a, p)
    if (is.null(ab) || !NROW(ab)) stop("actual and forecast cover different periods.", call. = FALSE)
    a <- ab[, 1]; p <- ab[, 2] }
  a <- to_num(as.numeric(a)); p <- to_num(as.numeric(p))
  if (length(a) != length(p)) stop("Lengths differ: actual ", length(a), ", forecast ", length(p), ".", call. = FALSE)
  ok <- !is.na(a) & !is.na(p); if (any(!ok)) message(sum(!ok), " pair(s) with missing values dropped.")
  list(a = a[ok], p = p[ok])
}

# ---- forecast accuracy table: model vs naive benchmarks (MAE, RMSE, MAPE) ----
fc_errors <- function(actual, pred, train = NULL) {
  v <- align_fc(actual, pred)
  err <- function(a, p) { e <- a - p; nz <- abs(a) > 1e-9
    c(MAE = mean(abs(e)), RMSE = sqrt(mean(e^2)), MAPE = if (any(nz)) 100 * mean(abs(e[nz] / a[nz])) else NA,
      sMAPE = 100 * mean(ifelse(abs(a) + abs(p) > 0, 2 * abs(e) / (abs(a) + abs(p)), 0))) }
  out <- rbind(model = err(v$a, v$p))
  if (!is.null(train)) {
    tr <- as_values(train); trn <- to_num(as.numeric(tr)); trn <- trn[!is.na(trn)]; h <- length(v$a)
    out <- rbind(out, naive = err(v$a, rep(tail(trn, 1), h)))
    f <- if (is.ts(tr)) frequency(tr) else 1
    if (f > 1 && length(trn) >= f) out <- rbind(out, seasonal_naive = err(v$a, rep_len(tail(trn, f), h)))
  }
  attr(out, "actual") <- v$a; out
}

# ---- draw on screen and, if out_png is set, into a file ----
plot_both <- function(out_png, draw, width = 9, height = 6) {
  draw()
  if (!is.null(out_png)) { png(out_png, width = width, height = height, units = "in", res = 200); on.exit(dev.off()); draw() }
  invisible(NULL)
}
message("Series setup loaded.")
```

</details>

[↑ top](#time-series)

### De-seasonalising

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| remove the seasonal pattern | – | additive (constant seasonal swing) vs multiplicative (swing grows with the level) | centred moving average over one cycle → seasonal indices → subtract (additive) or divide (multiplicative); X-13 or STL in software |

<details>
<summary><b>R skeleton</b></summary>

```r
# ==== De-seasonalising: seasonal indices + seasonally adjusted series ====
##############################################################################################
######################           INPUTS: CHANGE ONLY THIS BLOCK           ####################
##############################################################################################
data_obj  <- "df"                  ###### data frame with the series, or a ts object
time_col  <- "date"                ###### time column, or two columns: c("year", "month") / c("year", "quarter")
value_col <- "y"                   ###### value column
freq      <- "auto"                ###### "auto", 12 (monthly) or 4 (quarterly)
type      <- "auto"                ###### "auto", "additive" (constant swing) or "multiplicative" (swing grows with the level)
out_png   <- "deseasonalised.png"  ###### NULL = don't save
##############################################################################################
##############################  NOTHING TO CHANGE BELOW THIS LINE  ###########################
##############################################################################################
if (!exists("make_ts")) stop("Run the 'Series setup' block first.")
y <- make_ts(get(data_obj), time_col, value_col, freq)
f <- frequency(y); n <- length(y)
if (f == 1) stop("Annual data (one value per year): there is no seasonal pattern to remove.")
if (n < 2 * f + 1) stop("Need more than two full cycles: at least ", 2 * f + 1, " periods, have ", n, ".")

# additive or multiplicative: does the seasonal swing grow with the level of the series?
if (type == "auto") {
  if (any(y <= 0)) { type <- "additive"; message("type = 'additive' (series has values <= 0).") } else {
    tr   <- stats::filter(y, if (f %% 2 == 0) c(0.5, rep(1, f - 1), 0.5) / f else rep(1 / f, f), sides = 2)
    yr   <- floor(time(y) + 1e-6); ok <- !is.na(tr)
    full <- names(which(table(yr[ok]) == f))
    lev  <- tapply(as.numeric(tr)[ok], yr[ok], mean)[full]
    swg  <- tapply(as.numeric(y - tr)[ok], yr[ok], function(v) diff(range(v)))[full]
    r    <- if (length(full) >= 3) cor(lev, swg) else NA
    type <- if (!is.na(r) && r > 0.5) "multiplicative" else "additive"
    message("type = '", type, "': correlation of yearly level and seasonal swing = ", round(r, 2),
            if (is.na(r)) " (fewer than 3 full years -> additive)" else "")
  }
}
if (type == "multiplicative" && any(y <= 0)) { message("Values <= 0: multiplicative impossible -> additive."); type <- "additive" }
mult <- type == "multiplicative"

dec  <- decompose(y, type = type)
y_sa <- if (mult) y / dec$seasonal else y - dec$seasonal            # seasonally adjusted series (ts)

# seasonal indices in calendar order (decompose() starts them at the first observation's period)
per <- if (f == 12) c("jan", "feb", "marc", "apr", "maj", "jun", "jul", "aug", "szept", "okt", "nov", "dec") else
  if (f == 4) paste0("Q", 1:4) else paste0("P", 1:f)
pos <- cycle(y)[1:f]
idx <- data.frame(period = per[pos], index = round(if (mult) 100 * dec$figure else dec$figure, 2))[order(pos), ]
names(idx)[2] <- if (mult) "index_pct (100 = average)" else "index (units of y, 0 = average)"
print(idx, row.names = FALSE)
cat("Highest:", idx$period[which.max(idx[[2]])], " Lowest:", idx$period[which.min(idx[[2]])],
    if (mult) "\nRead: 112 = this period runs 12% above the trend; divide by index/100 to adjust.\n" else
      "\nRead: +5 = this period runs 5 units above the trend; subtract to adjust.\n")

draw <- function() {
  op <- par(no.readonly = TRUE); on.exit(par(op))
  layout(matrix(1:4), heights = c(2.2, 1, 1, 1)); par(mar = c(2.5, 4.5, 2.2, 1))
  plot(y, col = "grey60", lwd = 1.2, xlab = "", ylab = value_col,
       main = paste0("Eredeti es szezonalisan kiigazitott idosor (", if (mult) "multiplikativ" else "additiv", " modell)"))
  lines(y_sa, col = "#1F4E79", lwd = 2)
  legend("topleft", c("eredeti", "szezonalisan kiigazitott"), col = c("grey60", "#1F4E79"), lwd = c(1.2, 2), bty = "n")
  plot(dec$trend, col = "#B2182B", lwd = 2, xlab = "", ylab = "", main = "Trend (centralt mozgo atlag)")
  plot(dec$seasonal, col = "#2E7D32", xlab = "", ylab = "", main = "Szezonalis komponens")
  abline(h = if (mult) 1 else 0, lty = 2, col = "grey50")
  plot(dec$random, xlab = "Ido", ylab = "", main = "Veletlen komponens (maradek)")
  abline(h = if (mult) 1 else 0, lty = 2, col = "grey50")
}
plot_both(out_png, draw, 9, 9)
```

</details>

<details>
<summary><b>Secondary Code</b></summary>

```r
y <- ts(df$y,                                              # df sorted by date
        start = c(2010, 1),                                # << first year, first period
        frequency = 12)                                    # << 12 monthly, 4 quarterly
plot(y)

dec <- decompose(y, type = "multiplicative")               # << "additive" if the swing is constant
plot(dec)
dec$figure                                                 # seasonal indices
y_sa <- y / dec$seasonal                                   # additive: y - dec$seasonal

plot(stl(log(y), s.window = "periodic"))                   # STL, robust alternative

# X-13ARIMA-SEATS (official-statistics standard)
# y_sa <- seasonal::final(seasonal::seas(y))
```

</details>

[↑ top](#time-series)

### ADF test

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| stationarity | unit root (non-stationary) | lag length chosen by AIC; include constant / trend as the series needs | reject → stationary; otherwise difference and retest |

<details>
<summary><b>R skeleton</b></summary>

```r
# ==== ADF test (+ KPSS cross-check): how many differences make the series stationary ====
##############################################################################################
######################           INPUTS: CHANGE ONLY THIS BLOCK           ####################
##############################################################################################
data_obj  <- "df"                  ###### data frame with the series, or a ts object
time_col  <- "date"                ###### time column, or c("year", "month") / c("year", "quarter")
value_col <- "y"                   ###### value column
freq      <- "auto"                ###### "auto", 12, 4 or 1
log_y     <- FALSE                 ###### TRUE = test log(y) (series that grow by percentages)
type      <- "auto"                ###### "auto" (trend for the level, drift for differences), "none", "drift", "trend"
max_d     <- 2                     ###### test up to this many differences
alpha     <- 0.05                  ###### 0.01, 0.05 or 0.10
out_png   <- "adf.png"             ###### NULL = don't save
##############################################################################################
##############################  NOTHING TO CHANGE BELOW THIS LINE  ###########################
##############################################################################################
if (!exists("make_ts")) stop("Run the 'Series setup' block first.")
y <- make_ts(get(data_obj), time_col, value_col, freq)
if (log_y) { if (any(y <= 0)) stop("log_y = TRUE needs every value > 0."); y <- log(y) }
if (length(y) < 15) warning("Only ", length(y), " observations: unit-root tests have little power, read with care.", call. = FALSE)
cv_col <- c("1pct", "5pct", "10pct")[match(alpha, c(0.01, 0.05, 0.10))]
if (is.na(cv_col)) { cv_col <- "5pct"; message("alpha must be 0.01, 0.05 or 0.10 -> 0.05 used."); alpha <- 0.05 }

res <- list(); series <- list(); z <- y; d_needed <- NA
for (d in 0:max_d) {
  if (d > 0) z <- diff(z)
  if (length(z) < 8) { message("Too few observations left after ", d, " differences."); break }
  tp   <- if (type == "auto") (if (d == 0) "trend" else "drift") else type
  lmax <- max(1, min(floor(12 * (length(z) / 100)^0.25), floor(length(z) / 3) - 2))
  u    <- urca::ur.df(as.numeric(z), type = tp, lags = lmax, selectlags = "AIC")
  stat <- u@teststat[1]; crit <- u@cval[1, cv_col]
  lags <- sum(grepl("z.diff.lag", rownames(coef(u@testreg))))
  kp   <- suppressWarnings(tseries::kpss.test(as.numeric(z), null = if (tp == "trend") "Trend" else "Level")$p.value)
  res[[d + 1]] <- data.frame(d = d, type = tp, lags = lags, ADF_stat = round(stat, 3), crit = round(crit, 2),
                             ADF = ifelse(stat < crit, "stationary", "unit root"), KPSS_p = round(kp, 3),
                             KPSS = ifelse(kp > alpha, "stationary", "not stationary"))
  series[[d + 1]] <- z
  if (stat < crit) { d_needed <- d; break }
}
res <- do.call(rbind, res); print(res, row.names = FALSE)
cat("ADF H0: unit root (reject if ADF_stat < crit). KPSS H0: stationary (KPSS_p is capped at 0.01-0.10).\n")
if (is.na(d_needed)) cat("Not stationary even after", max_d, "differences: check for breaks or try log_y = TRUE.\n") else
  cat("-> stationary after d =", d_needed, "difference(s)",
      if (res$KPSS[d_needed + 1] == "stationary") "(KPSS agrees)." else "(KPSS disagrees: borderline, also try d + 1).", "\n")
cat("forecast::ndiffs suggests d =", forecast::ndiffs(y), "\n")
if (frequency(y) > 1 && length(y) >= 3 * frequency(y))
  cat("forecast::nsdiffs suggests seasonal D =", tryCatch(forecast::nsdiffs(y), error = function(e) NA), "\n")

draw <- function() {
  op <- par(no.readonly = TRUE); on.exit(par(op))
  par(mfrow = c(length(series), 1), mar = c(3, 4.5, 2.5, 1))
  for (i in seq_along(series)) {
    plot(series[[i]], xlab = "", ylab = "", col = "#1F4E79",
         main = paste0(if (i == 1) "Szint" else paste0(i - 1, ". differencia"), if (log_y) " (log)" else "",
                       ": ADF = ", res$ADF_stat[i], ", krit. ertek = ", res$crit[i], " -> ",
                       if (res$ADF[i] == "stationary") "stacionarius" else "nem stacionarius"))
    if (i > 1) abline(h = 0, lty = 2, col = "grey50")
  }
}
plot_both(out_png, draw, 9, 3 * length(series) + 0.5)
```

</details>

<details>
<summary><b>Secondary Code</b></summary>

```r
# y = ts object (see De-seasonalising)
tseries::adf.test(y)                                       # constant + trend, lags automatic

summary(urca::ur.df(y, type = "trend",                     # << "none", "drift" (constant), "trend"
                    selectlags = "AIC"))

tseries::adf.test(diff(y))                                 # retest after differencing
forecast::ndiffs(y)                                        # suggested number of differences
```

</details>

[↑ top](#time-series)

### ACF

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| correlation of the series with its own lags | autocorrelation at lag k = 0 (bands ±1.96 / √n) | stationary series | MA(q): cuts off after lag q; AR: decays gradually |

<details>
<summary><b>R skeleton</b></summary>

```r
# ==== ACF: autocorrelation of the (stationary) series with its own lags ====
##############################################################################################
######################           INPUTS: CHANGE ONLY THIS BLOCK           ####################
##############################################################################################
data_obj  <- "df"                  ###### data frame with the series, or a ts object
time_col  <- "date"                ###### time column, or c("year", "month") / c("year", "quarter")
value_col <- "y"                   ###### value column
freq      <- "auto"                ###### "auto", 12, 4 or 1
log_y     <- FALSE                 ###### TRUE = use log(y)
d         <- "auto"                ###### differences: "auto" (ndiffs) or 0, 1, 2
D         <- "auto"                ###### seasonal differences: "auto" (nsdiffs) or 0, 1
lag_max   <- NULL                  ###### NULL = 3 seasons (monthly 36, quarterly 12), 20 for annual data
alpha     <- 0.05
out_png   <- "acf.png"             ###### NULL = don't save
##############################################################################################
##############################  NOTHING TO CHANGE BELOW THIS LINE  ###########################
##############################################################################################
if (!exists("make_ts")) stop("Run the 'Series setup' block first.")
y <- make_ts(get(data_obj), time_col, value_col, freq)
if (log_y) { if (any(y <= 0)) stop("log_y = TRUE needs every value > 0."); y <- log(y) }
f <- frequency(y)
D_used <- if (identical(D, "auto")) (if (f > 1 && length(y) >= 3 * f) tryCatch(forecast::nsdiffs(y), error = function(e) 0) else 0) else D
z <- if (D_used > 0) diff(y, lag = f, differences = D_used) else y
d_used <- if (identical(d, "auto")) forecast::ndiffs(z) else d
if (d_used > 0) z <- diff(z, differences = d_used)
what <- paste(c(if (log_y) "log", if (D_used > 0) "szezonalis differencia", if (d_used > 0) paste0(d_used, ". differencia"),
                if (D_used + d_used == 0) "szint"), collapse = ", ")
message("ACF of: ", what, " (d = ", d_used, ", D = ", D_used, ")")

zn <- as.numeric(z); nz <- length(zn)                                # numeric: lags counted in periods, not years
if (nz < 10) stop("Only ", nz, " observations after differencing: too few for an ACF.")
lag_max <- min(if (is.null(lag_max)) (if (f > 1) 3 * f else 20) else lag_max, nz - 2)
a    <- acf(zn, lag.max = lag_max, plot = FALSE)
a$acf <- a$acf[-1, , , drop = FALSE]; a$lag <- a$lag[-1, , , drop = FALSE]            # drop lag 0 (always 1)
band <- qnorm(1 - alpha / 2) / sqrt(nz)
r    <- as.numeric(a$acf); sig <- which(abs(r) > band)
q_hint <- if (!1 %in% sig) 0 else max(which(cumprod(seq_len(lag_max) %in% sig) == 1))
lb <- Box.test(zn, lag = min(if (f > 1) 2 * f else 10, nz - 1), type = "Ljung-Box")

if (length(sig)) print(data.frame(lag = sig, acf = round(r[sig], 3)), row.names = FALSE)
cat("Band: +/-", round(band, 3), " Significant lags:", if (length(sig)) paste(sig, collapse = ", ") else "none", "\n")
cat("Ljung-Box up to lag", lb$parameter, ": Q =", round(lb$statistic, 2), " p =", signif(lb$p.value, 3),
    if (lb$p.value < alpha) "-> autocorrelated (there is structure to model)\n" else "-> white noise (nothing to model)\n")
cat("If the ACF cuts off sharply: MA order q =", q_hint, " (gradual decay instead -> AR, read the PACF).\n")
if (f > 1 && any(sig %% f == 0)) cat("Significant seasonal lags (", paste(sig[sig %% f == 0], collapse = ", "), "): seasonal terms / D needed.\n")

draw <- function() {
  plot(a, ci = 1 - alpha, main = paste0("Autokorrelacios fuggveny (ACF): ", what), xlab = "Kesleltetes (periodus)",
       ylab = "Autokorrelacio", ylim = range(c(r, -band, band)) * 1.1)
  if (f > 1) abline(v = seq(f, lag_max, by = f), col = "grey80", lty = 3)
}
plot_both(out_png, draw, 9, 5)
```

</details>

<details>
<summary><b>Secondary Code</b></summary>

```r
# y = ts object (see De-seasonalising)
y_st <- diff(y)                                            # << stationary version (from ADF)
acf(y_st, lag.max = 36)                                    # << number of lags
Box.test(y_st, lag = 12, type = "Ljung-Box")               # << joint H0: no autocorrelation up to lag
```

</details>

[↑ top](#time-series)

### PACF

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| correlation at lag k net of shorter lags | partial autocorrelation at lag k = 0 | stationary series | AR(p): cuts off after lag p; MA: decays gradually |

<details>
<summary><b>R skeleton</b></summary>

```r
# ==== PACF: correlation at lag k net of shorter lags (+ series / ACF / PACF in one view) ====
##############################################################################################
######################           INPUTS: CHANGE ONLY THIS BLOCK           ####################
##############################################################################################
data_obj  <- "df"                  ###### data frame with the series, or a ts object
time_col  <- "date"                ###### time column, or c("year", "month") / c("year", "quarter")
value_col <- "y"                   ###### value column
freq      <- "auto"                ###### "auto", 12, 4 or 1
log_y     <- FALSE                 ###### TRUE = use log(y)
d         <- "auto"                ###### differences: "auto" (ndiffs) or 0, 1, 2
D         <- "auto"                ###### seasonal differences: "auto" (nsdiffs) or 0, 1
lag_max   <- NULL                  ###### NULL = 3 seasons (monthly 36, quarterly 12), 20 for annual data
alpha     <- 0.05
out_png   <- "pacf.png"            ###### NULL = don't save
##############################################################################################
##############################  NOTHING TO CHANGE BELOW THIS LINE  ###########################
##############################################################################################
if (!exists("make_ts")) stop("Run the 'Series setup' block first.")
y <- make_ts(get(data_obj), time_col, value_col, freq)
if (log_y) { if (any(y <= 0)) stop("log_y = TRUE needs every value > 0."); y <- log(y) }
f <- frequency(y)
D_used <- if (identical(D, "auto")) (if (f > 1 && length(y) >= 3 * f) tryCatch(forecast::nsdiffs(y), error = function(e) 0) else 0) else D
z <- if (D_used > 0) diff(y, lag = f, differences = D_used) else y
d_used <- if (identical(d, "auto")) forecast::ndiffs(z) else d
if (d_used > 0) z <- diff(z, differences = d_used)
what <- paste(c(if (log_y) "log", if (D_used > 0) "szezonalis differencia", if (d_used > 0) paste0(d_used, ". differencia"),
                if (D_used + d_used == 0) "szint"), collapse = ", ")
message("PACF of: ", what, " (d = ", d_used, ", D = ", D_used, ")")

zn <- as.numeric(z); nz <- length(zn)
if (nz < 10) stop("Only ", nz, " observations after differencing: too few for a PACF.")
lag_max <- min(if (is.null(lag_max)) (if (f > 1) 3 * f else 20) else lag_max, nz - 2)
pa   <- pacf(zn, lag.max = lag_max, plot = FALSE)
a    <- acf(zn, lag.max = lag_max, plot = FALSE)
a$acf <- a$acf[-1, , , drop = FALSE]; a$lag <- a$lag[-1, , , drop = FALSE]            # drop lag 0 (always 1)
band <- qnorm(1 - alpha / 2) / sqrt(nz)
r    <- as.numeric(pa$acf); sig <- which(abs(r) > band)
p_hint <- if (!1 %in% sig) 0 else max(which(cumprod(seq_len(lag_max) %in% sig) == 1))

if (length(sig)) print(data.frame(lag = sig, pacf = round(r[sig], 3)), row.names = FALSE)
cat("Band: +/-", round(band, 3), " Significant lags:", if (length(sig)) paste(sig, collapse = ", ") else "none", "\n")
cat("If the PACF cuts off sharply: AR order p =", p_hint, " (gradual decay instead -> MA, read the ACF).\n")

draw <- function() {
  op <- par(no.readonly = TRUE); on.exit(par(op))
  layout(matrix(c(1, 1, 2, 3), 2, byrow = TRUE)); par(mar = c(4.5, 4.5, 3.5, 1))
  plot(z, col = "#1F4E79", xlab = "", ylab = "", main = paste0("Az elemzett idosor: ", what))
  if (d_used + D_used > 0) abline(h = 0, lty = 2, col = "grey50")
  plot(a, ci = 1 - alpha, main = "ACF", xlab = "Kesleltetes (periodus)", ylab = "Autokorrelacio")
  if (f > 1) abline(v = seq(f, lag_max, by = f), col = "grey80", lty = 3)
  plot(pa, ci = 1 - alpha, main = "PACF", xlab = "Kesleltetes (periodus)", ylab = "Parcialis autokorrelacio")
  if (f > 1) abline(v = seq(f, lag_max, by = f), col = "grey80", lty = 3)
}
plot_both(out_png, draw, 10, 7)
```

</details>

<details>
<summary><b>Secondary Code</b></summary>

```r
# y = ts object (see De-seasonalising)
y_st <- diff(y)                                            # << stationary version
pacf(y_st, lag.max = 36)                                   # << number of lags
forecast::ggtsdisplay(y_st)                                # series + ACF + PACF in one view
```

</details>

[↑ top](#time-series)

### Durbin-Watson

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| first-order autocorrelation in regression residuals | no autocorrelation | invalid with lagged y among the regressors | DW ≈ 2(1 − ρ): 2 = none, toward 0 = positive, toward 4 = negative |

<details>
<summary><b>R skeleton</b></summary>

```r
# ==== Durbin-Watson (+ Breusch-Godfrey): autocorrelation in the residuals of a time-ordered regression ====
##############################################################################################
######################           INPUTS: CHANGE ONLY THIS BLOCK           ####################
##############################################################################################
data_obj  <- "df"                  ###### data frame
time_col  <- "year"                ###### time column, or c("year", "month") / c("year", "quarter")
y_col     <- "y"                   ###### dependent variable
x_cols    <- c("x1", "x2")         ###### regressors; "trend" = linear time trend (created if not a column)
lagged_y  <- "auto"                ###### "auto", TRUE or FALSE: is lagged y among the regressors? (DW is invalid then)
freq      <- "auto"                ###### "auto", 12, 4 or 1
alpha     <- 0.05
out_png   <- "durbin_watson.png"   ###### NULL = don't save
##############################################################################################
##############################  NOTHING TO CHANGE BELOW THIS LINE  ###########################
##############################################################################################
if (!exists("prep_time_df")) stop("Run the 'Series setup' block first.")
d   <- prep_time_df(get(data_obj), time_col, c(y_col, x_cols), freq)       # sorted by time, numeric, no NA rows
fml <- as.formula(paste0("`", y_col, "` ~ ", paste0("`", x_cols, "`", collapse = " + ")))
fit <- lm(fml, data = d)
e   <- residuals(fit); n <- length(e); f <- attr(d, "freq")
if (n < 10) warning("Only ", n, " observations: autocorrelation tests have little power.", call. = FALSE)

if (identical(lagged_y, "auto")) lagged_y <- any(vapply(x_cols, function(x) is.numeric(d[[x]]) &&
  (grepl("lag", tolower(x)) || isTRUE(cor(d[[x]][-1], d[[y_col]][-n]) > 0.999)), TRUE))
rho <- cor(e[-1], e[-n])
dw  <- lmtest::dwtest(fit, alternative = "two.sided")
bgo <- max(1, min(if (f > 1) f else 2, floor(n / 5)))
bg  <- lmtest::bgtest(fit, order = bgo)
print(data.frame(test = c("Durbin-Watson (two-sided)", paste0("Breusch-Godfrey (order ", bgo, ")")),
                 statistic = round(c(dw$statistic, bg$statistic), 3), p = signif(c(dw$p.value, bg$p.value), 3)), row.names = FALSE)
cat("Residual rho(1) =", round(rho, 3), " -> DW ~ 2(1 - rho) =", round(2 * (1 - rho), 2),
    "(2 = none, toward 0 = positive, toward 4 = negative autocorrelation)\n")
p_use <- if (lagged_y) bg$p.value else dw$p.value
if (lagged_y) cat("Lagged y among the regressors: DW is biased toward 2 -> decide by Breusch-Godfrey.\n")
if (p_use < alpha) {
  cat("Autocorrelated residuals: OLS standard errors are wrong -> Newey-West (HAC) standard errors:\n")
  print(lmtest::coeftest(fit, vcov = sandwich::NeweyWest(fit)))
} else { cat("No significant autocorrelation: ordinary OLS inference is fine.\n"); print(lmtest::coeftest(fit)) }

draw <- function() {
  op <- par(no.readonly = TRUE); on.exit(par(op)); par(mfrow = c(1, 2), mar = c(5, 4.5, 3, 1))
  at <- unique(round(seq(1, n, length.out = min(n, 8))))
  plot(seq_len(n), e, type = "b", pch = 16, cex = 0.7, col = "#1F4E79", xaxt = "n", xlab = "Ido", ylab = "Rezidum",
       main = "Rezidumok idorendben"); axis(1, at = at, labels = d$.label[at], cex.axis = 0.8)
  abline(h = 0, lty = 2, col = "grey50")
  plot(e[-n], e[-1], pch = 16, col = "#1F4E7999", xlab = "Elozo periodus rezidumja e(t-1)", ylab = "Rezidum e(t)",
       main = paste0("Rezidum es elozo rezidum (rho = ", round(rho, 2), ", DW = ", round(dw$statistic, 2), ")"))
  abline(lm(e[-1] ~ e[-n]), col = "#B2182B", lwd = 2); abline(h = 0, v = 0, lty = 2, col = "grey60")
}
plot_both(out_png, draw, 11, 5)
```

</details>

<details>
<summary><b>Secondary Code</b></summary>

```r
fit <- lm(y ~ x1 + x2, data = df)                          # << time-ordered regression
lmtest::dwtest(fit)

lmtest::coeftest(fit, vcov = sandwich::NeweyWest(fit))     # if autocorrelated: HAC standard errors
```

</details>

[↑ top](#time-series)

### Chow test

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| structural break at a known date (or between two groups) | no break: same coefficients before and after | break date set in advance from theory (e.g. 2008, 2020); enough observations on both sides | reject → relationship changed: estimate separately or add a break dummy and interactions |

<details>
<summary><b>R skeleton</b></summary>

```r
# ==== Chow test: structural break at a known date (or between groups) + search for unknown breaks ====
##############################################################################################
######################           INPUTS: CHANGE ONLY THIS BLOCK           ####################
##############################################################################################
data_obj  <- "df"                  ###### data frame
time_col  <- "year"                ###### time column, or c("year", "month") / c("year", "quarter")
y_col     <- "y"                   ###### dependent variable
x_cols    <- c("x1")               ###### regressors; "trend" = linear time trend; NULL = mean only (level shift)
break_at  <- 2020                  ###### FIRST period of the new regime: 2020, "2020-03", "2020 Q2" or c(2020, 3)
group_col <- NULL                  ###### instead of a date: column splitting the sample into groups (e.g. "budapest"); NULL = time break
search_unknown <- TRUE             ###### also search all dates for the best break (strucchange::breakpoints)
freq      <- "auto"                ###### "auto", 12, 4 or 1
alpha     <- 0.05
out_png   <- "chow.png"            ###### NULL = don't save
##############################################################################################
##############################  NOTHING TO CHANGE BELOW THIS LINE  ###########################
##############################################################################################
if (!exists("prep_time_df")) stop("Run the 'Series setup' block first.")
rhs <- if (length(x_cols)) paste0("`", x_cols, "`", collapse = " + ") else "1"
fml <- as.formula(paste0("`", y_col, "` ~ ", rhs))
rss <- function(m) sum(residuals(m)^2)
x1  <- if (length(x_cols)) x_cols[1] else NULL

if (!is.null(group_col)) {                                           # ---- groups instead of dates ----
  d <- as.data.frame(get(data_obj))
  for (c in c(y_col, x_cols)) { c0 <- find_col(c, d); d[[c]] <- to_num(d[[c0]]) }
  d$.g <- factor(d[[find_col(group_col, d)]])
  d <- d[complete.cases(d[, c(y_col, x_cols, ".g")]), ]
  if (nlevels(d$.g) < 2) stop("group_col has only one value.")
  if (any(table(d$.g) <= length(x_cols) + 1)) stop("A group has too few rows: ", paste(names(table(d$.g)), table(d$.g), collapse = ", "))
  fit  <- lm(fml, data = d)
  fitg <- lm(as.formula(paste0("`", y_col, "` ~ (", rhs, ") * .g")), data = d)
  print(anova(fit, fitg))
  p_chow <- anova(fit, fitg)$`Pr(>F)`[2]
  cat(if (p_chow < alpha) "-> Coefficients differ between the groups: estimate separately or keep the interactions.\n" else
    "-> No significant difference: one pooled regression is fine.\n")
  draw <- function() {
    cols <- hcl.colors(nlevels(d$.g), "Dark 3")
    xv <- if (is.null(x1)) seq_len(nrow(d)) else d[[x1]]
    plot(xv, d[[y_col]], pch = 16, col = adjustcolor(cols[d$.g], 0.7), xlab = if (is.null(x1)) "Sorszam" else x1, ylab = y_col,
         main = paste0("Csoportok kozti elteres (Chow-tipusu F-teszt, p = ", signif(p_chow, 3), ")"))
    if (!is.null(x1)) for (i in seq_len(nlevels(d$.g))) { s <- d[d$.g == levels(d$.g)[i], ]
      if (nrow(s) > 1) abline(lm(s[[y_col]] ~ s[[x1]]), col = cols[i], lwd = 2) }
    legend("topleft", levels(d$.g), col = cols, pch = 16, lwd = 2, bty = "n", title = group_col)
  }
  plot_both(out_png, draw, 9, 6)
} else {                                                             # ---- known break date ----
  d <- prep_time_df(get(data_obj), time_col, c(y_col, x_cols), freq); f <- attr(d, "freq"); n <- nrow(d)
  bk <- if (is.numeric(break_at) && length(break_at) == 2) break_at[1] * f + break_at[2] - 1 else {
    tb <- parse_time(data.frame(break_at), freq = f); tb$year * f + tb$sub - 1 }
  bp <- sum(d$.key < bk)                                             # observations in the old regime
  fit <- lm(fml, data = d); k <- length(coef(fit))
  if (bp <= k || n - bp <= k) stop("Too few observations on one side of the break: before ", bp, ", after ", n - bp,
                                   "; each side needs more than ", k, " (number of coefficients).")
  f1 <- lm(fml, data = d[seq_len(bp), ]); f2 <- lm(fml, data = d[(bp + 1):n, ])
  if (anyNA(coef(f1)) || anyNA(coef(f2))) warning("A coefficient cannot be estimated on one side (constant regressor there).", call. = FALSE)
  Fst <- ((rss(fit) - rss(f1) - rss(f2)) / k) / ((rss(f1) + rss(f2)) / (n - 2 * k))
  p_chow <- pf(Fst, k, n - 2 * k, lower.tail = FALSE)
  cat("Break between", d$.label[bp], "and", d$.label[bp + 1], " | before:", bp, "obs, after:", n - bp, "obs\n")
  cat("Chow F(", k, ",", n - 2 * k, ") =", round(Fst, 3), " p =", signif(p_chow, 3),
      if (p_chow < alpha) "-> structural break: the relationship changed\n" else "-> no significant break\n")
  print(round(rbind(before = coef(f1), after = coef(f2)), 4))
  if (requireNamespace("strucchange", quietly = TRUE)) print(strucchange::sctest(fml, data = d, type = "Chow", point = bp))
  bps <- NULL
  if (search_unknown && requireNamespace("strucchange", quietly = TRUE)) {
    h <- max(k + 1, floor(0.15 * n))
    if (n >= 2 * h + 1) {
      bps <- strucchange::breakpoints(fml, data = d, h = h)
      found <- bps$breakpoints
      cat("Unknown-date search (BIC):", if (all(is.na(found))) "no break" else
        paste0("break after ", d$.label[found], collapse = "; "), "\n")
    } else message("Too few observations to search for unknown breaks.")
  }
  draw <- function() {
    at <- unique(round(seq(1, n, length.out = min(n, 8))))
    plot(seq_len(n), d[[y_col]], pch = 16, col = "grey45", xaxt = "n", xlab = "Ido", ylab = y_col,
         main = paste0("Strukturalis toresteszt (Chow): F = ", round(Fst, 2), ", p = ", signif(p_chow, 3)))
    axis(1, at = at, labels = d$.label[at], cex.axis = 0.8)
    lines(seq_len(bp), fitted(f1), col = "#1F4E79", lwd = 2.5); lines((bp + 1):n, fitted(f2), col = "#B2182B", lwd = 2.5)
    abline(v = bp + 0.5, lty = 2, lwd = 1.5)
    if (!is.null(bps) && !all(is.na(bps$breakpoints))) abline(v = bps$breakpoints + 0.5, lty = 3, col = "#2E7D32", lwd = 1.5)
    legend("topleft", c("megfigyelt", "illesztett: tores elott", "illesztett: tores utan", "megadott torespont",
                        if (!is.null(bps) && !all(is.na(bps$breakpoints))) "talalt torespont (BIC)"),
           col = c("grey45", "#1F4E79", "#B2182B", "black", "#2E7D32"), pch = c(16, NA, NA, NA, NA),
           lty = c(NA, 1, 1, 2, 3), lwd = c(NA, 2.5, 2.5, 1.5, 1.5), bty = "n", cex = 0.85)
  }
  plot_both(out_png, draw, 9, 6)
}
```

</details>

<details>
<summary><b>Secondary Code</b></summary>

```r
library(strucchange)
# df sorted by date; period = time column
bp <- max(which(df$period < 2020))                         # << last observation before the break
sctest(y ~ x1, data = df, type = "Chow", point = bp)

# unknown break date: search all candidate dates
bps <- breakpoints(y ~ x1, data = df)
summary(bps)

# same idea across groups (e.g. Budapest vs rest): do the coefficients differ?
df$g <- factor(df$x == "Budapest")                         # << group split
anova(lm(y ~ x1, data = df), lm(y ~ x1 * g, data = df))
```

</details>

[↑ top](#time-series)

### AR(p)

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| value driven by its own past values | – | stationarity (AR(1): \|φ\| < 1) | y_t = c + φ1·y_t−1 + … + φp·y_t−p + ε_t |

<details>
<summary><b>R skeleton</b></summary>

```r
# ==== AR(p): value driven by its own past values ====
##############################################################################################
######################           INPUTS: CHANGE ONLY THIS BLOCK           ####################
##############################################################################################
data_obj  <- "df"                  ###### data frame with the series, or a ts object
time_col  <- "date"                ###### time column, or c("year", "month") / c("year", "quarter")
value_col <- "y"                   ###### value column
freq      <- "auto"                ###### "auto", 12, 4 or 1
log_y     <- FALSE                 ###### TRUE = model log(y)
d         <- "auto"                ###### differences before fitting: "auto" (ndiffs) or 0, 1, 2
D         <- "auto"                ###### seasonal differences: "auto" (nsdiffs) or 0, 1
p         <- "auto"                ###### AR order: "auto" (lowest AIC) or a number
p_max     <- 8                     ###### largest p tried with "auto"
alpha     <- 0.05
out_png   <- "ar_model.png"        ###### NULL = don't save
##############################################################################################
##############################  NOTHING TO CHANGE BELOW THIS LINE  ###########################
##############################################################################################
if (!exists("make_ts")) stop("Run the 'Series setup' block first.")
y <- make_ts(get(data_obj), time_col, value_col, freq)
if (log_y) { if (any(y <= 0)) stop("log_y = TRUE needs every value > 0."); y <- log(y) }
f <- frequency(y)
D_used <- if (identical(D, "auto")) (if (f > 1 && length(y) >= 3 * f) tryCatch(forecast::nsdiffs(y), error = function(e) 0) else 0) else D
z <- if (D_used > 0) diff(y, lag = f, differences = D_used) else y
d_used <- if (identical(d, "auto")) forecast::ndiffs(z) else d
if (d_used > 0) z <- diff(z, differences = d_used)                     # stationary series (still a ts)
what <- paste(c(if (log_y) "log", if (D_used > 0) "szezonalis differencia", if (d_used > 0) paste0(d_used, ". differencia"),
                if (D_used + d_used == 0) "szint"), collapse = ", ")
message("Modelling: ", what, " (d = ", d_used, ", D = ", D_used, ")")
p_max <- max(1, min(p_max, floor(length(z) / 4)))

if (identical(p, "auto")) {
  aic <- sapply(0:p_max, function(k) tryCatch(suppressMessages(safe_arima(z, c(k, 0, 0)))$aicc, error = function(e) NA))
  print(data.frame(p = 0:p_max, AICc = round(aic, 2)), row.names = FALSE)
  p <- (0:p_max)[which.min(aic)]; cat("-> p =", p, "(lowest AICc)\n")
}
fit <- safe_arima(z, c(p, 0, 0))
print(lmtest::coeftest(fit))
phi <- coef(fit)[grepl("^ar", names(coef(fit)))]
if (length(phi)) { rt <- min(Mod(polyroot(c(1, -phi))))
  cat("Smallest |root| of the AR polynomial =", round(rt, 3), if (rt > 1) "-> stationary\n" else "-> NOT stationary: difference more\n") }
lb <- Box.test(residuals(fit), lag = min(max(10, 2 * f, p + 3), length(z) - 1), type = "Ljung-Box", fitdf = p)
cat("Ljung-Box on residuals: p =", signif(lb$p.value, 3),
    if (lb$p.value < alpha) "-> residuals still autocorrelated: raise p or add MA terms\n" else "-> white noise: model is adequate\n")

draw <- function() {
  op <- par(no.readonly = TRUE); on.exit(par(op)); layout(matrix(1:2), heights = c(2, 1.2)); par(mar = c(4.5, 4.5, 3.5, 1))
  plot(z, col = "grey55", lwd = 1.2, xlab = "", ylab = "",
       main = paste0("AR(", p, ") modell: megfigyelt es illesztett ertekek",
                     " (", what, ")"))
  lines(fitted(fit), col = "#B2182B", lwd = 1.8)
  legend("topleft", c("megfigyelt", "illesztett"), col = c("grey55", "#B2182B"), lwd = c(1.2, 1.8), bty = "n")
  ra <- acf(as.numeric(residuals(fit)), plot = FALSE, lag.max = min(24, length(z) - 2))
  ra$acf <- ra$acf[-1, , , drop = FALSE]; ra$lag <- ra$lag[-1, , , drop = FALSE]
  plot(ra, main = "A rezidumok autokorrelacioja", xlab = "Kesleltetes (periodus)", ylab = "ACF")
}
plot_both(out_png, draw, 9, 7)
```

</details>

<details>
<summary><b>Secondary Code</b></summary>

```r
# y = ts object (see De-seasonalising)
y_st <- diff(y)                                            # << stationary series
fit_ar <- arima(y_st, order = c(2, 0, 0))                  # << p
fit_ar
ar(y_st, order.max = 12, aic = TRUE)                       # picks p by AIC
```

</details>

[↑ top](#time-series)

### MA(q)

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| value driven by past shocks | – | invertibility | y_t = μ + ε_t + θ1·ε_t−1 + … + θq·ε_t−q |

<details>
<summary><b>R skeleton</b></summary>

```r
# ==== MA(q): value driven by past shocks ====
##############################################################################################
######################           INPUTS: CHANGE ONLY THIS BLOCK           ####################
##############################################################################################
data_obj  <- "df"                  ###### data frame with the series, or a ts object
time_col  <- "date"                ###### time column, or c("year", "month") / c("year", "quarter")
value_col <- "y"                   ###### value column
freq      <- "auto"                ###### "auto", 12, 4 or 1
log_y     <- FALSE                 ###### TRUE = model log(y)
d         <- "auto"                ###### differences before fitting: "auto" (ndiffs) or 0, 1, 2
D         <- "auto"                ###### seasonal differences: "auto" (nsdiffs) or 0, 1
q         <- "auto"                ###### MA order: "auto" (lowest AIC) or a number
q_max     <- 8                     ###### largest q tried with "auto"
alpha     <- 0.05
out_png   <- "ma_model.png"        ###### NULL = don't save
##############################################################################################
##############################  NOTHING TO CHANGE BELOW THIS LINE  ###########################
##############################################################################################
if (!exists("make_ts")) stop("Run the 'Series setup' block first.")
y <- make_ts(get(data_obj), time_col, value_col, freq)
if (log_y) { if (any(y <= 0)) stop("log_y = TRUE needs every value > 0."); y <- log(y) }
f <- frequency(y)
D_used <- if (identical(D, "auto")) (if (f > 1 && length(y) >= 3 * f) tryCatch(forecast::nsdiffs(y), error = function(e) 0) else 0) else D
z <- if (D_used > 0) diff(y, lag = f, differences = D_used) else y
d_used <- if (identical(d, "auto")) forecast::ndiffs(z) else d
if (d_used > 0) z <- diff(z, differences = d_used)                     # stationary series (still a ts)
what <- paste(c(if (log_y) "log", if (D_used > 0) "szezonalis differencia", if (d_used > 0) paste0(d_used, ". differencia"),
                if (D_used + d_used == 0) "szint"), collapse = ", ")
message("Modelling: ", what, " (d = ", d_used, ", D = ", D_used, ")")
q_max <- max(1, min(q_max, floor(length(z) / 4)))

if (identical(q, "auto")) {
  aic <- sapply(0:q_max, function(k) tryCatch(suppressMessages(safe_arima(z, c(0, 0, k)))$aicc, error = function(e) NA))
  print(data.frame(q = 0:q_max, AICc = round(aic, 2)), row.names = FALSE)
  q <- (0:q_max)[which.min(aic)]; cat("-> q =", q, "(lowest AICc)\n")
}
fit <- safe_arima(z, c(0, 0, q))
print(lmtest::coeftest(fit))
theta <- coef(fit)[grepl("^ma", names(coef(fit)))]
if (length(theta)) { rt <- min(Mod(polyroot(c(1, theta))))
  cat("Smallest |root| of the MA polynomial =", round(rt, 3), if (rt > 1.001) "-> invertible\n" else
      "-> NOT invertible (root on the unit circle): series is probably over-differenced, try d - 1\n") }
lb <- Box.test(residuals(fit), lag = min(max(10, 2 * f, q + 3), length(z) - 1), type = "Ljung-Box", fitdf = q)
cat("Ljung-Box on residuals: p =", signif(lb$p.value, 3),
    if (lb$p.value < alpha) "-> residuals still autocorrelated: raise q or add AR terms\n" else "-> white noise: model is adequate\n")

draw <- function() {
  op <- par(no.readonly = TRUE); on.exit(par(op)); layout(matrix(1:2), heights = c(2, 1.2)); par(mar = c(4.5, 4.5, 3.5, 1))
  plot(z, col = "grey55", lwd = 1.2, xlab = "", ylab = "",
       main = paste0("MA(", q, ") modell: megfigyelt es illesztett ertekek",
                     " (", what, ")"))
  lines(fitted(fit), col = "#B2182B", lwd = 1.8)
  legend("topleft", c("megfigyelt", "illesztett"), col = c("grey55", "#B2182B"), lwd = c(1.2, 1.8), bty = "n")
  ra <- acf(as.numeric(residuals(fit)), plot = FALSE, lag.max = min(24, length(z) - 2))
  ra$acf <- ra$acf[-1, , , drop = FALSE]; ra$lag <- ra$lag[-1, , , drop = FALSE]
  plot(ra, main = "A rezidumok autokorrelacioja", xlab = "Kesleltetes (periodus)", ylab = "ACF")
}
plot_both(out_png, draw, 9, 7)
```

</details>

<details>
<summary><b>Secondary Code</b></summary>

```r
# y = ts object (see De-seasonalising)
y_st <- diff(y)                                            # << stationary series
fit_ma <- arima(y_st, order = c(0, 0, 1))                  # << q
fit_ma
```

</details>

[↑ top](#time-series)

### ARIMA(p, d, q)

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| AR + MA on a series differenced d times | – | stationary after differencing; residuals white noise (Ljung-Box) | d from ADF; p from PACF, q from ACF; pick by lowest AIC / BIC |

<details>
<summary><b>R skeleton</b></summary>

```r
# ==== ARIMA(p, d, q)(P, D, Q): fit on train, score on a held-out final period, then forecast ahead ====
##############################################################################################
######################           INPUTS: CHANGE ONLY THIS BLOCK           ####################
##############################################################################################
data_obj  <- "df"                  ###### data frame with the series, or a ts object
time_col  <- "date"                ###### time column, or c("year", "month") / c("year", "quarter")
value_col <- "y"                   ###### value column
freq      <- "auto"                ###### "auto", 12, 4 or 1
h         <- 12                    ###### periods held out for testing (0 = no test, fit on everything)
h_future  <- 12                    ###### periods to forecast beyond the data
order     <- NULL                  ###### NULL = auto.arima; or manual c(p, d, q), e.g. c(1, 1, 1)
seasonal_order <- NULL             ###### with a manual order: c(P, D, Q), e.g. c(0, 1, 1); NULL = no seasonal part
log_y     <- "auto"                ###### "auto" (log if the swing grows with the level), TRUE or FALSE
level     <- c(80, 95)             ###### prediction-interval coverages
out_png   <- "arima_forecast.png"  ###### NULL = don't save
##############################################################################################
##############################  NOTHING TO CHANGE BELOW THIS LINE  ###########################
##############################################################################################
if (!exists("make_ts")) stop("Run the 'Series setup' block first.")
library(forecast)
y <- make_ts(get(data_obj), time_col, value_col, freq)
f <- frequency(y); n <- length(y)
min_train <- max(2 * f + 2, 10)
if (h > n - min_train) { h_new <- max(0, n - min_train)
  message("h = ", h, " leaves too short a training set (n = ", n, ") -> h = ", h_new, "."); h <- h_new }

if (identical(log_y, "auto")) log_y <- all(y > 0) && isTRUE(BoxCox.lambda(y, lower = 0, upper = 1) < 0.5)
if (log_y && any(y <= 0)) { message("Values <= 0: log not possible -> log_y = FALSE."); log_y <- FALSE }
lam <- if (log_y) 0 else NULL
message("log scale: ", log_y)

fit_fun <- function(x) {
  if (is.null(order)) auto.arima(x, seasonal = f > 1, lambda = lam, biasadj = log_y, stepwise = length(x) > 150, approximation = FALSE)
  else safe_arima(x, order, if (is.null(seasonal_order) || f == 1) c(0, 0, 0) else seasonal_order, lambda = lam, biasadj = log_y)
}
train <- ts(y[1:(n - h)], start = start(y), frequency = f)
test  <- if (h > 0) ts(y[(n - h + 1):n], start = tsp(y)[1] + (n - h) / f, frequency = f) else NULL

fit <- fit_fun(train)
print(fit)
ao <- arimaorder(fit); k <- sum(ao[c("p", "q", "P", "Q")], na.rm = TRUE)
lb <- Box.test(residuals(fit), lag = min(max(2 * f, 10), length(train) - 1), type = "Ljung-Box", fitdf = k)
cat("Model:", as.character(fit), " | Ljung-Box on residuals p =", signif(lb$p.value, 3),
    if (lb$p.value < 0.05) "-> residuals autocorrelated: try another order\n" else "-> white noise\n")

if (h > 0) {
  fc <- forecast(fit, h = h, level = level)
  acc <- fc_errors(test, fc, train)
  cat("\nTest-period accuracy (", h, " periods; lower is better):\n"); print(round(acc[, , drop = FALSE], 3))
  cat(if (acc["model", "RMSE"] < min(acc[-1, "RMSE"])) "-> The model beats the naive benchmark(s).\n" else
    "-> The model does NOT beat a naive benchmark: report that honestly.\n")
}
final    <- fit_fun(y)                                                # refit on all data for the real forecast
fc_final <- forecast(final, h = h_future, level = level)
cat("\nForecast with", as.character(final), ":\n"); print(fc_final)

draw <- function() {
  op <- par(no.readonly = TRUE); on.exit(par(op)); par(mfrow = c(if (h > 0) 2 else 1, 1), mar = c(4, 4.5, 3, 1))
  if (h > 0) {
    plot(fc, main = paste0("Elorejelzes a visszatartott idoszakra: ", as.character(fit)), xlab = "Ido", ylab = value_col)
    lines(test, col = "#B2182B", lwd = 2)
    legend("topleft", c("tanito minta", "elorejelzes", "tenyleges (teszt)"), col = c("black", "#0072B2", "#B2182B"),
           lwd = 2, bty = "n", cex = 0.85)
  }
  plot(fc_final, main = paste0("Elorejelzes a kovetkezo ", h_future, " periodusra (", paste0(level, "%", collapse = " es "),
                               " predikcios intervallum)"), xlab = "Ido", ylab = value_col)
}
plot_both(out_png, draw, 10, if (h > 0) 9 else 5)
```

</details>

<details>
<summary><b>Secondary Code</b></summary>

```r
# y = ts object (see De-seasonalising)
library(forecast)
h <- 12                                                    # << periods held out / forecast
train <- head(y, length(y) - h)
test  <- tail(y, h)

fit <- auto.arima(train, seasonal = TRUE)                  # automatic (p,d,q)(P,D,Q)
fit_man <- Arima(train, order = c(1, 1, 1),                # << p, d, q
                 seasonal = c(0, 1, 1))                    # << P, D, Q
summary(fit)                                               # AIC, BIC
checkresiduals(fit)                                        # Ljung-Box on residuals

fc <- forecast(fit, h = h)
plot(fc); lines(test, col = "red")
accuracy(fc, test)                                         # MAE, RMSE, MAPE on train and test
```

</details>

[↑ top](#time-series)

### Prediction intervals

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| range a future value will fall in with a given probability | – | residuals roughly normal and white noise (else bootstrap the intervals) | 95% PI is wider than the CI of the mean and widens with the horizon; always show it with the point forecast |

<details>
<summary><b>R skeleton</b></summary>

```r
# ==== Prediction intervals: time-series forecast (mode "ts") or a new observation in a regression (mode "regression") ====
##############################################################################################
######################           INPUTS: CHANGE ONLY THIS BLOCK           ####################
##############################################################################################
mode      <- "ts"                  ###### "ts" (ARIMA forecast) or "regression" (lm)
data_obj  <- "df"                  ###### data frame (or a ts object in mode "ts")
level     <- c(80, 95)             ###### coverages
out_png   <- "prediction_intervals.png"  ###### NULL = don't save
# -- mode "ts" --
time_col  <- "date"                ###### time column, or c("year", "month") / c("year", "quarter")
value_col <- "y"                   ###### value column
freq      <- "auto"                ###### "auto", 12, 4 or 1
model_obj <- NULL                  ###### name of an ARIMA already fitted (e.g. "final" from the ARIMA block); NULL = auto.arima
h         <- 12                    ###### forecast horizon
bootstrap <- "auto"                ###### "auto" (if residuals are not normal), TRUE or FALSE
# -- mode "regression" --
y_col     <- "y"                   ###### dependent variable
x_cols    <- c("x1")               ###### regressors
new_x     <- list(x1 = c(50, 80))  ###### values of the regressors for the new observation(s); every x_col needs a value
##############################################################################################
##############################  NOTHING TO CHANGE BELOW THIS LINE  ###########################
##############################################################################################
if (!exists("make_ts")) stop("Run the 'Series setup' block first.")
if (mode == "ts") {
  library(forecast)
  pi_fit <- if (!is.null(model_obj)) get(model_obj) else {
    y <- make_ts(get(data_obj), time_col, value_col, freq)
    auto.arima(y, seasonal = frequency(y) > 1, approximation = FALSE) }
  e <- na.omit(as.numeric(residuals(pi_fit)))
  sw <- if (length(e) >= 3 && length(e) <= 5000) shapiro.test(e)$p.value else NA
  if (identical(bootstrap, "auto")) bootstrap <- isTRUE(sw < 0.05)
  cat("Model:", as.character(pi_fit), " | Shapiro-Wilk on residuals p =", signif(sw, 3),
      if (bootstrap) "-> intervals bootstrapped from the residuals\n" else "-> normal-theory intervals\n")
  pi_fc <- forecast(pi_fit, h = h, level = level, bootstrap = bootstrap, npaths = 2000)
  f <- frequency(pi_fc$mean); k0 <- round(tsp(pi_fc$mean)[1] * f)
  tab <- data.frame(period = time_label(k0 + 0:(h - 1), f), forecast = round(as.numeric(pi_fc$mean), 3))
  for (i in seq_along(level)) { tab[[paste0("lo", level[i])]] <- round(as.numeric(pi_fc$lower[, i]), 3)
                                tab[[paste0("hi", level[i])]] <- round(as.numeric(pi_fc$upper[, i]), 3) }
  print(tab, row.names = FALSE)
  cat("Read: with", max(level), "% probability the value of", tab$period[1], "falls in [", tab[1, ncol(tab) - 1], ",",
      tab[1, ncol(tab)], "]; the band widens with the horizon.\n")
  draw <- function() plot(pi_fc, main = paste0("Elorejelzes predikcios intervallumokkal (", paste0(level, "%", collapse = ", "), ")"),
                          xlab = "Ido", ylab = if (is.null(model_obj)) value_col else "")
  plot_both(out_png, draw, 9, 5.5)
} else {
  d <- as.data.frame(get(data_obj))
  for (c in c(y_col, x_cols)) { c0 <- find_col(c, d)
    d[[c]] <- tryCatch(to_num(d[[c0]]), error = function(e) { message("'", c, "' is categorical."); factor(d[[c0]]) }) }
  d <- d[complete.cases(d[, c(y_col, x_cols)]), ]
  miss <- setdiff(x_cols, names(new_x)); if (length(miss)) stop("new_x has no value for: ", paste(miss, collapse = ", "))
  nd <- as.data.frame(new_x[x_cols], stringsAsFactors = FALSE)
  for (c in x_cols) if (is.factor(d[[c]])) {
    bad <- setdiff(nd[[c]], levels(d[[c]])); if (length(bad)) stop("'", c, "' has no level ", paste(bad, collapse = ", "),
                                                                    ". Levels: ", paste(levels(d[[c]]), collapse = ", "))
    nd[[c]] <- factor(nd[[c]], levels = levels(d[[c]])) } else nd[[c]] <- to_num(nd[[c]])
  fit_lm <- lm(as.formula(paste0("`", y_col, "` ~ ", paste0("`", x_cols, "`", collapse = " + "))), data = d)
  out <- nd
  for (lv in level) {
    pr <- predict(fit_lm, newdata = nd, interval = "prediction", level = lv / 100)
    ci <- predict(fit_lm, newdata = nd, interval = "confidence", level = lv / 100)
    out$fit <- round(pr[, "fit"], 3)
    out[[paste0("PI", lv, "_lo")]] <- round(pr[, "lwr"], 3); out[[paste0("PI", lv, "_hi")]] <- round(pr[, "upr"], 3)
    out[[paste0("CI", lv, "_lo")]] <- round(ci[, "lwr"], 3); out[[paste0("CI", lv, "_hi")]] <- round(ci[, "upr"], 3)
  }
  print(out, row.names = FALSE)
  cat("PI = where ONE new observation falls; CI = where the MEAN of y at these x values lies (always narrower).\n")
  rng <- sapply(x_cols, function(c) is.numeric(d[[c]]) && any(nd[[c]] < min(d[[c]]) | nd[[c]] > max(d[[c]])))
  if (any(rng)) cat("Warning: new values outside the observed range of", paste(x_cols[rng], collapse = ", "), "-> extrapolation.\n")
  if (length(x_cols) == 1 && is.numeric(d[[x_cols]])) {
    draw <- function() {
      x <- d[[x_cols]]; g <- data.frame(seq(min(x, nd[[1]]), max(x, nd[[1]]), length.out = 200)); names(g) <- x_cols
      lv <- max(level); pr <- predict(fit_lm, g, interval = "prediction", level = lv / 100)
      ci <- predict(fit_lm, g, interval = "confidence", level = lv / 100)
      plot(x, d[[y_col]], pch = 16, col = "#1F4E7966", xlab = x_cols, ylab = y_col, ylim = range(pr, d[[y_col]]),
           main = paste0("Konfidencia- es predikcios intervallum (", lv, "%)"))
      polygon(c(g[[1]], rev(g[[1]])), c(pr[, 2], rev(pr[, 3])), col = "#9ECAE155", border = NA)
      polygon(c(g[[1]], rev(g[[1]])), c(ci[, 2], rev(ci[, 3])), col = "#3182BD66", border = NA)
      lines(g[[1]], pr[, 1], lwd = 2, col = "#08306B")
      points(nd[[1]], out$fit, pch = 18, cex = 2, col = "#B2182B")
      legend("topleft", c("illesztett egyenes", "konfidenciaintervallum (atlag)", "predikcios intervallum (uj megfigyeles)", "uj pont becslese"),
             col = c("#08306B", "#3182BD", "#9ECAE1", "#B2182B"), lwd = c(2, 8, 8, NA), pch = c(NA, NA, NA, 18), bty = "n", cex = 0.85)
    }
    plot_both(out_png, draw, 9, 6)
  }
}
```

</details>

<details>
<summary><b>Secondary Code</b></summary>

```r
library(forecast)
# fit = ARIMA from the ARIMA skeleton
fc <- forecast(fit, h = 12, level = c(80, 95))             # << horizon, coverage levels
fc                                                         # point forecast + Lo/Hi bounds
plot(fc)
# fc <- forecast(fit, h = 12, bootstrap = TRUE)            # non-normal residuals

# regression: interval for a new observation vs CI for the mean
fit_lm <- lm(y ~ x1, data = df)
new <- data.frame(x1 = 50)                                 # << new x value
predict(fit_lm, newdata = new, interval = "prediction", level = 0.95)
predict(fit_lm, newdata = new, interval = "confidence", level = 0.95)
```

</details>

[↑ top](#time-series)

### Granger causality

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| does past x improve the forecast of y | x does not Granger-cause y (lags of x jointly 0) | both series stationary; lag length chosen | F-test; shows predictive lead, not true causation |

<details>
<summary><b>R skeleton</b></summary>

```r
# ==== Granger causality: does the past of x improve the forecast of y (and the reverse)? ====
##############################################################################################
######################           INPUTS: CHANGE ONLY THIS BLOCK           ####################
##############################################################################################
data_obj  <- "df"                  ###### data frame holding both series
time_col  <- "date"                ###### time column, or c("year", "month") / c("year", "quarter")
y_col     <- "y"                   ###### series to be forecast
x_col     <- "x"                   ###### candidate leading series
order     <- "auto"                ###### lags: "auto" (lowest AIC up to max_order) or a number
max_order <- 8
d         <- "auto"                ###### differences applied to BOTH series: "auto" (larger ndiffs of the two) or 0, 1, 2
freq      <- "auto"                ###### "auto", 12, 4 or 1
alpha     <- 0.05
out_png   <- "granger.png"         ###### NULL = don't save
##############################################################################################
##############################  NOTHING TO CHANGE BELOW THIS LINE  ###########################
##############################################################################################
if (!exists("prep_time_df")) stop("Run the 'Series setup' block first.")
dd <- prep_time_df(get(data_obj), time_col, c(y_col, x_col), freq)       # sorted, numeric, rows with NA dropped
yy <- dd[[y_col]]; xx <- dd[[x_col]]
if (!is.numeric(yy) || !is.numeric(xx)) stop("Both series must be numeric.")
d_used <- if (identical(d, "auto")) max(forecast::ndiffs(yy), forecast::ndiffs(xx)) else d
if (d_used > 0) { yy <- diff(yy, differences = d_used); xx <- diff(xx, differences = d_used) }
lab <- dd$.label[(d_used + 1):nrow(dd)]; n <- length(yy)
message("Both series differenced ", d_used, " time(s); n = ", n)
max_order <- max(1, min(max_order, floor((n - 1) / 4)))

if (identical(order, "auto")) {                                         # lag length by AIC on a common sample
  E <- embed(cbind(yy, xx), max_order + 1)
  aic <- sapply(1:max_order, function(k) AIC(lm(E[, 1] ~ E[, 2 + seq_len(2 * k)])))
  order <- which.min(aic); cat("Lag length by AIC:", order, "\n")
}
g <- data.frame(yy = yy, xx = xx)
r1 <- lmtest::grangertest(yy ~ xx, order = order, data = g)            # H0: x does not Granger-cause y
r2 <- lmtest::grangertest(xx ~ yy, order = order, data = g)            # reverse direction
res <- data.frame(direction = c(paste(x_col, "->", y_col), paste(y_col, "->", x_col)), lags = order,
                  F = round(c(r1$F[2], r2$F[2]), 3), p = signif(c(r1$`Pr(>F)`[2], r2$`Pr(>F)`[2]), 3))
res$conclusion <- ifelse(res$p < alpha, "Granger-causes (past helps the forecast)", "no predictive lead")
print(res, row.names = FALSE)
if (all(res$p < alpha)) cat("Both directions significant: feedback, or a common driver behind both.\n")
cat("Granger causality = predictive lead, not proof of a causal effect.\n")

draw <- function() {
  op <- par(no.readonly = TRUE); on.exit(par(op)); par(mfrow = c(2, 1), mar = c(4, 4.5, 3, 1))
  at <- unique(round(seq(1, n, length.out = min(n, 8))))
  plot(seq_len(n), scale(yy), type = "l", lwd = 2, col = "#1F4E79", xaxt = "n", xlab = "Ido", ylab = "Standardizalt ertek",
       ylim = range(scale(yy), scale(xx)),
       main = paste0("A ket idosor (standardizalva", if (d_used > 0) paste0(", ", d_used, ". differencia") else "", ")"))
  lines(seq_len(n), scale(xx), lwd = 2, col = "#B2182B"); axis(1, at = at, labels = lab[at], cex.axis = 0.8)
  legend("topleft", c(y_col, x_col), col = c("#1F4E79", "#B2182B"), lwd = 2, bty = "n")
  cc <- ccf(xx, yy, lag.max = min(2 * order + 4, n - 2), plot = FALSE)
  plot(cc, main = paste0("Keresztkorrelacio: ", x_col, "(t+k) es ", y_col, "(t)"),
       xlab = paste0("Kesleltetes k (negativ: ", x_col, " megelozi ", y_col, "-t)"), ylab = "Korrelacio")
}
plot_both(out_png, draw, 9, 8)
```

</details>

<details>
<summary><b>Secondary Code</b></summary>

```r
# x, y numeric and sorted by date
dx <- diff(df$x)                                           # stationary versions of both series
dy <- diff(df$y)
lmtest::grangertest(dy ~ dx, order = 4)                    # << lags; H0: x does not Granger-cause y
lmtest::grangertest(dx ~ dy, order = 4)                    # reverse direction
```

</details>

[↑ top](#time-series)

### MAE

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| mean absolute forecast error | – | – | in units of y; less sensitive to outliers |

<details>
<summary><b>R skeleton</b></summary>

```r
# ==== MAE: mean absolute forecast error, against naive benchmarks ====
##############################################################################################
######################           INPUTS: CHANGE ONLY THIS BLOCK           ####################
##############################################################################################
actual_obj <- "test"               ###### actual values: a ts / vector name, or a column like "df$y"
pred_obj   <- "fc"                 ###### forecast: a forecast object, ts, vector, or "df$pred"
train_obj  <- "train"              ###### training series for the naive benchmarks; NULL = no benchmark
##############################################################################################
##############################  NOTHING TO CHANGE BELOW THIS LINE  ###########################
##############################################################################################
if (!exists("fc_errors")) stop("Run the 'Series setup' block first.")
acc <- fc_errors(actual_obj, pred_obj, train_obj)
cat("MAE =", round(acc["model", "MAE"], 4), "over", length(attr(acc, "actual")), "periods (units of y)\n")
if (nrow(acc) > 1) {
  print(round(acc[, "MAE", drop = FALSE], 4))
  cat("Model / best naive =", round(acc["model", "MAE"] / min(acc[-1, "MAE"]), 3), "(< 1: the model beats the benchmark)\n")
}
```

</details>

<details>
<summary><b>Secondary Code</b></summary>

```r
# train, test, fc from the ARIMA skeleton
mean(abs(as.numeric(test) - as.numeric(fc$mean)))

forecast::accuracy(forecast::snaive(train, h = length(test)), test)  # benchmark: seasonal naive
```

</details>

[↑ top](#time-series)

### RMSE

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| square root of mean squared forecast error | – | – | penalises large misses; always ≥ MAE |

<details>
<summary><b>R skeleton</b></summary>

```r
# ==== RMSE: square root of the mean squared forecast error, against naive benchmarks ====
##############################################################################################
######################           INPUTS: CHANGE ONLY THIS BLOCK           ####################
##############################################################################################
actual_obj <- "test"               ###### actual values: a ts / vector name, or a column like "df$y"
pred_obj   <- "fc"                 ###### forecast: a forecast object, ts, vector, or "df$pred"
train_obj  <- "train"              ###### training series for the naive benchmarks; NULL = no benchmark
##############################################################################################
##############################  NOTHING TO CHANGE BELOW THIS LINE  ###########################
##############################################################################################
if (!exists("fc_errors")) stop("Run the 'Series setup' block first.")
acc <- fc_errors(actual_obj, pred_obj, train_obj)
cat("RMSE =", round(acc["model", "RMSE"], 4), " MAE =", round(acc["model", "MAE"], 4),
    " RMSE/MAE =", round(acc["model", "RMSE"] / acc["model", "MAE"], 2), "(well above 1: a few large misses dominate)\n")
if (nrow(acc) > 1) {
  print(round(acc[, c("RMSE", "MAE")], 4))
  cat("Model / best naive (RMSE) =", round(acc["model", "RMSE"] / min(acc[-1, "RMSE"]), 3), "(< 1: the model beats the benchmark)\n")
}
```

</details>

<details>
<summary><b>Secondary Code</b></summary>

```r
# train, test, fc from the ARIMA skeleton
sqrt(mean((as.numeric(test) - as.numeric(fc$mean))^2))
```

</details>

[↑ top](#time-series)

### MAPE

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| mean absolute forecast error in % | – | y never zero or close to it | scale-free, so it compares series in different units; explodes near zero |

<details>
<summary><b>R skeleton</b></summary>

```r
# ==== MAPE: mean absolute forecast error in %, against naive benchmarks ====
##############################################################################################
######################           INPUTS: CHANGE ONLY THIS BLOCK           ####################
##############################################################################################
actual_obj <- "test"               ###### actual values: a ts / vector name, or a column like "df$y"
pred_obj   <- "fc"                 ###### forecast: a forecast object, ts, vector, or "df$pred"
train_obj  <- "train"              ###### training series for the naive benchmarks; NULL = no benchmark
##############################################################################################
##############################  NOTHING TO CHANGE BELOW THIS LINE  ###########################
##############################################################################################
if (!exists("fc_errors")) stop("Run the 'Series setup' block first.")
acc <- fc_errors(actual_obj, pred_obj, train_obj)
a <- attr(acc, "actual")
n0 <- sum(abs(a) <= 1e-9); small <- sum(abs(a) < 0.05 * median(abs(a)))
if (n0) cat(n0, "actual value(s) equal 0: left out of MAPE (division by zero).\n")
if (small > n0) cat("Some actual values are close to 0: MAPE is inflated -> quote sMAPE as well.\n")
if (any(a < 0)) cat("Series has negative values: MAPE is hard to interpret -> prefer MAE / RMSE.\n")
cat("MAPE =", round(acc["model", "MAPE"], 2), "%   sMAPE =", round(acc["model", "sMAPE"], 2), "%\n")
if (nrow(acc) > 1) {
  print(round(acc[, c("MAPE", "sMAPE")], 2))
  cat("Model / best naive (MAPE) =", round(acc["model", "MAPE"] / min(acc[-1, "MAPE"]), 3), "(< 1: the model beats the benchmark)\n")
}
```

</details>

<details>
<summary><b>Secondary Code</b></summary>

```r
# test, fc from the ARIMA skeleton
actual <- as.numeric(test); pred <- as.numeric(fc$mean)
mean(abs((actual - pred) / actual)) * 100
```

</details>

[↑ top](#time-series)
