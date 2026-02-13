# Setup Guide

## 1) Prerequisites

- Node.js + n8n installed
- FFmpeg installed and available in PATH
- Google Cloud OAuth client configured for:
  - Drive API
  - Sheets API
- OAuth redirect URI in Google Cloud:
  - `http://localhost:5678/rest/oauth2-credential/callback`

## 2) Start n8n correctly

Use this exact command (required for Execute Command node):

```bash
NODES_EXCLUDE='["n8n-nodes-base.localFileTrigger"]' N8N_ENABLE_EXECUTE_COMMAND=true n8n start
```

## 3) Import workflow

1. Open n8n UI.
2. Import:
   - `/Users/anugrahdayal/Desktop/n8n files/crowdwisdom_trading_workflow_antigravity.json`
3. Save workflow.

## 4) Credential assignment in workflow nodes

Assign credentials in these nodes:

- `Upload Final Video to Google Drive (HTTP POST)` -> `Google Drive OAuth2 API` credential
- `Set Drive File Public Permission (HTTP POST)` -> same `Google Drive OAuth2 API` credential
- `Log Success Run (Sheets HTTP POST)` -> `Google Sheets OAuth2 API` credential
- `Log Runtime Error (Sheets HTTP POST)` -> `Google Sheets OAuth2 API` credential
- `Log Upload Error (Sheets HTTP POST)` -> `Google Sheets OAuth2 API` credential
- `Log Validation Error (Sheets HTTP POST)` -> `Google Sheets OAuth2 API` credential

## 5) API key notes

Current JSON has direct headers already configured for:

- OpenRouter
- Tavily
- Pexels

If you rotate keys, update those HTTP Request headers directly in:

- `OpenRouter Primary (Auto)`
- `OpenRouter Fallback (Auto)`
- `Research Products (Tavily POST)`
- `Research ICP + Pains (Tavily POST)`
- `Pexels Scene Search (POST)`

## 6) Google Sheet details

- Spreadsheet ID: `1R6sv0xj3xEKMRrgY6AVELoDPhBYFiCpH5psOL21poZA`
- Range: `Sheet1!A:Z`
- Ensure tab name is exactly `Sheet1`.
