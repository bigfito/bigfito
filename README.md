# Hi, I'm Adolfo Orozco

**Senior Solutions Architect · Mexico City · 20+ years across LATAM**

Search, data and cloud: explained to the C-suite, built for production. I help teams as a freelance consultant, from the first workshop to a working proof of concept.

*Hola, soy Adolfo: arquitecto de soluciones en Ciudad de México. Preventa técnica, búsqueda, ingeniería de datos y cloud.*

**Open to:** Senior Data Engineer roles and freelance engagements (data engineering, cloud, project management, ML). Consulting site: [bigfito.cloud](https://bigfito.cloud).

**Background:** Senior Solutions Architect at Elastic (Feb–Oct 2026). Senior Partner Solutions Engineer at Snowflake (2025–2026). Enterprise Sales Engineer at Datadog. Data Engineer, Cloud Program Manager and Infrastructure Cloud Consultant at Google Cloud. Sales Engineer at Verizon. Presales / Solutions Architect at Axway.

## What I work on

- **Technical presales and solutions architecture.** Discovery, demos, proofs of concept, and demo scripts built around business questions.
- **Search and AI with Elasticsearch.** Assessments and prototypes comparing BM25, k-NN and hybrid (RRF) search, with precision measured on test queries.
- **Data engineering and analytics.** Pipelines and platform work on Google Cloud and Snowflake, including Cortex AI. Hands-on labs for change data capture (PostgreSQL → Iceberg/BigQuery), Medallion architecture, SCD Type 2 dimensional models and orchestration with Airflow.
- **Cloud and platform engineering.** Infrastructure as code with Terraform, short-lived credentials instead of static keys, CI/CD on GitHub Actions and Cloud Build, and Cloud Run deployments behind a global load balancer.
- **Cloud program management.** Plans, risk tracking and delivery assurance across teams or vendors.

## Featured projects

| Project | What it is |
|---|---|
| [postgresql-19-cdc-duckdb](https://github.com/bigfito/postgresql-19-cdc-duckdb) | End-to-end data engineering lab (v1.0.3): PostgreSQL 19 → Flink CDC → Apache Iceberg (Bronze, Silver, Gold) → PySpark + Airflow → DuckDB → Superset. SCD Type 2 dimensional model over 6,899 movies, everything in containers with a single `docker compose up`. |
| [elastiflix-reloaded](https://github.com/bigfito/elastiflix-reloaded) | Current Elastiflix movie search demo in Java 25 + Spring Boot 4.1: full-text (BM25), vector (k-NN) and hybrid (RRF) on Elasticsearch Serverless, with a Spanish/English UI. On 40 graded bilingual queries (measurement M4, 13 Nov 2026), 1024-d vector search puts the right movie first in 63% of queries and in the top 5 in 37 of 40, over 6,899 movies. |
| [elastiflix-reloaded-local](https://github.com/bigfito/elastiflix-reloaded-local) | Fully local variant of elastiflix-reloaded: a 3-node Elasticsearch cluster, Kibana and Qwen3 embeddings served by Text Embeddings Inference, all in one Docker Compose file. |
| [elastiflix-java](https://github.com/bigfito/elastiflix-java) | Earlier Spring Boot movie search app that compares six Elasticsearch modes side by side, including ELSER, E5, hybrid RRF and reranking. |
| [gotham-media-browser](https://github.com/bigfito/gotham-media-browser) | News and media browser prototype on Elastic Cloud Serverless and Google Cloud Storage, with semantic, hybrid, vector and multimodal search. |
| [snowflake-intelligence](https://github.com/bigfito/snowflake-intelligence) | Snowflake Intelligence demo script for a fictional pizzeria: Cortex Analyst, Cortex LLM functions, sales forecasting and anomaly detection. |
| [il-giro-de-fito](https://github.com/bigfito/il-giro-de-fito) | Snowflake platform tour (fictional Tuscan restaurant): table and view types, Iceberg, streams and tasks, dynamic tables, RBAC and stored procedures. |
| [datadog-gcp-integration](https://github.com/bigfito/datadog-gcp-integration) | Bash scripts that set up the Datadog integration with Google Cloud: required APIs, a dedicated observability project, and log forwarding through a log sink. |
| [aws-vpn-hub-reference](https://github.com/bigfito/aws-vpn-hub-reference) | Terraform reference architecture for an AWS Client VPN hub with split tunnel, Route 53 and IAM Roles Anywhere. |
| [vibe-coding-skills](https://github.com/bigfito/vibe-coding-skills) | Installer for my own AI coding skills (Claude Code, Cursor, Junie, Antigravity) to speed up building software prototypes. |

## Tech I use

![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat&logo=elasticsearch&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat&logo=apachemaven&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache_Spark-E25A1C?style=flat&logo=apachespark&logoColor=white)
![Apache Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white)
![Apache Flink](https://img.shields.io/badge/Flink-E6526F?style=flat&logo=apacheflink&logoColor=white)
![Apache Iceberg](https://img.shields.io/badge/Iceberg-1D6FA5?style=flat)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat&logo=duckdb&logoColor=black)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=flat&logo=googlebigquery&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat&logo=snowflake&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat&logo=googlecloud&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik02LjggMTB2LjdsLjMuNnYuNGwtLjYuNGgtLjRsLS4zLS40LS4zLS41YTMgMyAwIDAgMS0yLjMgMXEtMSAwLTEuNi0uNWEyIDIgMCAwIDEtLjYtMS41cTAtMSAuNy0xLjcuOC0uNiAyLS42bDEuNy4zdi0uNnEwLS45LS4zLTEuMy0uNC0uNC0xLjMtLjRsLS45LjEtLjkuMy0uMi4xaC0uMmwtLjEtLjJ2LS43bC4yLS4xIDEtLjRMNCA0LjhxMS40IDAgMiAuNy43LjUuNyAyem0tMy4zIDEuMmguOGwuOC0uNi4zLS41VjlsLS43LS4ySDRxLS45IDAtMS4yLjMtLjQuMy0uNCAxIDAgLjUuMy44dC44LjNtNi40IDEtLjMtLjItLjEtLjMtMi02LjF2LS40cTAtLjIuMi0uMmguOGwuMy4xLjIuMyAxLjMgNS4zIDEuMi01LjMuMi0uM0gxM2wuMS4zIDEuMyA1LjQgMS40LTUuNC4xLS4zSDE3bC4yLjF2LjRsLTIgNi4xcTAgLjMtLjIuM2wtLjMuMWgtMWwtLjEtLjQtMS4zLTUuMS0xLjIgNS4xcTAgLjMtLjIuM2wtLjMuMXptMTAuMy4xQTUgNSAwIDAgMSAxOCAxMmwtLjItLjNWMTFsLjEtLjJoLjRhNCA0IDAgMCAwIDEuOC40cS43IDAgMS4yLS4yYTEgMSAwIDAgMCAuNC0uOGwtLjItLjUtLjgtLjUtMS4yLS4zcS0uOS0uMy0xLjMtLjhhMiAyIDAgMCAxLS40LTEuMkwxOCA2bC42LS42LjgtLjQgMS42LS4xaC41bC44LjMuMi4yLjEuM1Y2cTAgLjItLjIuMmgtLjNsLTEuNS0uNC0xIC4ycS0uNC4zLS40Ljd0LjIuNnEuMi4zLjkuNGwxLjEuNHEuOS4zIDEuMi44LjQuNS40IDF0LS4yIDEtLjYuN3EtLjMuMy0uOS41em0xLjUgNEExNy42IDE3LjYgMCAwIDEgLjEgMTQuNnEtLjItLjYuMy0uNGEyNCAyNCAwIDAgMCAyMSAxLjNjLjQtLjIuNy4zLjMuNm0xLTEuM2MtLjItLjUtMi4xLS4yLTMtLjFxLS40IDAgMC0uNGMxLjUtMSA0LS44IDQuMi0uNHMwIDIuOC0xLjUgNHEtLjQuMi0uMy0uMWMuMy0uOCAxLTIuNi43LTMiLz48L3N2Zz4%3D&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat&logo=terraform&logoColor=white)
![Datadog](https://img.shields.io/badge/Datadog-632CA6?style=flat&logo=datadog&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)

## Certifications

SnowPro Core, Data & Information Governance (ITAM), and Google Cloud: Cloud Digital Leader, Associate Cloud Engineer, Professional Cloud Architect, and Professional Cloud Developer.

## Languages

I work in English and Spanish every day, and I get by professionally in French and Portuguese.

## Let's connect

- Portfolio: [cv.bigfito.cloud](https://cv.bigfito.cloud)
- Consulting: [bigfito.cloud](https://bigfito.cloud)
- LinkedIn: [linkedin.com/in/bigfito](https://www.linkedin.com/in/bigfito/)
- X: [@thebigfito](https://x.com/thebigfito)
- GitHub: [github.com/bigfito](https://github.com/bigfito)
