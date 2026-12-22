I have created a streaming processing azrue-medallion-pipeline for incremental Fitness Data Processing
In this PySpark-based data engineering project, i have implemented Bronze, Silver, and Gold data layers using Databricks, Spark Structured Streaming, Auto Loader, and Delta Lake.

The pipeline processes simulated fitness events, including user registrations, profile changes, workout sessions, gym logins, and heart-rate measurements.

Key implementation features:

File-based event simulation for incremental ingestion.
Auto Loader ingestion of CSV and Kafka-formatted JSON files.
Event-time deduplication and watermarking.
CDC processing using Delta MERGE.
Stateful joins for workout-session reconstruction.
Temporal joins to associate heart-rate measurements with workouts.
Incremental analytical aggregations.
Batch loading of historical reference data.
Configurable execution modes and validation checks.
