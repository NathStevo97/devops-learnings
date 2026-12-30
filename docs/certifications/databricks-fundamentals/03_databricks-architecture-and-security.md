# 3.0 - Databricks Architecture

```mermaid
flowchart LR

    subgraph Arch[Unified Architecture]
        Ingest[Ingest] --> Transform[Transform] --> Query[Query] --> Visualize[Visualize] --> Serve[Serve]
    end

    Source["Data Sources"] --> Ingest
    Serve --> Dest["External Apps"]
```

## Data Journey

1. Organisations likely have multiple data sources, e.g. warehouses, cloud storage, local computers, etc.
   1. It is the responsibility of data practitioners to set up methods of ingesting the data.
2. Ingestion is the process of importing, processing, and storing the data for downstream use.
   1. This process is simplified via multiple tools available within Databricks; regardless of structure.
3. Once ingested, data can be transformed.
   1. The process of taking raw data that's been extracted and turning it into usable datasets for business operations.
   2. Transformation operations include data deduplication, refinement (filtering for irrelevant data), and data integration (merging data types to a cohesive structure)
4. Querying is the foundational step for all data-driven tasks in DataBricks.
   1. Regardless of the operation, all DataBricks operations involve querying data from a table or data source of some form
5. Once queried, data can be visualised in graphical form to help users understand the information presented, identify trends, etc.
6. Once queried, data can also be made readily available to be **served** to external applications, usually via APIs/endpoints.
   1. An example would be to point AI models for real-time predictions
7. The data served can then be picked up by external applications, connections can be configured as required.
   1. DataBricks Apps are also available, these are in-house apps that can be launched from the platform.

## Where does Data Live

- In DataBricks, data resides in cloud object storage systems associated with your designated cloud provider, e.g. S3 (AWS), Azure Blob Storage (Azure) or GCP.

## The Well-Architected Lakehouse

- **Lakehouse:** The foundation of the data intelligence platform.
- **Well-Architected:** principles and best practices for the implementation of the operation of the lakehouse using Databricks.
- Cloud providers have their own well-architected framework. Through pillars, these can be linked to the well-architected Lakehouse.
  - Operational Excellence
  - Security
  - Reliability
  - Performance Efficiency
  - Cost Optimization
- 2 additional pillars of excellence have been added, these are Lakehouse-specific:
  - Data Governance
  - Interoperability and Usability
- The Lakehouse comprises of 4 main product sets:
  - **Mosaic AI**:
    - empowers teams to build and collaborate on compound AI systems from a single platform with centralized governance
    - Offers a unified interface to track, train, evaluate, swap and deploy models.
    - Enables organisations to move from general knowledge to data intelligence.
    - Results in greater data-based insights for organisations
  - **Databricks SQL**:
    - The collection of services that brings data warehousing capabilities and performance to existing data lakes
    - Includes an in-platform SQL editor as well as dashboarding tools
    - Enables team members to collaborate with other Databricks users directly in the workspace
    - Integrates with a variety of tools so analysts can author queries and dashboards in their preferred environments, without needing to adjust to a new platform.
  - **Workflows/DLT (Lakeflow)**:
    - Unites and simplifies all aspects of data engineering, from ingestion to transformation and orchestration
    - Enables teams to simply and efficiently ingest data at scale from databases like MySQL, Postgres, and Oracle.
    - Enterprise applications like SharePoint, Workday, and SalesForce are also available as sources.
  - **AI/BI**:
    - A business intelligence product designed to provide a deep understanding of data semantics.
    - Enables self-service data analytics
    - With AI BI Genie, users can get insights from data simply via natural language questions to the AI.

## Serverless Compute to Power Workloads

- **Databricks Compute:** the selection of computing resources available via Databricks
- Serverless compute is particularly popular as it is simple and fast, as well as efficient and reliable for usage.
  - Simplicity available as fast startup
  - Efficiency through fully managed and versionless; with only payment based on usage.
  - Reliability offered through secure-by-default configs, and smart failover processes pre-configured.
- Serverless is recommended generally, however **Pro Compute** is available for specific compliance/regulatory needs.

## Security and Governance

- Key elements of data security and governance are:
  - Data cataloguing
  - Data classification
  - Auditing data entitlements and access
  - Data discovery
  - Data sharing and collaboration
  - Data lineage
  - Data security
  - Data quality
- Common challenges faced when implementing data governance are:
  - Fragmented views of the data estate
  - Multiple tools used for access management
  - Incomplete monitoring and visibility
  - Lack of cross-platform data sharing
- These challenges lead to issues such as:
  - Reduced pace of innovation
  - Increased data breach risk and operational expenses
  - Non-compliance risk and reputational harm
  - Costly data sharing, untapped monetization
- Areas of top concern around governance are:
  - AI regulation
  - Data Privacy
  - Cyberattacks

### Unity Catalog

- Aims to help resolve the previously outlined challenges and mitigate issues faced
- Offers unified capabilities for every use case:
  - Security (Access Control and Auditing)
  - Collaboration (Discovery and Secure Open Data Sharing)
  - Quality (Lineage and Quality Monitoring)
  - Insights (Cost Controls and Business Semantics)
- Also enables unified governance for all assets
  - Tables
  - AI Models
  - Files
  - Notebooks
  - Dashboards
- Key features:
  - "Define once, secure everywhere": Data access policies are defined in one place and can be applied across all workspaces
  - Standards-compliant security model
  - Built-in auditing and lineage
  - Data asset discovery - assets can be tagged, documented, and searched
  - System tables access
- Regulation and Compliance standards supported are:
  - SOC 2 Type II
  - ISO 27001
  - ISO 27017
  - ISO 27018
  - FedRAMP High
  - HITRUST
  - HIPAA
  - PCI
  - GDPR
  - CCPA
