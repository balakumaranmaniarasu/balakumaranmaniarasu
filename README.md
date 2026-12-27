# Hi, I'm Balakumaran Maniarasu 👋

**Data Architect & Engineering Lead | AI-Powered Pipelines | Cloud & ETL Expert**

Senior Data Architect with 13+ years designing enterprise-grade data platforms across AWS, GCP, and Azure. I specialize in building scalable, AI-augmented data pipelines using Snowflake, Kafka, DBT, and Airflow, delivering measurable results: 25% faster ingestion, 30% faster query processing, and 20% fewer data errors.
📍 California, USA | 📧 balakumaranmaniarasu@gmail.com | 🔗 [LinkedIn](https://www.linkedin.com/in/balakumaran-maniarasu-7b30bb69/)

## Portfolio Project

### [Healthcare RAG Pipeline with PHI Masking](https://github.com/balakumaranmaniarasu/healthcare-rag-phi)
`Python` `RAG` `sentence-transformers` `Chroma` `FHIR` `Healthcare`

A retrieval-augmented generation (RAG) pipeline over 80 synthetic clinical notes and FHIR-style records. Patient identifiers are masked and dates are shifted per patient before chunking, embedding, and indexing, and quality gates stop the pipeline if PHI is left over. Includes local vector search in Chroma, optional cited answers from a local LLM, and retrieval evaluation on 15 test questions: hit rate@1 0.60, hit rate@3 1.00, hit rate@5 1.00.

### [Healthcare Claims Data Warehouse](https://github.com/balakumaranmaniarasu/healthcare-claims-warehouse)
`dbt` `DuckDB` `Dimensional Modeling` `Star Schema` `SCD Type 2` `Healthcare`

A healthcare claims data warehouse with a star schema, conformed dimensions and SCD Type 2 member history, built with dbt and DuckDB. Claims join to the member version that was true on the service date, including a late-arriving member change. Tests check grain, referential integrity and non-overlapping history. All data is synthetic.

## Experience Highlights

**LLM-Powered SQL Assistant & Data Documentation Engine**
OpenAI APIs Snowflake Python LangChain DBT
Integrated LLM-based tooling into enterprise data platforms to automatically generate SQL documentation, data dictionaries, pipeline summaries, and data lineage reports. Used prompt engineering and OpenAI APIs to create a conversational SQL assistant that lets business analysts query Snowflake in plain English, reducing analyst dependency on data engineers by 40% and cutting documentation effort by 60%.

**Real-Time Streaming Analytics Pipeline**
Apache Kafka Snowflake DBT Apache Airflow Python Azure
Designed and implemented an end-to-end real-time streaming pipeline integrating Kafka with Snowflake, enabling live data ingestion, transformation, and analytics with sub-second latency. Built DBT models on top of streaming data to serve real-time dashboards for business stakeholders. Handled 5TB+ monthly data volume across 100+ tables from 3 enterprise source systems.

**Enterprise Data Pipeline Automation**
Kafka Azure Blob Storage Snowflake Airflow DBT SAP
Built and maintained 4 robust end-to-end data pipelines automating ingestion, transformation, and loading (ETL) across 100+ tables and 3 source systems. Created comprehensive source-to-target mapping documents with transformation logic to ensure data accuracy, consistency, and auditability at scale. Implemented AI-assisted anomaly detection to proactively flag data quality issues.

**CI/CD for Data Pipelines**
GitHub Actions ArgoCD Jenkins Docker Snowflake DBT
Implemented a full CI/CD framework for data pipeline deployment using ArgoCD, GitHub Actions, and Jenkins. Automated testing, validation, and deployment of DBT models and Snowflake pipeline changes, reducing release cycle time significantly and eliminating manual deployment errors. Established branching strategies, code review workflows, and rollback procedures for production-safe deployments.

**Airflow DAG Orchestration Framework**
Apache Airflow Python Snowflake SQL
Designed a reusable, modular Airflow DAG framework using Python to orchestrate complex multi-step data workflows. Built-in retry logic, alerting, SLA monitoring, and dependency management reduced pipeline failure rates and improved operational reliability across all data engineering teams.

**Cloud Data Warehouse Architecture & Migration**
Snowflake GCP AWS Azure Informatica SQL
Designed and implemented a scalable cloud data warehouse architecture resulting in a 30% reduction in query processing time. Developed a comprehensive data quality and governance framework. Successfully migrated legacy on-premise data to a modern cloud platform, improving accessibility and reducing operational costs significantly.

**Enterprise Data Lake Implementation**
Hadoop HDFS Amazon S3 GCP Python Airflow
Led design and implementation of an enterprise data lake to store and manage large volumes of unstructured and semi-structured data for advanced analytics. Defined data standards, governance guidelines, and lifecycle management practices. Enabled self-serve analytics for business units, reducing dependency on centralized data teams.

**Pipeline Security & Vulnerability Management**
Prisma Qualys Security Console GitHub Grafana Splunk
Proactively monitored vulnerabilities across data repositories using Security Console, Prisma, and Qualys. Implemented security scanning into CI/CD pipelines to catch issues before production. Monitored and visualized system performance metrics with Grafana and Splunk dashboards, maintaining 99.9% pipeline uptime.
