# analytics-engine

Data pipelines and analytics models for Tonelab Music. Aggregates sales, inventory, and subscription data into reporting tables and dashboards. Built on Apache Spark and dbt; orchestrated via Jenkins.

## Stack

- **Language**: Python 3.12
- **Processing**: Apache Spark (PySpark)
- **Transforms**: dbt (BigQuery)
- **Orchestration**: Jenkins
- **Storage**: BigQuery + S3

## Pipelines

| Pipeline | Schedule | Description |
|---|---|---|
| `daily_sales` | 02:00 UTC | Revenue, AOV, conversion by channel |
| `inventory_forecast` | 06:00 UTC | 30/60/90-day demand forecast per SKU |
| `subscription_health` | 04:00 UTC | Churn risk scores, cohort retention |
| `product_performance` | 08:00 UTC | Sales velocity, return rates per product |
| `tone_box_fulfillment` | 10:00 UTC | Monthly Tone Box pick-list generation |

## Local development

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python -m src.pipelines.daily_sales --date 2024-01-15 --dry-run
```

## Project structure

```
src/
  pipelines/      # One module per pipeline
  models/         # Pydantic schemas, BigQuery table defs
  connectors/     # BigQuery, S3, Postgres clients
  utils/          # Spark session factory, logging, date helpers
notebooks/        # Exploratory analysis (not production)
tests/
  test_pipelines/
  test_models/
Jenkinsfile       # Declarative pipeline — build, test, deploy stages
```

## Deployment

Jenkins builds the Docker image on merge to `main` and deploys to ECS. Each pipeline is a separate Spark job submitted via the Jenkins `spark-submit` step.
