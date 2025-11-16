# OffshoreLeaks Documentation Index

Welcome to the comprehensive documentation for the ICIJ OffshoreLeaks data converter project. This documentation provides detailed information about converting offshore leaks data from ICIJ's CSV format to the FollowTheMoney semantic data model.

---

## Documentation Overview

This documentation suite consists of multiple specialized documents covering different aspects of the project:

### Core Documentation

#### 📘 [Main Documentation (claude.md)](../claude.md)
**Complete project analysis and overview**

- Executive summary
- Project background and purpose
- Complete architecture analysis
- Data processing pipeline
- Code quality analysis
- Technology stack
- Further reading and resources

**Best for:** Understanding the entire project, architecture decisions, and implementation details

**Sections:**
- Executive Summary
- Project Overview
- Architecture & Design
- Data Processing Pipeline
- Data Model
- Key Components
- Configuration System
- Technologies & Dependencies
- Usage & Commands
- Code Quality Analysis

---

#### 📗 [Architecture Documentation](architecture.md)
**Deep dive into system architecture**

- System design principles
- Component architecture
- Data flow diagrams
- Processing stages
- Design patterns
- Performance characteristics
- Scalability considerations

**Best for:** Developers wanting to understand or modify the system architecture

**Topics:**
- ETL Pipeline Design
- In-Memory Processing Model
- Schema Mapping Strategy
- Entity Merging Algorithm
- Configuration-Driven Approach
- Performance Optimization

---

#### 📕 [Data Model Documentation](data-model.md)
**Comprehensive data model reference**

- FollowTheMoney entity schemas
- Entity types and properties
- Relationship types
- Field mappings from CSV to FtM
- Example entities
- Schema evolution and conflicts

**Best for:** Data analysts, journalists, and developers working with the output data

**Entity Types:**
- Company
- LegalEntity
- Address
- Directorship
- Ownership
- Representation
- UnknownLink

---

#### 📙 [Command Reference](command-reference.md)
**Complete command-line reference with examples**

- Installation instructions
- Data acquisition commands
- Conversion commands
- Validation and inspection
- Integration examples
- Development commands
- Troubleshooting guide

**Best for:** Users who want to run the converter and work with the data

**Sections:**
- Installation
- Data Acquisition
- Data Conversion
- Data Validation
- Integration (Aleph, SQLite, Neo4j)
- Development
- Troubleshooting

---

#### 📰 [Deutsche Artikel](artikel-de.md)
**Umfassender Artikel auf Deutsch**

Ein ausführlicher 2000-Wörter-Artikel über das Projekt, die Datenquellen, die Architektur und die Bedeutung für investigativen Journalismus.

**Geeignet für:** Deutschsprachige Leser, die einen detaillierten Überblick über das Projekt suchen

**Themen:**
- Offshore-Leaks-Datenbanken
- Technische Architektur
- Datenmodell und Verarbeitung
- Bedeutung für Investigativjournalismus
- Panama Papers, Paradise Papers, und mehr

---

## Quick Navigation

### Getting Started

**New to the project?** Start here:

1. Read the [Executive Summary](../claude.md#executive-summary) for a high-level overview
2. Follow the [Command Reference - Installation](command-reference.md#installation) to set up the tool
3. Try the [Basic Conversion](command-reference.md#basic-conversion) example
4. Explore the [Data Model](data-model.md) to understand the output

### Common Tasks

#### I want to convert ICIJ data to FollowTheMoney format

→ **[Command Reference - Data Conversion](command-reference.md#data-conversion)**

Start with:
```bash
pip install -r requirements.txt
make data/full-oldb.zip
make full
```

#### I want to understand the entity types in the output

→ **[Data Model Documentation](data-model.md)**

Learn about:
- Company entities
- Directorship relationships
- Ownership structures
- Property schemas

#### I want to modify the converter or add new features

→ **[Architecture Documentation](architecture.md)**

Understand:
- System design principles
- Component responsibilities
- Extension points
- Configuration system

#### I want to integrate the data with other tools

→ **[Command Reference - Integration](command-reference.md#integration)**

Examples for:
- Aleph platform
- SQLite databases
- Neo4j graph databases
- Custom APIs

#### I'm getting errors or unexpected results

→ **[Command Reference - Troubleshooting](command-reference.md#troubleshooting)**

Solutions for:
- Memory errors
- File not found
- Invalid JSON
- Slow processing

---

## Project Structure

```
offshoreleaks/
├── oldb_to_ftm.py          # Main converter script
├── oldb.yml                # Configuration (relationships, dates, countries)
├── requirements.txt        # Python dependencies
├── Makefile               # Build automation
├── README.md              # Project README
├── LICENSE                # MIT License
├── claude.md              # Main documentation (this analysis)
├── docs/
│   ├── index.md           # This file - documentation index
│   ├── architecture.md    # Architecture deep dive
│   ├── data-model.md      # Data model reference
│   ├── command-reference.md  # Command reference guide
│   └── artikel-de.md      # German article
└── data/
    ├── full-oldb.zip      # Input: ICIJ CSV data
    └── full-oldb.ijson    # Output: FtM entities
```

---

## Documentation By Role

### For Data Analysts / Journalists

**Goal:** Analyze offshore leaks data

**Recommended Reading:**
1. [Main Documentation - Executive Summary](../claude.md#executive-summary)
2. [Data Model Documentation](data-model.md) - Understand entity types
3. [Command Reference - Data Validation](command-reference.md#data-validation) - Query the data
4. [Command Reference - Integration](command-reference.md#integration) - Export to analysis tools

**Key Skills:**
- Understanding entity relationships
- Querying JSON data with `jq`
- Loading data into Aleph or Neo4j
- Filtering by country, date, or entity type

### For Developers

**Goal:** Modify or extend the converter

**Recommended Reading:**
1. [Architecture Documentation](architecture.md) - System design
2. [Main Documentation - Key Components](../claude.md#key-components) - Code walkthrough
3. [Main Documentation - Configuration System](../claude.md#configuration-system) - YAML config
4. [Command Reference - Development](command-reference.md#development) - Testing and debugging

**Key Skills:**
- Python development
- FollowTheMoney library
- YAML configuration
- CSV/JSON processing

### For System Administrators

**Goal:** Deploy and operate the converter

**Recommended Reading:**
1. [Command Reference - Installation](command-reference.md#installation)
2. [Command Reference - Data Acquisition](command-reference.md#data-acquisition)
3. [Main Documentation - Technologies & Dependencies](../claude.md#technologies--dependencies)
4. [Command Reference - Troubleshooting](command-reference.md#troubleshooting)

**Key Skills:**
- Python environment setup
- Resource monitoring (memory, disk, CPU)
- Batch processing
- Data validation

### For Researchers

**Goal:** Understand the methodology and data quality

**Recommended Reading:**
1. [Main Documentation - Project Overview](../claude.md#project-overview) - Background and purpose
2. [Main Documentation - Data Processing Pipeline](../claude.md#data-processing-pipeline) - Transformation logic
3. [Data Model Documentation](data-model.md) - Schema definitions
4. [Main Documentation - Code Quality Analysis](../claude.md#code-quality-analysis) - Data quality issues

**Key Skills:**
- Understanding ETL processes
- Data normalization techniques
- Entity resolution
- Cross-dataset integration

---

## Key Concepts

### FollowTheMoney (FtM)

A semantic data model for anti-corruption investigations, developed by OCCRP. Provides:

- Standardized entity schemas (Company, Person, Ownership, etc.)
- Property type validation (dates, countries, amounts)
- Cross-dataset compatibility
- Integration with Aleph research platform

**Learn more:** https://followthemoney.readthedocs.io/

### ICIJ Offshore Leaks

A collection of offshore company leaks published by ICIJ:

- **Panama Papers (2016):** Mossack Fonseca leak, 11.5M documents
- **Paradise Papers (2017):** Appleby leak, 13.4M documents
- **Pandora Papers (2021):** 14 service providers, 11.9M documents
- **Bahamas Leaks (2016):** Bahamas corporate registry
- **Offshore Leaks (2013):** Original offshore investigation

**Learn more:** https://offshoreleaks.icij.org/

### ETL Pipeline

Extract-Transform-Load pattern used in this project:

1. **Extract:** Read CSV files from ICIJ ZIP archive
2. **Transform:** Convert to FtM entities, normalize data
3. **Load:** Write FtM JSON output

**Details:** [Architecture Documentation](architecture.md)

### Entity Resolution

Process of identifying duplicate entities and merging them:

- Entities created from multiple sources (nodes, relationships)
- Schema conflicts resolved (Asset + Organization → Company)
- Properties merged (multi-valued properties accumulate)

**Implementation:** [Main Documentation - Entity Merger](../claude.md#4-entity-merger-emit_entity)

---

## Data Sources

### ICIJ Official Downloads

| Dataset | URL | Size |
|---------|-----|------|
| Full Database | https://offshoreleaks-data.icij.org/offshoreleaks/csv/full-oldb-20211202.zip | ~1.5 GB |
| Panama Papers | https://offshoreleaks-data.icij.org/offshoreleaks/csv/csv_panama_papers.2022-09-28.zip | ~700 MB |
| Paradise Papers | https://offshoreleaks-data.icij.org/offshoreleaks/csv/csv_paradise_papers.2022-09-28.zip | ~900 MB |
| Bahamas Leaks | https://offshoreleaks-data.icij.org/offshoreleaks/csv/csv_bahamas_leaks.2022-09-28.zip | ~150 MB |
| Offshore Leaks | https://offshoreleaks-data.icij.org/offshoreleaks/csv/csv_offshore_leaks.2022-09-28.zip | ~200 MB |

### OCCRP Pre-Converted Data

| Dataset | URL | Format |
|---------|-----|--------|
| Panama Papers | https://public.data.occrp.org/datasets/icij/panama_papers.ijson | FtM JSON |
| Paradise Papers | https://public.data.occrp.org/datasets/icij/paradise_papers.ijson | FtM JSON |
| Bahamas Leaks | https://public.data.occrp.org/datasets/icij/bahamas_leaks.ijson | FtM JSON |
| Offshore Leaks | https://public.data.occrp.org/datasets/icij/offshore_leaks.ijson | FtM JSON |

---

## External Resources

### Project Resources

- **GitHub Repository:** https://github.com/alephdata/offshoreleaks
- **License:** MIT License (2020 Journalism Development Network, Inc.)
- **Maintained by:** OCCRP / Aleph Data

### Related Tools

- **Aleph:** Investigative research platform - https://docs.aleph.occrp.org/
- **FollowTheMoney:** Data model library - https://followthemoney.readthedocs.io/
- **Datapatch:** Pattern matching library - https://github.com/pudo/datapatch
- **Normality:** Text normalization - https://github.com/pudo/normality

### Investigative Journalism

- **ICIJ:** International Consortium of Investigative Journalists - https://www.icij.org/
- **OCCRP:** Organized Crime and Corruption Reporting Project - https://www.occrp.org/
- **Offshore Leaks Database:** https://offshoreleaks.icij.org/

### Learn More

- **Panama Papers:** https://www.icij.org/investigations/panama-papers/
- **Paradise Papers:** https://www.icij.org/investigations/paradise-papers/
- **Pandora Papers:** https://www.icij.org/investigations/pandora-papers/
- **FollowTheMoney Guide:** https://docs.aleph.occrp.org/developers/followthemoney/

---

## Version Information

- **Documentation Version:** 1.0
- **Last Updated:** November 16, 2025
- **Analyzed by:** Claude (Sonnet 4.5)
- **Project Branch:** claude/project-analysis-docs-01Ene5G3tjHnFBb268NHMRhx
- **ICIJ Data Version:** December 2, 2021 (full-oldb-20211202.zip)

---

## Contributing

This documentation was generated through AI analysis. To improve it:

1. **Report Issues:** Create a GitHub issue with documentation errors or gaps
2. **Suggest Improvements:** Submit pull requests with corrections
3. **Add Examples:** Contribute real-world usage examples
4. **Translate:** Help translate documentation to other languages

---

## License

This documentation is provided under the MIT License, consistent with the project's license.

```
MIT License

Copyright (c) 2020 Journalism Development Network, Inc.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files...
```

---

## Need Help?

### Quick Questions

- **Installation issues?** → [Command Reference - Troubleshooting](command-reference.md#troubleshooting)
- **Data format questions?** → [Data Model Documentation](data-model.md)
- **Architecture questions?** → [Architecture Documentation](architecture.md)

### In-Depth Support

- **GitHub Issues:** https://github.com/alephdata/offshoreleaks/issues
- **ICIJ Data Help:** https://offshoreleaks.icij.org/help
- **Aleph Documentation:** https://docs.aleph.occrp.org/

---

**Happy Analyzing!**

This tool enables investigative journalists, researchers, and activists worldwide to analyze offshore financial structures and expose corruption. Your work matters.

---

*Generated by Claude (Sonnet 4.5) - November 16, 2025*
