# Startup

[← Back to index](README.md)

Run this first on a new data set. Columns can be picked by position (`7:13`), by name range (`list(c("KOR", "ISKOLA"))`) or by pattern (`"~^ln_"`), so you never type hundreds of names.

| Method | Use |
| --- | --- |
| [Data prep: column types, logs, histograms, correlation heatmap](#data-prep-column-types-logs-histograms-correlation-heatmap) | first look at a big data set: set column types by ranges, log skewed variables, check distributions and correlations |

### Data prep: column types, logs, histograms, correlation heatmap

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| first look at a big data set: set column types by ranges, log skewed variables, check distributions and correlations | – | numbers stored as text are converted (decimal comma, space separators); log needs values > 0 (or log(1 + x)) | messages show values that could not be read as numbers; skewed histogram → use the ln_ version; heatmap: navy = positive, red = negative, \|r\| > 0.8 = redundant pair |

<details>
<summary><b>R skeleton</b></summary>

```r
# ==== Data prep: convert column ranges, log, histograms, correlation heatmap ====
library(ggplot2)

##############################################################################################
##############################################################################################
######################           INPUTS: CHANGE ONLY THIS BLOCK           ####################
##############################################################################################
##############################################################################################

data_file <- "data.csv"        ###### .csv (; separator, decimal comma) or .xlsx; NULL = use df already in R

###### HOW TO PICK COLUMNS (works in every input below, mix freely inside list()):
######   positions:        7:13   or  c(3:5, 20:40)
######   name range:       list(c("KOR", "ISKOLA"))         = every column from KOR to ISKOLA
######   pattern:          "~^ln_"  (all columns starting with ln_),  "~_2016$" (ending with _2016)
######   exact names:      c("EGYER", "REGIO")
######   combined:         list(3:7, c("KOR", "ISKOLA"), "~^ln_")
to_numeric   <- list(c("k", "l"), c("n", "p"))   ###### -> numeric (handles "1 234,5" style numbers)
to_factor    <- list(c("x", "z"))                ###### -> factor (categories, codes like region / sex)
to_character <- list()                           ###### -> character (IDs, free text); list() = none

log_cols     <- c("k", "n")    ###### columns to log; new columns ln_<name> are added
log_plus_one <- FALSE          ###### TRUE = log(1 + x), use when there are zeros

hist_cols    <- NULL           ###### columns to plot, e.g. 7:13 or "~^ln_"; NULL = log_cols and their ln_ versions
hist_bins    <- 30             ###### number of bins

cor_cols     <- NULL           ###### columns for the heatmap, e.g. 7:30; NULL = all numeric columns
cor_method   <- "pearson"      ###### "pearson" or "spearman" (ranks: robust to outliers / skew)
cor_triangle <- "lower"        ###### "lower", "upper" or "full"
cor_order    <- TRUE           ###### TRUE = put similar variables next to each other
cor_png      <- "cor_heatmap.png"   ###### NULL = don't save

##############################################################################################
##############################  NOTHING TO CHANGE BELOW THIS LINE  ###########################
##############################################################################################


# ---- 1. data ----
if (!is.null(data_file)) {
  df <- if (grepl("\\.xlsx?$", data_file)) as.data.frame(readxl::read_excel(data_file))
        else read.csv2(data_file, stringsAsFactors = FALSE, check.names = FALSE)
}

# ---- 2. turn any column selection into column names ----
pick_cols <- function(spec, df) {
  if (is.null(spec) || length(spec) == 0) return(character(0))
  one <- function(e) {
    if (is.numeric(e)) return(names(df)[e[e >= 1 & e <= ncol(df)]])              # positions
    e <- as.character(e)
    if (length(e) == 2 && !any(startsWith(e, "~")) && all(e %in% names(df))) {   # name range
      pos <- match(e, names(df)); return(names(df)[pos[1]:pos[2]])
    }
    unlist(lapply(e, function(z)
      if (startsWith(z, "~")) grep(substring(z, 2), names(df), value = TRUE)       # pattern
      else { if (!z %in% names(df)) warning("Column not found: ", z); z[z %in% names(df)] }))
  }
  out <- if (is.list(spec)) unlist(lapply(spec, one)) else one(spec)
  unique(out)
}
num_cols  <- pick_cols(to_numeric,   df)
fac_cols  <- pick_cols(to_factor,    df)
char_cols <- pick_cols(to_character, df)
clash <- intersect(num_cols, c(fac_cols, char_cols))
if (length(clash)) warning("Columns in more than one type list (last one wins): ", paste(clash, collapse = ", "))
cat("numeric:", length(num_cols), "| factor:", length(fac_cols), "| character:", length(char_cols), "columns\n")

# ---- 3. convert ----
parse_num <- function(v) {
  if (is.numeric(v)) return(v)
  v <- trimws(as.character(v))
  v <- gsub("[[:space:]\u00a0]", "", v)              # thousands separators (spaces, non-breaking spaces)
  v <- ifelse(grepl(",", v) & !grepl("\\.", v), sub(",", ".", v), v)   # decimal comma -> dot
  suppressWarnings(as.numeric(v))
}
for (col in num_cols) {
  before_na <- sum(is.na(df[[col]]) | df[[col]] %in% "")
  df[[col]] <- parse_num(df[[col]])
  new_na <- sum(is.na(df[[col]])) - before_na
  if (new_na > 0) message(col, ": ", new_na, " values could not be read as numbers -> NA")
}
for (col in fac_cols)  df[[col]] <- factor(df[[col]])
for (col in char_cols) df[[col]] <- as.character(df[[col]])

str(df[, unique(c(num_cols, fac_cols, char_cols)), drop = FALSE])   # check the types

# ---- 4. logs ----
log_cols <- pick_cols(log_cols, df)
for (col in log_cols) {
  if (!is.numeric(df[[col]])) { warning(col, " is not numeric, skipped"); next }
  bad <- sum(df[[col]] <= ifelse(log_plus_one, -1, 0), na.rm = TRUE)
  if (bad > 0) message(col, ": ", bad, " values <= ", ifelse(log_plus_one, -1, 0), " -> NA after log",
                       if (!log_plus_one) " (consider log_plus_one = TRUE)" else "")
  x <- df[[col]]
  x[x <= ifelse(log_plus_one, -1, 0)] <- NA
  df[[paste0("ln_", col)]] <- if (log_plus_one) log1p(x) else log(x)
}

# ---- 5. histograms (9 per page) ----
hist_cols <- if (is.null(hist_cols)) {
  intersect(c(rbind(log_cols, paste0("ln_", log_cols))), names(df))
} else pick_cols(hist_cols, df)
hist_cols <- hist_cols[vapply(df[hist_cols], is.numeric, logical(1))]          # numeric only
if (!length(hist_cols)) message("No numeric columns selected for histograms")
for (start in seq_len(ceiling(length(hist_cols) / 9)) * 9 - 8) {
  page <- hist_cols[start:min(start + 8, length(hist_cols))]
  nr <- ceiling(length(page) / 3)
  op <- par(mfrow = c(nr, min(3, length(page))), mar = c(4, 4, 2.5, 1))
  for (col in page) {
    x <- df[[col]][is.finite(df[[col]])]
    hist(x, breaks = hist_bins, col = "#E8F1F8", border = "#1C75BC",
         main = col, xlab = NULL, ylab = "frequency")
    abline(v = median(x), col = "#C0392B", lwd = 2)      # red line = median
  }
  par(op)
}

# ---- 6. correlation heatmap ----
cor_cols <- if (is.null(cor_cols)) names(df) else pick_cols(cor_cols, df)
cor_cols <- cor_cols[vapply(df[cor_cols], function(v) is.numeric(v) && isTRUE(sd(v, na.rm = TRUE) > 0), logical(1))]
if (length(cor_cols) > 30) message(length(cor_cols), " variables: the heatmap will be crowded; set cor_cols")
R <- cor(df[cor_cols], use = "pairwise.complete.obs", method = cor_method)

ord <- if (cor_order && ncol(R) > 2) hclust(as.dist(1 - abs(R)))$order else seq_len(ncol(R))
R <- R[ord, ord]
cd <- as.data.frame(as.table(R), stringsAsFactors = FALSE)
names(cd) <- c("v1", "v2", "r")
i1 <- match(cd$v1, colnames(R)); i2 <- match(cd$v2, colnames(R))
keep <- switch(cor_triangle, lower = i1 <= i2, upper = i1 >= i2, full = rep(TRUE, nrow(cd)))   # lower = bottom-left
cd <- cd[keep, ]
cd$v1 <- factor(cd$v1, levels = colnames(R))
cd$v2 <- factor(cd$v2, levels = rev(colnames(R)))
txt_size <- max(2, min(4, 40 / ncol(R)))

p <- ggplot(cd, aes(v1, v2, fill = r)) +
  geom_tile(colour = "white", linewidth = 0.6) +
  geom_text(aes(label = sprintf("%.2f", r), colour = abs(r) > 0.6), size = txt_size) +
  scale_colour_manual(values = c(`FALSE` = "#1F2933", `TRUE` = "white"), guide = "none") +
  scale_fill_gradient2(low = "#C0392B", mid = "white", high = "#0B2A4A",
                       midpoint = 0, limits = c(-1, 1), name = cor_method) +
  coord_fixed() +
  labs(x = NULL, y = NULL, title = paste0("Correlation matrix (", cor_method, ")")) +
  theme_minimal(base_size = 11) +
  theme(axis.text.x = element_text(angle = 45, hjust = 1), panel.grid = element_blank(),
        plot.title = element_text(face = "bold", colour = "#0B2A4A"))
print(p)
if (!is.null(cor_png)) ggsave(cor_png, p, width = max(6, 0.45 * ncol(R) + 2),
                              height = max(5, 0.45 * ncol(R) + 1.5), dpi = 300, bg = "white")

# strongest pairs, for the text
pairs <- cd[as.character(cd$v1) != as.character(cd$v2), ]
head(pairs[order(-abs(pairs$r)), ], 10)
```

</details>

[↑ top](#startup)
