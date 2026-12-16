<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Data Catalog & Metadata Management Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🗂️ Awesome Data Catalog & Metadata Management

## 🚀 Top Data Catalog, Active Metadata & Data Governance Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Active Metadata Management, Enterprise Data Governance, End-to-End Column Lineage, Business Glossaries, Data Contracts & Open Lakehouse Catalogs*  

**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Catalog & Metadata Management**. These platforms harvest technical, operational, and business metadata across databases, cloud warehouses, BI tools, streaming pipelines, and AI assets—enabling data stewardship, regulatory governance, column-level impact analysis, business glossary standardization, and self-service data discovery.

**Examples** include Oracle Cloud Infrastructure (OCI) Data Catalog, Alation, Collibra, Atlan, Acryl Data (DataHub Cloud), Informatica Enterprise Data Catalog (EDC), Select Star, CastorDoc, Monte Carlo, and Secoda.

**Open-source emphasis**: This section is heavily expanded with every major active project for active metadata & governance platforms (`OpenMetadata`, `DataHub`, `Amundsen`, `Apache Atlas`, `Egeria`, `Magda`), open lakehouse & federated technical catalogs (`Apache Iceberg`, `Unity Catalog OSS`, `Apache Gravitino`, `Apache Polaris`, `Project Nessie`), open lineage standards (`OpenLineage`, `Marquez`, `Spline`), and data-contract & SQL lineage tools (`SQLGlot`, `SQLLineage`, `SchemaSpy`, `dbt Docs`, `CKAN`) — ideal for data governance officers, platform architects, and data engineers building sovereign metadata management stacks.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global **Data Catalog** market is estimated at **$3.7B–$4.4B** in 2026 (within a broader **$14.8B–$15.1B** Metadata Management market), growing at ~18%–21% CAGR driven by enterprise AI governance, multi-cloud data sprawl, and regulatory compliance. The sector is **moderately concentrated at the enterprise top end**—where incumbents like Informatica, Collibra, Alation, Oracle, and Atlan command large deployments—while remaining **semi-fragmented overall** with specialized startups, hyperscaler-native catalogs, and a thriving open-source ecosystem actively consolidating through M&A (e.g., Snowflake acquiring Select Star, Atlassian acquiring Secoda, and Coalesce acquiring CastorDoc).

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Oracle Cloud Infrastructure (OCI) Data Catalog](https://oracle.com)** | Fully managed cloud metadata management and self-service data discovery service harvesting schemas across Oracle databases, object storage, MySQL, Hive, and Kafka with automated business glossary tagging. | Pay-As-You-Go based on active metadata/processing units per hour | No Always Free tier for Data Catalog; **$300 in free OCI credits for 30 days** via OCI Free Trial | **~$290B–$340B** market cap; **$67.4B** FY26 revenue (Oracle) |
| **[Informatica Enterprise Data Catalog (EDC) & CDGC](https://informatica.com)** | AI-powered enterprise metadata management and Cloud Data Governance & Catalog suite offering automated PII discovery, data quality scoring, and multi-system lineage. | Starts at **~$100,000–$130,000/yr** (IPU-based enterprise bundles; up to $250,000+/yr) | No self-serve free trial for EDC/CDGC (sales-guided PoC only; **30-day free trial** for lighter CDI/CDQ modules) | **~$7.64B** market cap; **~$1.68B** annual revenue |
| **[Collibra](https://collibra.com)** | Enterprise Data Intelligence Cloud uniting data cataloging, regulatory data governance, privacy compliance, business glossaries, data quality, and end-to-end lineage across hybrid estates. | Starts at **~$170,000/yr** (12-month enterprise base subscription) | No public free trial; sales-led demo and custom PoC only | **$5.25B** valuation; **~$350M** est. ARR |
| **[Alation](https://alation.com)** | Enterprise data intelligence and catalog platform combining behavioral query popularity scoring, automated stewardship workflows, business glossaries, and AI-assisted data discovery. | Starts at **~$60,000/yr** (enterprise subscription) | No public free trial; sales-guided demo/PoC or sandbox only | **$1.7B** valuation; **~$100M–$500M** est. revenue |
| **[Monte Carlo](https://montecarlodata.com)** | Data + AI Observability platform pairing automated freshness/volume/schema anomaly detection with granular field-level lineage and catalog health insights. | Starts at **~$50,000/yr** (consumption-based credits; Start/Scale/Enterprise tiers) | No self-serve free tier; **14–30 day** sales-guided PoC on a subset of data sources | **$1.6B** valuation; **~$81M+** est. ARR |
| **[Atlan](https://atlan.com)** | Active metadata management platform featuring automated column-level lineage, programmatic governance policies, embedded Slack/Teams collaboration, and business glossaries. | Starts at **~$15,000–$50,000/yr** median ACV (**$120,000/yr** marketplace baseline) | No self-serve free trial; **14-day** sales-provisioned PoC / evaluation environment | **$750M** valuation; **~$10M–$50M** est. revenue |
| **[Acryl Data (Managed DataHub Cloud)](https://acryldata.io)** | Enterprise SaaS offering built atop open-source DataHub featuring real-time streaming metadata, data contracts, automated anomaly assertions, and AI documentation enrichment. | Starts at **$75,000/yr** (Discover & Govern, up to 20 MAUs) | No self-serve cloud trial (demo/trial via sales); **DataHub Core** is free forever (Apache 2.0 OSS, self-hosted) | **$65M** total funding; **~$3M–$8.5M+** est. ARR |
| **[CastorDoc (Catalog by Coalesce)](https://castordoc.com)** | Collaborative data catalog and AI analytics assistant automating documentation, lineage visualization, and natural-language data discovery for modern data teams. | Starts at **~$150/user/month** or **~$10,000/yr** starter cloud tier (enterprise from ~$100,000/yr) | **14-day free trial** on Coalesce platform | Acquired by Coalesce (**$87M+** total funding); **$26M** pre-acquisition funding |
| **[Select Star](https://selectstar.com)** | Automated metadata management and data discovery platform analyzing warehouse query logs to map column-level lineage, table popularity, and BI dashboard dependencies. | Historically **$270–$300/month** base (now integrated into Snowflake Horizon Catalog) | Historically offered a **free trial**; standalone sign-ups sunset post-Snowflake acquisition | Acquired by Snowflake (**$20M** pre-acquisition funding; **~$5.3M** est. ARR) |
| **[Secoda](https://secoda.co)** | All-in-one AI-powered data discovery, catalog, lineage, and documentation workspace designed for rapid self-service analytics across Snowflake, BigQuery, dbt, and Looker. | Historically **$50–$99/month** entry tier (now custom quote via Atlassian) | **Free trial** available for core cataloging, lineage, and AI features | Acquired by Atlassian (**$16.3M** pre-acquisition funding) |

## 🔓 Open-Source GitHub Projects

- **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)** [![GitHub_Stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Unified open-source metadata repository, data quality profiler, and data collaboration workspace offering interactive lineage graphs, glossary terms, and native data quality tests.

- **[DataHub](https://github.com/datahub-project/datahub)** [![GitHub_Stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  Leading modern open-source active metadata platform built on a stream-first architecture supporting real-time column lineage, data contracts, business glossaries, and 80+ connectors.

- **[SQLGlot](https://github.com/tobymao/sqlglot)** [![GitHub_Stars](https://img.shields.io/github/stars/tobymao/sqlglot?style=social&color=white)](https://github.com/tobymao/sqlglot/stargazers)  
  Zero-dependency Python SQL parser, transpiler, optimizer, and engine used widely for static column-level lineage extraction across 20+ SQL dialects.

- **[Apache Iceberg](https://github.com/apache/iceberg)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/iceberg?style=social&color=white)](https://github.com/apache/iceberg/stargazers)  
  Open table format for huge analytic datasets providing snapshot isolation, schema evolution, and a standardized REST Catalog specification for modern lakehouses.

- **[CKAN](https://github.com/ckan/ckan)** [![GitHub_Stars](https://img.shields.io/github/stars/ckan/ckan?style=social&color=white)](https://github.com/ckan/ckan/stargazers)  
  The world's leading open-source data portal and metadata management platform powering enterprise, government, and research data hubs with customizable schemas and REST APIs.

- **[Amundsen (Linux Foundation)](https://github.com/amundsen-io/amundsen)** [![GitHub_Stars](https://img.shields.io/github/stars/amundsen-io/amundsen?style=social&color=white)](https://github.com/amundsen-io/amundsen/stargazers)  
  Open-source data discovery and metadata engine created at Lyft that indexes tables, dashboards, and users using PageRank-style query popularity scoring.

- **[SchemaSpy](https://github.com/schemaspy/schemaspy)** [![GitHub_Stars](https://img.shields.io/github/stars/schemaspy/schemaspy?style=social&color=white)](https://github.com/schemaspy/schemaspy/stargazers)  
  Open-source database metadata analyzer generating interactive HTML entity-relationship (ER) diagrams, foreign-key graphs, and schema dictionaries from live SQL databases.

- **[Unity Catalog (Open Source)](https://github.com/unitycatalog/unitycatalog)** [![GitHub_Stars](https://img.shields.io/github/stars/unitycatalog/unitycatalog?style=social&color=white)](https://github.com/unitycatalog/unitycatalog/stargazers)  
  Open, multi-modal catalog for data and AI governing tabular datasets (Delta Lake, Apache Iceberg, UniForm), unstructured volumes, and AI tools across compute engines.

- **[Apache Gravitino](https://github.com/apache/gravitino)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/gravitino?style=social&color=white)](https://github.com/apache/gravitino/stargazers)  
  High-performance, geo-distributed federated metadata lake managing relational, lakehouse (Iceberg/Hudi/Paimon), messaging, and AI/fileset catalogs under one unified namespace.

- **[OpenLineage](https://github.com/OpenLineage/OpenLineage)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenLineage/OpenLineage?style=social&color=white)](https://github.com/OpenLineage/OpenLineage/stargazers)  
  Open standard and framework for capturing and emitting real-time job runs, dataset versions, and column-level lineage across Airflow, Spark, dbt, and Flink.

- **[Marquez](https://github.com/MarquezProject/marquez)** [![GitHub_Stars](https://img.shields.io/github/stars/MarquezProject/marquez?style=social&color=white)](https://github.com/MarquezProject/marquez/stargazers)  
  Reference metadata server for OpenLineage, collecting, aggregating, and visualizing data ecosystem lineage and job execution metadata.

- **[Apache Atlas](https://github.com/apache/atlas)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/atlas?style=social&color=white)](https://github.com/apache/atlas/stargazers)  
  Mature open-source metadata management and data governance framework providing classification tagging, audit trails, lineage visualization, and Apache Ranger policy enforcement.

- **[Apache Polaris (Incubating)](https://github.com/apache/polaris)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/polaris?style=social&color=white)](https://github.com/apache/polaris/stargazers)  
  Vendor-neutral open-source catalog implementation for Apache Iceberg supporting the Iceberg REST Catalog protocol, credential vending, and fine-grained RBAC.

- **[Metacat (Netflix)](https://github.com/Netflix/metacat)** [![GitHub_Stars](https://img.shields.io/github/stars/Netflix/metacat?style=social&color=white)](https://github.com/Netflix/metacat/stargazers)  
  Unified metadata management and federated catalog service built by Netflix providing a single API over Hive, Iceberg, S3, Redshift, Snowflake, and relational stores.

- **[SQLLineage](https://github.com/reata/sqllineage)** [![GitHub_Stars](https://img.shields.io/github/stars/reata/sqllineage?style=social&color=white)](https://github.com/reata/sqllineage/stargazers)  
  SQL Lineage Analysis Tool powered by Python, extracting table- and column-level dependencies with an interactive DAG visualization UI.

- **[Project Nessie](https://github.com/projectnessie/nessie)** [![GitHub_Stars](https://img.shields.io/github/stars/projectnessie/nessie?style=social&color=white)](https://github.com/projectnessie/nessie/stargazers)  
  Git-like transactional catalog for Apache Iceberg data lakes enabling teams to branch, tag, merge, and govern historical dataset snapshots across engines.

- **[Egeria (LF AI & Data)](https://github.com/odpi/egeria)** [![GitHub_Stars](https://img.shields.io/github/stars/odpi/egeria?style=social&color=white)](https://github.com/odpi/egeria/stargazers)  
  Open-source metadata and governance interoperability framework synchronizing metadata automatically across heterogeneous enterprise catalogs, engines, and cloud platforms.

- **[Spline](https://github.com/AbsaOSS/spline)** [![GitHub_Stars](https://img.shields.io/github/stars/AbsaOSS/spline?style=social&color=white)](https://github.com/AbsaOSS/spline/stargazers)  
  Data lineage tracking and visualization tool for Apache Spark pipelines, capturing execution plans and dataset transformations automatically.

- **[Magda](https://github.com/magda-io/magda)** [![GitHub_Stars](https://img.shields.io/github/stars/magda-io/magda?style=social&color=white)](https://github.com/magda-io/magda/stargazers)  
  Federated, open-source data catalog platform designed to crawl, index, enrich, and search disparate organizational data repositories through one unified web UI.

- **[dbt Docs (`dbt-core`)](https://github.com/dbt-labs/dbt-docs)** [![GitHub_Stars](https://img.shields.io/github/stars/dbt-labs/dbt-docs?style=social&color=white)](https://github.com/dbt-labs/dbt-docs/stargazers)  
  Built-in static documentation and interactive DAG lineage explorer generating searchable model descriptions, column definitions, and data contracts directly from dbt projects.

### 🧩 Additional Strong Open-Source Options

- **[Microsoft Presidio](https://github.com/microsoft/presidio)** for automated PII entity recognition and sensitive column tagging during metadata profiling scans.
- **[Great Expectations](https://github.com/great-expectations/great_expectations)** and **[Soda Core](https://github.com/sodadata/soda-core)** for publishing live data quality assertions directly into metadata catalogs.
- **[Apache Ranger](https://github.com/apache/ranger)** and **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** for enforcing tag-based access control and dynamic column masking driven by catalog classifications.
- **[Backstage (Spotify)](https://github.com/backstage/backstage)** for unifying software service catalogs with data product ownership and documentation portals.
- Many community **DataHub / OpenMetadata + Local LLM (Ollama)** scripts for auto-generating business descriptions and glossary mappings for undocumented tables.

**Frameworks for building custom systems**: Combine **DataHub** or **OpenMetadata** (active metadata, governance & glossary), **Unity Catalog / Apache Polaris** (technical lakehouse REST catalog), **OpenLineage + Marquez** (automated pipeline lineage), **Microsoft Presidio** (PII classification), and **OPA / Apache Ranger** (tag-based access enforcement) for a sovereign Data Catalog & Metadata Management stack.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⭐ Star History

[![Star History Chart](https://www.strr-history.com/svg?repos=ishandutta2007/Awesome-Data-Catalog-Metadata-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Data-Catalog-Metadata-Management&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Data Catalog & Metadata Management**! 🙏  
If you found this curated list helpful, please consider **starring ⭐**, **forking 🍴**, and **sharing 📢** this repository with your data engineering and governance community.

☕ **Buy me a coffee / Sponsor my work:** [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
