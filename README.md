# World Commodities Exploration

**Team Sunny Side Egg:** Ikareach Kimhor (Matin), Ari Cohen, Joseph Saputra
DS 212, Macalester College Fall-2026

Are global commodities connected, or do they move independently? This project uses World Bank commodity prices from 1960 to 2025 to explore how oil, metals, coffee, cocoa, fertilizer, and rice move together.

The main report is **`index.qmd`**. It is written in R and rendered to a web page with Quarto.

## What the report covers

| Section | Content | Method |
|---|---|---|
| 1. Overview | Animated map of merchandise exports, dataset summary | World Bank API, `plotly`, `gt` |
| 2. Closer Look | Oil vs. metals, and coffee and cocoa vs. oil | Price indices, heatmap, ANOVA |
| 3. Forecasting | 10-year rice price forecast and the effect of an oil shock | VAR(2) model, impulse response |
| 4. Conclusions | Whether all commodities move together | Two-way ANOVA |

## Quick start

If you already have R and Quarto installed:

```bash
git clone https://github.com/mac-ds212-f26/ds212-project-group-2.git
cd ds212-project-group-2
Rscript -e 'renv::restore(prompt = FALSE)'
Rscript -e 'renv::install(c("plotly", "countrycode", "gt", "this.path"), prompt = FALSE)'
quarto render index.qmd
```

Then open `docs/index.html` in your browser.

## Step-by-step setup

### 1. Install the software

| Tool | Version we used | Link |
|---|---|---|
| R | 4.6.1 | https://cran.r-project.org |
| Quarto | 1.10.19 | https://quarto.org/docs/get-started |
| RStudio (optional) | any recent version | https://posit.co/download/rstudio-desktop |
| Git | any recent version | https://git-scm.com |

Check that R and Quarto work:

```bash
R --version
quarto --version
```

### 2. Get the project

```bash
git clone https://github.com/mac-ds212-f26/ds212-project-group-2.git
cd ds212-project-group-2
```

If you use RStudio, open `project.Rproj`.

### 3. Install the R packages

We use `renv` to manage package versions. It starts automatically when you open R in the project folder. In the R console, run:

```r
renv::restore()
```

Four packages used by `index.qmd` are not in `renv.lock` yet, so install them separately:

```r
renv::install(c("plotly", "countrycode", "gt", "this.path"))
```

Packages loaded in `index.qmd`: `tidyverse`, `janitor`, `vars`, `tseries`, `conflicted`, `plotly`, `countrycode`, `gt`, `jsonlite`. It also calls `this.path`.

### 4. Render the report

You need an internet connection, because the export map downloads live data from the World Bank API.

```bash
# Render only the main report
quarto render index.qmd

# Or preview it with live reload while editing
quarto preview index.qmd
```

In RStudio, you can also open `index.qmd` and click **Render**.

The output is `docs/index.html`. The `docs/` folder is ignored by Git, so you need to render the report yourself after cloning.

### 5. Render the full book (optional)

The sidebar links to the EDA and appendix pages only work after a full render. Those pages need a few more packages:

```r
renv::install(c("visdat", "SmartEDA", "DataExplorer", "dataReporter"))
```

```bash
quarto render
```

## Data

| File or source | Contents |
|---|---|
| `data/raw/CMO-Historical-Data-Annual.xlsx` | World Bank Pink Sheet workbook with nominal and real prices |
| `data/raw/CMO-AnnualPrice.csv` | **Real** prices (constant 2010 USD) |
| `data/raw/CMO-AnnualPriceReal.csv` | **Nominal** prices (current USD) |
| World Bank API, indicator `TX.VAL.MRCH.CD.WT` | Merchandise exports by country, downloaded during rendering |

> **Note:** The two CSV file names are reversed compared with their contents. Check this table before choosing a file.

Commodity data: [World Bank Commodity Markets](https://www.worldbank.org/en/research/commodity-markets)

## Project structure

```text
.
├── index.qmd          # Main report (start here)
├── _quarto.yml        # Book settings, chapters, theme, output folder
├── style.css          # Styling for index.qmd
├── style/custom.css   # Styling for the whole book
├── data/raw/          # Original data files
├── eda/               # Individual exploratory analysis
├── appx/              # Proposals and case study
├── wa/                # Individual work areas
├── assets/            # Logo and images
├── renv.lock          # R package versions
└── docs/              # Rendered site (created by Quarto, not in Git)
```

## Guide to make your own version

1. **Use different commodities.** In the `setup` chunk of `index.qmd`, change the columns in `model_data` and `ts_data`. `clean_names()` converts the CSV headers, so `Crude oil, average` becomes `crude_oil_average`. Update the same names in the forecast and impulse response chunks.
2. **Use newer data.** Replace the CSV files in `data/raw/` and keep the same column headers. Then update fixed years in the code, such as `slice(1:66)`, `2024`, and `2025`.
3. **Change the model.** Edit `VAR(ts_data, p = 2, type = "both")`. Here, `p` is the number of lagged years.
4. **Change the forecast length.** Edit `n.ahead = 10`, and the matching year ranges `1:10` and `0:10` in the code.
5. **Change the pages or title.** Edit `_quarto.yml`.
6. **Check the text.** Some numbers in the writing and figure alt text are typed by hand, so they will not update when the data changes.

## Limitations

- The data is annual, so the forecast is a general guide and not a precise prediction.
- The ANOVA results are exploratory and do not prove causation.

## Authors

- Ikareach Kimhor (Matin)
- Ari Cohen
- Joseph Saputra