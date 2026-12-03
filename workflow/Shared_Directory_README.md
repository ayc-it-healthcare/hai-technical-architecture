# **Data Science Department — Shared Directory Guide**

This README outlines the directory structure and file naming conventions for the AYC IT Healthcare Data Science Department. It serves as a guide to help team members organize, locate, and share project files consistently.

## **Quick Link**

For detailed requirements on documenting data sources, transformations, and technical decisions, please refer to the Technical Documentation Standards (internal AYC Drive file).The Data Quality Assurance Standards.md (internal AYC Drive file) establish minimum requirements for data validation, including schema consistency, missing values, duplicate records, geographic consistency, and data integrity.

The technical architecture outlines the platform's key components, data flow, design principles, and module interfaces. For more details, see the technical\_architecture\_v02.md (internal AYC Drive file).

The Issues & Dependencies Tracker is used to document project-related questions, blockers, and outstanding dependencies, along with temporary solutions when available. If you encounter any issues or need additional support, please feel free to add them to the Issues & Dependencies Tracker (internal AYC Drive file), so we can address them together.

This document provides access to reference materials shared by the Healthcare Research Department for the Healthcare Access Intelligence Platform. These materials are maintained by the Research Department and support the Data Science team's work. Research Department Shared Files (internal AYC Drive file)&nbsp;

## **1\. Directory Structure & Usage**

All project files should be stored in the appropriate directories based on their purpose.

| Directory | Description |
| :---- | :---- |
| `data/raw/` | Original datasets obtained from external sources. Keep files unchanged. |
| `data/processed/` | Cleaned, transformed, or integrated datasets ready for further analysis. |
| `data/reference/` | Data dictionaries, dataset registries, official definitions, and geographic reference materials. |
| `data/metadata/` | Stores dataset acquisition metadata, including download logs, timestamps, and file hashes. |
| `notebooks/` | Jupyter Notebooks (`.ipynb`) for data exploration, experimentation, and preliminary analysis. |
| `src/ingestion/` | Scripts for downloading, importing, and retrieving datasets. |
| `src/cleaning/` | Reusable scripts for data cleaning and preprocessing. |
| `src/geospatial/` | Code for geographic matching, spatial processing, and coordinate transformations. |
| `src/analysis/` | Reusable scripts for statistical analysis and metric calculations. |
| `src/database/` | SQL queries, database schemas, and database-related scripts. |
| `visualizations/` | Exported charts, maps, and dashboard designs. |
| `reports/` | Summaries, analytical findings, and final project reports.&nbsp; |
| `documentation/` | Technical architecture, methodologies, documentation standards, and coordination notes. |

Important Notes:

* Do not modify or overwrite original datasets in `data/raw/`.  
* Research reference materials should be kept unchanged unless updates are authorized.  
* Store Jupyter Notebooks in `notebooks/` and reusable scripts in the appropriate `src/` subdirectory.  
* Organize files by purpose rather than by individual team members.

## **2\. File Naming Conventions**

To maintain consistency and make files easier to locate, please follow the naming conventions below.

| File Type | Naming Convention | Example |
| :---- | :---- | :---- |
| Dataset | `source_topic_period_status.ext` | `cdph_facilities_2025_raw.csv` |
| Notebook | `topic_purpose.ipynb` | `cdc_places_eda.ipynb` |
| Python Script | `action_topic.py` | `clean_facilities.py` |
| SQL Script | `action_topic.sql` | `create_facility_tables.sql` |
| Visualization | `topic_chart_type.ext` | `facility_distribution_map.png` |
| Report | `week##_name_topic.ext` | `week01_nathan_community_health.pdf` |
| Documentation | `descriptive_topic.md` | `technical_architecture.md` |

**General Rules:**

* Avoid spaces, special characters, and ambiguous filenames.  
* Include version numbers (`v01`, `v02`) when multiple versions need to be retained.  
* Use descriptive filenames that clearly indicate the content or purpose.  
* Preserve original filenames for raw datasets. Apply the naming conventions to processed datasets and other project files.

## 

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;