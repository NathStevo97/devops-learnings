# 4.0 - Databricks Products and Features

- Databricks is designed for ALL data practictioners, enabling jobs such asL
  - Data science
  - Machine learning
  - Generative AI
  - Orchestration and ETL
  - Data Engineering
  - Data Analysis
  - Data Warehousing
  - Data Governance
- There are 4 key categories:
  - Lakeflow (Ingestion)
  - Databricks SQL (Data Warehousing)
  - Databricks AI/BI (Business Intelligence)
  - Mosaic AI

## Lakeflow

- Data engineering encompasses Ingestion, ETL, data processing and orchestration
- Lakeflow offers functionality to cover all these tasks:
  - Connect: supports connections to multiple key data sources like Oracle, PostgreSQL, Salesforce, etc
  - DLT: Enables creation of reliable data pipelines in a simple manner
  - Jobs: Allows for orchestration within the platform for analytics and AI Needs

### Lakeflow COnnect

- Offers no-code connectors to a variety of data applications and sources, to enable data to get into Databricks.
- **Applications** include Salesforce, Workday, ServiceNow, and Dynamics 365
- **Databases** include PostgreSQL, MongoDB, Amazon DynamoDB
- Benefits offered include:
  - No-code offering low maintenance requirements
  - Safe and healthy pipelines
  - High scale and high performance

### Lakeflow DLT

- The first ETL framework offering a declarative approach
- Automatically manages infrastructure at scale
- Offers simplififed authoring, intelligent optimizations, and batch & streaming via a single API, rather than separate.

### Lakeflow Jobs

- Enables orchestration of data-based jobs within the platform:
  - Automate data and AI workloads
  - Robust production workloads
  - Production issues can be quickly identified and fixed via real-time monitoring

## Databricks SQL

- Developed to support data warehousing operations
- A collection of tools for BI and analytics
- Supports ANSI SQL via a full-featured SQL editing environment
- Offers:
  - WOrld-class price/performance: Up to 10x faster than alternatives at high concurrency
  - Lower costs: predictive optimisations deliver automatic AI-driven savings
  - Quicker answers: natural language queries that understand user semantics

## AI/BI

- Two AI/BI tools offered: Dashboards and Genie
- **Dashboards** are built-in environments for presenting and reviewing data analytics and BI work.
- BI can be scaled org-wide with no additional cost
- High performance out of the box
- Secure-by design via Unity
- **Genie** is a space for users to ask questions directly to the data via natural language prompts
  - Open Q&A format to the data
  - Context can be maintained between sessions
  - Responses are returned in natural language, data tables, and visualisations
- Integrations with popular tools like PowerBI and Tableau are also available to facilitate ease of use and eventual migration.

## Mosaic AI

### Model Serving

- Provides an environment for delivering both traditional and large language models to production.
- **Features include:**
  - Unified interface to manage all deployed models
  - Secure data access via integration with **Vector Search** and **Feature Store**
  - Govern and monitor usage of models
  - Reduce cost with auto-scaling and optimized endpoints
  - High availability and low latency for production use
- Model serving is typically the catalyst for getting models into production.
- In classic ML or GenAI model lifecycle, model serving is tightly integrated with **model registry**
- Model registry allows efficient management and staging of models, whilst serving handles deployment of any version via rest endpoints
- Databricks extends model registration with real-time inferencing
- MLFlow model registry is seamlessly integrated into databricks mdoel serving
- REST endpoints allow integration with dashboards and external applications

## Data / Storage Layer

- Databricks supports all popular formates, building upon the open parquet, iceberg, or delta format.
- This enables data to be unified across the entire ecosystem and break free of lock-in with open format.
  
### Delta Sharing

- An open cross-platform sharing tool easily allowing sharing of existing delta/iceberg/parquet without having to establish new ingestion processes
- Provides central administration and governance to the data provider as the data is governed, tracked and audited from a single location
  - Enables usage to be monitored at the table, partition and version level.
- Data products can be built and packaged through a central marketplace to anywhere.
- Delta sharing offers confidential collaboration on sensitive data with sclable clean rooms

## Databricks MArketplace

- An open exchange for all data products:
  - Datasets
  - notebooks
  - dashboards
  - ml models
  - solution accelerators
- Doesn't require recipient to have a databricks workspace
- As databricks is built on open source and open standards, it integrates with a wide variety of common and popular tools.

## Databricks Workspace

- The space for all work and coworkers in Databricks
- Offers several benefits including:
  - Centralized access
  - task shortcuts
  - object management
  - ai-enhanced search
  - git integration

### Databricks Notebooks

- A core component of workspaces
- Supports Python, Scala and SQL

### Catalog Explorer

- Offers a searchable view of all data and associated catalogues

## Summary

- Databricks offers multiple benefits to organisations:
  - Transforming:
    - Fragmented expensive data silos
    - Complex, disjointed governance
    - TEchnical barriers to AI and analytics
  - Into:
    - Unified data across the enterprise
    - Unified governance for all assets
    - AI-driven insights and performance
  - To achieve:
    - Budget freed up for investment into new data and AI initiatives
    - Quality data that meets business and regulatory demands
    - Data-driven innovation that's easily scaled to every department
