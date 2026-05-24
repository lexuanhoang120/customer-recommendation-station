# FTEL Station SDF

This repository contains Jupyter notebooks for station-level data processing and model training for FTEL SDF datasets.

## Project Overview

The project is organized around two notebooks:

- `[SDF] Station Process_Data.ipynb`
  - Connects to HDFS and Spark to load FTEL dataset sources.
  - Processes profile, transaction, behavior, device, topic, and station data.
  - Aggregates and saves processed feature tables into Parquet files.
  - Builds a consolidated `ftel_full_agg` dataset for downstream modeling.

- `[SDF] Station Model_FTEL.ipynb`
  - Loads the aggregated FTEL dataset.
  - Selects station-related features and prepares training/dev/test splits.
  - Trains a station classification model using CatBoost and evaluates results.
  - Saves predictions and inspects feature importance.

## Key Features

- PySpark integration for large-scale HDFS data reading and transformation.
- Data transformation pipelines for multiple FTEL sources.
- Model training and evaluation using CatBoost and scikit-learn metrics.
- Output saved as Parquet files on HDFS.

## Dependencies

The required Python packages are listed in `requirements.txt`.

- numpy
- pyarrow
- pandas
- scikit-learn
- catboost
- pyspark
- tqdm

Additional packages used in the notebooks:

- matplotlib
- xgboost
- imbalanced-learn
- lightgbm
- dateutil

## Environment Requirements

The notebooks assume access to a Hadoop/Spark cluster and HDFS paths.

Environment variables configured in the notebooks include:

- `HADOOP_CONF_DIR`
- `JAVA_HOME`
- `HADOOP_HOME`
- `ARROW_LIBHDFS_DIR`
- `CLASSPATH`
- `SPARK_HOME`
- `SPARK_CONF_DIR`

The default Spark mode in the notebooks is `yarn` with Hive support enabled.

## Running the Notebooks

1. Install dependencies from `requirements.txt`.
2. Open the notebooks in Jupyter Lab / Jupyter Notebook.
3. Update file paths and environment variables as needed for your local cluster.
4. Run cells sequentially.

### Suggested order

1. `[SDF] Station Process_Data.ipynb`
   - Perform data ingestion, transformation, aggregation, and save the processed Parquet tables.
2. `[SDF] Station Model_FTEL.ipynb`
   - Use the aggregated dataset from the processing notebook to train and evaluate the station model.

## Notes

- The notebooks contain project-specific HDFS paths and cluster configuration values that must be adapted before reuse.
- Data source paths are hard-coded with FTEL `cads/dep_solution/user` locations. Update these paths if your data is stored elsewhere.
- The repository currently contains only notebooks and dependency metadata.

## Contact

For questions about the workflow or environment setup, inspect the notebook headers and environment configuration cells.
