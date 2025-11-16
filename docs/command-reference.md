# OffshoreLeaks Command Reference

Complete command reference with practical usage examples for the ICIJ OffshoreLeaks data converter.

---

## Table of Contents

1. [Installation](#installation)
2. [Data Acquisition](#data-acquisition)
3. [Data Conversion](#data-conversion)
4. [Data Validation](#data-validation)
5. [Integration](#integration)
6. [Development](#development)
7. [Troubleshooting](#troubleshooting)

---

## Installation

### Install Python Dependencies

```bash
pip install -r requirements.txt
```

**Expected Output:**
```
Collecting followthemoney
  Downloading followthemoney-1.33.4-py3-none-any.whl
Collecting datapatch
  Downloading datapatch-1.1.6-py3-none-any.whl
...
Successfully installed followthemoney-1.33.4 datapatch-1.1.6 normality-2.4.0 click-8.1.3
```

### Install with Virtual Environment

```bash
# Create virtual environment
python3 -m venv venv

# Activate (Linux/Mac)
source venv/bin/activate

# Activate (Windows)
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Verify Installation

```bash
# Check Python version
python --version
# Output: Python 3.10.x or higher

# Test import
python -c "from followthemoney import model; print('FollowTheMoney installed successfully')"
# Output: FollowTheMoney installed successfully
```

---

## Data Acquisition

### Download Full ICIJ Database

#### Using Makefile

```bash
make data/full-oldb.zip
```

**What it does:**
- Downloads the latest full ICIJ Offshore Leaks database
- Saves to `data/full-oldb.zip`
- File size: ~1.5 GB (compressed)

#### Manual Download

```bash
# Create data directory
mkdir -p data

# Download full database (December 2021 version)
wget https://offshoreleaks-data.icij.org/offshoreleaks/csv/full-oldb-20211202.zip \
  -O data/full-oldb.zip
```

**Alternative with curl:**

```bash
curl -o data/full-oldb.zip \
  https://offshoreleaks-data.icij.org/offshoreleaks/csv/full-oldb-20211202.zip
```

### Download Specific Leaks

#### Panama Papers

```bash
wget https://offshoreleaks-data.icij.org/offshoreleaks/csv/csv_panama_papers.2022-09-28.zip \
  -O data/panama_papers.zip
```

**Size:** ~700 MB
**Entities:** ~500,000 offshore companies
**Source:** Mossack Fonseca leak (2016)

#### Paradise Papers

```bash
wget https://offshoreleaks-data.icij.org/offshoreleaks/csv/csv_paradise_papers.2022-09-28.zip \
  -O data/paradise_papers.zip
```

**Size:** ~900 MB
**Entities:** ~600,000 offshore entities
**Source:** Appleby leak (2017)

#### Bahamas Leaks

```bash
wget https://offshoreleaks-data.icij.org/offshoreleaks/csv/csv_bahamas_leaks.2022-09-28.zip \
  -O data/bahamas_leaks.zip
```

**Size:** ~150 MB
**Entities:** ~100,000 Bahamas companies
**Source:** Bahamas corporate registry (2016)

#### Offshore Leaks

```bash
wget https://offshoreleaks-data.icij.org/offshoreleaks/csv/csv_offshore_leaks.2022-09-28.zip \
  -O data/offshore_leaks.zip
```

**Size:** ~200 MB
**Entities:** ~120,000 offshore entities
**Source:** Original offshore investigation (2013)

### Verify Downloaded Data

```bash
# Check file size
ls -lh data/*.zip

# Verify ZIP integrity
unzip -t data/full-oldb.zip

# List CSV files in ZIP
unzip -l data/full-oldb.zip
```

**Expected ZIP Contents:**
```
  Length      Date    Time    Name
---------  ---------- -----   ----
 50000000  2021-12-02 14:30   nodes-entities.csv
 80000000  2021-12-02 14:30   nodes-officers.csv
 20000000  2021-12-02 14:30   nodes-intermediaries.csv
 10000000  2021-12-02 14:30   nodes-others.csv
  5000000  2021-12-02 14:30   nodes-addresses.csv
150000000  2021-12-02 14:30   relationships.csv
```

---

## Data Conversion

### Basic Conversion

#### Convert Full Database

```bash
python oldb_to_ftm.py data/full-oldb.zip data/full-oldb.ijson
```

**What it does:**
1. Reads 6 CSV files from ZIP archive
2. Converts to FollowTheMoney entities
3. Merges duplicate entities
4. Outputs line-delimited JSON

**Expected Runtime:** 10-15 minutes (full database)
**Output Size:** ~3 GB (uncompressed JSON)

**Example Output:**
```
INFO:root:Processing nodes-entities.csv...
INFO:root:Created 500000 Company entities
INFO:root:Processing nodes-officers.csv...
INFO:root:Created 300000 LegalEntity entities
INFO:root:Processing relationships.csv...
INFO:root:Created 1000000 relationships
INFO:root:Total entities: 1850000
```

#### Using Makefile

```bash
make full
```

**Equivalent to:**
```bash
make data/full-oldb.zip  # Download if not exists
python oldb_to_ftm.py data/full-oldb.zip data/full-oldb.ijson
```

### Convert Specific Leaks

#### Panama Papers

```bash
python oldb_to_ftm.py data/panama_papers.zip data/panama_papers.ijson
```

**Runtime:** ~5 minutes
**Output Size:** ~1.2 GB

#### Paradise Papers

```bash
python oldb_to_ftm.py data/paradise_papers.zip data/paradise_papers.ijson
```

**Runtime:** ~6 minutes
**Output Size:** ~1.5 GB

#### Bahamas Leaks

```bash
python oldb_to_ftm.py data/bahamas_leaks.zip data/bahamas_leaks.ijson
```

**Runtime:** ~2 minutes
**Output Size:** ~300 MB

### Advanced Conversion Options

#### With Logging

```bash
# Enable debug logging
python oldb_to_ftm.py data/full-oldb.zip data/output.ijson 2>&1 | tee conversion.log

# Filter warnings only
python oldb_to_ftm.py data/full-oldb.zip data/output.ijson 2>&1 | grep WARNING
```

#### Process in Background

```bash
# Run in background
nohup python oldb_to_ftm.py data/full-oldb.zip data/output.ijson > conversion.log 2>&1 &

# Check progress
tail -f conversion.log

# Find process ID
ps aux | grep oldb_to_ftm
```

#### With Resource Limits

```bash
# Limit memory to 8 GB
ulimit -v 8388608  # 8 GB in KB
python oldb_to_ftm.py data/full-oldb.zip data/output.ijson

# Limit CPU time to 30 minutes
timeout 30m python oldb_to_ftm.py data/full-oldb.zip data/output.ijson
```

---

## Data Validation

### Count Entities

```bash
# Total entity count
wc -l data/full-oldb.ijson
```

**Expected Output:**
```
1850000 data/full-oldb.ijson
```

### View Sample Entities

#### First Entity

```bash
head -n 1 data/full-oldb.ijson | jq .
```

**Example Output:**
```json
{
  "id": "icijol-80230411",
  "schema": "Company",
  "properties": {
    "name": ["PORTCULLIS TRUSTNET CHAMBERS"],
    "incorporationDate": ["2001-01-17"],
    "jurisdiction": ["cy"],
    "legalForm": ["International Business Company"],
    "topics": ["corp.offshore"],
    "publisher": ["Mossack Fonseca"],
    "sourceUrl": ["https://offshoreleaks.icij.org/nodes/80230411"]
  }
}
```

#### Random Sample

```bash
# 10 random entities
shuf -n 10 data/full-oldb.ijson | jq .
```

#### Specific Entity by ID

```bash
grep '"icijol-80230411"' data/full-oldb.ijson | jq .
```

### Count by Entity Type

```bash
cat data/full-oldb.ijson | jq -r '.schema' | sort | uniq -c | sort -rn
```

**Example Output:**
```
 850000 Company
 500000 LegalEntity
 300000 Directorship
 120000 Ownership
  50000 Address
  20000 Representation
  10000 UnknownLink
```

### Validate Entity Properties

#### Companies with Incorporation Dates

```bash
cat data/full-oldb.ijson | \
  jq -r 'select(.schema == "Company") | .properties.incorporationDate[0]' | \
  grep -v null | wc -l
```

#### Entities by Country

```bash
cat data/full-oldb.ijson | \
  jq -r '.properties.jurisdiction[]?' | \
  sort | uniq -c | sort -rn | head -20
```

**Example Output:**
```
 150000 pa  # Panama
 120000 bvi # British Virgin Islands
  80000 ky  # Cayman Islands
  50000 bs  # Bahamas
  30000 ch  # Switzerland
```

#### Directorships by Role

```bash
cat data/full-oldb.ijson | \
  jq -r 'select(.schema == "Directorship") | .properties.role[0]' | \
  sort | uniq -c | sort -rn | head -10
```

**Example Output:**
```
 80000 Director
 30000 Shareholder
 20000 Beneficial Owner
 15000 Secretary
 10000 President
```

### Validate JSON Syntax

```bash
# Validate all entities
cat data/full-oldb.ijson | while read line; do
  echo "$line" | jq empty || echo "Invalid JSON on line $LINENO"
done

# Quick validation (first 1000 entities)
head -n 1000 data/full-oldb.ijson | jq -s . > /dev/null && echo "Valid JSON"
```

### Check for Errors

```bash
# Find entities with missing names
cat data/full-oldb.ijson | jq -r 'select(.properties.name == null or .properties.name == []) | .id'

# Find relationships with missing dates
cat data/full-oldb.ijson | \
  jq -r 'select(.schema == "Directorship") | select(.properties.startDate == null) | .id' | \
  wc -l
```

---

## Integration

### Load into Aleph

#### Using Aleph CLI

```bash
# Install Aleph CLI
pip install alephclient

# Configure Aleph instance
export ALEPH_HOST=https://aleph.occrp.org
export ALEPH_API_KEY=your_api_key_here

# Create dataset
aleph write-entities -i data/full-oldb.ijson -d offshoreleaks_full

# Update existing dataset
aleph write-entities -i data/panama_papers.ijson -d panama_papers_2024 --update
```

**Expected Output:**
```
Writing entities to dataset 'offshoreleaks_full'...
Progress: 100000/1850000 entities (5.4%)
Progress: 200000/1850000 entities (10.8%)
...
Completed: 1850000 entities written
```

#### Bulk Upload

```bash
# Split into smaller chunks (100k entities each)
split -l 100000 data/full-oldb.ijson data/chunks/chunk-

# Upload chunks sequentially
for chunk in data/chunks/chunk-*; do
  aleph write-entities -i "$chunk" -d offshoreleaks_full
done
```

### Export to Other Formats

#### Convert to CSV

```bash
# Extract companies to CSV
cat data/full-oldb.ijson | \
  jq -r 'select(.schema == "Company") |
         [.id, .properties.name[0], .properties.jurisdiction[0], .properties.incorporationDate[0]] |
         @csv' > companies.csv
```

#### Convert to SQLite

```bash
# Using ftm CLI tool
pip install followthemoney-util

ftm store write -d data/full-oldb.ijson

# Query with SQL
sqlite3 followthemoney.db "SELECT COUNT(*) FROM entity WHERE schema='Company'"
```

#### Convert to Neo4j

```bash
# Export for Neo4j import
cat data/full-oldb.ijson | \
  jq -r 'select(.schema == "Company") |
         [.id, .properties.name[0]] |
         @csv' > neo4j/nodes.csv

cat data/full-oldb.ijson | \
  jq -r 'select(.schema == "Directorship") |
         [.properties.director[0], .properties.organization[0], .properties.role[0]] |
         @csv' > neo4j/relationships.csv
```

### API Integration

#### Python Example

```python
import json

# Load entities
entities = {}
with open('data/full-oldb.ijson', 'r') as f:
    for line in f:
        entity = json.loads(line)
        entities[entity['id']] = entity

# Query by ID
company = entities.get('icijol-80230411')
print(f"Company: {company['properties']['name'][0]}")

# Filter by schema
companies = [e for e in entities.values() if e['schema'] == 'Company']
print(f"Total companies: {len(companies)}")
```

#### JavaScript Example

```javascript
const fs = require('fs');
const readline = require('readline');

// Stream large file
const rl = readline.createInterface({
  input: fs.createReadStream('data/full-oldb.ijson'),
  crlfDelay: Infinity
});

let count = 0;
rl.on('line', (line) => {
  const entity = JSON.parse(line);
  if (entity.schema === 'Company') {
    count++;
  }
});

rl.on('close', () => {
  console.log(`Total companies: ${count}`);
});
```

---

## Development

### Modify Configuration

#### Add New Relationship Type

```bash
# Edit configuration
nano oldb.yml
```

**Add to relationships section:**

```yaml
relationships:
  match:
    "Chief Technology Officer": {schema: Directorship, value: CTO}
  contains:
    "Tech Lead": Directorship
```

**Test changes:**

```bash
# Re-run conversion
python oldb_to_ftm.py data/test.zip data/test.ijson

# Check logs for unmapped relationships
python oldb_to_ftm.py data/test.zip data/test.ijson 2>&1 | grep "not found in lookup"
```

#### Add Country Normalization

```yaml
countries:
  match:
    "BVI": British Virgin Islands
    "Caymans": Cayman Islands
```

#### Add Date Correction

```yaml
dates:
  match:
    "32/01/2020": "2020-01"  # Invalid day → year-month
    "00/00/2020": "2020"     # Invalid date → year only
```

### Create Test Data

```bash
# Extract first 1000 rows from each CSV
mkdir -p data/test

# Create test ZIP
python << 'EOF'
import zipfile
import csv
from io import StringIO

# Read sample data
with zipfile.ZipFile('data/full-oldb.zip', 'r') as source:
    with zipfile.ZipFile('data/test.zip', 'w') as target:
        for filename in source.namelist():
            with source.open(filename) as f:
                # Read first 1000 rows
                lines = f.read().decode('utf-8').split('\n')[:1001]
                target.writestr(filename, '\n'.join(lines))

print("Created data/test.zip with 1000 rows per file")
EOF
```

**Test conversion:**

```bash
python oldb_to_ftm.py data/test.zip data/test.ijson
wc -l data/test.ijson
```

### Debug Mode

```bash
# Enable Python debug output
python -m pdb oldb_to_ftm.py data/test.zip data/test.ijson

# Set breakpoint in code
# Add to oldb_to_ftm.py:
import pdb; pdb.set_trace()
```

### Profile Performance

```bash
# Time execution
time python oldb_to_ftm.py data/full-oldb.zip data/output.ijson

# Profile with cProfile
python -m cProfile -o profile.stats oldb_to_ftm.py data/test.zip data/test.ijson

# View profile
python << EOF
import pstats
p = pstats.Stats('profile.stats')
p.sort_stats('cumulative').print_stats(20)
EOF
```

### Monitor Resource Usage

```bash
# Memory usage
/usr/bin/time -v python oldb_to_ftm.py data/full-oldb.zip data/output.ijson

# Watch memory in real-time
watch -n 1 'ps aux | grep oldb_to_ftm | grep -v grep'
```

---

## Troubleshooting

### Common Issues

#### Issue: "File not found" Error

```bash
# Error
FileNotFoundError: [Errno 2] No such file or directory: 'data/full-oldb.zip'

# Solution
mkdir -p data
wget https://offshoreleaks-data.icij.org/offshoreleaks/csv/full-oldb-20211202.zip \
  -O data/full-oldb.zip
```

#### Issue: Memory Error

```bash
# Error
MemoryError: Unable to allocate array

# Solution: Increase swap space or use a machine with more RAM
# Check available memory
free -h

# Add swap space (Linux)
sudo fallocate -l 8G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

#### Issue: YAML Syntax Error

```bash
# Error
yaml.scanner.ScannerError: mapping values are not allowed here

# Solution: Validate YAML syntax
python -c "import yaml; yaml.safe_load(open('oldb.yml'))"

# Or use online validator: https://www.yamllint.com/
```

#### Issue: Slow Processing

```bash
# Problem: Conversion taking too long

# Solution 1: Check disk I/O
iostat -x 5

# Solution 2: Use SSD instead of HDD
mv data /mnt/ssd/data

# Solution 3: Process in chunks
# Split ZIP into smaller files first
```

#### Issue: Invalid JSON Output

```bash
# Check for invalid JSON
cat data/output.ijson | jq . > /dev/null

# Find problematic line
cat data/output.ijson | jq -c . > /dev/null 2>&1 || echo "Line $?: Invalid JSON"
```

### Get Help

#### Check Logs

```bash
# Run with verbose logging
python oldb_to_ftm.py data/test.zip data/test.ijson 2>&1 | tee conversion.log

# Filter errors
grep ERROR conversion.log

# Filter warnings
grep WARNING conversion.log
```

#### Inspect Entity

```bash
# View specific entity
grep '"icijol-12345"' data/output.ijson | jq .

# View all properties
grep '"icijol-12345"' data/output.ijson | jq '.properties'
```

#### Compare with Original CSV

```bash
# Extract CSV from ZIP
unzip -p data/full-oldb.zip nodes-entities.csv | head -n 2

# Compare with converted entity
grep '"icijol-80230411"' data/output.ijson | jq .
```

### Report Issues

```bash
# Create issue report
cat > issue_report.md << 'EOF'
# Issue Report

**Date:** $(date)
**Input:** data/full-oldb.zip
**Output:** data/output.ijson
**Command:** python oldb_to_ftm.py data/full-oldb.zip data/output.ijson

## Error Message
[paste error here]

## Environment
- Python version: $(python --version)
- OS: $(uname -a)
- Memory: $(free -h | grep Mem)

## Logs
[paste relevant logs]
EOF
```

---

## Quick Reference

### Essential Commands

```bash
# Install
pip install -r requirements.txt

# Download
make data/full-oldb.zip

# Convert
make full

# Validate
cat data/full-oldb.ijson | jq -r '.schema' | sort | uniq -c
```

### File Locations

| File | Purpose |
|------|---------|
| `oldb_to_ftm.py` | Main converter script |
| `oldb.yml` | Configuration (relationships, dates, countries) |
| `data/full-oldb.zip` | Input data (ICIJ CSV files) |
| `data/full-oldb.ijson` | Output data (FtM entities) |
| `requirements.txt` | Python dependencies |

### Data Sources

| Leak | URL |
|------|-----|
| Full Database | https://offshoreleaks-data.icij.org/offshoreleaks/csv/full-oldb-20211202.zip |
| Panama Papers | https://public.data.occrp.org/datasets/icij/panama_papers.ijson |
| Paradise Papers | https://public.data.occrp.org/datasets/icij/paradise_papers.ijson |
| Bahamas Leaks | https://public.data.occrp.org/datasets/icij/bahamas_leaks.ijson |

### Support

- **Documentation:** `/docs/index.md`
- **GitHub Issues:** https://github.com/alephdata/offshoreleaks/issues
- **ICIJ Data:** https://offshoreleaks.icij.org/
- **FollowTheMoney Docs:** https://followthemoney.readthedocs.io/

---

**Last Updated:** November 16, 2025
**Version:** 1.0
