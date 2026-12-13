# Tran Duc An


---

## Summary
Data Engineer with 1+ year of experience building automated ETL pipelines and operating terabyte-scale Lakehouse architectures for 10M+ users. Skilled in optimizing high-throughput data systems and architecting hybrid pipelines across cloud and on-premises environments. Driven to master scalable infrastructure and advanced data modeling, with a long-term goal of evolving into a Data Architect.

---

## Education
**Posts and Telecommunications Institute of Technology** — Computer Science *(2022 – 2027)*
* GPA: 3.2/4.0

---

## Work Experience

### Data Engineer, TOPCV Vietnam Joint Stock Company *(Sep 2025 – Present)*
Operate, maintain, and optimize a terabyte-scale Lakehouse ecosystem (Airflow, Kafka, Trino, Hive, MinIO, Iceberg, Superset, Open Policy Agent, OpenMetadata, RDBMS) serving a 10M+ user base; engineer hybrid ETL pipelines and data migration workflows from Google Cloud Platform to on-premise environments; leverage Grafana and ArgoCD to monitor cluster health, track deployment sync statuses, and ensure high system reliability.

* **Lakehouse Operations & Ecosystem Maintenance:**
  * Build and operate OpenMetadata to centralize data discovery and visualize data quality metrics across the Lakehouse.
  * Build and operate Open Policy Agent (OPA) and Rego policy logic; enforce fine-grained access control across all data hierarchy levels to govern PII data access and grant tailored dataset permissions for cross-functional teams.
  * Build and migrate Apache Airflow from Bitnami (v2.3.3) to the official distribution (v3.1.6), optimizing DAG performance to eliminate parsing errors and reduce scheduler overhead.
  * Optimize raw data processing using partitioned Hive tables, resolving out-of-memory (OOM) issues and boosting pipeline execution speed at high data volumes.
  * Optimize PowerBI dashboard queries via Trino by 4x by staging pre-aggregated data into a dedicated serving layer.
  * Oversee and maintain operational Change Data Capture (CDC) pipelines for table ingestion, ensuring reliable, low-latency data synchronization and minimizing pipeline downtime for downstream analytics.
  * Design and implement data visualizations via Apache Superset, enabling self-service analytics and automated reporting for teams, focusing on pipeline metrics and service costs.

* **Automated Data Collection & Crawling Systems:**
  * Develop high-performance ingestion pipelines using Asynchronous logic and multi-proxy rotation; leverage Airflow's dynamic pod creation to parallelize tasks across a K8s cluster, boosting execution speed by 70% with automated recovery.

* **Data Warehousing & Business Automation:**
  * Engineer mission-critical ETL pipelines across enterprise datasets, including syncing GA4 events and Google Search Console data from BigQuery to an on-premise Lakehouse, to eliminate manual operational workflows, support high-impact strategic reporting, and enable cross-system log verification.
  * Contribute to building a corporate Data Mart utilizing Star Schema and SCD Type 1 logic, streamlining business reporting and ensuring high data integrity for downstream analytics.

### Data Engineer (Collaborator), Center for Digital Innovation and Technology in PTIT *(Jun 2026 – Aug 2026)*
Researched and supported the implementation of a lightweight game tracking log system leveraging Python and Redis to ingest logs and sync GA4/Firebase app events into MongoDB.

---

## Projects

### Data Platform — [GitHub Repository](https://github.com/anptitd22/DataPlatform)
Architected an enterprise-grade, ACID-compliant data lakehouse platform on Google Cloud VMs (MinIO, Apache Iceberg, Trino, Spark, Airflow) and built end-to-end data pipelines atop the infrastructure, spanning low-latency MongoDB CDC ingestion via Kafka (KRaft), micro-batch log ingestion with PySpark Structured Streaming, and batch ELT pipelines into Star Schema (SCD Type 1) data marts using PyIceberg, Trino, and Apache Superset.

---

## Certificates
* **TOEIC:** 630 *(2026)*

---

## Skills
* **Lakehouse:** Iceberg, MinIO, Trino, Hive, Spark, Kafka
* **Orchestration:** Airflow, CronJob
* **Data Visualization & Monitoring:** Superset, Grafana
* **Data Governance & Authorization:** OpenMetadata, Open Policy Agent
* **Databases & Cache:** MySQL, PostgreSQL, MongoDB, Redis
* **Data Crawling:** Selenium, Playwright
* **Data Modeling:** Dimensional Modeling (Star Schema, SCD1)
* **Cloud:** Google Cloud Platform
* **Programming Languages:** Python
* **DevOps & Infrastructure (Basic):** Docker, Kubernetes, Helm, CI/CD, ArgoCD
* **Others:** Git, Jira, Confluence, Linux