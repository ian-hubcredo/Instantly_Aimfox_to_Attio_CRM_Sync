# Instantly to Attio

## Overview

This workflow connects Instantly email campaigns and Aimfox LinkedIn outreach to the Attio CRM. When a webhook event is received, it creates a company record in Attio and then creates a person record linked to that company. It also includes a query endpoint to look up existing records by email. This provides a basic CRM sync pipeline so that outreach contacts are automatically tracked in Attio without manual data entry.

## How It Works

```
Instantly Webhook (POST) -> Create Company in Attio -> Create Person Record (linked to company)
```

```
Aimfox Webhook (POST) -> (To be connected)
```

### Workflow Diagram

```mermaid
flowchart TD
    A["Instantly Webhook\n(POST)"] --> B["Attio API\nCreate Company"]
    B --> C["Attio API\nCreate Person Record"]

    D["Aimfox Webhook\n(POST)"] --> E["(To be connected)"]

    F["Query Record\nby Email"] --> G["(Lookup endpoint)"]

    style A fill:#1B3A4B,color:#fff
    style B fill:#2C5F7C,color:#fff
    style C fill:#3D5A80,color:#fff
    style D fill:#1B3A4B,color:#fff
```

## Integrations

- **Instantly** - Email campaign webhook trigger
- **Aimfox** - LinkedIn campaign webhook trigger
- **Attio** - CRM company and person record creation

## Setup

1. Import `instantly_to_attio.json` into your n8n instance.
2. Update the Attio API bearer token in the HTTP Request nodes.
3. Customize the company and person record fields to match your Attio schema.
4. Register the webhook URLs in your Instantly and Aimfox campaign settings.
5. Activate the workflow.
