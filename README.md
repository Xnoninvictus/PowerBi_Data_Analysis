# Data Analytics Portfolio — Power BI Dashboards

A collection of end-to-end data analytics projects that transform raw, publicly available datasets into interactive Power BI dashboards. Each project follows the same structure and conventions — a documented data pipeline, a cleaned dataset, a set of `.pbix` report files, and its own project-level `Readme.md` — so the repository can grow incrementally as new analyses are added.

Each folder is self-contained: it holds its own data, scripts (where applicable), images, report files, and documentation. This top-level README serves as the index and entry point for the collection.

---

## Dashboard Preview

| Project | Preview |
|---|---|
| **Bitcoin Price Analysis** | ![BTC Overview](BTC_analysis/Images/Dark_mode.PNG) |
| **World GDP Analysis** | ![GDP Overview](GDP_analysis/Images/Dashboard_Overview.PNG) |
| **Job Market Analysis** | ![Job Market Overview](Job_analysis/Images/Dashboard/dashboard_1.PNG) |
| **US Mortality Analysis** | ![Mortality Overview](US_mortality_analysis/Images/Overview.PNG) |

---

## Repository Structure

```
Data-Analytics-Portfolio/
├── BTC_analysis/                 # Bitcoin price trends, volume & volatility
│   ├── Data/
│   ├── Icons/
│   ├── Images/
│   ├── BTC_Dark_Themed.pbix
│   ├── BTC_Light_Themed.pbix
│   └── Readme.md
├── GDP_analysis/                 # World Bank GDP, country overview & comparison
│   ├── Data/
│   ├── Scripts/
│   ├── Background/
│   ├── Icons/
│   ├── Images/
│   ├── Dashboard.pbix
│   └── Readme.md
├── Job_analysis/                 # Data science job postings, salaries & skills
│   ├── Dashboard/
│   │   ├── Dashboard.pbix
│   │   └── Dashboard_Extended.pbix
│   ├── Images/
│   └── Readme.md
├── US_mortality_analysis/        # CDC leading causes of death by state & year
│   ├── Data/
│   ├── Scripts/
│   ├── Images/
│   ├── Leading_causes_of_death_US_upto_2017_V2.pbix
│   └── Readme.md
└── Readme.md                     # This file
```

Each project folder is organized around the same conventions:

| Folder / File | Purpose |
|---|---|
| `Data/` | Raw source data and/or cleaned dataset (`*_cleaned.csv`) |
| `Scripts/` | Python ETL / cleaning pipelines (where applicable) |
| `Images/` | Dashboard screenshots used in documentation |
| `Icons/`, `Background/` | Design assets (SVG icons, PNG backgrounds) |
| `*.pbix` | Power BI Desktop report file(s) |
| `Readme.md` | Project-specific documentation: source, pipeline, schema, dashboard walkthrough |

---

## Projects

### 1. [Bitcoin Price Analysis Dashboard](BTC_analysis/Readme.md)

An end-to-end analysis of daily Bitcoin (BTC-USD) price data from 2015 to 2025 (~3,912 trading days), built into a single-page interactive Power BI report available in both dark and light themes.

**Highlights**
- Trading volume bars overlaid with a 30-day moving average.
- Closing price line chart with 7-, 30-, and 200-day moving averages.
- Combo chart of close price, daily high–low spread, and daily return percentage.
- Dynamic KPI cards: Highest Price, Lowest Price, ROI, Maximum Drawdown.
- Time-granularity slicer (Year / Quarter / Month / Week / Day) that cross-filters all visuals.

**Data source:** Publicly available cryptocurrency price data (CSV).
**Report files:** `BTC_Dark_Themed.pbix`, `BTC_Light_Themed.pbix`

---

### 2. [World GDP Analysis Dashboard](GDP_analysis/Readme.md)

An analysis of World Bank GDP data (indicator `NY.GDP.MKTP.CD`, current USD) covering 262 countries and regions from 1960 to 2024, with a reproducible Python ETL pipeline and a two-page Power BI report.

**Highlights**
- **Page 1 — Country Overview:** single-country deep dive with KPIs (Latest GDP, Average GDP, Peak GDP Year, Largest Drop Year, 10-Year CAGR) plus GDP growth % and cumulative GDP visuals.
- **Page 2 — Country Comparison:** side-by-side comparison of any two countries with per-country KPI cards and dual-line growth / absolute GDP charts.
- Four-stage `cleanup.py` pipeline: load → melt (wide-to-long) → classify → clean country names, producing a 14,561-row cleaned dataset.

**Data source:** [World Bank Open Data](https://data.worldbank.org/) (CC BY 4.0).
**Report file:** `Dashboard.pbix`

---

### 3. [Job Market Analysis Dashboard](Job_analysis/Readme.md)

A multi-page exploration of 2024 data science job postings, covering role demand, salary distributions, hiring companies, employment types, and in-demand skills.

**Highlights**
- **Executive summary report:** KPI cards (total jobs, average annual/hourly salary), job-posting trends over time, and jobs/salary breakdowns by skill, filtered by job title.
- **Extended analysis report:** dedicated pages for companies, salary by role, schedule type, skills, and an in-depth postings table with drill-through detail.
- Transformation performed in Power Query and DAX, with all visuals cross-filtering.

**Data source:** Public 2024 data science job postings dataset (courtesy of Luke Barousse, [HuggingFace](https://huggingface.co/datasets/lukebarousse/data_jobs)).
**Report files:** `Dashboard.pbix`, `Dashboard_Extended.pbix`

---

### 4. [US Mortality Analysis Dashboard](US_mortality_analysis/Readme.md)

An analysis of CDC/NCHS leading-causes-of-death data across the United States, presented as a single interactive report page for state- and year-level exploration.

**Highlights**
- KPI cards: Total Deaths, Average Deaths per Year, Average Deaths per Cause, Difference from National Average.
- Pie chart of the leading causes of death with percentage contributions that also acts as a page-wide filter.
- Line chart of total deaths per year, responding to every slicer and selection.
- Year and state slicers driving all visuals dynamically.

**Data source:** CDC National Center for Health Statistics (NCHS).
**Report file:** `Leading_causes_of_death_US_upto_2017_V2.pbix`

---

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Power BI Desktop | Dashboard authoring, data modeling, DAX measures, Power Query |
| Python 3 / pandas | Data cleaning and ETL pipelines (GDP, mortality) |
| Microsoft Excel / CSV | Source and intermediate data storage |
| SVG / PNG | Custom icons and dashboard backgrounds |

---

## Getting Started

1. **Clone or download** this repository.
2. **Open the project of interest** by navigating to its folder and reading its `Readme.md`.
3. **Open the relevant `.pbix` file** in Power BI Desktop.
4. If prompted, **update the data source path** to point to the project's CSV file (e.g. `Data/bitcoin_price_2015_2025.csv`, `Data/GDP_cleaned.csv`, `Data/Data_cleaned.csv`, or the original job postings CSV).
5. **Refresh the dataset** and explore — all visuals are interactive and cross-filter across each report page.
6. *(Optional)* Regenerate cleaned datasets by running the project's ETL script, where one is provided:
   ```bash
   pip install pandas
   python Scripts/cleanup.py
   ```

---

## Repository Conventions

All projects in this collection adhere to the following conventions:

- Each project lives in its own top-level folder, named `<topic>_analysis/`.
- Each project contains its own `Readme.md` documenting the source, pipeline, dataset schema, dashboard contents, and usage instructions.
- Raw data is retained in `Data/` alongside any cleaned output, so pipelines are reproducible.
- Dashboard screenshots are stored under `Images/` and referenced from documentation.
- Power BI reports are committed as `.pbix` files, with alternate themes or extended reports suffixed accordingly (e.g. `_Dark_Themed`, `_Extended`).

---

## Data Sources & Credits

All datasets used in these projects are publicly available and are credited within their respective project `Readme.md` files:

- **Bitcoin price data** — public cryptocurrency price dataset.
- **World GDP data** — [World Bank Open Data](https://data.worldbank.org/), CC BY 4.0.
- **Job postings data** — Luke Barousse's data science jobs dataset ([HuggingFace](https://huggingface.co/datasets/lukebarousse/data_jobs)).
- **US mortality data** — CDC National Center for Health Statistics (NCHS).

Please refer to the original sources for licensing and usage terms.
