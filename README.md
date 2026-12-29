<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Saif-Eddine EL KHANTACHE — AI Engineer · Generative AI · LLM Agents · RAG · MLOps" src="assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <a href="mailto:saifdineelkhantache@gmail.com"><img src="https://img.shields.io/badge/Email-saifdineelkhantache%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://linkedin.com/in/saif-eddine-el-khantache"><img src="https://img.shields.io/badge/LinkedIn-Saif--Eddine_EL_KHANTACHE-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/Based_in-Calais%2C_France-334155?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Location">
  <img src="https://img.shields.io/badge/Available-Feb_2027_%C2%B7_6_months-22C55E?style=for-the-badge" alt="Availability">
</p>

---

## 👋 About me

I'm a final-year **AI engineering student** at **EILCO** (France), in a double degree with **ENSIAS** (Morocco), with a B.Sc. in Applied Mathematics.

I work on **generative AI, LLM agents and RAG** — and I care about one thing above all: **measuring before claiming**. Every project below is compared against a baseline, on a test set, before I report a number.

- 🎯 Looking for a **6-month end-of-studies internship (PFE)** starting **February 2027**
- 🌍 Arabic (native) · French (C1) · English (B2)
- 📍 Calais, France — open to anywhere in France

### 🧭 How I work

```mermaid
flowchart LR
    A["Business problem"] --> B["Baseline"]
    B --> C["Test set + metrics"]
    C --> D["Iterate"]
    D --> E{"Better?"}
    E -- "no" --> D
    E -- "yes" --> F["Ship it<br/>API · Docker · Cloud"]
```

---

## 💼 Experience

### 🧠 Back-End & AI Engineer (SaaS) — **DATALIA**
`Paris, France` · `May – Aug 2026`
- Two-step **prompt-engineering pipeline** (select the relevant criteria, then generate) for image and code generation: controlled outputs, variable choices validated by tests, multilingual output.

### 📰 Data Scientist, Fake-News Detection — **INTELLCAP**
`Morocco` · `Jun – Aug 2025`
- Compared SVM, Random Forest (TF-IDF, Word2Vec) and LSTM against a fine-tuned **BERT** on **72,000 articles**: **97% accuracy** vs 94% for classical models.
- Modeled articles, authors and websites as a **Neo4j graph** (Louvain) to reveal disinformation networks — and identified a **source bias** in the dataset.

### 🦷 AI Engineer, 3D Vision — **3D SMART FACTORY**
`Morocco` · `Jul – Sep 2024`
- Dental segmentation on 3D meshes with **MeshSegNet**: **Dice > 95%**.
- Automated the preprocessing of **20 GB** of raw medical data (Python, Shell, Docker).

---

## 🚀 Featured projects

<table>
<tr>
<td width="33%" valign="top">

### 🔎 Regulatory RAG
Q&A over French environmental regulations, citing the **source page**.

**61% → 83%** correct answers
**64% → 89%** recall@4

`LangChain` `BM25` `Reranker` `FastAPI` `AWS` `K3s`

[**→ Repository**]([https://github.com/SAIFDINE23/REPO-RAG](https://github.com/SAIFDINE23/AI-RAG-Entreprise.git))

</td>
<td width="33%" valign="top">

### 🤖 Multi-agent Fact-checker
Verifies a claim and returns a **sourced verdict**, with guardrails and human escalation.

**76.7%** accuracy
on the public **AVeriTeC** benchmark

`LangGraph` `Pydantic` `Tool calling` `pytest`

[**→ Repository**]([https://github.com/SAIFDINE23/REPO-FACTCHECK](https://github.com/SAIFDINE23/fact-checker-agent.git))

</td>
<td width="33%" valign="top">

### ⚡ Real-time Recommender
Batch + streaming recommendations on **110M events**.

**+58%** Recall@10
**+87%** NDCG@10 vs popularity

`Spark` `Kafka` `Redis` `Airflow` `MLflow`

[**→ Repository**]([https://github.com/SAIFDINE23/REPO-RECO](https://github.com/SAIFDINE23/ecommerce-reco.git))

</td>
</tr>
</table>

<details>
<summary><b>🔎 Regulatory RAG — architecture & results</b></summary>
<br>

```mermaid
flowchart LR
    Q["Question"] --> BM["BM25<br/>lexical"]
    Q --> VS["Vector search<br/>semantic"]
    BM --> RRF["RRF fusion"]
    VS --> RRF
    RRF --> CE["Cross-encoder<br/>reranker"]
    CE --> T4["Top 4 passages"]
    T4 --> LLM["LLM answer<br/>+ page citation"]
```

| Metric (21-question test set) | Before | With reranker |
|---|---|---|
| recall@4 | 64% | **89%** |
| Correct answers | 61% | **83%** |
| Wrong refusals | 17% | **6%** |

Hybrid search alone gave almost no gain — the **reranker** is what moved the numbers. Deployed with FastAPI, Docker, AWS (Terraform + Ansible) and Kubernetes (K3s).
</details>

<details>
<summary><b>🤖 Multi-agent Fact-checker — architecture</b></summary>
<br>

```mermaid
flowchart LR
    C["Claim"] --> G["Input guardrails<br/>prompt-injection filter"]
    G --> S["Evidence search<br/>web"]
    S --> V["Structured verdict<br/>Pydantic + citations"]
    V --> K{"Critic"}
    K -- "revise · bounded loop" --> V
    K -- "sourced" --> O["Final verdict"]
    K -- "uncertain / unsourced" --> H["Human-in-the-loop"]
```

Evaluated on **30 claims** from AVeriTeC: **76.7% accuracy**, macro-F1 0.65.
</details>

<details>
<summary><b>⚡ Real-time Recommender — architecture</b></summary>
<br>

```mermaid
flowchart LR
    E["110M events"] --> K["Kafka"]
    K --> SS["Spark Streaming"]
    SS --> R[("Redis<br/>session profiles")]
    E --> DL[("Spark data lake")]
    DL --> ALS["ALS training<br/>nightly · Airflow"]
    ALS --> ML["MLflow<br/>champion / challenger"]
    R --> API["Recommendations"]
    ML --> API
```
</details>

---

## 🛠️ Currently building

**An MCP-based customer-service agent** connected to a simulated information system (CRM, tickets, knowledge base): risk-tiered actions, human validation on irreversible ones, tracing, and an evaluation set. _Work in progress._

---

## 🧰 Tech stack

<table>
<tr><td><b>Languages</b></td><td>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
<img src="https://img.shields.io/badge/SQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white">
<img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white">
</td></tr>
<tr><td><b>GenAI & Agents</b></td><td>
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white">
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white">
<img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black">
<img src="https://img.shields.io/badge/RAG_%C2%B7_Reranking-7C3AED?style=for-the-badge">
<img src="https://img.shields.io/badge/RAGAS-DB2777?style=for-the-badge">
</td></tr>
<tr><td><b>Machine Learning</b></td><td>
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white">
<img src="https://img.shields.io/badge/BERT_%C2%B7_NLP-0891B2?style=for-the-badge">
<img src="https://img.shields.io/badge/Neo4j-4581C3?style=for-the-badge&logo=neo4j&logoColor=white">
</td></tr>
<tr><td><b>Data & MLOps</b></td><td>
<img src="https://img.shields.io/badge/Apache_Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white">
<img src="https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white">
<img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white">
<img src="https://img.shields.io/badge/Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white">
<img src="https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white">
<img src="https://img.shields.io/badge/dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white">
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white">
</td></tr>
<tr><td><b>Cloud & DevOps</b></td><td>
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white">
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white">
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white">
<img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white">
<img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white">
<img src="https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white">
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white">
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black">
</td></tr>
</table>

---

## 🎓 Education

| Years | Degree | School |
|---|---|---|
| 2025 – 2027 | Engineering degree, **Artificial Intelligence** | EILCO — Calais, France |
| 2023 – 2025 | Engineering degree, **Data Science & IoT** | ENSIAS — Rabat, Morocco |
| 2022 – 2023 | B.Sc. **Applied Mathematics** | Ibn Tofail University — Kénitra, Morocco |

**Certifications** — Master DevOps: CI/CD, Automation & Monitoring (Coursera, 2025) · AWS Cloud Foundations (IBM) · Generative Adversarial Networks (DeepLearning.AI)

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/footer-dark.svg">
  <img alt="Measure before you claim." src="assets/footer-light.svg" width="100%">
</picture>
