# OffshoreLeaks Architecture Documentation

Deep dive into the system architecture, design patterns, and implementation details of the ICIJ OffshoreLeaks data converter.

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Design Principles](#design-principles)
3. [System Components](#system-components)
4. [Data Flow](#data-flow)
5. [Processing Stages](#processing-stages)
6. [Design Patterns](#design-patterns)
7. [Performance Characteristics](#performance-characteristics)
8. [Scalability Considerations](#scalability-considerations)
9. [Extension Points](#extension-points)

---

## Architecture Overview

### High-Level Architecture

The OffshoreLeaks converter implements a classic **ETL (Extract-Transform-Load) pipeline** architecture with the following characteristics:

```
┌─────────────────────────────────────────────────────────┐
│                    SINGLE-PROCESS                       │
│                    IN-MEMORY                            │
│                    SEQUENTIAL PROCESSING                │
└─────────────────────────────────────────────────────────┘

Input: ZIP Archive (1.5 GB compressed)
  ↓
┌─────────────────────────────────────────────────────────┐
│  EXTRACTION LAYER                                       │
│  • zipfile.ZipFile (streaming from compressed)          │
│  • csv.DictReader (header-based parsing)                │
│  • io.TextIOWrapper (UTF-8 encoding)                    │
└─────────────────────────────────────────────────────────┘
  ↓
┌─────────────────────────────────────────────────────────┐
│  TRANSFORMATION LAYER                                   │
│  • Date parsing (7 formats + YAML fallback)             │
│  • Country normalization (ISO codes + lookup)           │
│  • Text cleaning (normality library)                    │
│  • Relationship mapping (200+ patterns → 5 schemas)     │
│  • Entity schema inference and upgrading                │
└─────────────────────────────────────────────────────────┘
  ↓
┌─────────────────────────────────────────────────────────┐
│  MERGING LAYER                                          │
│  • In-memory entity store (Dict[str, EntityProxy])      │
│  • Deduplication by entity ID                           │
│  • Schema conflict resolution                           │
│  • Property merging (accumulation)                      │
└─────────────────────────────────────────────────────────┘
  ↓
┌─────────────────────────────────────────────────────────┐
│  OUTPUT LAYER                                           │
│  • FollowTheMoney ijson format (line-delimited JSON)    │
│  • Buffered file I/O                                    │
└─────────────────────────────────────────────────────────┘
  ↓
Output: IJSON File (3 GB uncompressed)
```

### Architecture Style: Monolithic Pipeline

**Single File:** Entire converter implemented in one 305-line Python file (`oldb_to_ftm.py`)

**Single Process:** No multiprocessing or threading (sequential execution)

**In-Memory:** All entities stored in memory before output

**Configuration-Driven:** Business logic externalized to YAML file

**Rationale:** Simplicity and maintainability over distributed complexity. The entire ICIJ dataset fits comfortably in modern server memory, making distributed processing unnecessary.

---

## Design Principles

### 1. Simplicity Over Complexity

**Philosophy:** Use the simplest approach that meets requirements

**Implementation:**
- Single-file architecture (not microservices)
- In-memory processing (not distributed streaming)
- Sequential CSV processing (not parallel)
- Python dict for entity storage (not database)

**Benefits:**
- Easy to understand and debug
- Minimal dependencies
- Low deployment complexity
- Fast development iteration

**Trade-offs:**
- Memory usage scales with dataset size
- No parallelization of CSV processing
- Single point of failure

### 2. Configuration-Driven Normalization

**Philosophy:** Separate domain knowledge from code logic

**Implementation:**
- All relationship type mappings in YAML
- Date correction rules in YAML
- Country normalization in YAML
- Pattern matching via datapatch library

**Benefits:**
- Domain experts can improve data quality without coding
- New relationship types can be added without releases
- Easy to audit and review mappings
- Version-controlled data quality improvements

**Trade-offs:**
- YAML syntax can be error-prone
- No compile-time validation of mappings
- Need to learn datapatch pattern syntax

### 3. Defensive Programming

**Philosophy:** Handle real-world messy data gracefully

**Implementation:**
- Multiple date format parsers with fallbacks
- Null handling throughout
- Graceful degradation (invalid date → year-only → null)
- Extensive logging of unmapped values
- Audit trails for unused CSV fields

**Benefits:**
- Robust against data quality issues
- No silent data loss
- Easy to identify and fix mapping gaps
- Continuous improvement via logs

**Trade-offs:**
- More complex parsing logic
- Larger YAML configuration file
- Potential performance overhead

### 4. Entity-Centric Data Model

**Philosophy:** Entities are first-class citizens, relationships are also entities

**Implementation:**
- Everything is an EntityProxy (companies, people, directorships)
- Relationships have properties (dates, roles, status)
- Entities can be upgraded (LegalEntity → Organization)
- Entities can be merged from multiple sources

**Benefits:**
- Rich relationship modeling
- Temporal information preserved
- Type safety via FtM schemas
- Cross-dataset compatibility

**Trade-offs:**
- More complex than simple graph edges
- Larger output file size
- Learning curve for FtM model

### 5. Idempotent Transformations

**Philosophy:** Same input always produces same output

**Implementation:**
- Deterministic entity IDs (based on ICIJ node_id)
- Deterministic relationship IDs (slugified combination)
- No timestamps or random values
- Cache decorators for consistent lookups

**Benefits:**
- Reproducible results
- Easy testing and debugging
- No state persistence required
- Safe to re-run

**Trade-offs:**
- Cannot handle incremental updates
- Must reprocess entire dataset for changes

---

## System Components

### Component Diagram

```
┌─────────────────────────────────────────────────────────────┐
│  CLI Interface (Click)                                      │
│  • Argument parsing                                         │
│  • File path validation                                     │
└────────────────┬────────────────────────────────────────────┘
                 ↓
┌─────────────────────────────────────────────────────────────┐
│  Orchestrator: make_db()                                    │
│  • Opens ZIP archive                                        │
│  • Processes CSVs sequentially                              │
│  • Writes output                                            │
└────────────────┬────────────────────────────────────────────┘
                 ↓
       ┌─────────┴─────────┐
       ↓                   ↓
┌─────────────┐    ┌──────────────────┐
│  Entity     │    │  Relationship    │
│  Factories  │    │  Factory         │
└──────┬──────┘    └────────┬─────────┘
       ↓                    ↓
┌──────────────────────────────────────┐
│  Normalization Services              │
│  • parse_date()                      │
│  • parse_countries()                 │
│  • lookup()                          │
│  • normalize (from normality lib)    │
└──────────────┬───────────────────────┘
               ↓
┌──────────────────────────────────────┐
│  Configuration (oldb.yml)            │
│  • Relationship mappings             │
│  • Date corrections                  │
│  • Country mappings                  │
└──────────────────────────────────────┘
               ↓
┌──────────────────────────────────────┐
│  Entity Store (ENTITIES dict)        │
│  • Deduplication                     │
│  • Schema conflict resolution        │
│  • Property merging                  │
└──────────────┬───────────────────────┘
               ↓
┌──────────────────────────────────────┐
│  Output Writer (FtM)                 │
│  • write_entities()                  │
│  • ijson format                      │
└──────────────────────────────────────┘
```

### Component Responsibilities

#### 1. CLI Interface (`make_db` function)

**Location:** Lines 268-302

**Responsibilities:**
- Parse command-line arguments (zip_file, out_file)
- Validate file paths
- Orchestrate processing pipeline
- Handle top-level exceptions

**Dependencies:**
- Click library
- Python pathlib

**Interface:**
```python
@click.command()
@click.argument("zip_file", type=click.Path(exists=True))
@click.argument("out_file", type=click.Path())
def make_db(zip_file: str, out_file: str) -> None
```

#### 2. Entity Factories (`make_row_entity`, `make_row_address`)

**Location:** Lines 118-205

**Responsibilities:**
- Convert CSV rows to FtM entity proxies
- Map CSV columns to FtM properties
- Apply transformations (dates, countries, text)
- Create entity references (addresses)
- Tag entities with topics

**Dependencies:**
- FollowTheMoney model
- Normalization services
- Configuration lookups

**Interface:**
```python
def make_row_entity(row: Dict[str, str], schema: str) -> None
def make_row_address(row: Dict[str, str]) -> None
```

#### 3. Relationship Factory (`make_row_relationship`)

**Location:** Lines 211-265

**Responsibilities:**
- Map relationship types using YAML config
- Create typed relationship entities
- Upgrade entity schemas as needed
- Handle special cases (addresses as properties)
- Extract relationship properties (dates, roles)

**Dependencies:**
- Lookup service
- Entity store (for schema upgrading)
- FollowTheMoney relationship schemas

**Interface:**
```python
def make_row_relationship(row: Dict[str, str]) -> None
```

#### 4. Normalization Services

**Date Parser (`parse_date`):**
- Location: Lines 52-65
- Supports 7 date formats
- YAML fallback for known errors
- Returns ISO format or None

**Country Parser (`parse_countries`):**
- Location: Lines 68-80
- Normalizes to ISO codes
- Handles multiple countries (semicolon-separated)
- FtM registry + YAML lookups

**Lookup Service (`lookup`):**
- Location: Lines 38-43
- Retrieves values from YAML config
- Uses datapatch pattern matching
- Logs missing values

#### 5. Entity Store (`emit_entity` + ENTITIES dict)

**Location:** Lines 89-100, Line 19

**Responsibilities:**
- Store entities by ID (deduplication)
- Resolve schema conflicts
- Merge properties from multiple sources
- Maintain referential integrity

**Data Structure:**
```python
ENTITIES: Dict[str, EntityProxy] = {}
```

**Schema Conflict Resolution:**
- Asset + Organization → Company
- Asset + LegalEntity → Company

#### 6. Configuration System (`oldb.yml`)

**Format:** YAML with datapatch syntax

**Sections:**
- `relationships`: 200+ type mappings
- `dates`: Malformed date corrections
- `countries`: Country name normalization

**Loading:**
```python
@cache
def load_yaml() -> Dict[str, Any]:
    return yaml.safe_load(open("oldb.yml"))
```

#### 7. Output Writer

**Location:** Lines 303-305

**Responsibilities:**
- Write entities as line-delimited JSON
- Use FollowTheMoney ijson format
- Buffered I/O for performance

**Interface:**
```python
with open(out_file, "w") as fh:
    write_entities(fh, ENTITIES.values())
```

---

## Data Flow

### Sequence Diagram

```
User → CLI: python oldb_to_ftm.py data.zip output.ijson
CLI → Orchestrator: make_db(data.zip, output.ijson)

Orchestrator → ZipFile: open(data.zip)

# Phase 1: Entity Nodes
Orchestrator → CSV: read nodes-entities.csv
CSV → EntityFactory: for each row
EntityFactory → Normalizers: parse_date(), parse_countries()
EntityFactory → EntityProxy: create Company
EntityProxy → EntityStore: emit_entity()
EntityStore → ENTITIES: store by ID

Orchestrator → CSV: read nodes-officers.csv
CSV → EntityFactory: for each row
EntityFactory → EntityProxy: create LegalEntity
EntityProxy → EntityStore: emit_entity()

Orchestrator → CSV: read nodes-intermediaries.csv
CSV → EntityFactory: for each row
EntityFactory → EntityProxy: create LegalEntity
EntityProxy → EntityStore: emit_entity()

Orchestrator → CSV: read nodes-others.csv
CSV → EntityFactory: for each row
EntityFactory → EntityProxy: create LegalEntity
EntityProxy → EntityStore: emit_entity()

Orchestrator → CSV: read nodes-addresses.csv
CSV → EntityFactory: for each row
EntityFactory → EntityProxy: create Address
EntityProxy → EntityStore: emit_entity()

# Phase 2: Relationships
Orchestrator → CSV: read relationships.csv
CSV → RelationshipFactory: for each row
RelationshipFactory → Config: lookup(relationship_type)
Config → RelationshipFactory: schema, value
RelationshipFactory → EntityStore: upgrade entity schemas
RelationshipFactory → EntityProxy: create Directorship/Ownership/etc.
EntityProxy → EntityStore: emit_entity()

# Phase 3: Output
Orchestrator → EntityStore: get all entities
EntityStore → OutputWriter: write_entities()
OutputWriter → File: write ijson
OutputWriter → User: done
```

### Data Transformations

#### CSV Row → FtM Entity

```
CSV Row:
{
  "node_id": "80230411",
  "name": "PORTCULLIS TRUSTNET CHAMBERS",
  "incorporation_date": "17-JAN-2001",
  "jurisdiction": "Samoa",
  "company_type": "International Business Company",
  "status": "Active"
}

↓ (Entity Factory)

FtM Entity:
{
  "id": "icijol-80230411",
  "schema": "Company",
  "properties": {
    "name": ["PORTCULLIS TRUSTNET CHAMBERS"],
    "incorporationDate": ["2001-01-17"],
    "jurisdiction": ["ws"],  # Samoa ISO code
    "legalForm": ["International Business Company"],
    "status": ["Active"],
    "topics": ["corp.offshore"]
  }
}
```

#### Relationship Row → FtM Relationship

```
CSV Row:
{
  "start_id": "12345",
  "end_id": "67890",
  "link": "Director of",
  "start_date": "01/01/2010",
  "end_date": "",
  "status": "Active"
}

↓ (Relationship Factory + Lookup)

FtM Entity:
{
  "id": "icijol-directorship-12345-67890",
  "schema": "Directorship",
  "properties": {
    "director": ["icijol-12345"],
    "organization": ["icijol-67890"],
    "role": ["Director"],
    "startDate": ["2010-01-01"],
    "status": ["Active"]
  }
}
```

---

## Processing Stages

### Stage 1: Initialization

**Duration:** < 1 second

**Actions:**
1. Load YAML configuration (cached)
2. Initialize entity store (empty dict)
3. Open ZIP archive
4. Validate file paths

**Resources:**
- Memory: ~10 MB (YAML config)
- Disk: Read-only ZIP access

### Stage 2: Entity Extraction

**Duration:** 3-5 minutes (full database)

**Actions:**
1. Read `nodes-entities.csv` (500k rows)
   - Create Company entities
   - Parse dates, countries
   - Link to addresses
   - Tag with "corp.offshore"

2. Read `nodes-officers.csv` (300k rows)
   - Create LegalEntity entities
   - Basic field mapping

3. Read `nodes-intermediaries.csv` (150k rows)
   - Create LegalEntity entities

4. Read `nodes-others.csv` (100k rows)
   - Create LegalEntity entities

5. Read `nodes-addresses.csv` (50k rows)
   - Create Address entities

**Resources:**
- Memory: ~1-2 GB (entities in ENTITIES dict)
- CPU: Moderate (date parsing, text normalization)

### Stage 3: Relationship Processing

**Duration:** 5-8 minutes (full database)

**Actions:**
1. Read `relationships.csv` (1M rows)
2. For each relationship:
   - Lookup type in YAML (200+ patterns)
   - Create appropriate entity (Directorship, Ownership, etc.)
   - Upgrade entity schemas if needed
   - Extract properties (dates, roles, status)
   - Emit relationship entity

**Resources:**
- Memory: +1-2 GB (relationship entities)
- CPU: High (YAML lookups, schema upgrades)

**Bottleneck:** This is the most CPU-intensive stage due to:
- YAML pattern matching
- Entity schema lookups and upgrades
- Property merging

### Stage 4: Output

**Duration:** 2-3 minutes (full database)

**Actions:**
1. Iterate through all entities in ENTITIES dict
2. Serialize each to JSON
3. Write as line-delimited file

**Resources:**
- Disk I/O: ~3 GB write
- CPU: Low (JSON serialization)

**Optimization:** Uses buffered I/O for performance

---

## Design Patterns

### 1. Factory Pattern

**Usage:** Entity creation (`make_row_entity`, `make_row_relationship`)

**Benefits:**
- Centralized entity creation logic
- Consistent field mappings
- Easy to add new entity types

### 2. Registry Pattern

**Usage:** Entity store (ENTITIES dict)

**Benefits:**
- Global entity access by ID
- Automatic deduplication
- Schema conflict resolution

### 3. Strategy Pattern

**Usage:** Relationship type mapping (YAML config)

**Benefits:**
- Runtime configuration
- Easy to add new strategies
- Separation of concerns

### 4. Caching Pattern

**Usage:** `@functools.cache` decorator on:
- YAML loading
- Lookups
- Date parsing
- Country parsing

**Benefits:**
- Significant performance improvement
- Reduced redundant computation
- Memory-computation trade-off

### 5. Pipeline Pattern

**Usage:** ETL stages (extract → transform → merge → load)

**Benefits:**
- Clear separation of concerns
- Easy to understand flow
- Modular stages

---

## Performance Characteristics

### Benchmarks (Full ICIJ Database)

**Input:**
- Size: 1.5 GB (compressed ZIP)
- Entities: ~1.1 million nodes
- Relationships: ~1 million edges

**Output:**
- Size: 3 GB (uncompressed JSON)
- Entities: ~1.85 million FtM entities

**Runtime:**
- Total: 10-15 minutes (2.4 GHz CPU)
- Extraction: 3-5 minutes
- Transformation: 5-8 minutes
- Output: 2-3 minutes

**Resources:**
- Memory: 2-4 GB peak
- CPU: Single core, 80-100% utilization
- Disk: Read 1.5 GB, Write 3 GB

### Performance Bottlenecks

1. **Relationship processing** (40-50% of time)
   - YAML pattern matching
   - Entity schema lookups
   - Property merging

2. **Date parsing** (20-30% of time)
   - Trying 7 formats per date
   - YAML fallback lookups
   - Mitigated by caching

3. **Disk I/O** (15-20% of time)
   - Reading compressed ZIP
   - Writing large output file

### Optimization Opportunities

1. **Multi-threading:**
   - Process CSV files in parallel
   - Potential 2-3x speedup
   - Requires thread-safe entity store

2. **Batch output:**
   - Write entities in batches
   - Reduce I/O syscalls
   - Potential 10-20% improvement

3. **Compiled lookups:**
   - Pre-compile YAML patterns to regex
   - Cache compiled patterns
   - Potential 20-30% improvement in relationship processing

---

## Scalability Considerations

### Current Limits

**Memory:**
- Full database: 2-4 GB
- Limit: ~10 million entities (8-16 GB RAM)

**Processing Time:**
- Full database: 10-15 minutes
- Linear growth with entity count

**File Size:**
- Output: 3 GB for 1.85M entities
- ~1.6 KB per entity average

### Scaling Strategies

#### For Larger Datasets (10-50M entities)

**Streaming Output:**
```python
def emit_entity(proxy):
    write_entity(output_file, proxy)  # Immediate write
    ENTITY_IDS.add(proxy.id)  # Track IDs only (64 bytes vs 1.6 KB)
```

**Benefits:**
- Constant memory usage
- No output stage delay

**Trade-offs:**
- Cannot merge entities from different sources
- Must ensure entities created before relationships

#### For Very Large Datasets (50M+ entities)

**Database-Backed Store:**
```python
import sqlite3

# Use SQLite for entity store
conn = sqlite3.connect("entities.db")
ENTITIES = EntityDatabase(conn)  # Custom class
```

**Benefits:**
- Disk-based storage
- SQL queries for lookups
- No memory limits

**Trade-offs:**
- Slower than in-memory
- Added complexity
- Database file management

#### For Distributed Processing

**Split by Source:**
```python
# Process each leak separately
process("panama_papers.zip", "panama.ijson")
process("paradise_papers.zip", "paradise.ijson")

# Merge outputs
merge_ftm_files(["panama.ijson", "paradise.ijson"], "combined.ijson")
```

**Benefits:**
- Parallel processing
- Smaller memory footprint
- Incremental updates

---

## Extension Points

### Adding New Entity Types

1. Create factory function:
```python
def make_row_custom(row: Dict[str, str]) -> None:
    entity = model.make_entity("CustomSchema")
    # ... field mappings
    emit_entity(entity)
```

2. Add to orchestrator:
```python
process_csv(archive, "nodes-custom.csv", make_row_custom)
```

### Adding New Relationship Types

1. Update `oldb.yml`:
```yaml
relationships:
  match:
    "new relationship": CustomRelationship
```

2. No code changes needed!

### Adding New Normalizations

1. Update `oldb.yml`:
```yaml
countries:
  match:
    "NewCountry": Proper Country Name

dates:
  match:
    "99/99/9999": null
```

### Adding Data Quality Checks

```python
def validate_entity(proxy: EntityProxy) -> bool:
    if not proxy.get("name"):
        log.error(f"Entity {proxy.id} missing name")
        return False
    return True

def emit_entity(proxy: EntityProxy) -> None:
    if validate_entity(proxy):
        # ... existing logic
```

---

**Last Updated:** November 16, 2025
**Version:** 1.0
