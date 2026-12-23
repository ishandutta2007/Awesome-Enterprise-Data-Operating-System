# Awesome-Enterprise-Data-Operating-System

# Top Enterprise Data Operating System Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on End-to-End Data Operating Systems, Semantic Ontologies & Knowledge Graphs, Open Lakehouse Architectures, Unified Data & AI Orchestration, Operational App Builders & Enterprise Data Governance*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Data Operating Systems**. These platforms act as the central nervous system of the modern enterprise—uniting multi-source data integration, open lakehouse storage, semantic business ontologies, distributed compute and SQL analytics, MLOps/GenAI agent workflows, fine-grained RBAC governance, and low-code operational applications that write decisions back into transactional systems.

**Examples** include Palantir Foundry, Databricks Data Intelligence Platform, Snowflake AI Data Cloud, C3 AI, Dataiku, Microsoft Fabric, Informatica Intelligent Data Management Cloud (IDMC), Cloudera Data Platform (CDP), Teradata VantageCloud, and Domo (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, open lakehouse storage & multi-engine catalogs (Apache Iceberg, Delta Lake, Apache Polaris, Unity Catalog OSS, MinIO), distributed compute & MPP SQL engines (Apache Spark, Ray, Trino, StarRocks, ClickHouse), data & AI orchestration (Dagster, Apache Airflow, Airbyte, dbt Core, MLflow), and semantic governance/operational UI suites (OpenMetadata, DataHub, Apache Superset, Directus/Budibase) — ideal for CDOs, enterprise architects, data platform engineers, and CTOs.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir Foundry & AIP](https://palantir.com)**  
  Flagship Enterprise Data Operating System integrating data pipelines, semantic Ontologies, granular security governance, operational low-code apps (Workshop), and autonomous AI agents with closed-loop writeback.

- **[Databricks Data Intelligence Platform](https://databricks.com)**  
  Unified cloud data and AI operating layer combining Delta Lake, Apache Spark, Photon vectorized compute, Unity Catalog governance, Mosaic AI, and AI/BI Genie.

- **[Snowflake AI Data Cloud](https://snowflake.com)**  
  Cloud data platform providing elastic multi-cluster compute, Snowpark Python/Java pipelines, Snowflake Native Apps, Cortex AI/LLM services, Apache Iceberg support, and cross-cloud data sharing.

- **[C3 AI Platform](https://c3.ai)**  
  Model-driven enterprise AI and data operating system providing unified data integration, semantic type systems, feature stores, and pre-built industrial AI applications.

- **[Dataiku](https://dataiku.com)**  
  Collaborative Everyday AI and data platform uniting visual and code-based data preparation, AutoML, LLM Mesh governance, and operational analytics apps for technical and business teams.

- **[Microsoft Fabric](https://microsoft.com)**  
  All-in-one SaaS data and analytics operating platform consolidating OneLake storage, Synapse Data Engineering/Warehouse/Science, Real-Time Intelligence, Data Factory, and Power BI.

- **[Informatica Intelligent Data Management Cloud (IDMC)](https://informatica.com)**  
  Enterprise cloud data management suite powered by CLAIRE AI uniting data integration, Master Data Management (MDM), active data catalog, data quality, and governance.

- **[Cloudera Data Platform (CDP)](https://cloudera.com)**  
  Hybrid and multi-cloud enterprise data platform integrating Apache Iceberg lakehouse storage, Spark, Flink, Impala, Ozone, and centralized SDX security/lineage governance.

- **[Teradata VantageCloud](https://teradata.com)**  
  Hybrid and multi-cloud enterprise analytics and data platform delivering high-concurrency MPP SQL workloads, ClearScape in-database ML, and open table format integration.

- **[Domo](https://domo.com)**  
  Cloud-native Business Intelligence and data experience platform combining 1,000+ connectors, Magic ETL, cloud data warehousing, real-time executive dashboards, and low-code operational apps.

## Open-Source GitHub Projects

- **[Apache Iceberg (`apache/iceberg`) & Delta Lake (`delta-io/delta`)](https://github.com)**  
  Foundational open-source lakehouse table formats bringing ACID transactions, time travel, schema/partition evolution, and multi-engine interoperability to cloud object storage.

- **[Apache Polaris (`apache/polaris`) & Unity Catalog OSS (`unitycatalog/unitycatalog`)](https://github.com)**  
  Vendor-neutral open-source lakehouse catalogs serving as the central governance plane with unified RBAC permissions, credential vending, and Iceberg REST APIs across engines.

- **[MinIO (`minio/minio`)](https://github.com)**  
  High-performance, Kubernetes-native open-source S3-compatible object storage acting as the scalable, multi-cloud storage layer for self-hosted data operating systems.

- **[Apache Spark (`apache/spark`)](https://github.com)**  
  Industry-standard open-source distributed data processing engine for large-scale batch ETL, Spark SQL, structured streaming, and machine learning across Kubernetes and cloud clusters.

- **[Ray (`ray-project/ray`)](https://github.com)**  
  Leading open-source unified compute framework for scaling Python and AI workloads—powering distributed data preprocessing (Ray Data), model training, hyperparameter tuning, and Ray Serve.

- **[Trino (`trinodb/trino`)](https://github.com)**  
  High-concurrency distributed MPP SQL query engine enabling fast interactive federated analytics across data lakes, warehouses, and operational databases in place.

- **[StarRocks (`StarRocks/starrocks`) & ClickHouse (`ClickHouse/ClickHouse`)](https://github.com)**  
  Next-generation open-source vectorized MPP/columnar analytical databases delivering sub-second OLAP queries, real-time ingestion, and lakehouse analytics.

- **[Dagster (`dagster-io/dagster`)](https://github.com)**  
  Modern, asset-centric open-source data and AI orchestrator designed for building, testing, and observing software-defined data assets, tables, and ML models with built-in lineage.

- **[Apache Airflow (`apache/airflow`)](https://github.com)**  
  Ubiquitous open-source workflow orchestration platform for programmatically authoring, scheduling, and monitoring complex enterprise data pipelines as Python DAGs.

- **[Airbyte (`airbytehq/airbyte`) & Debezium (`debezium/debezium`)](https://github.com)**  
  Flagship open-source ELT connector hub (350+ connectors) and log-based Change Data Capture (CDC) engine syncing operational databases and SaaS APIs into the data OS.

- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com)**  
  Standard open-source analytics engineering transformation framework enabling teams to build modular, version-controlled, tested SQL data models and semantic metrics.

- **[OpenMetadata (`open-metadata/OpenMetadata`) & DataHub (`datahub-project/datahub`)](https://github.com)**  
  Unified open-source active metadata platforms providing end-to-end column-level lineage, business glossaries (semantic ontologies), data quality profiling, and RBAC governance.

- **[MLflow (`mlflow/mlflow`)](https://github.com)**  
  Comprehensive open-source MLOps and GenAI lifecycle platform for experiment tracking, centralized model registry, prompt/agent evaluation, and standardized model serving.

- **[Dify (`langgenius/dify`) & LangGraph (`langchain-ai/langgraph`)](https://github.com)**  
  Open-source AI application and stateful agent orchestration frameworks connecting enterprise knowledge bases, SQL databases, and operational tools into governed workflows.

- **[Apache Superset (`apache/superset`) & Metabase (`metabase/metabase`)](https://github.com)**  
  Enterprise-grade open-source Business Intelligence and visualization platforms layered over Trino, StarRocks, ClickHouse, and Iceberg for self-service dashboards and SQL exploration.

- **[Directus (`directus/directus`) & Budibase (`Budibase/budibase`)](https://github.com)**  
  Open-source low-code operational app builders and data platforms enabling teams to build Palantir Workshop-style operational UIs, approval workflows, and transactional writeback apps over SQL databases.

- **[Appsmith (`appsmithorg/appsmith`) & ToolJet (`ToolJet/ToolJet`)](https://github.com)**  
  Developer-friendly open-source internal tool builders connecting directly to PostgreSQL, Trino, Snowflake, REST/GraphQL APIs, and Python/JS logic to turn analytical insights into operational actions.

- **[Cube (`cube-js/cube`)](https://github.com)**  
  Leading open-source universal semantic layer and headless BI engine providing centralized business metric definitions, pre-aggregations, and row-level security across apps and dashboards.

- **[Apache Flink (`apache/flink`) & Apache Kafka (`apache/kafka`)](https://github.com)**  
  Premier open-source distributed event streaming and stateful stream-processing backbone powering real-time operational telemetry and continuous data synchronization.

- **[TerminusDB (`terminusdb/terminusdb`) & Neo4j Community (`neo4j/neo4j`)](https://github.com)**
