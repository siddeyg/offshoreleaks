# OffshoreLeaks Data Model Documentation

Comprehensive reference for the FollowTheMoney entity schemas used in the ICIJ OffshoreLeaks dataset.

---

## Table of Contents

1. [Data Model Overview](#data-model-overview)
2. [Entity Types](#entity-types)
3. [Relationship Types](#relationship-types)
4. [Property Types](#property-types)
5. [Field Mappings](#field-mappings)
6. [Schema Evolution](#schema-evolution)
7. [Examples](#examples)
8. [Query Patterns](#query-patterns)

---

## Data Model Overview

### FollowTheMoney (FtM) Basics

The output data uses the **FollowTheMoney (FtM)** semantic data model, which represents entities and relationships as typed, property-rich objects.

**Key Concepts:**

- **Entity:** A thing in the world (company, person, relationship)
- **Schema:** The type of entity (Company, Directorship, Ownership)
- **Property:** An attribute of an entity (name, date, country)
- **Type:** The data type of a property (string, date, country, entity reference)

### Entity Structure

All FtM entities follow this JSON structure:

```json
{
  "id": "unique-entity-identifier",
  "schema": "EntityType",
  "properties": {
    "propertyName": ["value1", "value2"],
    "anotherProperty": ["singleValue"]
  }
}
```

**Key Features:**

1. **Multi-valued properties:** All property values are arrays (even single values)
2. **String representation:** All values stored as strings (dates as ISO strings, countries as ISO codes)
3. **Entity references:** Properties can reference other entities by ID
4. **Immutable IDs:** Entity IDs never change (deterministic based on source data)

---

## Entity Types

### 1. Company

**Description:** Offshore companies and corporate entities

**Source:** `nodes-entities.csv`

**Count:** ~850,000 in full database

**Schema Name:** `Company`

**Inherits From:** `Organization`, `Asset`, `Thing`

#### Properties

| Property | Type | Description | Example |
|----------|------|-------------|---------|
| `id` | identifier | Unique entity ID | `icijol-80230411` |
| `name` | name | Company name | `PORTCULLIS TRUSTNET CHAMBERS` |
| `previousName` | name | Former names | `ACME CORP INTERNATIONAL` |
| `icijId` | identifier | Original ICIJ node ID | `80230411` |
| `legalForm` | string | Legal structure | `International Business Company` |
| `incorporationDate` | date | Date incorporated | `2001-01-17` |
| `dissolutionDate` | date | Date dissolved | `2015-12-31` |
| `jurisdiction` | country | Incorporation jurisdiction | `pa` (Panama) |
| `country` | country | Countries of operation | `pa`, `ky` (multiple) |
| `address` | string | Text address | `P.O. Box 3342, Road Town, Tortola` |
| `addressEntity` | entity | Link to Address entity | `icijol-addr-12345` |
| `status` | string | Current status | `Active`, `Inactive` |
| `publisher` | string | Data source | `Mossack Fonseca` |
| `sourceUrl` | url | ICIJ database URL | `https://offshoreleaks.icij.org/nodes/80230411` |
| `program` | string | Leak source | `Panama Papers` |
| `ibcRuc` | string | IBC/RUC number | `123456-1-2020` |
| `topics` | topic | Categorization | `corp.offshore` |

#### Tags

All companies are automatically tagged with:
- `corp.offshore` - Indicates offshore corporate entity

#### Example

```json
{
  "id": "icijol-80230411",
  "schema": "Company",
  "properties": {
    "name": ["PORTCULLIS TRUSTNET CHAMBERS"],
    "incorporationDate": ["2001-01-17"],
    "jurisdiction": ["ws"],
    "country": ["Samoa"],
    "legalForm": ["International Business Company"],
    "status": ["Active"],
    "publisher": ["Mossack Fonseca"],
    "program": ["Panama Papers"],
    "topics": ["corp.offshore"],
    "sourceUrl": ["https://offshoreleaks.icij.org/nodes/80230411"]
  }
}
```

---

### 2. LegalEntity

**Description:** Generic legal entities (persons or organizations not yet classified)

**Source:** `nodes-officers.csv`, `nodes-intermediaries.csv`, `nodes-others.csv`

**Count:** ~500,000 in full database

**Schema Name:** `LegalEntity`

**Inherits From:** `Thing`

**Note:** LegalEntities can be upgraded to more specific schemas (Organization, Person) based on relationships.

#### Properties

| Property | Type | Description | Example |
|----------|------|-------------|---------|
| `id` | identifier | Unique entity ID | `icijol-12345678` |
| `name` | name | Entity name | `John Smith` |
| `previousName` | name | Former names | `John J. Smith` |
| `icijId` | identifier | Original ICIJ node ID | `12345678` |
| `country` | country | Associated countries | `gb` (United Kingdom) |
| `address` | string | Text address | `London, UK` |
| `addressEntity` | entity | Link to Address entity | `icijol-addr-789` |
| `publisher` | string | Data source | `Mossack Fonseca` |
| `sourceUrl` | url | ICIJ database URL | `https://offshoreleaks.icij.org/nodes/12345678` |

#### Schema Evolution

LegalEntity can be upgraded to:

- **Organization:** If entity acts as director, shareholder, or intermediary
- **Person:** If explicitly identified as individual (requires manual classification)

#### Example

```json
{
  "id": "icijol-12345678",
  "schema": "LegalEntity",
  "properties": {
    "name": ["John Smith"],
    "country": ["gb"],
    "address": ["123 High Street, London"],
    "publisher": ["Mossack Fonseca"],
    "sourceUrl": ["https://offshoreleaks.icij.org/nodes/12345678"]
  }
}
```

---

### 3. Address

**Description:** Physical addresses

**Source:** `nodes-addresses.csv`

**Count:** ~50,000 in full database

**Schema Name:** `Address`

**Inherits From:** `Thing`

#### Properties

| Property | Type | Description | Example |
|----------|------|-------------|---------|
| `id` | identifier | Unique entity ID | `icijol-addr-456` |
| `full` | string | Complete address | `P.O. Box 3342, Road Town, Tortola, British Virgin Islands` |
| `summary` | string | Address summary | `Road Town, Tortola` |
| `country` | country | Address country | `vg` (British Virgin Islands) |
| `remarks` | string | Additional notes | `Registered office` |
| `recordId` | identifier | Original ICIJ node ID | `456789` |
| `publisher` | string | Data source | `Mossack Fonseca` |
| `sourceUrl` | url | ICIJ database URL | `https://offshoreleaks.icij.org/nodes/456789` |

#### Example

```json
{
  "id": "icijol-addr-456",
  "schema": "Address",
  "properties": {
    "full": ["P.O. Box 3342, Road Town, Tortola, British Virgin Islands"],
    "summary": ["Road Town, Tortola"],
    "country": ["vg"],
    "recordId": ["456789"],
    "publisher": ["Mossack Fonseca"]
  }
}
```

---

## Relationship Types

### 1. Directorship

**Description:** Corporate directorship and officer positions

**Source:** `relationships.csv` (when link matches director patterns)

**Count:** ~300,000 in full database

**Schema Name:** `Directorship`

**Inherits From:** `Thing`

#### Properties

| Property | Type | Description | Example |
|----------|------|-------------|---------|
| `id` | identifier | Unique relationship ID | `icijol-dir-123-456` |
| `director` | entity | The director (→Organization) | `icijol-12345` |
| `organization` | entity | The organization (→Organization) | `icijol-67890` |
| `role` | string | Director role | `Director`, `CEO`, `Secretary` |
| `status` | string | Relationship status | `Active`, `Inactive` |
| `startDate` | date | Start date | `2010-01-01` |
| `endDate` | date | End date | `2020-12-31` |
| `publisher` | string | Data source | `Mossack Fonseca` |
| `sourceUrl` | url | ICIJ database URL | `https://offshoreleaks.icij.org/...` |

#### Mapped Relationship Types (150+ variants)

**Executive Roles:**
- director, co-director, alternate director, shadow director
- president, vice president, vice-president
- CEO, Chief Executive Officer
- CFO, Chief Financial Officer
- COO, Chief Operating Officer
- managing director, executive director

**Board Roles:**
- chairman, chairperson, chair
- board member, member of the board
- secretary, company secretary, corporate secretary
- treasurer

**Trust Roles:**
- trustee, co-trustee
- protector, trust protector
- settler, settlor

**Other:**
- manager, general manager
- partner, general partner
- authorized signatory, authorized person

#### Example

```json
{
  "id": "icijol-dir-12345-67890",
  "schema": "Directorship",
  "properties": {
    "director": ["icijol-12345"],
    "organization": ["icijol-67890"],
    "role": ["Director"],
    "startDate": ["2010-01-01"],
    "status": ["Active"],
    "publisher": ["Mossack Fonseca"]
  }
}
```

---

### 2. Ownership

**Description:** Ownership and beneficial ownership relationships

**Source:** `relationships.csv` (when link matches ownership patterns)

**Count:** ~120,000 in full database

**Schema Name:** `Ownership`

**Inherits From:** `Thing`

#### Properties

| Property | Type | Description | Example |
|----------|------|-------------|---------|
| `id` | identifier | Unique relationship ID | `icijol-own-123-456` |
| `owner` | entity | The owner (→LegalEntity) | `icijol-12345` |
| `asset` | entity | The owned entity (→Asset) | `icijol-67890` |
| `role` | string | Ownership role | `Shareholder`, `Beneficial Owner` |
| `percentage` | number | Ownership percentage | `50.0` |
| `status` | string | Relationship status | `Active` |
| `startDate` | date | Start date | `2010-01-01` |
| `endDate` | date | End date | `2020-12-31` |
| `publisher` | string | Data source | `Mossack Fonseca` |
| `sourceUrl` | url | ICIJ database URL | `https://offshoreleaks.icij.org/...` |

#### Mapped Relationship Types (20+ variants)

**Direct Ownership:**
- shareholder, stockholder
- owner, co-owner, joint owner
- partner, limited partner, general partner
- unit holder, bondholder

**Beneficial Ownership:**
- beneficial owner, beneficiary
- ultimate beneficial owner (UBO)
- beneficiary of trust
- beneficial shareholder

**Other:**
- nominee shareholder, nominee owner
- power of attorney over

#### Example

```json
{
  "id": "icijol-own-12345-67890",
  "schema": "Ownership",
  "properties": {
    "owner": ["icijol-12345"],
    "asset": ["icijol-67890"],
    "role": ["Beneficial Owner"],
    "percentage": ["75.0"],
    "status": ["Active"],
    "publisher": ["Mossack Fonseca"]
  }
}
```

---

### 3. Representation

**Description:** Professional representation relationships (lawyers, accountants, intermediaries)

**Source:** `relationships.csv` (when link matches intermediary patterns)

**Count:** ~20,000 in full database

**Schema Name:** `Representation`

**Inherits From:** `Thing`

#### Properties

| Property | Type | Description | Example |
|----------|------|-------------|---------|
| `id` | identifier | Unique relationship ID | `icijol-rep-123-456` |
| `agent` | entity | The representative (→LegalEntity) | `icijol-12345` |
| `client` | entity | The client (→LegalEntity) | `icijol-67890` |
| `role` | string | Representation role | `Intermediary`, `Attorney` |
| `status` | string | Relationship status | `Active` |
| `startDate` | date | Start date | `2010-01-01` |
| `endDate` | date | End date | `2020-12-31` |
| `publisher` | string | Data source | `Mossack Fonseca` |
| `sourceUrl` | url | ICIJ database URL | `https://offshoreleaks.icij.org/...` |

#### Mapped Relationship Types (30+ variants)

**Intermediaries:**
- intermediary, intermediary of
- agent, agent of
- nominee, nominee for

**Legal:**
- attorney, lawyer, legal counsel
- legal advisor, legal representative
- power of attorney holder

**Financial:**
- accountant, accountant of
- tax advisor, tax agent
- financial advisor, investment advisor

**Corporate Services:**
- corporate service provider
- registered agent, resident agent
- company administrator

#### Example

```json
{
  "id": "icijol-rep-12345-67890",
  "schema": "Representation",
  "properties": {
    "agent": ["icijol-12345"],
    "client": ["icijol-67890"],
    "role": ["Intermediary"],
    "status": ["Active"],
    "publisher": ["Mossack Fonseca"]
  }
}
```

---

### 4. UnknownLink

**Description:** Generic relationships with unclear semantics

**Source:** `relationships.csv` (when link type is ambiguous)

**Count:** ~10,000 in full database

**Schema Name:** `UnknownLink`

**Inherits From:** `Thing`

#### Properties

| Property | Type | Description | Example |
|----------|------|-------------|---------|
| `id` | identifier | Unique relationship ID | `icijol-unk-123-456` |
| `subject` | entity | Start entity (→Thing) | `icijol-12345` |
| `object` | entity | End entity (→Thing) | `icijol-67890` |
| `role` | string | Relationship description | `Connected to` |
| `status` | string | Relationship status | `Active` |
| `startDate` | date | Start date | `2010-01-01` |
| `endDate` | date | End date | `2020-12-31` |
| `publisher` | string | Data source | `Mossack Fonseca` |
| `sourceUrl` | url | ICIJ database URL | `https://offshoreleaks.icij.org/...` |

#### Mapped Relationship Types (15+ variants)

- connected to, related to
- associated with, linked to
- auditor of, consultant to
- authorized representative of
- power of attorney
- protector of
- assistant to

#### Example

```json
{
  "id": "icijol-unk-12345-67890",
  "schema": "UnknownLink",
  "properties": {
    "subject": ["icijol-12345"],
    "object": ["icijol-67890"],
    "role": ["Connected to"],
    "status": ["Active"],
    "publisher": ["Mossack Fonseca"]
  }
}
```

---

## Property Types

### String Properties

**Examples:** `name`, `address`, `legalForm`, `status`

**Format:** UTF-8 text

**Normalization:**
- Whitespace trimmed
- Multiple spaces collapsed
- Newlines removed

### Date Properties

**Examples:** `incorporationDate`, `startDate`, `endDate`

**Format:** ISO 8601 (YYYY-MM-DD)

**Supported Input Formats:**
1. DD-MMM-YYYY (e.g., "17-JAN-2001")
2. YYYY-MM-DD (ISO)
3. DD/MM/YYYY
4. YYYY (year only)
5. DD-MMM-YY
6. DD/MM/YY
7. MM/DD/YYYY

**Degradation:**
- Invalid date → Year only
- Unknown date → `null`

### Country Properties

**Examples:** `jurisdiction`, `country`

**Format:** ISO 3166-1 alpha-2 codes (lowercase)

**Examples:**
- `pa` - Panama
- `ky` - Cayman Islands
- `vg` - British Virgin Islands
- `ch` - Switzerland
- `gb` - United Kingdom

**Multi-valued:** Can contain multiple countries (semicolon-separated in source)

### Entity Reference Properties

**Examples:** `director`, `organization`, `owner`, `asset`

**Format:** Entity ID string

**Example:** `icijol-80230411`

**Usage:** References another entity by ID for graph traversal

### Topic Properties

**Example:** `topics`

**Format:** Controlled vocabulary

**Values:**
- `corp.offshore` - Offshore corporate entity

---

## Field Mappings

### CSV → FtM: Company Entity

| CSV Column | FtM Property | Transformation |
|------------|--------------|----------------|
| `node_id` | `id` | Prefix with `icijol-` |
| `name` | `name` | Normalize text |
| `former_name` | `previousName` | Normalize text |
| `incorporation_date` | `incorporationDate` | Parse date (7 formats) |
| `inactivation_date` | `dissolutionDate` | Parse date |
| `jurisdiction` | `jurisdiction` | Parse countries → ISO codes |
| `jurisdiction_description` | `country` | Parse countries → ISO codes |
| `service_provider` | `publisher` | Normalize text |
| `company_type` | `legalForm` | Normalize text |
| `status` | `status` | Normalize text |
| `address` | `address` | Normalize text |
| `valid_until` | - | Currently ignored |
| `ibcRUC` | `ibcRuc` | Normalize text |
| `country_codes` | `country` | Parse countries |
| `countries` | `country` | Parse countries |
| `sourceID` | `program` | Normalize text (leak source) |
| `struck_off_date` | `dissolutionDate` | Parse date |

### CSV → FtM: Directorship Relationship

| CSV Column | FtM Property | Transformation |
|------------|--------------|----------------|
| `start_id` | `director` | Prefix with `icijol-` |
| `end_id` | `organization` | Prefix with `icijol-` |
| `link` | `role` | Lookup in YAML → role name |
| `start_date` | `startDate` | Parse date |
| `end_date` | `endDate` | Parse date |
| `status` | `status` | Normalize text |

---

## Schema Evolution

### Schema Conflicts

When an entity is referenced with different schemas, the converter resolves conflicts:

#### Rule 1: Asset + Organization → Company

```
Initial: Entity A created as "Asset" (from relationships.csv)
Later: Entity A referenced as "Organization" (from nodes-entities.csv)
Result: Entity A upgraded to "Company"
```

**Rationale:** Company is a subtype that satisfies both Asset and Organization requirements.

#### Rule 2: LegalEntity → Organization

```
Initial: Entity B created as "LegalEntity" (from nodes-officers.csv)
Later: Entity B acts as director (requires Organization schema)
Result: Entity B upgraded to "Organization"
```

**Rationale:** Organizations can be directors, LegalEntities cannot.

### Schema Hierarchy

```
Thing (base)
├── LegalEntity
│   ├── Organization
│   │   └── Company
│   └── Person
├── Asset
│   └── Company (also inherits from Organization)
└── Address
```

---

## Examples

### Complete Company Example

```json
{
  "id": "icijol-80230411",
  "schema": "Company",
  "properties": {
    "name": ["PORTCULLIS TRUSTNET CHAMBERS"],
    "previousName": ["PORTCULLIS CHAMBERS LTD"],
    "icijId": ["80230411"],
    "incorporationDate": ["2001-01-17"],
    "dissolutionDate": ["2015-12-31"],
    "jurisdiction": ["ws"],
    "country": ["Samoa", "Panama"],
    "legalForm": ["International Business Company"],
    "address": ["P.O. Box 3342, Road Town"],
    "addressEntity": ["icijol-addr-12345"],
    "status": ["Inactive"],
    "publisher": ["Mossack Fonseca"],
    "program": ["Panama Papers"],
    "ibcRuc": ["123456-1-2020"],
    "topics": ["corp.offshore"],
    "sourceUrl": ["https://offshoreleaks.icij.org/nodes/80230411"]
  }
}
```

### Complete Directorship Example

```json
{
  "id": "icijol-dir-12345-80230411",
  "schema": "Directorship",
  "properties": {
    "director": ["icijol-12345"],
    "organization": ["icijol-80230411"],
    "role": ["Chief Executive Officer"],
    "startDate": ["2005-03-15"],
    "endDate": ["2015-12-31"],
    "status": ["Inactive"],
    "publisher": ["Mossack Fonseca"],
    "sourceUrl": ["https://offshoreleaks.icij.org/..."]
  }
}
```

---

## Query Patterns

### Using jq (Command Line)

#### Find All Companies in Panama

```bash
cat output.ijson | \
  jq -r 'select(.schema == "Company" and (.properties.jurisdiction[] == "pa"))'
```

#### Count Directorships by Role

```bash
cat output.ijson | \
  jq -r 'select(.schema == "Directorship") | .properties.role[0]' | \
  sort | uniq -c | sort -rn
```

#### Find Beneficial Owners

```bash
cat output.ijson | \
  jq -r 'select(.schema == "Ownership" and (.properties.role[] | contains("Beneficial")))'
```

### Using Python

#### Load All Entities

```python
import json

entities = {}
with open('output.ijson', 'r') as f:
    for line in f:
        entity = json.loads(line)
        entities[entity['id']] = entity
```

#### Find Network of Entity

```python
def find_relationships(entity_id, entities):
    related = []
    for entity in entities.values():
        if entity['schema'] in ['Directorship', 'Ownership', 'Representation']:
            props = entity['properties']
            # Check if entity_id is involved
            for prop in props.values():
                if isinstance(prop, list) and entity_id in prop:
                    related.append(entity)
    return related
```

#### Filter by Date Range

```python
from datetime import datetime

def entities_in_date_range(entities, start, end):
    result = []
    for entity in entities.values():
        if 'incorporationDate' in entity['properties']:
            date_str = entity['properties']['incorporationDate'][0]
            if date_str:
                date = datetime.fromisoformat(date_str)
                if start <= date <= end:
                    result.append(entity)
    return result
```

---

**Last Updated:** November 16, 2025
**Version:** 1.0
