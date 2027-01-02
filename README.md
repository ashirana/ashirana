<h1 align="center">Hi, I'm Ashish 👋</h1>

<p align="center">
  <a href="https://github.com/ashirana">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=2800&pause=900&color=0E75B6&center=true&vCenter=true&width=720&lines=Graduate+Data+Engineer;Python+%C2%B7+SQL+%C2%B7+Kafka+%C2%B7+Spark;Airflow+%C2%B7+dbt+%C2%B7+PostgreSQL;Batch+%26+streaming+pipelines+that+catch+bad+data" alt="Typing intro" />
  </a>
</p>

<p align="center">
  <strong>MSc Data Science (Merit), Coventry University · Coventry, UK · Open to Graduate / Junior Data Engineer roles anywhere in the UK</strong>
</p>

<p align="center">
  <a href="https://datadriven.io/u/ashish_rana"><img src="https://img.shields.io/badge/DataDriven-ashish__rana-0E75B6?style=for-the-badge" alt="DataDriven" /></a>
  <a href="mailto:ashish.01.rana@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://app.joinhandshake.com/profiles/73xvpc"><img src="https://img.shields.io/badge/Handshake-FF6B35?style=for-the-badge" alt="Handshake" /></a>
  <img src="https://komarev.com/ghpvc/?username=ashirana&label=Profile%20views&color=0E75B6&style=for-the-badge" alt="Profile views" />
</p>

---

## About

I build batch and streaming data pipelines: ingestion, incremental loads, data modelling,
and tests that catch bad data before it reaches a report.

Recent work includes a Kafka and Spark Structured Streaming research project evaluated on
**62,065 held-out sessions**, an Airflow pipeline with incremental S3 loads into PostgreSQL,
and a dbt project with staging/mart layers plus data-quality tests.

- 🎓 MSc Data Science (Merit), Coventry University
- 📍 Coventry, UK — happy to relocate
- 🔭 Currently learning: dbt patterns, data modelling, Spark performance tuning
- 🌱 Open to: Graduate / Junior Data Engineer roles anywhere in the UK

## Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,postgres,docker,git,linux,aws&theme=dark" alt="Core tools" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white" alt="SQL" />
  <img src="https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" alt="Kafka" />
  <img src="https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white" alt="Spark" />
  <img src="https://img.shields.io/badge/Apache%20Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white" alt="Airflow" />
  <img src="https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white" alt="dbt" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
</p>

**Languages:** Python, SQL, Bash
**Data engineering:** Kafka, Spark / PySpark, Airflow, dbt, PostgreSQL, Docker, Git
**Also used:** AWS S3, MinIO, Databricks, pytest, DuckDB

## How I build pipelines

```mermaid
flowchart LR
    A[Sources<br/>APIs · files · events] --> B[Ingest<br/>Kafka · S3]
    B --> C[Process<br/>Spark · Python]
    C --> D[Model<br/>dbt staging → marts]
    D --> E[Store<br/>PostgreSQL · MinIO]
    E --> F[Serve<br/>metrics · reports]
    G[Airflow orchestration] -.-> B
    G -.-> C
    G -.-> D
    H[Data-quality tests<br/>pytest · dbt tests] -.-> D
    H -.-> E
```

## Featured projects

| Project | What it shows | Stack |
|---|---|---|
| [MSc Research Project](https://github.com/ashirana/MSc_Research_Project) | Kafka replay, Spark Structured Streaming sessionisation, 12 features, Isolation Forest, evaluated on 62,065 held-out sessions | Kafka · Spark · PostgreSQL · pytest |
| [Real-Time E-commerce Analytics](https://github.com/ashirana/realtime-ecommerce-analytics-platform) | Streaming events into Bronze/Silver/Gold layers, metrics in PostgreSQL | Kafka · Spark · MinIO · Docker |
| [Airflow S3 Incremental Pipeline](https://github.com/ashirana/airflow_s3_incremental_pipeline) | Orchestrated incremental S3 loads into a PostgreSQL warehouse | Airflow · AWS S3 · PostgreSQL |
| [dbt Council Services](https://github.com/ashirana/dbt-council-services) | Staging/mart models for council service requests with schema + custom tests | dbt · DuckDB · data quality |
| [Kafka Streaming Data](https://github.com/ashirana/kafka-streaming-data) | Producer → Kafka → consumer → PostgreSQL event pipeline | Python · Kafka · PostgreSQL |
| [Databricks ML Project](https://github.com/ashirana/databricks-ml-project) | NYC taxi analysis at scale — 84.6M records | Spark · Databricks |

<details>
<summary><strong>More projects & practice</strong></summary>

<br/>

| Project | What it shows |
|---|---|
| [User Activity Analytics Platform](https://github.com/ashirana/user-activity-analytics-platform) | Spark + Airflow user-activity pipeline into PostgreSQL |
| [DataDriven Practice](https://github.com/ashirana/datadriven-practice) | Scored SQL / Python / Spark practice from datadriven.io |
| [ETL Pipeline](https://github.com/ashirana/etl-pipeline) | Simple Python extract → transform → load with logging and CLI |

</details>

<details>
<summary><strong>Certifications</strong></summary>

<br/>

- DataCamp Data Science Associate (verified): https://www.datacamp.com/certificate/DSA0012075237716

</details>

## GitHub stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=ashirana&show_icons=true&theme=tokyonight&hide_border=true&count_private=false" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ashirana&layout=compact&theme=tokyonight&hide_border=true&langs_count=6" alt="Top languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=ashirana&theme=tokyonight&hide_border=true" alt="GitHub streak" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ashirana/ashirana/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ashirana/ashirana/output/github-contribution-grid-snake.svg" />
    <img alt="Contribution snake" src="https://raw.githubusercontent.com/ashirana/ashirana/output/github-contribution-grid-snake.svg" />
  </picture>
</p>

---

<p align="center">
  <em>Open to Graduate / Junior Data Engineer roles in the UK — happy to relocate.</em><br/>
  <a href="mailto:ashish.01.rana@gmail.com">ashish.01.rana@gmail.com</a> ·
  <a href="https://datadriven.io/u/ashish_rana">DataDriven</a> ·
  <a href="https://app.joinhandshake.com/profiles/73xvpc">Handshake</a>
</p>
