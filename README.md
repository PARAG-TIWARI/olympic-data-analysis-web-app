# Olympic Data Analysis — Interactive Dashboard

An interactive Streamlit application for exploring historical **Summer Olympic Games** data through medal tables, country comparisons, athlete statistics, and participation trends.

<p align="center">
  <a href="https://olympic-data-analysis-web-app-am3jfyvy4gxsad7yi4xbug.streamlit.app/"><strong>Open the live application</strong></a>
  ·
  <a href="https://github.com/PARAG-TIWARI/olympic-data-analysis-web-app"><strong>View source code</strong></a>
</p>

## 1. Project overview

This application turns a historical Olympic dataset into an interactive dashboard. Users can filter medal tables by year and country, inspect overall participation trends, compare country performance, and explore athlete-level distributions.

The application is an exploratory analytics tool. It describes patterns in the supplied historical dataset; it does not estimate causal effects or predict future Olympic outcomes.

## 2. Dashboard capabilities

### Medal tally
- Select an Olympic year and/or country.
- Compare Gold, Silver, Bronze, and total medal counts.
- Inspect the medal table for the selected filters.

### Overall analysis
- View high-level counts for editions, host cities, sports, events, nations, and athletes.
- Explore how the number of participating nations, events, and athlete records changes across years.
- View sport-by-year event coverage.
- Inspect athletes with high medal counts, overall or for a selected sport.

### Country analysis
- Explore a selected country's medal history.
- Compare medal records across sports and years.
- Inspect athletes with high medal counts for the selected country.

### Athlete analysis
- Explore age distributions overall and by medal category.
- Compare age distributions of gold-medal records across selected sports.
- Explore height and weight distributions by sport, medal category, and sex.
- Compare male and female athlete participation records over time.

## 3. Dataset and scope

The project uses two CSV files:

| File | Purpose |
|---|---|
| **athlete_events.csv** | Athlete-event records, including year, sport, event, team/NOC, age, height, weight, sex, and medal |
| **noc_regions.csv** | Maps NOC codes to country/region labels |

The notebook documentation describes the source as the Kaggle **120 Years of Olympic History** dataset, covering 1896–2016. The preprocessing code filters the records to **Season = Summer** before the dashboard calculations.

The dashboard therefore focuses on Summer Olympic data, not Winter Olympics.

## 4. Data preparation and application flow

The preprocessing function:
1. Filters the athlete-event table to Summer Games.
2. Merges region labels using the NOC code.
3. Drops exact duplicate rows.
4. Creates indicator columns for medal categories.

The application then uses Pandas aggregations and helper functions to produce medal tables and time-series summaries. Plotly, Matplotlib, and Seaborn are used for visualisation.

~~~mermaid
flowchart TD
    A[athlete_events.csv] --> C[Preprocessing]
    B[noc_regions.csv] --> C
    C --> D[Summer Games filter]
    D --> E[Merge NOC region labels]
    E --> F[Remove duplicate rows]
    F --> G[Create medal indicator columns]
    G --> H[Streamlit dashboard]
    H --> I[Medal tally]
    H --> J[Overall trends]
    H --> K[Country analysis]
    H --> L[Athlete analysis]
~~~

## 5. Technology stack

| Area | Technology |
|---|---|
| Language | Python |
| Data processing | Pandas, NumPy |
| Interactive application | Streamlit |
| Interactive charts | Plotly |
| Static and statistical visualisation | Matplotlib, Seaborn |
| Data format | CSV |

## 6. Run locally

### Requirements

- Python 3.10 or a compatible Python version.
- The two CSV files in the repository root.
- Packages listed in requirements.txt.

### Setup

~~~bash
git clone https://github.com/PARAG-TIWARI/olympic-data-analysis-web-app.git
cd olympic-data-analysis-web-app

python -m venv .venv

# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate

python -m pip install --upgrade pip
pip install -r requirements.txt
~~~

Start the dashboard:

~~~bash
streamlit run app.py
~~~

Streamlit prints a local URL, normally http://localhost:8501.

## 7. Repository structure

~~~text
olympic-data-analysis-web-app/
├── app.py                  # Streamlit dashboard and page routing
├── helper.py               # Aggregation and analysis functions
├── preprocessor.py         # Summer filter, NOC merge, medal indicators
├── athlete_events.csv      # Historical athlete-event data
├── noc_regions.csv         # NOC-to-region mapping
├── requirements.txt        # Python dependencies
└── README.md
~~~

## 8. Interpretation and methodology notes

The app reports several types of counts. They should be interpreted according to their calculation:

- Medal tally helper functions remove duplicate team/event records before aggregating medals. This is intended to avoid counting duplicate athlete rows as separate medal awards for a team event.
- Participation trend charts count unique values by year for the selected field. Depending on the field, this may represent unique regions, events, or athlete names—not necessarily the number of individual event entries.
- Athlete summaries use names and region labels. Identical names can refer to different people, so name-based grouping may merge distinct athletes in edge cases.
- Historical country/region labels can change across Olympic history. NOC and region mappings should be interpreted in the context of the source dataset.

## 9. Limitations and possible improvements

- The dashboard uses a fixed historical dataset and does not fetch new Olympic results.
- The app filters to Summer Games only.
- Some summaries use athlete name as an identifier; a stable athlete ID would improve deduplication.
- The helper functions should be supplemented with unit tests for edge cases in team events, country mappings, and year filters.
- A clear data dictionary, source citation, and dataset licence note should accompany any redistribution.
- The application is descriptive and does not establish why participation or medal totals change over time.

Suggested improvements:
1. Add an explicit data-quality summary after preprocessing.
2. Use unique athlete IDs when available rather than name-only joins.
3. Add downloadable filtered tables and charts.
4. Add tests for medal aggregation and country/year filtering.
5. Document the exact counting rules for each dashboard metric.

## 10. Data attribution

The repository documentation identifies the dataset as **120 Years of Olympic History: Athletes and Results** from Kaggle. Refer to the original dataset page for source details and current terms:

https://www.kaggle.com/datasets/heesoo37/120-years-of-olympic-history-athletes-and-results

## Author

**Parag Tiwari**  
[GitHub profile](https://github.com/PARAG-TIWARI)

---

[Live application](https://olympic-data-analysis-web-app-am3jfyvy4gxsad7yi4xbug.streamlit.app/) · [Source repository](https://github.com/PARAG-TIWARI/olympic-data-analysis-web-app)
