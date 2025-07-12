

🎧 Welcome to the Spotify Lakehouse Portfolio Project Wiki

This wiki documents the architecture, design principles, and development lifecycle of the Spotify Lakehouse Integration Project — a modern data platform that ingests, processes, and analyzes Spotify streaming data using the medallion architecture (Bronze, Silver, Gold).

🔍 Overview

This project simulates a production-grade data lakehouse system tailored for music streaming analytics. It focuses on artist popularity metrics, user listening patterns, and genre trend insights — powered by Databricks, PySpark, Delta Lake, and Synapse.

🛠️ Core Technologies
	•	Databricks & Delta Lake for scalable batch processing
	•	Apache Spark (PySpark) for distributed transformation
	•	Azure Data Lake Storage (ADLS) for layer-based storage
	•	Synapse Pipelines for orchestration
	•	Metadata DB for dynamic parameterization
	•	Key Vault for secure credential management

🧱 Medallion Architecture
	•	Bronze: Raw ingestion from the Spotify API via notebooks or Azure Functions
	•	Silver: Cleaned and enriched data with deduplication and validation
	•	Gold: Aggregated, report-ready datasets used for dashboards and KPIs

📊 Business Use Cases
	•	Track artist popularity over time
	•	Analyze user listening behaviour and session counts
	•	Detect genre trends by geography or season

📁 Repository Structure

See the [README](https://github.com/patrickokare/spotify-lakehouse-portfolio-project/blob/main/README.md) for a breakdown of the project folder structure, including ingestion notebooks, pipeline templates, and documentation assets.
