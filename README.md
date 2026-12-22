# Azure Medallion Pipeline: Incremental Fitness Data Processing

In this PySpark-based data engineering project, I have implemented **Bronze**, **Silver**, and **Gold** data layers using **Databricks**, **Spark Structured Streaming**, **Auto Loader**, and **Delta Lake**.

The pipeline processes simulated fitness events, including:
- User registrations
- Profile changes
- Workout sessions
- Gym logins
- Heart-rate measurements

## Key Implementation Features

- **File-based event simulation** for incremental ingestion.
- **Auto Loader ingestion** of CSV and Kafka-formatted JSON files.
- **Event-time deduplication** and watermarking.
- **CDC processing** using Delta `MERGE`.
- **Stateful joins** for workout-session reconstruction.
- **Temporal joins** to associate heart-rate measurements with workouts.
- **Incremental analytical aggregations** across the Gold layer.
- **Batch loading** of historical reference data.
- **Configurable execution modes** and data validation checks.
