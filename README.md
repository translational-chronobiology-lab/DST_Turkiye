# Melanopic light exposure patterns and lived experience under permanent daylight-saving time in Türkiye

[![Scientific Reports](https://img.shields.io/badge/Scientific_Reports-2026-164863)](https://www.nature.com/articles/s41598-026-85286-1)
[![DOI](https://img.shields.io/badge/DOI-10.1038%2Fs41598--026--85286--1-087F75)](https://doi.org/10.1038/s41598-026-85286-1)
[![R](https://img.shields.io/badge/R-4.4.1-276DC3)](https://www.r-project.org/)

**[Read the paper](https://www.nature.com/articles/s41598-026-85286-1) · [Download the HTML report](https://github.com/translational-chronobiology-lab/DST_Turkiye/raw/refs/heads/main/DST_Turkiye.html) · [Explore the R code](DST_Turkiye.Rmd) · [Supplementary information](https://www.nature.com/articles/s41598-026-85286-1#Sec13)**

How much daylight is available during the morning commute in Türkiye? How does personal light exposure vary across the year, and how do people describe life under a permanent summer clock?

We combined astronomical modelling in İzmir and Van with wearable light measurements in İzmir, sleep diaries, repeated ratings of sleepiness and mood, and interviews in western Türkiye. This repository contains the analysis notebook, a rendered report and the additional İzmir data used alongside the public MeLiDos dataset.

## Morning light across Türkiye

The table shows the annual average fraction of **06:00–09:00 local time** falling after dawn under each simulated clock policy.

| Location | Permanent daylight-saving time (UTC+3) | Seasonal clock changes | Permanent standard time (UTC+2) |
| :--- | ---: | ---: | ---: |
| İzmir · west | 73% | 87% | 91% |
| Van · east | 93% | 100% | 100% |

In İzmir, the November–March group experienced lower morning geometric mean melanopic equivalent daylight illuminance (EDI), lower morning melanopic dose and less morning time above 250 lx melanopic EDI (TAT250). All three differences survived false discovery rate correction.

> [!IMPORTANT]
> Only the astronomical models compare clock policies. All wearable recordings took place under UTC+3. The seasonal comparisons involve different participants and cannot isolate a causal effect of clock policy.

## Explore the study

Download [DST_Turkiye.html](DST_Turkiye.html) using **Download raw file** and open it in a browser. Use the contents panel to jump between sections and expand the folded R code alongside each result. Reading the report requires no R installation.

| Paper | Report section | What to look for |
| :--- | :--- | :--- |
| Figure 1 | §4 · Solar cycle models | Dawn and dusk under three clock policies |
| Figure 2 | §5 · Study descriptions | Geography, recording dates and data completeness |
| Table 1 and Tables S1–S5 | §§6–7 · Light metrics | Descriptive statistics, mixed models and sensitivity analyses |
| Figures 3 and S1 | §8 · Light exposure plot | Wrist and near-corneal light profiles |
| Tables S6–S7 and Figure 4 | §§9–10 · Sleepiness, mood and sleep | Diary outcomes, time-of-day curves and daily TAT250 |
| Figure S2 and Table S8 | §11 · Qualitative study results | Co-occurrence of coded themes across 17 interviews |

The interview analysis uses coded indicators embedded in the notebook. See the article’s supplementary information for selected quotations. Interview transcripts are excluded from this repository.

### Checks for a successful run

| Analysis | Expected sample |
| :--- | :--- |
| Seasonal groups | 28 participants in November–March and 24 in April–October |
| Wrist recordings | 445 participant-days before completeness filtering, 340 retained |
| Wrist sensitivity analyses | 333 days after non-wear adjustment, 142 days from 41 participants for waking mornings |
| Near-corneal recordings | 96 days from 16 participants |
| Sleep diaries | 434 diaries from 52 participants |

Sample sizes vary by outcome. Eight of the 12 primary wrist outcomes meet the 5% FDR threshold. In §7, use the **`_normalized`** model results for the paper’s comparisons. These apply the reported log transformations to selected outcomes. The notebook also shows fits on the original scale.

## Data sources

**MeLiDos** · The notebook retrieves the [İzmir dataset](https://github.com/MeLiDosProject/DidikogluEtAl_Dataset_2025) with [melidosData](https://github.com/MeLiDosProject/melidosData) using site code `IZTECH`. It includes wrist and glasses measurements, diaries, momentary assessments, demographics, light exposure behaviour and wear logs. Sixteen participants contributed to the seasonal comparison.

**Additional İzmir cohort** · Thirty-six of 40 participants contributed to the seasonal comparison. The four [local inputs](data/) retain the fields used by the notebook. Participant identifiers link records across files.

| Input | Contents |
| :--- | :--- |
| [light_wrist_iztech.RData](data/light_wrist_iztech.RData) | Time-stamped melanopic EDI and photopic illuminance |
| [demographics_iztech.RData](data/demographics_iztech.RData) | Age, sex and four Light Exposure Behavior Assessment scores |
| [sleep_diary_iztech.RData](data/sleep_diary_iztech.RData) | Sleep timing, latency, awakenings, wake duration, sleep duration, quality and day type |
| [wearlog_iztech.RData](data/wearlog_iztech.RData) | Start and end of documented device-off intervals |

The analysis uses local time in `Europe/Istanbul`. Each participant’s recordings must fall entirely within 1 November–25 March or 1 April–25 October. The main morning window includes sleep. The waking-morning sensitivity analysis uses diary-defined wakefulness.

## Reproduce the analysis

1. Download and extract the repository or clone it. Open the repository root in a fresh R session with Pandoc available (included in RStudio).
2. Run the commands below. The first render needs internet access for package installation and MeLiDos downloads. Allow several GB of free memory and disk space.
3. Open the newly rendered HTML and check the sample sizes above.

```r
install.packages(c("remotes", "rmarkdown"), repos = "https://cloud.r-project.org")
remotes::install_github(
  "MeLiDosProject/melidosData@39b95772e6308c7e486483270bdafffda0ce65a4",
  upgrade = "never"
)
rmarkdown::render("DST_Turkiye.Rmd")
```

The setup chunk installs missing CRAN packages. On the first run, §3 combines both cohorts and creates `data/DST_cleaned.RData` locally (about 1 GB). Subsequent renders reuse this file. Move it out of `data/` before rebuilding after changes to inputs or preprocessing. Rendering also writes figures and model diagnostics locally. To export additional Word and PNG tables, set `options(dst.export_tables = TRUE)` before rendering with Chrome or Chromium installed.

<details>
<summary><strong>Software versions and data provenance</strong></summary>

The analysis used R 4.4.1. The article reports LightLogR 0.10.0, suncalc 0.5.1, lme4 1.1-35.5, lmerTest 3.1-3 and performance 0.16.0. The refreshed report used LightLogR 0.10.3, suncalc 0.5.3, lme4 2.0-6, lmerTest 3.2-1, performance 0.17.1 and melidosData 1.0.6. The installed version at rendering does not establish which version created the cached metrics.

The refreshed HTML uses the existing study cache. The original notebook identifies 10 October 2026 as the data reference date. The package commit above pins the client, while the client retrieves data from the upstream repository’s main branch. Updated data or dependencies may change results. See §2 for package versions. The points in Figure 3c–d use random jitter, so their placement can vary across renders.

</details>

## Published tables and figures

See [Table 1](https://www.nature.com/articles/s41598-026-85286-1/tables/1) for the primary wrist models and [Supplementary Material 2](https://www.nature.com/articles/s41598-026-85286-1#Sec13) for Tables S1–S8 and Figures S1–S2. The HTML report includes the quantitative analyses and plots. Table S8 contains selected quotations and is available only in the supplement. Individual clinical histories used to describe the sample are outside the scope of the shared analysis data.

## Citation

Eren, M. C., Celik, M., Akgun, S. G., Gemici, B., Kaptan, S. K., Ozen Dursun, B. & Didikoglu, A. (2026). Melanopic light exposure patterns and lived experience under permanent daylight-saving time in Türkiye. *Scientific Reports*. [https://doi.org/10.1038/s41598-026-85286-1](https://doi.org/10.1038/s41598-026-85286-1)

For reuse of the MeLiDos data, please also consult the [source repository](https://github.com/MeLiDosProject/DidikogluEtAl_Dataset_2025) for attribution and terms.
