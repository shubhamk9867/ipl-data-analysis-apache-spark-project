# IPL Data Analysis with Apache Spark

## Overview
End-to-end **Indian Premier League (IPL)** data analysis using **Apache Spark (PySpark)** on Databricks. The project loads 6 CSV datasets from S3, performs data transformations (filtering, aggregations, window functions, conditional columns), runs analytical SQL queries, and visualizes insights using Matplotlib and Seaborn.

## Datasets (CSV files in S3)
| Dataset | Description |
|---------|-------------|
| `Ball_By_Ball.csv` | Ball-by-ball match data (47 columns) |
| `Match.csv` | Match-level data (16 columns) |
| `Player.csv` | Player demographics (7 columns) |
| `Player_match.csv` | Player-match participation (22 columns) |
| `Team.csv` | Team lookup data (3 columns) |

## Tech Stack
- **PySpark 3.3.2** — Data processing (DataFrame API, Spark SQL, Window functions)
- **Databricks** — Notebook environment
- **Matplotlib & Seaborn** — Visualizations
- **Amazon S3** — Data source

## Analyses Performed
1. **Top Scoring Batsmen Per Season** — Aggregated runs grouped by player & season
2. **Most Economical Bowlers in Powerplay** — Runs/ball in overs 1–6
3. **Toss Impact on Match Outcomes** — Win/loss percentage after winning toss
4. **Average Runs in Winning Matches** — Runs scored by batsmen in team wins
5. **Scores by Venue** — Average & highest total per venue
6. **Most Frequent Dismissal Types** — Distribution of wicket types
7. **Team Performance After Winning Toss** — Conversion rate of toss wins to match wins

## Visualizations (6 charts)
- Top 10 economical powerplay bowlers
- Toss impact on match outcomes (by team)
- Top 10 batsmen by average runs in wins
- Distribution of average scores by venue
- Dismissal type frequency
- Team wins after winning toss

## How to Run
Open `IPL_DATA_ANALYSIS_SPARK.ipynb` in **Databricks** (or any Spark-enabled environment with S3 access) and run all cells. Ensure AWS credentials are configured for the S3 bucket `s3://ipl-data-analysis-project/`.

## Requirements
- Apache Spark 3.3.2+
- Python 3.x
- Databricks (recommended) or local Spark cluster
- AWS access to the S3 data bucket
