[English](README.md) | Español

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-es-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-es-light.svg">
    <img alt="Adolfo Orozco, arquitecto de soluciones senior. Ingeniería de datos, búsqueda e IA agéntica, cloud. Búsqueda, datos y cloud: explicados a la dirección, construidos para producción." src="assets/hero-es-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://cv.bigfito.cloud">Portafolio</a>
  ·
  <a href="https://bigfito.cloud">Consultoría</a>
  ·
  <a href="https://www.linkedin.com/in/bigfito/">LinkedIn</a>
  ·
  <a href="https://x.com/thebigfito">X</a>
</p>

**Arquitecto de Soluciones Senior · Ciudad de México · 20+ años en LATAM**

Búsqueda, datos y cloud: explicados a la dirección, construidos para producción. Acompaño a equipos como consultor freelance, del primer taller a una prueba de concepto que funciona.

**Disponible para:** roles de Senior Data Engineer y encargos freelance en ingeniería de datos, cloud, gestión de proyectos y ML vía [bigfito.cloud](https://bigfito.cloud).

**Trayectoria:** Senior Solutions Architect en Elastic (feb–oct 2026). Senior Partner Solutions Engineer en Snowflake (2025–2026). Enterprise Sales Engineer en Datadog. Data Engineer, Cloud Program Manager e Infrastructure Cloud Consultant en Google Cloud. Sales Engineer en Verizon. Preventa / Arquitecto de Soluciones en Axway.

## Proyecto insignia

### [Wellmart ROC (`wellmart-rag-elevenlabs`)](https://github.com/bigfito/wellmart-rag-elevenlabs)

Copiloto bilingüe (ES/EN) de operaciones de retail con RAG agéntico. El personal de tienda pregunta en español o en inglés; el copiloto recupera la política vigente, consulta el pedido de la sesión y puede dictar o leer la respuesta en voz alta.

**Stack:** Java 25, Spring Boot 4.2, Spring AI 2.1, MongoDB Atlas (Hybrid Search + autoEmbed), PostgreSQL 18 (herramientas del agente acotadas a la sesión), Anthropic Claude (vía Spring AI) y voz con ElevenLabs (dictado y respuestas habladas).

[![Arquitectura de una consulta de soporte en Wellmart ROC](https://raw.githubusercontent.com/bigfito/wellmart-rag-elevenlabs/main/docs/img/arquitectura.png)](https://github.com/bigfito/wellmart-rag-elevenlabs)

**Evidencia verificada de evaluación e ingeniería**

- 30/30 casos sintéticos de evaluación aprobados (29/30 estrictos, 9/9 críticos).
- 19/19 de recuperación híbrida en el top 3 en Community (18/19 en Atlas frente a 14/19 solo texto y 17/19 solo semántica).
- 2,218 comprobaciones automatizadas (1,505 Java, 459 Node/JS, 133 PowerShell, 121 Python).
- 26/26 pruebas de extremo a extremo.
- CI en verde en `main`.

## Proyectos principales

<table>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/bigfito/elastiflix-reloaded">elastiflix-reloaded</a></strong><br>
      Búsqueda bilingüe de películas en Java 25 + Spring Boot 4.1 sobre Elasticsearch Serverless (BM25, k-NN, híbrida RRF). La búsqueda vectorial de 1024 dimensiones pone la película correcta en el puesto 1 en el 63% y en el top 5 en 37/40 consultas bilingües calificadas, sobre 6,899 películas.
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/bigfito/postgresql-19-cdc-duckdb">postgresql-19-cdc-duckdb</a></strong><br>
      Laboratorio CDC Lakehouse de extremo a extremo (v1.0.3): PostgreSQL 19 → Flink CDC → Apache Iceberg (Bronze/Silver/Gold) → PySpark + Airflow → DuckDB → Superset. SCD Type 2 sobre 6,899 películas con un solo <code>docker compose up</code>.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/bigfito/datadog-gcp-integration">datadog-gcp-integration</a></strong><br>
      Automatización en Bash para observabilidad de Datadog + Google Cloud (APIs, proyecto de observabilidad dedicado, reenvío por log sink; 5★).
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/bigfito/aws-vpn-hub-reference">aws-vpn-hub-reference</a></strong><br>
      Arquitectura de referencia en Terraform para un hub de AWS Client VPN con split tunnel, Route 53 e IAM Roles Anywhere.
    </td>
  </tr>
</table>

<details>
<summary>Más proyectos</summary>

| Proyecto | Qué es |
|---|---|
| [elastiflix-reloaded-local](https://github.com/bigfito/elastiflix-reloaded-local) | Variante totalmente local de elastiflix-reloaded: un clúster de Elasticsearch de 3 nodos, Kibana y embeddings Qwen3 servidos por Text Embeddings Inference, todo en un archivo de Docker Compose. |
| [gotham-media-browser](https://github.com/bigfito/gotham-media-browser) | Prototipo de navegador de noticias y medios sobre Elastic Cloud Serverless y Google Cloud Storage, con búsqueda semántica, híbrida, vectorial y multimodal. |
| [snowflake-intelligence](https://github.com/bigfito/snowflake-intelligence) | Guion de demo de Snowflake Intelligence para una pizzería ficticia: Cortex Analyst, funciones LLM de Cortex, pronóstico de ventas y detección de anomalías. |
| [il-giro-de-fito](https://github.com/bigfito/il-giro-de-fito) | Recorrido por la plataforma Snowflake (restaurante toscano ficticio): tipos de tablas y vistas, Iceberg, streams y tasks, dynamic tables, RBAC y procedimientos almacenados. |
| [vibe-coding-skills](https://github.com/bigfito/vibe-coding-skills) | Instalador de mis propias skills de programación con IA (Claude Code, Cursor, Junie, Antigravity) para acelerar prototipos de software. |
| [elastiflix-java](https://github.com/bigfito/elastiflix-java) | Aplicación anterior de búsqueda de películas en Spring Boot que compara seis modos de Elasticsearch lado a lado, incluidos ELSER, E5, híbrida RRF y reranking. |

</details>

## En qué trabajo

- **IA agéntica y RAG.** Copilotos bilingües que recuperan fuentes vigentes, llaman herramientas acotadas a la sesión y dejan la evidencia de evaluación junto a la demo.
- **Preventa técnica y arquitectura de soluciones.** Descubrimiento, demos, pruebas de concepto y guiones de demo construidos alrededor de preguntas de negocio.
- **Búsqueda con Elasticsearch.** Evaluaciones y prototipos que comparan BM25, k-NN y búsqueda híbrida (RRF), con precisión medida sobre consultas de prueba.
- **Ingeniería de datos y analítica.** Pipelines y trabajo de plataforma en Google Cloud y Snowflake, incluido Cortex AI. Laboratorios prácticos de captura de cambios (PostgreSQL → Iceberg/BigQuery), arquitectura Medallion, modelos dimensionales SCD Type 2 y orquestación con Airflow.
- **Cloud e ingeniería de plataforma.** Infraestructura como código con Terraform, credenciales de corta duración en lugar de claves estáticas, CI/CD en GitHub Actions y Cloud Build, y despliegues en Cloud Run detrás de un balanceador global.
- **Gestión de programas cloud.** Planes, seguimiento de riesgos y aseguramiento de la entrega entre equipos o proveedores.

## Stack técnico

**IA y búsqueda**

![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat&logo=elasticsearch&logoColor=white)
![Spring AI](https://img.shields.io/badge/Spring_AI-6DB33F?style=flat&logo=spring&logoColor=white)
![MongoDB Atlas](https://img.shields.io/badge/MongoDB_Atlas-00684A?style=flat&logo=mongodb&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat&logo=anthropic&logoColor=white)
![ElevenLabs](https://img.shields.io/badge/ElevenLabs-111111?style=flat&logo=elevenlabs&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)

**Ingeniería de datos**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache_Spark-E25A1C?style=flat&logo=apachespark&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white)
![Flink](https://img.shields.io/badge/Flink-E6526F?style=flat&logo=apacheflink&logoColor=white)
![Iceberg](https://img.shields.io/badge/Iceberg-1D6FA5?style=flat)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat&logo=duckdb&logoColor=black)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=flat&logo=googlebigquery&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat&logo=snowflake&logoColor=white)

**Cloud, IaC y observabilidad**

![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat&logo=googlecloud&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik02LjggMTB2LjdsLjMuNnYuNGwtLjYuNGgtLjRsLS4zLS40LS4zLS41YTMgMyAwIDAgMS0yLjMgMXEtMSAwLTEuNi0uNWEyIDIgMCAwIDEtLjYtMS41cTAtMSAuNy0xLjcuOC0uNiAyLS42bDEuNy4zdi0uNnEwLS45LS4zLTEuMy0uNC0uNC0xLjMtLjRsLS45LjEtLjkuMy0uMi4xaC0uMmwtLjEtLjJ2LS43bC4yLS4xIDEtLjRMNCA0LjhxMS40IDAgMiAuNy43LjUuNyAyem0tMy4zIDEuMmguOGwuOC0uNi4zLS41VjlsLS43LS4ySDRxLS45IDAtMS4yLjMtLjQuMy0uNCAxIDAgLjUuMy44dC44LjNtNi40IDEtLjMtLjItLjEtLjMtMi02LjF2LS40cTAtLjIuMi0uMmguOGwuMy4xLjIuMyAxLjMgNS4zIDEuMi01LjMuMi0uM0gxM2wuMS4zIDEuMyA1LjQgMS40LTUuNC4xLS4zSDE3bC4yLjF2LjRsLTIgNi4xcTAgLjMtLjIuM2wtLjMuMWgtMWwtLjEtLjQtMS4zLTUuMS0xLjIgNS4xcTAgLjMtLjIuM2wtLjMuMXptMTAuMy4xQTUgNSAwIDAgMSAxOCAxMmwtLjItLjNWMTFsLjEtLjJoLjRhNCA0IDAgMCAwIDEuOC40cS43IDAgMS4yLS4yYTEgMSAwIDAgMCAuNC0uOGwtLjItLjUtLjgtLjUtMS4yLS4zcS0uOS0uMy0xLjMtLjhhMiAyIDAgMCAxLS40LTEuMkwxOCA2bC42LS42LjgtLjQgMS42LS4xaC41bC44LjMuMi4yLjEuM1Y2cTAgLjItLjIuMmgtLjNsLTEuNS0uNC0xIC4ycS0uNC4zLS40Ljd0LjIuNnEuMi4zLjkuNGwxLjEuNHEuOS4zIDEuMi44LjQuNS40IDF0LS4yIDEtLjYuN3EtLjMuMy0uOS41em0xLjUgNEExNy42IDE3LjYgMCAwIDEgLjEgMTQuNnEtLjItLjYuMy0uNGEyNCAyNCAwIDAgMCAyMSAxLjNjLjQtLjIuNy4zLjMuNm0xLTEuM2MtLjItLjUtMi4xLS4yLTMtLjFxLS40IDAgMC0uNGMxLjUtMSA0LS44IDQuMi0uNHMwIDIuOC0xLjUgNHEtLjQuMi0uMy0uMWMuMy0uOCAxLTIuNi43LTMiLz48L3N2Zz4%3D&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat&logo=terraform&logoColor=white)
![Datadog](https://img.shields.io/badge/Datadog-632CA6?style=flat&logo=datadog&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

**Backend y herramientas**

![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat&logo=apachemaven&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)

## Certificaciones e idiomas

**Certificaciones:** SnowPro Core, Data & Information Governance (ITAM) y Google Cloud: Cloud Digital Leader, Associate Cloud Engineer, Professional Cloud Architect y Professional Cloud Developer.

**Idiomas:** trabajo en inglés y español todos los días, y me desenvuelvo profesionalmente en francés y portugués.
