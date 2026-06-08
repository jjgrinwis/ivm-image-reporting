# IVM Image Reporting

Notebook-based Akamai Image and Video Manager reporting workflow.

This project uses Akamai EdgeGrid authentication to call the delivery IVM image policy stats endpoint and render a Matplotlib gauge that highlights bytes saved and reduction percentage.

## What This Includes

- EdgeGrid authentication from local .edgerc using the gss section
- Reporting API request to /reporting-api/v2/reports/delivery/ivm/image-policy-stats/data
- Time-range-based query support (for example LAST_1_WEEK)
- Optional accountSwitchKey support via environment variable
- Matplotlib visualization of optimization impact

## Project Files

- ivm_image_reporting.ipynb: main notebook with auth, request, and plotting cells
- pyproject.toml: dependencies and project metadata

## Requirements

- Python 3.14+ (as currently declared in pyproject.toml)
- uv (recommended) or another Python environment manager
- Akamai API credentials in your local .edgerc file

## Setup

1. Clone the repository and enter the folder.

2. Install dependencies with uv:

   uv sync

3. Start Jupyter Lab:

   uv run jupyter lab

## Credentials and Secrets

### EdgeGrid credentials

The notebook reads credentials from:

- File: ~/.edgerc
- Section: <user your own>

Your section in ~/.edgerc should include the usual EdgeGrid values (host, client_token, client_secret, access_token).

### Optional account switch key

The notebook only sends accountSwitchKey when the environment variable is set:

- Variable name: AKAMAI_ACCOUNT_SWITCH_KEY

Set it in your shell if needed:

    export AKAMAI_ACCOUNT_SWITCH_KEY="F-AC-XXXXXX:1-YYYYYY"

If this variable is not set, the request runs without accountSwitchKey.

## How To Run the Notebook

Open ivm_image_reporting.ipynb and run cells in order:

1. Authentication cell
2. Request cell
3. Plot cell

The request cell currently uses:

- Endpoint: /reporting-api/v2/reports/delivery/ivm/image-policy-stats/data
- Query parameter: timeRange
- Default timeRange value: LAST_1_WEEK

Available predefined timeRange options:

- LAST_1_DAY
- LAST_1_WEEK
- LAST_30_DAYS
- LAST_90_DAYS

## Troubleshooting

- Missing .edgerc: confirm ~/.edgerc exists and includes the gss section.
- Authentication failures: verify host/token values in .edgerc.
- 4xx/5xx from API: verify permissions, endpoint access, and account switch key (if used).
- Empty or unexpected chart output: print and inspect response payload keys from the request cell before plotting.

## Notes

- Avoid committing credentials or account switch keys into notebook cells.
- Keep secret values in .edgerc and environment variables only.
