# Awesome-Data-Catalog-Metadata-Management

# Top Data Catalog & Metadata Management Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Active Metadata Management, Enterprise Data Governance, End-to-End Column Lineage, Business Glossaries, Data Contracts & Open Lakehouse Catalogs*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Catalog & Metadata Management**. These platforms harvest technical, operational, and business metadata across databases, cloud warehouses, BI tools, streaming pipelines, and AI assets—enabling data stewardship, regulatory governance, column-level impact analysis, business glossary standardization, and self-service data discovery.

**Examples** include Oracle Cloud Infrastructure (OCI) Data Catalog, Alation, Collibra, Atlan, Acryl Data (DataHub Cloud), Informatica Enterprise Data Catalog (EDC), Select Star, CastorDoc, Monte Carlo, and Secoda (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for active metadata & governance platforms (`DataHub`, `OpenMetadata`, `Apache Atlas`, `Egeria`, `Amundsen`, `Magda`), open lakehouse & federated technical catalogs (`Unity Catalog OSS`, `Apache Polaris`, `Apache Gravitino`, `Project Nessie`), open lineage standards (`OpenLineage`, `Marquez`), and data-contract & SQL lineage tools (`dbt Docs`, `SQLLineage`, `CKAN`) — ideal for data governance officers, platform architects, and data engineers building sovereign metadata management stacks.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Collibra](https://collibra.com)**  
  Enterprise Data Intelligence Cloud uniting data cataloging, regulatory data governance, privacy compliance, business glossaries, data quality, and end-to-end lineage across hybrid estates.

- **[Alation](https://alation.com)**  
  Enterprise data intelligence and catalog platform combining behavioral query popularity scoring, automated stewardship workflows, business glossaries, and AI-assisted data discovery.

- **[Atlan](https://atlan.com)**  
  Active metadata management platform featuring automated column-level lineage, programmatic governance policies, embedded Slack/Teams collaboration, and business glossaries.

- **[Oracle Cloud Infrastructure (OCI) Data Catalog](https://oracle.com)**  
  Fully managed cloud metadata management and self-service data discovery service harvesting schemas across Oracle databases, object storage, MySQL, Hive, and Kafka with automated business glossary tagging.

- **[Informatica Enterprise Data Catalog (EDC) & CDGC](https://informatica.com)**  
  AI-powered enterprise metadata management and Cloud Data Governance & Catalog suite offering automated PII discovery, data quality scoring, and multi-system lineage.

- **[Acryl Data (Managed DataHub Cloud)](https://acryldata.io)**  
  Enterprise SaaS offering built atop open-source DataHub featuring real-time streaming metadata, data contracts, automated anomaly assertions, and AI documentation enrichment.

- **[Select Star](https://selectstar.com)**  
  Automated metadata management and data discovery platform analyzing warehouse query logs to map column-level lineage, table popularity, and BI dashboard dependencies.

- **[CastorDoc (Catalog by Coalesce)](https://castordoc.com)**  
  Collaborative data catalog and AI analytics assistant automating documentation, lineage visualization, and natural-language data discovery for modern data teams.

- **[Secoda](https://secoda.co)**  
  All-in-one AI-powered data discovery, catalog, lineage, and documentation workspace designed for rapid self-service analytics across Snowflake, BigQuery, dbt, and Looker.

- **[Monte Carlo](https://montecarlodata.com)**  
  Data + AI Observability platform pairing automated freshness/volume/schema anomaly detection with granular field-level lineage and catalog health insights.

## Open-Source GitHub Projects

- **[DataHub](https://github.com)**  
  Leading modern open-source active metadata platform built on a stream-first architecture supporting real-time column lineage, data contracts, business glossaries, and 80+ connectors.

- **[OpenMetadata](https://github.com)**  
  Unified open-source metadata repository, data quality profiler, and data collaboration workspace offering interactive lineage graphs, glossary terms, and native data quality tests.

- **[Apache Atlas](https://github.com)**  
  Mature open-source metadata management and data governance framework providing classification tagging, audit trails, lineage visualization, and Apache Ranger policy enforcement.

- **[Unity Catalog (Open Source)](https://github.com)**  
  Open, multi-modal catalog for data and AI governing tabular datasets (Delta Lake, Apache Iceberg, UniForm), unstructured volumes, and AI tools across compute engines.

- **[Apache Polaris (Incubating)](https://github.com)**  
  Vendor-neutral open-source catalog implementation for Apache Iceberg supporting the Iceberg REST Catalog protocol, credential vending, and fine-grained RBAC.

- **[Apache Gravitino](https://github.com)**  
  High-performance, geo-distributed federated metadata lake managing relational, lakehouse (Iceberg/Hudi/Paimon), messaging, and AI/fileset catalogs under one unified namespace.

- **[Egeria (LF AI & Data)](https://github.com)**  
  Open-source metadata and governance interoperability framework synchronizing metadata automatically across heterogeneous enterprise catalogs, engines, and cloud platforms.

- **[OpenLineage](https://github.com)** & **[Marquez](https://github.com)**  
  Open standard and reference metadata server for capturing and visualizing real-time job runs, dataset versions, and column-level lineage across Airflow, Spark, dbt, and Flink.

- **[Amundsen (Linux Foundation)](https://github.com)**  
  Open-source data discovery and metadata engine created at Lyft that indexes tables, dashboards, and users using PageRank-style query popularity scoring.

- **[Project Nessie](https://github.com)**  
  Git-like transactional catalog for Apache Iceberg data lakes enabling teams to branch, tag, merge, and govern historical dataset snapshots across engines.

- **[Magda](https://github.com)**  
  Federated, open-source data catalog platform designed to crawl, index, enrich, and search disparate organizational data repositories through one unified web UI.

- **[CKAN](https://github.com)**  
  The world's leading open-source data portal and metadata management platform powering enterprise, government, and research data hubs with customizable schemas and REST APIs.

- **[Metacat (Netflix)](https://github.com)**  
  Unified metadata management and federated catalog service built by Netflix providing a single API over Hive, Iceberg, S3, Redshift, Snowflake, and relational stores.

- **[dbt Docs (`dbt-core`)](https://github.com)**  
  Built-in static documentation and interactive DAG lineage explorer generating searchable model descriptions, column definitions, and data contracts directly from dbt projects.

- **[SQLLineage](https://github.com)** & **[SQLGlot](https://github.com)**  
  Open-source SQL parsing, transpilation, and static lineage analysis libraries extracting table- and column-level dependencies across 20+ SQL dialects.

- **[SchemaSpy](https://github.com)**  
  Open-source database metadata analyzer generating interactive HTML entity-relationship (ER) diagrams, foreign-key graphs, and schema dictionaries from live SQL databases.

### Additional Strong Open-Source Options

- **[Microsoft Presidio](https://github.com)** for automated PII entity recognition and sensitive column tagging during metadata profiling scans.
- **[Great Expectations](https://github.com)** and **[Soda Core](https://github.com)** for publishing live data quality assertions directly into metadata catalogs.
- **[Apache Ranger](https://github.com)** and **[Open Policy Agent (OPA)](https://github.com)** for enforcing tag-based access control and dynamic column masking driven by catalog classifications.
- **[Backstage (Spotify)](https://github.com)** for unifying software service catalogs with data product ownership and documentation portals.
- Many community **DataHub / OpenMetadata + Local LLM (Ollama)** scripts for auto-generating business descriptions and glossary mappings for undocumented tables.

**Frameworks for building custom systems**: Combine **DataHub** or **OpenMetadata** (active metadata, governance & glossary), **Unity Catalog / Apache Polaris** (technical lakehouse REST catalog), **OpenLineage + Marquez** (automated pipeline lineage), **Microsoft Presidio** (PII classification), and **OPA / Apache Ranger** (tag-based access enforcement) for a sovereign Data Catalog & Metadata Management stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
