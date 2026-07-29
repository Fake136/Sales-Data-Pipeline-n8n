# 📊 Sales Data Pipeline — n8n Automation

An end-to-end data pipeline built in [n8n](https://n8n.io) that fetches sales data from an API, transforms and validates it, branches into parallel processing paths, and generates a downloadable CSV report — all triggered from a single execution.

![n8n](https://img.shields.io/badge/n8n-automation-EA4B71?style=flat-square)
![Status](https://img.shields.io/badge/status-working-brightgreen?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

## Overview

This workflow simulates a real business scenario: multiple departments (Operations, Finance, Management) each need a different view of the same sales data. Instead of fetching that data three separate times, the pipeline calls the source **once**, then branches to produce three tailored outputs from a single, consistent snapshot.

**What it does, step by step:**

1. **Fetch** 50 sales orders from a REST API, authenticated via HTTP header (not query string)
2. **Split** the response array into individual order items
3. **Transform** each order, calculating `order_total = quantity × unit_price`
4. **Branch A — Operations:** aggregate all orders and push them to a processing endpoint
5. **Branch B — Finance:** filter for `status == "delivered"`, summarize totals/counts/averages by region, and push the analysis for validation
6. **Branch C — Management:** take the regional summary, add report metadata, convert it to a CSV file, and upload the finished report

## Architecture

```
                                   ┌─→ Aggregate (Orders) ─→ POST /process-orders
                                   │
Manual Trigger → GET /sales-data → Split Out → Set (calc totals) ─┤
                                   │
                                   └─→ IF (status = delivered) ─→ Summarize (by region) → Rename Keys ─┬─→ Aggregate (Regions) ─→ POST /validate-analysis
                                                                                                         │
                                                                                                         └─→ Set (report metadata) → Convert to CSV → POST /send-report
```

## Skills demonstrated

| Area | Details |
|---|---|
| **Authentication** | Header-based auth (`X-Header` + credential), not query-string params |
| **Data transformation** | `Split Out`, `Set`/`Edit Fields`, calculated fields via expressions |
| **Branching logic** | A single data source feeding three independent, parallel output paths |
| **Conditional filtering** | `IF` node filtering by field value |
| **Aggregation & reporting** | `Aggregate`, `Summarize` (sum/count/average grouped by field), `Rename Keys` |
| **Binary data handling** | `Convert to File` (JSON → CSV) and file upload via HTTP Request |
| **Expressions** | Dynamic values, node-to-node references, date formatting |

## Setup

1. Import `sales-data-pipeline.json` into your n8n instance (**Workflows → Import from File**)
2. Create a **Header Auth** credential and attach it to the four HTTP Request nodes (`GetSalesData`, `SendOrders`, `SendAnalysis`, `SendReport`)
3. Replace every `YOUR_ASSESSMENT_ID` placeholder with your own identifier header value
4. Point the URLs at your own API endpoints (this version targets a training/sandbox API — swap in your real sales data source)
5. Run the workflow manually via the `TriggerManual` node, or swap it for a Schedule/Webhook trigger for production use

## Notes

- Built and tested on a self-hosted n8n instance (Community Edition)
- Original version of this pipeline was built as part of a structured n8n training course; node names and structure follow a consistent `PascalCase` convention for readability and maintainability
- Sensitive values (API credentials, personal identifiers) have been stripped from the exported JSON — see `YOUR_ASSESSMENT_ID` placeholders

## Possible extensions

- Slack/Discord notification when the pipeline completes
- Email the CSV report to stakeholders automatically
- Alert on regional anomalies (e.g. unusually low order volume)
- Replace the Manual Trigger with a Schedule Trigger for daily/weekly automated runs
