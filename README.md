# Polyglot Data Architectures

**Integrating heterogeneous data models, storage systems, and computational paradigms**

This research investigates how complementary data representations, storage technologies, and processing engines can be integrated into flexible architectures for data-intensive applications. Rather than imposing a single data model or processing paradigm on all analytical tasks, it explores how different technologies can coexist over a shared data foundation.

<p align="center">
  <img src="assets/polyglot-architecture.png" alt="Polyglot architecture integrating HDFS, Hive and HBase with task-specific processing" width="850">
</p>
<p align="center"><em>Foundational polyglot architecture for data storage and processing.</em></p>

## Research Foundations

The research distinguishes three complementary architectural dimensions:

| Dimension | Focus |
|---|---|
| **Polyglot Persistence** | Selecting specialized storage systems according to data characteristics and access requirements. |
| **Polyglot Modeling** | Representing shared data through different logical models, such as relational, textual, and graph representations. |
| **Polyglot Computing** | Selecting computational engines and paradigms according to the requirements of each analytical task. |

These dimensions support the separation of physical storage, logical representation, and computation. A shared data foundation allows analytical workloads to reuse existing data, avoiding unnecessary replication into specialized systems where feasible.

## Experimental Evaluation: Social Network Analytics

The experimental studies explore complementary analytical workloads over social network data using the Hadoop–Spark ecosystem.

<p align="center">
  <img src="assets/social-network-computing-white.png" alt="Polyglot computing architecture for social network analytics" width="850">
</p>
<p align="center"><em>Social network analytics through task-specific processing over a shared data foundation.</em></p>

Three analytical tasks were evaluated:

- **User influence:** aggregation of impressions, likes, quotes, replies, and retweets using Hive and HBase.
- **Text analytics:** identification of the most frequent terms using Spark and MapReduce.
- **Social relationships:** analysis of graph structures using Spark GraphX.

Experiments used datasets of approximately 500,000 and 5 million tweets on a three-node Google Dataproc cluster (four cores, 32 GB RAM, and 500 GB SSD per node). Each job was executed ten times.

| Analytical task | Processing technology | 500K tweets | 5M tweets |
|---|---|---:|---:|
| User influence | Hive | 12 s | 22 s |
| User influence | HBase | 17 s | 30 s |
| Most frequent terms | Spark–MapReduce | 28 s | 80 s |
| Social relationships | Spark GraphX | 42 s | 52 s |

*Mean execution times as reported in Section 6 of Towards Polyglot Modeling and Computing for Big Data Analytics. Hive and HBase execute the same aggregation task; the other workloads are distinct and should not be interpreted as a direct performance ranking of the engines.*

The experiments illustrate the feasibility of combining SQL, textual, and graph analytics within a common data architecture. The [experimental evaluation cycle](assets/evaluation-cycle.png) provides additional context.

## Application Domains

### Healthcare Data Integration and Analytics

Healthcare is among the application domains explored in the foundational research. Its proposed architecture connects streaming data ingestion, health records, and analytical workloads through complementary technologies.

<p align="center">
  <img src="assets/healthcare-architecture.png" alt="Proposed polyglot data architecture for healthcare analytics" width="850">
</p>
<p align="center"><em>Conceptual healthcare architecture proposed in the foundational study.</em></p>

The scenario illustrates potential applications involving patient risk prediction, treatment outcome analysis, and querying health records and imaging data. It provides an architectural perspective on heterogeneous healthcare data integration, rather than a clinically validated decision-support system.

Other application scenarios include social networks and [smart cities](assets/smart-cities-architecture.png).

## Research Evolution

| Study | Contribution |
|---|---|
| *Towards Polyglot Computation and Storage for Big Data Processing using the Hadoop ecosystem* | Architectural foundations and conceptual application scenarios in healthcare, social networks, and smart cities. |
| *Towards Polyglot Data Processing in Social Networks using the Hadoop-Spark ecosystem* (2025) | Experimental assessment of complementary storage and processing technologies for social network analytics. [Paper](https://aircconline.com/csit/abstract/v15n01/csit150110.html) · [arXiv](https://arxiv.org/abs/2504.14314) |
| *Towards Polyglot Modeling and Computing for Big Data Analytics* | Further development of the distinction between persistence, modeling, and computing, with an experimental social network scenario. |

## Connections to Decision Support Research

Polyglot data architectures provide a foundation for integrating and exploiting heterogeneous data in complex decision domains. This line of research complements:

- [**RDBScore**](https://github.com/aseabramedeiros/rdbscore) — relational database design and quality assessment.
- [**KOA**](https://github.com/aseabramedeiros/koa) — ontology-grounded knowledge construction and exploration for decision support.

Together, these research directions address complementary challenges in the progression from heterogeneous data management to semantic knowledge construction and informed decision-making.

## Technologies

Apache Hadoop · HDFS · Apache Spark · MapReduce · Apache Hive · Apache HBase · Spark GraphX · Apache Kafka · Apache Storm · Google Cloud Dataproc

## Repository Structure

```text
polyglot-data-architectures/
├── README.md
└── assets/
    ├── polyglot-architecture.png
    ├── social-network-computing.png
    ├── healthcare-architecture.png
    ├── smart-cities-architecture.png
    └── evaluation-cycle.png
```

The figures are drawn from the research papers described above.
