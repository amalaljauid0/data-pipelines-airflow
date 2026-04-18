# Data Pipelines with Apache Airflow

## Overview
Automated ETL pipeline using Apache Airflow to load and transform Sparkify's music data from S3 to Amazon Redshift.

## Architecture
S3 → Staging Tables → Fact & Dimension Tables → Data Quality Checks

## Custom Operators
- StageToRedshiftOperator: Loads JSON data from S3 to Redshift
- LoadFactOperator: Loads songplays fact table
- LoadDimensionOperator: Loads dimension tables with truncate-insert mode
- DataQualityOperator: Validates data integrity

## Technologies
Apache Airflow, Amazon S3, Amazon Redshift, Python
