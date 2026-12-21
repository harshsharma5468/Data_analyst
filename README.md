# Personal Data Analyst

A Streamlit application for exploring tabular datasets, visualizing business metrics, writing SQL and experimenting with predictive models.

## Features and implementation

| Workflow | Source |
|---|---|
| Upload data or generate samples | [Application](app.py) and [sidebar](components/sidebar.py) |
| Exploratory analysis and profiling | [EDA](components/eda.py) and [profiling](components/profiling.py) |
| Interactive charts | [Visualization](components/visualize.py) |
| SQL queries on uploaded data | [DuckDB SQL Lab](components/sql_lab.py) |
| Classification and regression | [ML module](components/ml.py) |
| Time-series analysis | [Time series](components/timeseries.py) |
| Analysis export | [Reports](components/reports.py) |

## Getting started

```bash
git clone https://github.com/harshsharma5468/data_analyst.git
cd data_analyst
python -m venv .venv
# Activate the virtual environment, then:
pip install -r requirements.txt
streamlit run app.py
```

Use the bundled [sample data](data/uploads/sample.csv) or upload a non-sensitive dataset. In SQL Lab, the uploaded table is also available as `df`:

```sql
SELECT * FROM df LIMIT 10;
```

## Limitations

This is a local analytics portfolio application. Model metrics depend on the dataset and its split. Validate data quality, avoid target leakage, and use suitable evaluation methods before making decisions. The SQL Lab accepts user-provided SQL, so do not expose it to untrusted users without enforcing query and file-access restrictions. No hosted demo or benchmark is asserted.
