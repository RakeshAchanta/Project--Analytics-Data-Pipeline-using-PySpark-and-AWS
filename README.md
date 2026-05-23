Overview

This project is an end-to-end sales analytics data pipeline built using PySpark and AWS services to process large-scale sales
transaction datasets. The pipeline ingests raw CSV files from AWS S3, performs schema validation, data quality checks, 
transformations, and loads curated analytical datasets for reporting and downstream analytics.

The project demonstrates real-world Data Engineering concepts including ETL pipeline development, distributed data processing, 
schema drift handling, partitioned Parquet generation, automated recovery mechanisms, and analytical data mart creation.

Architecture

Source Files (CSV) → AWS S3 → PySpark ETL Pipeline → Validation & Transformation → Analytical Data Marts → Parquet Output → Reporting & Analytics

Technologies Used
PySpark,
Python,
AWS S3,
Spark SQL,
MySQL,
Parquet,
AWS SDK (Boto3),
ETL Pipelines,
Data Validation,
Window Functions and
Partitioning

Key Features:
Scalable Data Ingestion
Ingests large-scale sales transaction datasets from AWS S3.
Supports multiple CSV input files.
Handles structured and semi-structured data.
Schema Validation & Data Quality
Validates incoming file schemas before processing.
Detects missing mandatory columns.
Handles schema drift dynamically.
Segregates invalid files into error locations.
Distributed Data Processing with PySpark
Uses Spark DataFrames and Spark SQL for distributed transformations.
Performs joins, aggregations, ranking, and analytical computations.
Optimized for large-scale batch processing workloads.
Analytical Data Mart Creation
Builds customer and sales-team analytical data marts.
Generates business-ready datasets for downstream reporting.
Advanced Transformations
Window functions for ranking and performance calculations.
Monthly sales aggregation logic.
Incentive and sales performance calculations.
Partitioned Parquet Output
Writes optimized Parquet datasets partitioned by sales_month and store_id.
Improves query performance and downstream analytics efficiency.
Error Handling & Recovery
Implements staging and recovery mechanisms.
Supports reruns and failed pipeline recovery.
Maintains auditability of processed and failed files.
File Management Automation
Automatically archives processed files.
Moves invalid files into dedicated error locations.
Cleans temporary processing artifacts after successful execution.
Project Workflow
Raw sales transaction files are uploaded to AWS S3.
PySpark pipeline reads incoming datasets.
Schema validation and data quality checks are executed.
Invalid records/files are identified and isolated.
Data transformations and business logic are applied.
Analytical data marts are generated.
Curated datasets are written as partitioned Parquet files.
Processed files are archived for audit and traceability.
