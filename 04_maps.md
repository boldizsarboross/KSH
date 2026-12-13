# Maps of Hungary

[← Back to index](README.md)

Five map levels: counties (19 + Budapest), NUTS2 regions (8), the pre-2018 regions (7), KSH macro-regions ("nagyrégió", NUTS1, 3) and Budapest districts (23). Blank maps are for colouring by hand in Paint; the R plotter draws the finished map and prints the exact colour of every unit.

| Method | Use |
| --- | --- |
| [Blank maps for Paint](#blank-maps-for-paint) | colour a map by hand |
| [Rename guide: counties](#rename-guide-counties) | exact county names to type in Excel |
| [Rename guide: NUTS2 regions](#rename-guide-nuts2-regions) | exact region names to type in Excel |
| [Rename guide: 7 regions (pre-2018)](#rename-guide-7-regions-pre-2018) | exact names when Budapest and Pest form one region |
| [Rename guide: macro-regions (NUTS1)](#rename-guide-macro-regions-nuts1) | exact names for KSH's three "nagyrégió" |
| [Rename guide: Budapest districts](#rename-guide-budapest-districts) | exact district names to type in Excel |
| [Choropleth plotter](#choropleth-plotter) | map mean / median / sum / min / max / sd / n / share by unit in R |

### Blank maps for Paint

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| colour a map by hand | – | one colour per class, low = light, high = dark | Fill with colour (bucket) inside each unit; colours from the plotter's colour table |

<details>
<summary><b>Files and how to use them</b></summary>

| File | Content |
| --- | --- |
| `hu_counties_labeled.png` / `hu_counties_blank.png` | 19 counties + Budapest, with / without names |
| `hu_nuts2_labeled.png` / `hu_nuts2_blank.png` | 8 NUTS2 regions, with / without code and name |
| `hu_region7_labeled.png` / `hu_region7_blank.png` | 7 regions before 2018 (HU10 = Budapest + Pest), with / without code and name |
| `hu_nuts1_labeled.png` / `hu_nuts1_blank.png` | 3 macro-regions (nagyrégió), with / without code and name |
| `bp_districts_labeled.png` / `bp_districts_blank.png` | 23 Budapest districts, with / without Roman numerals |

1. **Colour the blank version, keep the labelled one open as the key.** Deleting a label with a selection also deletes any border under it, and the bucket then leaks into the neighbour.
2. **Borders are hard-edged** (pure black on pure white, no grey edge pixels), so the bucket fills right up to the line with no white halo.
3. **Exact colours:** run the plotter, then in Paint use Edit colours and type the R, G, B values from its colour table.
4. **Small units:** Budapest on the county map and districts V–VIII on the Budapest map are small, so zoom in before filling.
5. **Legend:** draw a column of rectangles with the class ranges printed in the plotter's colour table.

</details>

[↑ top](#maps-of-hungary)

### Rename guide: counties

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| exact county names to type in Excel | – | one name per county; Budapest counts as a county | type the name in column 3; the plotter prints how every value was matched and warns about anything it couldn't match |

<details>
<summary><b>Rename table</b></summary>

| KSH code | NUTS3 | Type this in Excel | NUTS2 region |
| --- | --- | --- | --- |
| 01 | HU110 | `Budapest` | HU11 Budapest |
| 02 | HU231 | `Baranya` | HU23 Dél-Dunántúl |
| 03 | HU331 | `Bács-Kiskun` | HU33 Dél-Alföld |
| 04 | HU332 | `Békés` | HU33 Dél-Alföld |
| 05 | HU311 | `Borsod-Abaúj-Zemplén` | HU31 Észak-Magyarország |
| 06 | HU333 | `Csongrád-Csanád` | HU33 Dél-Alföld |
| 07 | HU211 | `Fejér` | HU21 Közép-Dunántúl |
| 08 | HU221 | `Győr-Moson-Sopron` | HU22 Nyugat-Dunántúl |
| 09 | HU321 | `Hajdú-Bihar` | HU32 Észak-Alföld |
| 10 | HU312 | `Heves` | HU31 Észak-Magyarország |
| 11 | HU212 | `Komárom-Esztergom` | HU21 Közép-Dunántúl |
| 12 | HU313 | `Nógrád` | HU31 Észak-Magyarország |
| 13 | HU120 | `Pest` | HU12 Pest |
| 14 | HU232 | `Somogy` | HU23 Dél-Dunántúl |
| 15 | HU323 | `Szabolcs-Szatmár-Bereg` | HU32 Észak-Alföld |
| 16 | HU322 | `Jász-Nagykun-Szolnok` | HU32 Észak-Alföld |
| 17 | HU233 | `Tolna` | HU23 Dél-Dunántúl |
| 18 | HU222 | `Vas` | HU22 Nyugat-Dunántúl |
| 19 | HU213 | `Veszprém` | HU21 Közép-Dunántúl |
| 20 | HU223 | `Zala` | HU22 Nyugat-Dunántúl |

The plotter also accepts these without renaming:

- **Case, accents and suffixes:** any capitalisation, missing accents, and "megye", "vármegye" or "county" at the end (`BEKES MEGYE` works).
- **Codes:** the KSH code (`1`–`20` or `01`–`20`) and the NUTS3 code (`HU110`).
- **Short forms:** `Bács`, `Borsod`, `BAZ`, `Csongrád`, `Győr`, `Hajdú`, `Komárom`, `Szabolcs`, `Szolnok`, `JNSZ`.

Check that your coding really is the KSH order above before relying on numbers. Csongrád became Csongrád-Csanád in 2020; both names work.

</details>

[↑ top](#maps-of-hungary)

### Rename guide: NUTS2 regions

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| exact region names to type in Excel | – | the 2018– division: Budapest and Pest are separate regions | type the name in column 2; county-level data rolls up to its region automatically |

<details>
<summary><b>Rename table</b></summary>

| NUTS2 | Type this in Excel | English | Counties in it |
| --- | --- | --- | --- |
| HU11 | `Budapest` | Budapest | Budapest |
| HU12 | `Pest` | Pest | Pest |
| HU21 | `Közép-Dunántúl` | Central Transdanubia | Fejér, Komárom-Esztergom, Veszprém |
| HU22 | `Nyugat-Dunántúl` | Western Transdanubia | Győr-Moson-Sopron, Vas, Zala |
| HU23 | `Dél-Dunántúl` | Southern Transdanubia | Baranya, Somogy, Tolna |
| HU31 | `Észak-Magyarország` | Northern Hungary | Borsod-Abaúj-Zemplén, Heves, Nógrád |
| HU32 | `Észak-Alföld` | Northern Great Plain | Hajdú-Bihar, Jász-Nagykun-Szolnok, Szabolcs-Szatmár-Bereg |
| HU33 | `Dél-Alföld` | Southern Great Plain | Bács-Kiskun, Békés, Csongrád-Csanád |

The plotter also accepts these without renaming:

- **Codes:** `HU11`, or just `11`.
- **Names:** the English names.
- **County names or NUTS3 codes:** these roll up to their region, so rows from Fejér, Veszprém and Komárom-Esztergom all go into HU21.
- **Not accepted:** KSH county numbers, because `11` and `12` would clash with the region codes.

Data before 2018 has HU10 Közép-Magyarország (Budapest + Pest together): use `level = "region7"` for that. The census microdata REGION codes `11` and `12` match automatically; check the codebook for the other codes and rename them.

</details>

[↑ top](#maps-of-hungary)

### Rename guide: 7 regions (pre-2018)

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| exact names when Budapest and Pest form one region | – | older KSH tables and time series that start before 2018 | `level = "region7"`; Budapest, Pest, HU11 and HU12 all go into HU10 |

<details>
<summary><b>Rename table</b></summary>

| Code | Type this in Excel | English | Counties in it |
| --- | --- | --- | --- |
| HU10 | `Közép-Magyarország` | Central Hungary | Budapest, Pest |
| HU21 | `Közép-Dunántúl` | Central Transdanubia | Fejér, Komárom-Esztergom, Veszprém |
| HU22 | `Nyugat-Dunántúl` | Western Transdanubia | Győr-Moson-Sopron, Vas, Zala |
| HU23 | `Dél-Dunántúl` | Southern Transdanubia | Baranya, Somogy, Tolna |
| HU31 | `Észak-Magyarország` | Northern Hungary | Borsod-Abaúj-Zemplén, Heves, Nógrád |
| HU32 | `Észak-Alföld` | Northern Great Plain | Hajdú-Bihar, Jász-Nagykun-Szolnok, Szabolcs-Szatmár-Bereg |
| HU33 | `Dél-Alföld` | Southern Great Plain | Bács-Kiskun, Békés, Csongrád-Csanád |

The plotter also accepts these without renaming:

- **Codes:** `HU10`, `10`, `HU21`, `21` and so on.
- **Names:** the English names.
- **Rolled up:** today's region names and codes (`Budapest`, `Pest`, `HU11`, `HU12`), plus county names and NUTS3 codes.

</details>

[↑ top](#maps-of-hungary)

### Rename guide: macro-regions (NUTS1)

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| exact names for KSH's three "nagyrégió" | – | the "nagyrégió" / "országrész" rows of KSH tables | `level = "nuts1"`; county and region names roll up automatically |

<details>
<summary><b>Rename table</b></summary>

| NUTS1 | Type this in Excel | English | Regions in it |
| --- | --- | --- | --- |
| HU1 | `Közép-Magyarország` | Central Hungary | Budapest, Pest |
| HU2 | `Dunántúl` | Transdanubia | Közép-, Nyugat-, Dél-Dunántúl |
| HU3 | `Alföld és Észak` | Great Plain and North | Észak-Magyarország, Észak-Alföld, Dél-Alföld |

The plotter also accepts these without renaming:

- **Codes:** `HU1`, `1`, and so on.
- **Names:** the English names.
- **Rolled up:** every NUTS2 name and code (old or new), county names and NUTS3 codes.
- **Not accepted:** bare region digits like `21`, because they'd be ambiguous at this level.

</details>

[↑ top](#maps-of-hungary)

### Rename guide: Budapest districts

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| exact district names to type in Excel | – | 23 districts | number, Roman numeral or name all work; the map shows Roman numerals |

<details>
<summary><b>Rename table</b></summary>

| No. | Type this in Excel | Also accepted |
| --- | --- | --- |
| 1 | `I. kerület` | `1`, `I`, `Budapest I. kerület`, `Várkerület` |
| 2 | `II. kerület` | `2`, `II`, `Budapest II. kerület` |
| 3 | `III. kerület` | `3`, `III`, `Budapest III. kerület`, `Óbuda-Békásmegyer` |
| 4 | `IV. kerület` | `4`, `IV`, `Budapest IV. kerület`, `Újpest` |
| 5 | `V. kerület` | `5`, `V`, `Budapest V. kerület`, `Belváros-Lipótváros` |
| 6 | `VI. kerület` | `6`, `VI`, `Budapest VI. kerület`, `Terézváros` |
| 7 | `VII. kerület` | `7`, `VII`, `Budapest VII. kerület`, `Erzsébetváros` |
| 8 | `VIII. kerület` | `8`, `VIII`, `Budapest VIII. kerület`, `Józsefváros` |
| 9 | `IX. kerület` | `9`, `IX`, `Budapest IX. kerület`, `Ferencváros` |
| 10 | `X. kerület` | `10`, `X`, `Budapest X. kerület`, `Kőbánya` |
| 11 | `XI. kerület` | `11`, `XI`, `Budapest XI. kerület`, `Újbuda` |
| 12 | `XII. kerület` | `12`, `XII`, `Budapest XII. kerület`, `Hegyvidék` |
| 13 | `XIII. kerület` | `13`, `XIII`, `Budapest XIII. kerület`, `Angyalföld` |
| 14 | `XIV. kerület` | `14`, `XIV`, `Budapest XIV. kerület`, `Zugló` |
| 15 | `XV. kerület` | `15`, `XV`, `Budapest XV. kerület`, `Rákospalota` |
| 16 | `XVI. kerület` | `16`, `XVI`, `Budapest XVI. kerület` |
| 17 | `XVII. kerület` | `17`, `XVII`, `Budapest XVII. kerület`, `Rákosmente` |
| 18 | `XVIII. kerület` | `18`, `XVIII`, `Budapest XVIII. kerület`, `Pestszentlőrinc-Pestszentimre` |
| 19 | `XIX. kerület` | `19`, `XIX`, `Budapest XIX. kerület`, `Kispest` |
| 20 | `XX. kerület` | `20`, `XX`, `Budapest XX. kerület`, `Pesterzsébet` |
| 21 | `XXI. kerület` | `21`, `XXI`, `Budapest XXI. kerület`, `Csepel` |
| 22 | `XXII. kerület` | `22`, `XXII`, `Budapest XXII. kerület`, `Budafok-Tétény` |
| 23 | `XXIII. kerület` | `23`, `XXIII`, `Budapest XXIII. kerület`, `Soroksár` |

The plotter ignores "Budapest", "kerület", "ker.", "district" and dots, so `Budapest XI. ker.`, `11` and `11th district` all match XI.

</details>

[↑ top](#maps-of-hungary)

### Choropleth plotter

| Use | H0 | Key assumptions | Read it |
| --- | --- | --- | --- |
| map mean / median / sum / min / max / sd / n / share by unit | – | `df` already loaded; one column names the unit, one holds the value; the folder `maps_data` sits in the working directory (or internet for the first run) | darker = higher; grey = no data; the console shows the name matching and a colour table (hex + R, G, B) for Paint |

<details>
<summary><b>R skeleton</b></summary>

```r
# ==== Choropleth map of Hungary: counties, NUTS2 regions or Budapest districts ====
library(sf); library(ggplot2)

##############################################################################################
######################           INPUTS: CHANGE ONLY THIS BLOCK           ####################
##############################################################################################
level       <- "county"           ###### "county" (19 + Budapest), "nuts2" (8 regions), "region7" (7 regions, pre-2018), "nuts1" (3 macro-regions) or "budapest" (23 districts)
region_col  <- "megye"            ###### column of df naming the unit: names, KSH codes or NUTS codes (see the rename guide)
value_col   <- "x1"               ###### numeric column to map (ignored when stat = "n")
stat        <- "mean"             ###### "mean", "median", "sum", "min", "max", "sd", "n", "share", or a function, e.g. function(v) quantile(v, 0.9, na.rm = TRUE)
share_of    <- 1                  ###### stat = "share" only: share of rows where value_col equals this
weight_col  <- NULL               ###### stat = "mean" only: column with weights (e.g. population) for a weighted mean; NULL = plain mean
n_classes   <- 5                  ###### colour classes (easy to copy into Paint); NULL = continuous colour scale
breaks_by   <- "quantile"         ###### "quantile", "equal", or your own cut points, e.g. c(0, 5, 10, 20)
palette     <- "Blues"            ###### hcl.colors() name ("Blues", "Reds", "Greens", "YlOrRd", "Viridis", "RdBu") or a vector of hex codes
flip_colors <- FALSE              ###### FALSE = low values light, high values dark; TRUE = the other way round
show_names  <- TRUE               ###### unit names on the map (Budapest districts show Roman numerals)
show_values <- TRUE               ###### computed value under the name
digits      <- 1                  ###### decimals on the map, in the legend and in the colour table
label_size  <- 3                  ###### text size on the map (small units get 70% of it)
wrap_names  <- TRUE               ###### break long names at the hyphens (Szabolcs-\nSzatmár-\nBereg)
title       <- "Average of x1 by county"
legend_name <- NULL               ###### NULL = built from stat and value_col
map_dir     <- "maps_data"        ###### folder with the three .geojson files (downloaded into it if missing)
out_png     <- "map.png"          ###### NULL = don't save
##############################################################################################
##############################  NOTHING TO CHANGE BELOW THIS LINE  ###########################
##############################################################################################

sf_use_s2(FALSE)
stopifnot(level %in% c("county", "nuts2", "region7", "nuts1", "budapest"), region_col %in% names(df))

# ---- dictionaries: canonical names + every spelling the script accepts ----
counties <- data.frame(
  ksh   = sprintf("%02d", 1:20),
  nuts3 = c("HU110","HU231","HU331","HU332","HU311","HU333","HU211","HU221","HU321","HU312",
            "HU212","HU313","HU120","HU232","HU323","HU322","HU233","HU222","HU213","HU223"),
  name  = c("Budapest","Baranya","Bács-Kiskun","Békés","Borsod-Abaúj-Zemplén","Csongrád-Csanád","Fejér",
            "Győr-Moson-Sopron","Hajdú-Bihar","Heves","Komárom-Esztergom","Nógrád","Pest","Somogy",
            "Szabolcs-Szatmár-Bereg","Jász-Nagykun-Szolnok","Tolna","Vas","Veszprém","Zala"),
  alias = c("főváros|capital","","Bács","","Borsod|BAZ","Csongrád","","Győr|GYMS","Hajdú","",
            "Komárom|KEM","","","","Szabolcs|SZSZB","Szolnok|JNSZ|Jász-Nagykun","","","",""),
  stringsAsFactors = FALSE)
counties$nuts2   <- substr(counties$nuts3, 1, 4)
counties$region7 <- ifelse(counties$nuts2 %in% c("HU11", "HU12"), "HU10", counties$nuts2)
counties$nuts1   <- substr(counties$nuts3, 1, 3)

regions <- data.frame(
  nuts2 = c("HU11","HU12","HU21","HU22","HU23","HU31","HU32","HU33"),
  name  = c("Budapest","Pest","Közép-Dunántúl","Nyugat-Dunántúl","Dél-Dunántúl",
            "Észak-Magyarország","Észak-Alföld","Dél-Alföld"),
  alias = c("","","Central Transdanubia","Western Transdanubia","Southern Transdanubia",
            "Northern Hungary","Northern Great Plain","Southern Great Plain"),
  stringsAsFactors = FALSE)
regions$region7 <- ifelse(regions$nuts2 %in% c("HU11", "HU12"), "HU10", regions$nuts2)
regions$nuts1   <- substr(regions$nuts2, 1, 3)

regions7 <- data.frame(                                    # NUTS2 before 2018: Budapest + Pest = Közép-Magyarország
  id    = c("HU10", regions$nuts2[3:8]),
  name  = c("Közép-Magyarország", regions$name[3:8]),
  alias = c("Central Hungary", regions$alias[3:8]), stringsAsFactors = FALSE)

macro <- data.frame(                                       # NUTS1 = KSH "nagyrégió" / "országrész"
  id    = c("HU1", "HU2", "HU3"),
  name  = c("Közép-Magyarország", "Dunántúl", "Alföld és Észak"),
  alias = c("Central Hungary", "Transdanubia", "Great Plain and North|Alföld és Észak-Magyarország"),
  stringsAsFactors = FALSE)

districts <- data.frame(id = 1:23, roman = as.character(as.roman(1:23)), stringsAsFactors = FALSE)
districts$name  <- paste0(districts$roman, ". kerület")
districts$alias <- c("Várkerület","","Óbuda-Békásmegyer|Óbuda","Újpest","Belváros-Lipótváros|Belváros","Terézváros",
                     "Erzsébetváros","Józsefváros","Ferencváros","Kőbánya","Újbuda","Hegyvidék","Angyalföld",
                     "Zugló","Rákospalota","","Rákosmente","Pestszentlőrinc-Pestszentimre|Pestszentlőrinc","Kispest",
                     "Pesterzsébet","Csepel","Budafok-Tétény|Budafok","Soroksár")

# ---- name normaliser: case, accents, spaces, hyphens, "megye"/"county"/"kerület" all ignored ----
nrm <- function(x, bp = FALSE) {
  x <- tolower(trimws(as.character(x)))
  x <- chartr("áéíóöőúüűàâäèêëìîïòôõùûñç", "aeiooouuuaaaeeeiiiooouunc", x)
  x <- gsub("varmegye|megye|county|nagyregio|regio[n]?|nuts ?[123]", "", x)
  if (bp) x <- gsub("budapest|bp\\.?|kerulet|ker\\.?|district|bezirk", "", x)
  x <- gsub("[^a-z0-9]", "", x)
  if (bp) x <- sub("^([0-9]+)(st|nd|rd|th)$", "\\1", x)
  if (bp) { r <- grepl("^[ivx]+$", x); x[r] <- as.character(as.integer(as.roman(toupper(x[r])))) }
  dig <- grepl("^[0-9]+$", x); x[dig] <- as.character(as.integer(x[dig]))   # "01" -> "1"
  x
}
keys <- function(id, ...) { k <- unlist(strsplit(paste(..., sep = "|"), "|", fixed = TRUE)); k <- k[k != ""]
                            data.frame(key = k, id = id, stringsAsFactors = FALSE) }

cty_k <- function(to) do.call(rbind, lapply(seq_len(nrow(counties)), function(i) with(counties[i, ],   # county names and NUTS3
  keys(get(to), name, alias, nuts3))))                                                                # codes roll up to bigger units
if (level == "county") {
  dict <- do.call(rbind, lapply(seq_len(nrow(counties)), function(i) with(counties[i, ],
    keys(nuts3, name, alias, ksh, nuts3, sub("HU", "", nuts3)))))
} else if (level == "nuts2") {
  dict <- rbind(do.call(rbind, lapply(seq_len(nrow(regions)), function(i) with(regions[i, ],
                  keys(nuts2, name, alias, nuts2, sub("HU", "", nuts2))))),
                cty_k("nuts2"))                                    # (KSH county numbers don't roll up: they clash with region digits)
} else if (level == "region7") {
  dict <- rbind(do.call(rbind, lapply(seq_len(nrow(regions7)), function(i) with(regions7[i, ],
                  keys(id, name, alias, id, sub("HU", "", id))))),
                do.call(rbind, lapply(seq_len(nrow(regions)), function(i) with(regions[i, ], keys(region7, name, alias, nuts2)))),
                cty_k("region7"))
} else if (level == "nuts1") {
  dict <- rbind(do.call(rbind, lapply(seq_len(nrow(macro)), function(i) with(macro[i, ],
                  keys(id, name, alias, id, sub("HU", "", id))))),
                data.frame(key = "HU10", id = "HU1"),
                do.call(rbind, lapply(seq_len(nrow(regions)), function(i) with(regions[i, ], keys(nuts1, name, alias, nuts2)))),
                cty_k("nuts1"))
} else {
  dict <- do.call(rbind, lapply(seq_len(nrow(districts)), function(i) with(districts[i, ],
    keys(as.character(id), name, roman, as.character(id), alias))))
}
dict$key <- nrm(dict$key, bp = level == "budapest")
dict <- dict[!duplicated(dict$key), ]

raw    <- df[[region_col]]
unit   <- dict$id[match(nrm(raw, bp = level == "budapest"), dict$key)]
bad    <- unique(as.character(raw[is.na(unit) & !is.na(raw)]))
check  <- unique(data.frame(in_your_data = as.character(raw), matched_to = unit, stringsAsFactors = FALSE))
cat("\n---- How your region values were matched ----\n"); print(check[order(check$matched_to), ], row.names = FALSE)
if (length(bad)) warning("NOT matched (these rows are left out, rename them in Excel using the guide): ",
                         paste(bad, collapse = ", "), call. = FALSE)

# ---- one number per unit ----
num <- function(v) suppressWarnings(as.numeric(gsub(",", ".", gsub("[[:space:]]", "", as.character(v)))))
v <- if (identical(stat, "n")) rep(1, nrow(df)) else
     if (identical(stat, "share")) as.numeric(as.character(df[[value_col]]) == as.character(share_of)) else
     num(df[[value_col]])
w <- if (!is.null(weight_col)) num(df[[weight_col]]) else NULL
safe <- function(f) function(x) if (all(is.na(x))) NA_real_ else f(x)
f <- if (is.function(stat)) stat else switch(stat,
  mean = safe(function(x) mean(x, na.rm = TRUE)),  median = safe(function(x) median(x, na.rm = TRUE)),
  sum  = safe(function(x) sum(x, na.rm = TRUE)),   min    = safe(function(x) min(x, na.rm = TRUE)),
  max  = safe(function(x) max(x, na.rm = TRUE)),   sd     = safe(function(x) sd(x, na.rm = TRUE)),
  n    = function(x) length(x),                    share  = safe(function(x) mean(x, na.rm = TRUE)),
  stop("stat must be mean, median, sum, min, max, sd, n, share or a function"))
ok  <- !is.na(unit)
ids <- sort(unique(unit[ok]))
val <- sapply(ids, function(u) {
  s <- ok & unit == u
  if (!is.null(w) && identical(stat, "mean")) { k <- s & !is.na(v) & !is.na(w); weighted.mean(v[k], w[k]) } else f(v[s])
})
res <- data.frame(id = ids, value = as.numeric(val), stringsAsFactors = FALSE)

# ---- shapes (read from map_dir, downloaded from GitHub the first time) ----
get_map <- function(level) {
  file <- file.path(map_dir, c(county = "hu_counties.geojson", nuts2 = "hu_nuts2.geojson", region7 = "hu_region7.geojson",
                               nuts1 = "hu_nuts1.geojson", budapest = "bp_districts.geojson")[[level]])
  if (file.exists(file)) return(st_read(file, quiet = TRUE))
  dir.create(map_dir, showWarnings = FALSE)
  if (level == "budapest") {
    u <- sprintf("https://raw.githubusercontent.com/integralvision/geo-data-hungary/master/GeoJSON/l40-district/%03d-budapest-%02d-kerulet.geojson", 1:23, 1:23)
    m <- do.call(rbind, lapply(1:23, function(i) st_sf(id = i, geometry = st_geometry(st_read(u[i], quiet = TRUE)))))
    m$name <- districts$name
  } else if (level == "region7") {                         # built from the county map
    cm <- get_map("county")
    g  <- counties$region7[match(cm$id, counties$nuts3)]
    m  <- st_sf(id = sort(unique(g)), geometry = do.call(c, lapply(sort(unique(g)), function(r) st_union(st_geometry(cm)[g == r]))))
    m$name <- regions7$name[match(m$id, regions7$id)]
  } else {
    lv <- c(county = 3, nuts2 = 2, nuts1 = 1)[[level]]
    m <- st_read(sprintf("https://raw.githubusercontent.com/eurostat/Nuts2json/master/pub/v2/2024/4326/03M/nutsrg_%d.json", lv), quiet = TRUE)
    m <- m[startsWith(m$id, "HU"), ]
    m <- st_sf(id = m$id, name = m$na, geometry = st_geometry(m))
  }
  st_write(m, file, quiet = TRUE); m
}
map <- st_transform(get_map(level), 23700)                 # EOV projection: Hungary's true shape
map$id <- as.character(map$id)
map$name <- switch(level,                                  # display names come from the dictionaries above
  county   = counties$name[match(map$id, counties$nuts3)],
  nuts2    = regions$name[match(map$id, regions$nuts2)],
  region7  = regions7$name[match(map$id, regions7$id)],
  nuts1    = macro$name[match(map$id, macro$id)],
  budapest = districts$name[match(map$id, as.character(districts$id))])
map <- merge(map, res, by = "id", all.x = TRUE)

# ---- colours ----
fmt  <- function(x) formatC(x, format = "f", digits = digits, big.mark = " ")
pal  <- function(n) { p <- if (length(palette) == 1) hcl.colors(n, palette, rev = TRUE) else colorRampPalette(palette)(n)
                      if (flip_colors) rev(p) else p }
vals  <- map$value[!is.na(map$value)]
lname <- if (is.null(legend_name)) paste(if (is.function(stat)) "value" else stat, "of", value_col) else legend_name
if (!is.null(n_classes)) {
  br <- if (is.numeric(breaks_by)) sort(breaks_by) else if (breaks_by == "equal")
          seq(min(vals), max(vals), length.out = n_classes + 1) else
          unique(quantile(vals, seq(0, 1, length.out = n_classes + 1), names = FALSE))
  if (length(br) < 2) br <- c(min(vals), max(vals) + 1e-9)
  labs <- paste0(fmt(head(br, -1)), " to ", fmt(br[-1]))
  map$class <- cut(map$value, br, labels = labs, include.lowest = TRUE)
  cols <- setNames(pal(length(labs)), labs)
  map$hex <- unname(cols[as.character(map$class)])
  fill_scale <- scale_fill_manual(values = cols, na.value = "#D9D9D9", drop = FALSE, name = lname)
  fill_var   <- "class"
} else {
  grad <- scales::gradient_n_pal(pal(9)); rng <- range(vals)
  map$hex <- grad(if (diff(rng) == 0) rep(0.5, nrow(map)) else (map$value - rng[1]) / diff(rng))
  fill_scale <- scale_fill_gradientn(colours = pal(9), limits = rng, na.value = "#D9D9D9", name = lname)
  fill_var   <- "value"
}
map$hex[is.na(map$value)] <- "#D9D9D9"                     # no data = light grey

# ---- map ----
pts <- suppressWarnings(st_point_on_surface(map))
xy  <- st_coordinates(pts)
pest <- map$id %in% c("HU120", "HU12")                     # Pest's centre sits on Budapest: move its label east
xy[pest, ] <- xy[pest, , drop = FALSE] + matrix(c(25000, -22000), sum(pest), 2, byrow = TRUE)
st_geometry(pts) <- st_sfc(lapply(seq_len(nrow(xy)), function(i) st_point(xy[i, 1:2])), crs = st_crs(map))
area <- as.numeric(st_area(map))
pts$size <- ifelse(area < quantile(area, 0.2), 0.7, 1) * label_size
shown_name <- if (level == "budapest") as.character(as.roman(as.integer(map$id))) else
              if (wrap_names) gsub("-", "-\n", map$name) else map$name
pts$lab <- trimws(paste0(if (show_names) shown_name else "",
                         if (show_names && show_values) "\n" else "",
                         if (show_values) ifelse(is.na(map$value), "n/a", fmt(map$value)) else ""))

p <- ggplot(map) +
  geom_sf(aes(fill = .data[[fill_var]]), colour = "black", linewidth = 0.3) +
  fill_scale + labs(title = title) + theme_void(base_size = 12) +
  theme(plot.title = element_text(face = "bold", hjust = 0.5),
        plot.background = element_rect(fill = "white", colour = NA))
if (show_names || show_values) p <- p + geom_sf_text(data = pts, aes(label = lab, size = size), lineheight = 0.85) + scale_size_identity()
print(p)
if (!is.null(out_png)) ggsave(out_png, p, width = if (level == "budapest") 8 else 10,
                              height = if (level == "budapest") 7.6 else 6.5, dpi = 300, bg = "white")

# ---- colour table for Paint: Edit colours -> type Red / Green / Blue ----
rgbm  <- t(col2rgb(map$hex))
paint <- data.frame(unit = map$name, value = round(map$value, digits),
                    class = if (!is.null(n_classes)) as.character(map$class) else NA,
                    hex = map$hex, R = rgbm[, 1], G = rgbm[, 2], B = rgbm[, 3])
paint <- paint[order(-paint$value, na.last = TRUE), ]
cat("\n---- Colours per unit (copy into Paint) ----\n"); print(paint, row.names = FALSE)
```

</details>

<details>
<summary><b>Good to know</b></summary>

1. **Raw rows or one row per unit both work.** With one row per unit the stat changes nothing, since the mean of one value is that value.
2. **A mean of means is not the regional mean.** Rolling county averages up to NUTS2 gives every county the same weight. Set `weight_col` to the population column for a population-weighted mean.
3. **Classes:**
    - `n_classes = 5` with `breaks_by = "quantile"` puts about the same number of units in each colour, which is the usual choice and the easiest to copy into Paint.
    - `breaks_by = "equal"` gives equal-width ranges.
    - Your own cut points (e.g. `c(0, 5, 10, 20)`) keep colours comparable across several maps.
4. **Continuous scale:** `n_classes = NULL` gives a gradient. The colour table still lists every unit's exact colour.
5. **Diverging data** (changes, positive vs negative): use `palette = "RdBu"` with your own breaks centred on 0.
6. **Counts vs rates:** map rates, not head counts. Big units always win on totals, so a count map is mostly a population map.
7. **Unmatched names:** the plotter warns and leaves those rows out. Fix the names in Excel using the rename tables and rerun.
8. **Shapes:** counties and NUTS2 come from Eurostat (NUTS 2024, 1:3 million). Budapest districts come from OpenStreetMap via the `integralvision/geo-data-hungary` repository. Maps use the EOV projection (EPSG:23700), so Hungary isn't stretched.

</details>

[↑ top](#maps-of-hungary)
