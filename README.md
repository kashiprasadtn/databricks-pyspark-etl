# PySpark ETL Demo (Databricks)

A small ETL notebook built on Databricks Free Edition: reads a CSV from a Unity Catalog Volume, applies a filter + column selection transformation with PySpark, and writes the result back out as Parquet.

## What it does

1. **Initializes a Spark session** scoped to the notebook.
2. **Reads source data** from a Unity Catalog Volume (`/Volumes/<catalog>/<schema>/<volume>/...`) as a CSV, with the first row treated as headers and column types auto-inferred.
3. **Transforms** the data — filters rows where `Rating > 4` and selects just the `Style` and `Rating` columns.
4. **Writes the result** back to the same Volume in Parquet format.

## Prerequisites

- A [Databricks Free Edition](https://docs.databricks.com/aws/en/getting-started/free-edition) workspace (or any Databricks workspace) — no cloud account required to sign up.
- A source CSV uploaded to a Unity Catalog Volume. In this project that's `/Volumes/workspace/etl_lab/sample_data_volume/`, containing a dataset with at least `Style` and `Rating` columns.

Databricks Free Edition is serverless — there's no cluster to create or manage manually; compute is attached automatically when you open the notebook.

## Project structure

```
databricks-pyspark-etl/
└── pyspark_etl_demo.ipynb   # the ETL notebook
```

Note: the source CSV and Parquet output live in a Unity Catalog Volume, not in this repo. Volumes are a separate storage layer from Databricks Git folders — raw data isn't tracked in version control here, only the notebook code.

## Running it

1. Open a Databricks workspace and clone this repo as a **Git folder** (Workspace → Create → Git folder → paste this repo's URL).
2. Open `pyspark_etl_demo.ipynb` inside the cloned folder.
3. Update the file path in the read step to match your own Volume location:
   ```python
   df = spark.read.csv(
       "/Volumes/<catalog>/<schema>/<volume>/<your_file>.csv",
       header=True,
       inferSchema=True
   )
   ```
4. Run all cells (▶ Run all). The transformed output writes to:
   ```
   /Volumes/<catalog>/<schema>/<volume>/etl_output
   ```

## Notebook walkthrough

**Step 1 — Spark session**
```python
from pyspark.sql import SparkSession
spark = SparkSession.builder.appName("PySpark_ETL_Demo").getOrCreate()
```

**Step 2 — Read source data**
```python
df = spark.read.csv(
    "/Volumes/workspace/etl_lab/sample_data_volume/Attribute details.xlsx.csv",
    header=True,
    inferSchema=True
)
```

**Step 3 — Transform**
```python
transformed_df = df.filter(df.Rating > 4).select("Style", "Rating")
```

**Step 4 — Write output**
```python
transformed_df.write.mode("overwrite").parquet(
    "/Volumes/workspace/etl_lab/sample_data_volume/etl_output"
)
```

## Output format note

Spark writes Parquet as a **directory**, not a single file — this is expected. The output folder (`etl_output`) contains one `part-*.parquet` file per data partition plus small metadata files (`_SUCCESS`, `_committed_*`, `_started_*`) used to confirm the write completed safely. To read it back:

```python
result = spark.read.parquet("/Volumes/workspace/etl_lab/sample_data_volume/etl_output")
result.show()
```

Spark automatically reads all `part-*` files in the folder as one logical dataset.

