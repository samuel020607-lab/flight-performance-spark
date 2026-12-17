# Airline Performance Analysis, 2025

An Apache Spark project using Databricks comparing U.S. reporting airlines on
punctuality, cancellations and consistency.

## Data
- Source: Bureau of Transportation Statistics (BTS), Reporting Carrier On-Time Performance
- URL: https://www.transtats.bts.gov/DL_SelectFields.aspx?gnoyr_VQ=FGJ&QO_fu146_anzr=b0-gvzr
- Files: 12 monthly CSV files for 2025 (7,001,619 flights) and L_AIRLINE_ID.csv
- The flight files are not stored here because of their size, each one is around 220mb.

## Pipeline
Raw CSV then Spark ingestion then column selection and cleaning then join with
airline names stored in Parquet analysis with Spark SQL and Matplotlib charts

## How to run
1. Download the 12 prezipped files for 2025 from BTS and unzip them.
2. In Databricks, create the volume workspace.default.flight_data.
3. Upload the flight CSV files to the volume and L_AIRLINE_ID.csv to a folder named lookup.
4. Import the .dbc file and run all cells.

## Main results
- Delayed arrivals: Hawaiian lowest (17.3%), Frontier highest (27.9%)
- Cancellations: Allegiant lowest (0.5%), PSA highest (4.6%)
- Delays peaked in July and the lowest were in September
