# Fivetran Connector Automation Skill

This Claude Code skill automates the entire Fivetran connector development lifecycle - from concept to deployed connector in minutes.

## What Does This Skill Do?

The Fivetran Connector Automation Skill (`fivetran-connector.md`) is an AI-powered assistant that creates production-ready Fivetran connectors from any data source with minimal manual effort.

### Complete Workflow Automation

1. **Gathers Requirements**
   - Asks clarifying questions about your data source
   - Source type (REST API, Database, File-based, GraphQL)
   - Authentication details
   - API endpoints or connection strings
   - Destination information

2. **Creates Project Structure**
   ```
   connectors/{connector_name}/
   ├── connector.py
   ├── configuration.json
   ├── requirements.txt
   ├── README.md
   └── DEPLOYMENT.md
   ```

3. **Generates Production Code**
   - Schema definition with primary keys
   - Incremental sync logic
   - State management via checkpoints
   - Comprehensive error handling
   - Strategic logging (info, warning, severe)
   - Follows all Fivetran SDK best practices

4. **Tests Locally**
   - Runs `python connector.py`
   - Validates data in DuckDB warehouse
   - Verifies checkpoint state
   - Auto-retries on errors with intelligent fixes

5. **Deploys to Fivetran**
   - Encodes API credentials
   - Runs `fivetran deploy` command
   - Captures connection details
   - Provides dashboard URL

6. **Generates Documentation**
   - **README.md**: Features, schema, configuration, usage
   - **DEPLOYMENT.md**: Step-by-step deployment instructions
   - Destination-specific verification queries

7. **Provides Verification**
   - SQL queries for your destination (Snowflake, BigQuery, PostgreSQL)
   - Sample data queries
   - Metadata checks

## Supported Data Sources

- **REST APIs**: JSON/XML endpoints with pagination, authentication, rate limiting
- **SQL Databases**: PostgreSQL, MySQL, SQL Server, Oracle, etc.
- **File-based Sources**: CSV, JSON, Parquet from S3, FTP, or local storage
- **GraphQL APIs**: Query-based data fetching with cursor pagination

## How to Use

### Simple Usage

Just describe your data source to Claude Code:

```
"Create a Fivetran connector for the GitHub API to sync repository data"
```

or

```
"Build a connector to sync my PostgreSQL database to Snowflake"
```

The skill handles everything:
1. Asks for missing details (API keys, endpoints, credentials)
2. Generates all required files
3. Tests locally and shows results
4. Deploys to Fivetran (with your approval)
5. Provides queries to verify data in your destination

### What You'll Need

- Fivetran account with Connector SDK access
- Fivetran API credentials (Key + Secret)
- Destination configured in Fivetran
- Python 3.9+ installed locally
- Details about your data source (API endpoint, credentials, etc.)

## Real-World Examples

### Example 1: FDA Food Enforcement Connector

**Request**: "Build a Fivetran connector for the FDA Food Enforcement API"

**What the skill did**:
- Created connector directory: `connectors/fda_food_enforcement/`
- Generated `connector.py` (7.9 KB) with incremental sync
- Created configuration for FDA API endpoint
- Tested locally: 10 records synced successfully
- Deployed to Fivetran
- Generated complete documentation

**Time**: ~5 minutes from request to deployed connector

### Example 2: Open-Meteo Weather Forecast Connector

**Request**: "Create a connector for Open-Meteo weather API for Mill Valley, CA"

**What the skill did**:
- Asked for location coordinates
- Asked which weather variables to sync
- Generated connector with daily forecast logic
- Tested locally: 7 days of forecast data
- Deployed to Snowflake destination
- Provided Snowflake verification queries with temperature conversions

**Time**: ~5 minutes from request to deployed connector

## Key Features

### Zero Manual Coding
You don't write any code - the skill generates everything:
- Production-ready Python connector
- Configuration files
- Documentation
- Test validation

### Best Practices Built-in
Every generated connector follows Fivetran SDK standards:
- Direct operation calls (no yield statements)
- Checkpoint-based state management
- Proper error handling
- Strategic logging patterns
- Security best practices

### Intelligent Prompting
The skill asks only for information it needs:
- Uses smart defaults where possible
- Interactive follow-up questions
- Clear option selection
- Validates inputs

### Auto-Retry Logic
Fixes common errors automatically:
- Authentication issues
- API rate limiting
- Configuration problems
- Network errors

### Complete Documentation
Never write docs manually again:
- README with full feature description
- DEPLOYMENT guide with step-by-step instructions
- Verification queries for your specific destination
- Troubleshooting sections

### End-to-End Workflow
From idea to production in minutes:
```
Describe Source → Generate Code → Test Locally → Deploy → Verify
     (30s)          (1min)          (1min)       (1min)    (30s)
```

## Generated Code Quality

### Follows SDK Best Practices

```python
# Schema definition - only table name and primary key
def schema(configuration: dict):
    return [
        {"table": "table_name", "primary_key": ["key_field"]}
    ]

# Update function with proper state management
def update(configuration: dict, state: dict):
    # Retrieve last state
    last_sync = state.get("table_name", {}).get("last_sync_date")

    # Fetch data from source
    data = fetch_from_source(configuration, last_sync)

    # Direct operation calls - no yield
    for record in data:
        op.upsert("table_name", record)

    # Save checkpoint for next sync
    op.checkpoint(state={"table_name": {"last_sync_date": current_date}})
```

### Security Standards
- No hardcoded credentials
- Environment variables for sensitive data
- Sanitized logging (no secrets in logs)
- Secure API key handling

### Error Handling
```python
try:
    response = requests.get(url, params=params, timeout=30)
    if response.status_code != 200:
        log.severe(f"API error: {response.status_code}")
        return
    data = response.json()
except requests.exceptions.RequestException as e:
    log.severe(f"Network error: {str(e)}")
    raise
except json.JSONDecodeError as e:
    log.severe(f"JSON parse error: {str(e)}")
    raise
```

## Benefits

### For Individual Developers
- **Time Savings**: Hours → Minutes
- **Learning Tool**: See best practices in action
- **No SDK Memorization**: Generate correct patterns automatically
- **Quick Prototyping**: Test ideas rapidly

### For Teams
- **Standardization**: Consistent connector quality
- **Knowledge Sharing**: Codified best practices
- **Lower Barrier**: Non-experts can contribute
- **Faster Onboarding**: New team members productive immediately

### For Organizations
- **Faster Data Integration**: New sources online quickly
- **Reduced Errors**: Automated testing catches issues
- **Better Maintenance**: Clear documentation for all connectors
- **Scalability**: Easy to create many connectors

## Technical Details

### Connector Structure

Generated connectors follow this structure:

```python
from fivetran_connector_sdk import Connector, Logging as log, Operations as op
import json
import requests

def schema(configuration: dict):
    # Define tables and primary keys
    return [...]

def update(configuration: dict, state: dict):
    # Main sync logic
    # 1. Get last state
    # 2. Fetch new data
    # 3. Process records
    # 4. Upsert data
    # 5. Save checkpoint
    pass

connector = Connector(update=update, schema=schema)

if __name__ == "__main__":
    with open("configuration.json", 'r') as f:
        configuration = json.load(f)
    connector.debug(configuration=configuration)
```

### Testing Approach

1. **Local Validation**: DuckDB warehouse for quick testing
2. **Data Verification**: Count and sample checks
3. **State Validation**: Checkpoint persistence
4. **Error Scenarios**: Network failures, API errors
5. **Incremental Logic**: Multiple sync runs

### Deployment Process

1. Encode Fivetran API credentials (base64)
2. Package connector files
3. Upload to Fivetran platform
4. Create connection with configuration
5. Return dashboard URL

### Naming Conventions

**Important**: The skill correctly maps Fivetran concepts to destinations:
- `destination_name` → Database name in Snowflake/BigQuery
- `connection_name` → Schema name in destination
- Table path: `database.schema.table_name`

Example:
```bash
fivetran deploy \
  --destination temperature_forecast \  # Database
  --connection weather_mill_valley      # Schema
```

Results in: `temperature_forecast.weather_mill_valley.daily_forecast`

## Skill Location

```
.claude/skills/fivetran-connector.md
```

## Extending the Skill

To improve or customize:

1. Edit `fivetran-connector.md`
2. Add new source type templates
3. Enhance error recovery logic
4. Add destination-specific features
5. Improve documentation generation

## Resources

- **Fivetran Connector SDK**: https://fivetran.com/docs/connector-sdk
- **Claude Code**: https://docs.claude.com/claude-code
- **Example Connectors**: See `../../connectors/` directory

## License

This skill is provided as part of the Fivetran Connector SDK ecosystem.

---

**Built with Claude Code** - Automating data integration, one connector at a time.
