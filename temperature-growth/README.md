# Temperature Shocks and Economic Growth: Replication and Extension

Replication and extension of Dell, Melissa, Benjamin F. Jones and Benjamin A. Olken (2012),
"Temperature Shocks and Economic Growth: Evidence from the Last Half Century",
*American Economic Journal: Macroeconomics* 4(3): 66–95, [doi:10.1257/mac.4.3.66](https://doi.org/10.1257/mac.4.3.66).

Group project for Empirical Methods (22MO0010), University of Zurich, HS 2026:
Problem Set 3 (replication report) and Problem Set 4 (website).

- **Website (PS4):** https://vincentmebes-lab.github.io/temperature-growth/
- **Authors' original replication package (not included here):** openICPSR project 114251,
  https://www.openicpsr.org/openicpsr/project/114251

## How to reproduce

1. Install R (4.3 or newer) and RStudio.
2. Open `replication/dell2012_full.Rmd` and click **Knit**, or run
   `rmarkdown::render("replication/dell2012_full.Rmd")` from this folder.
   Missing R packages (`haven`, `dplyr`, `tidyr`, `fixest`, `countrycode`, `ggplot2`, `flextable`)
   are installed automatically on the first run.
3. All tables and figures of the report are written to `replication/output/`. One run takes about a minute.
   The exact R and package versions of the run are saved to `replication/output/session_info.txt`.

## Software and package versions

The analysis was run with R 4.6.1 (macOS) and re-run from scratch with R 4.3.3 (Linux) with identical results, using:

| Package | Version | Used for |
|---|---|---|
| fixest | 0.14.2 | fixed-effects regressions, clustered standard errors, IV |
| haven | 2.5.4 | reading the authors' Stata `.dta` files |
| dplyr / tidyr | 1.1.4 / 1.3.1 | data preparation |
| countrycode | 1.9.0 | matching CRU country names to ISO3 codes |
| ggplot2 | 3.4.4 | figures |
| flextable | 0.9.4 | Word version of Table 1 |
| rmarkdown | 2.25 | knitting the notebook |

The analysis uses no random numbers (no simulation or bootstrapping), so no seeds are needed.

The notebook is our own R code (using `fixest`). It replaces the authors' Stata do-files, which are not included.

## Folder structure

```
temperature-growth/
├── README.md
├── index.html                  website (PS4)
├── data.js                     numbers shown on the website (built by export_site_data.R)
└── replication/
    ├── dell2012_full.Rmd       the whole analysis: replication, robustness, extension, report outputs
    ├── export_site_data.R      re-runs the notebook and writes ../data.js for the website
    ├── data/
    │   ├── climate_panel.dta                         paper's country-year panel (openICPSR 114251)
    │   ├── AreaWeightedClimate.dta                   paper's area-weighted climate (openICPSR 114251)
    │   ├── API_NY_GDP_PCAP_KN_DS2_en_csv_v2_7495.csv World Bank WDI, GDP per capita, constant LCU
    │   └── cru_country_year.csv                      CRU-CY v4.10 country temperature and precipitation
    └── output/                 tables and figures (created by the notebook)
```

## Which code produces which result

| Report element | Notebook section | Output file |
|---|---|---|
| Table 1 (replication of the paper's Table 2) | 2.2–2.3, 5.2 | `table1_replication.docx`, `table2_replication.tex` |
| Figure 1 (temperature and income, paper's Figure 1) | 5.3 | `fig1_temperature_income.png` / `.pdf` |
| Figure 2 (effect in rich vs. poor countries) | 2.4, 5.3 | `fig2_poor_rich.png` / `.pdf` |
| Placebo test with next year's temperature | 3.1 | (printed in notebook), `summary_key_numbers.csv` |
| Sensitivity to temperature weighting and GDP vintage | 3.2, 5.5 | `sensitivity.csv`, `fig3_sensitivity.pdf` |
| Measurement error (IV with CRU), lags, clustering | 5.4 | `lags_cumulative.csv`, `se_clustering.csv` |
| Table 2 (extension), panel A: samples (A)–(E) | 4.1–4.5 | `extension_results.csv` |
| Table 2 (extension), panel B: effect by period, Wald test | 4.6 | `extension_periods.csv`, `fig4_periods.pdf` |
| Extension: rolling 20-year windows | 4.7 | `rolling_poor_effect.csv`, `fig5_rolling.pdf` |
| Descriptive statistics | 5.1 | `desc_variation.csv`, `desc_by_group.csv` |
| All headline numbers in one table | 6 | `summary_key_numbers.csv` |
| Software versions of the run | 7 | `session_info.txt` |

## Data sources

- `climate_panel.dta`, `AreaWeightedClimate.dta`: data files from the authors' replication package
  (openICPSR 114251, CC BY 4.0). Only the two data files we use are included, not the authors' code or output.
- World Bank, World Development Indicators, indicator `NY.GDP.PCAP.KN` (GDP per capita, constant LCU),
  downloaded 9 November 2026 (data last updated 8 October 2026), https://data.worldbank.org/indicator/NY.GDP.PCAP.KN (CC BY 4.0).
- Climatic Research Unit, CRU-CY v4.10 country averages of CRU TS (Harris et al. 2020,
  *Scientific Data*, doi:10.1038/s41597-020-0453-3), https://crudata.uea.ac.uk/cru/data/hrg/.
  If `cru_country_year.csv` is deleted, section 1 of the notebook downloads and rebuilds it.
