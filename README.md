# n8n AI Automations

Small business automations built in n8n as part of the Applied AI Mastery Program (Edapt x IIT Madras Pravartak). Each folder holds one workflow with its exported JSON, a screenshot and a short write-up.

| # | Workflow | What it does |
|---|----------|--------------|
| 01 | [Sales lead routing](01-sales-lead-routing) | Form submission, routed by inquiry type, logged to Google Sheets, Gmail alert to the team |

More workflows will be added here as they are cleaned up and documented.

## Stack

n8n (self-hosted), Google Sheets, Gmail, n8n Form Trigger.

## Using a workflow

1. In n8n, create a new workflow, then use the menu and choose Import from file.
2. Pick the JSON from the workflow folder.
3. Reconnect your own Google credentials on the Sheets and Gmail nodes and point the Sheets nodes at your own spreadsheet.

Credentials and spreadsheet IDs are not included in the exports.
