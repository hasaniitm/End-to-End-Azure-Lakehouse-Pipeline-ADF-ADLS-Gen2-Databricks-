End-to-End Big Data Pipeline Using Azure Data Factory, ADLS Gen2 & Azure Databricks
Overview
This project implements an automated, batch data engineering pipeline on Microsoft Azure that ingests raw data from Azure Data Lake Storage Gen2 (ADLS Gen2), transforms and curates it using Apache Spark / PySpark in Azure Databricks following the Medallion Architecture (Bronze, Silver, Gold) into Delta Tables, and orchestrates the entire workflow end-to-end via Azure Data Factory (ADF).

The goal of this pipeline is to turn raw, unstructured or semi-structured lake files into reliable, ACID-compliant, analytics-ready Delta tables with automated orchestration, data quality checks, and clear separation between raw storage, business logic, and reporting outputs.


Step-by-Step Flow Explanation
Raw Ingestion into ADLS Gen2 (Bronze Layer):

Raw source files (such as CSV, JSON, or transactional extracts) land in the Bronze zone of ADLS Gen2 in their original format so raw data lineage is preserved without overwriting source records.

Bronze to Silver Transformation in Azure Databricks (PySpark):

Databricks reads raw files from the Bronze path using PySpark and applies foundational data hygiene: enforcing explicit schemas, parsing/standardizing timestamps and data types, handling nulls/malformed records, and deduplicating entries.

Transformed data is written as Delta Tables in the Silver layer, gaining ACID transactions, schema enforcement/evolution, and time-travel versioning.

Silver to Gold Curation (Business & Analytics Layer):

Databricks joins cleaned Silver tables, applies business rules, and aggregates metrics (such as daily/monthly summaries, entity dimensions, and KPIs) into Gold Delta Tables optimized for downstream BI and reporting.

End-to-End Automation & Orchestration via Azure Data Factory (ADF):

ADF coordinates the execution order across stages using pipelines, parameters/linked services, dependency chaining, and scheduled or event-based triggers.

If a notebook or activity fails, pipeline monitoring and failure handling make it clear which stage broke and allow clean re-runs without corrupting downstream tables.

Key Technical Highlights
Medallion Lakehouse Design: Clear separation between raw ingestion (Bronze), cleaned & conformed data (Silver), and business-ready aggregates (Gold).

Delta Lake Capabilities: Leveraged Delta format for reliable writes, ACID guarantees, version history (time travel), and efficient reads over object storage.

Modular PySpark Transformations: Separated ingestion, cleaning/deduplication, and business aggregation logic so individual stages are easy to debug, test, and maintain.

Automated Workflow Orchestration: Used ADF pipelines and triggers to run tasks in sequence rather than manually triggering notebooks one by one.
