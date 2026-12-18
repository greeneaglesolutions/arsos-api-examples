# Curtailment Planner Example

This directory contains example scripts in four programming languages (Python, PHP, JavaScript, and .NET/C#) that demonstrate how to interact with ARSOS Curtailment planner API

1. Load configuration from a JSON file
2. Create an API client with authentication
3. Login to the ARSOS API
4. Set authorization tokens for subsequent API calls
5. Import curtailment schedules from CSV files
6. Fetch site information from the API
7. Retrieve curtailment schedules from the API using site IDs

## Structure

```
├── python/
│   ├── main.py
│   └── requirements.txt
├── php/
│   └── main.php
├── javascript/
│   ├── main.js
│   └── package.json
├── dotnet/
│   ├── Program.cs
│   └── CurtailmentPlanner.csproj
├── config.template.json
├── curtailment-template.csv
├── swagger-curtailments.yaml
└── README.md
```

## Configuration

All scripts expect a `config.json` file with the following structure:

```json
{
  "api": {
    "baseUrl": "https://your-api-url.com"
  },
  "auth": {
    "user": "your_username",
    "password": "your_password"
  }
}
```

## CSV Format for Curtailment Import

The scripts expect a CSV file separated by semicolons (`;`) with the following columns:

```csv
site;startsAt (yyyy/mm/dd hh:mm);endAt (yyyy/mm/dd hh:mm);power (mw);motive
SITE001;2024/01/15 10:00;2024/01/15 12:00;25.5;0
SITE002;2024/01/16 14:00;2024/01/16 16:00;15.0;
```

Dates are in the local time of the site.

The `motive` column is optional:

- The header must be `motive` (case-insensitive). A column with any other header is ignored.
- The value must be a whole number equal to or greater than 0. `0` is a valid motive.
- Leave the cell empty, or omit the column, when a schedule has no motive. Files with only the first four columns are still valid.
- A row with any other value is rejected with error code `11` (`MotiveInvalidFormat`). The remaining rows are imported.

## Usage

### Python

1. Install dependencies:
   ```bash
   cd python
   pip install -r requirements.txt
   ```

2. Run the script:
   ```bash
   python main.py [config_path] [csv_file_path]
   ```

### PHP

1. Ensure PHP and cURL extension are installed
2. Run the script:
   ```bash
   php main.php [config_path] [csv_file_path]
   ```

### JavaScript (Node.js)

1. Ensure Node.js is installed
2. Run the script:
   ```bash
   node main.js [config_path] [csv_file_path]
   ```

### .NET (C#)

1. Ensure .NET 8.0 SDK is installed
2. Run the script:
   ```bash
   cd dotnet
   dotnet run -- [config_path] [csv_file_path]
   ```

## Command Line Arguments

- **config_path** (optional): Path to the configuration JSON file (default: `config.json`)
- **csv_file_path** (optional): Path to the CSV file for curtailment import (default: `curtailment-template.csv`)

## Features

- **ApiClient**: Handles HTTP requests with automatic authorization header injection
- **ConfigLoader**: Loads and validates JSON configuration files
- **Login**: Authenticates with the ARSOS API using `/Auth` endpoint
- **Token Management**: Automatically sets authorization tokens for subsequent requests
- **File Upload**: Supports CSV file upload for curtailment import
- **Site Discovery**: Fetches available sites from the API
- **Schedule Retrieval**: Fetches curtailment schedules from the API using site IDs

## API Endpoints

- `POST /Auth`: Login endpoint that returns a token
- `POST /curtailment/csv`: Import curtailment schedules from CSV file
- `GET /asset/site`: Retrieve list of available sites
- `POST /curtailment/by-site`: Retrieve curtailment schedules by site

### Site Information Response Format

```json
[
  {
    "id": "site_internal_id",
    "name": "Site Display Name"
  }
]
```

### Import Response Format

Response for the CSV above plus a third row, for `SITE003`, with the invalid motive `REE`:

```json
{
  "errors": [
    {
      "row": 3,
      "site": "SITE003",
      "errorCode": 11
    }
  ],
  "schedules": [
    {
      "row": 1,
      "id": "schedule_id",
      "site": "SITE001",
      "sitePath": "site_internal_id",
      "startsAt": "2024/01/15 10:00",
      "endsAt": "2024/01/15 12:00",
      "timeZone": "GMT +01:00",
      "power": 25.5,
      "timeLeft": 86400,
      "motive": 0
    },
    {
      "row": 2,
      "id": "another_schedule_id",
      "site": "SITE002",
      "sitePath": "another_site_internal_id",
      "startsAt": "2024/01/16 14:00",
      "endsAt": "2024/01/16 16:00",
      "timeZone": "GMT +01:00",
      "power": 15.0,
      "timeLeft": 187200,
      "motive": null
    }
  ]
}
```

`startsAt` and `endsAt` are in the local time of the site (`yyyy/mm/dd hh:mm`), and `timeZone` is its UTC offset at `startsAt`. `timeLeft` is the number of seconds until `startsAt`. `motive` is `null` when the schedule has none. See `swagger-curtailments.yaml` for the full list of error codes.

### Schedule Retrieval Payload

```json
{
  "pageSize": 50,
  "expanded": [],
  "sites": ["site_id_1", "site_id_2"]
}
```

## Workflow

The scripts follow this workflow:

1. **Configuration Loading**: Load API configuration from JSON file
2. **Authentication**: Login to the ARSOS API and obtain authorization token
3. **CSV Import**: Upload curtailment schedules from CSV file
4. **Site Discovery**: Fetch available sites from `/asset/site` endpoint
5. **Schedule Retrieval**: Use site IDs to retrieve curtailment schedules

## Error Handling

The scripts include comprehensive error handling for:
- Missing configuration files
- Invalid JSON configuration
- File upload errors
- API authentication failures
- Network connectivity issues
- Site fetching failures

## Example Output

```
Configuration loaded:
{
  "api": {
    "baseUrl": "https://api.example.com"
  },
  "auth": {
    "user": "your_username",
    "password": "your_password"
  }
}
Successfully logged in and set authorization token

Importing curtailments from: curtailment-template.csv
Curtailment import completed:
Errors: 0
Schedules imported: 3

Fetching site information...
Found 5 sites:
  - Solar Farm Alpha (ID: SITE001)
  - Wind Farm Beta (ID: SITE002)
  - Hydro Plant Gamma (ID: SITE003)
  - Solar Farm Delta (ID: SITE004)
  - Wind Farm Epsilon (ID: SITE005)

Retrieving curtailment schedules...
Curtailment schedules retrieved:
{
  "schedules": [...],
  "total": 3,
  "page": 1
}
``` 