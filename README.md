# CrowdWisdomTrading n8n Workflow

This folder contains the production n8n workflow JSON and supporting documentation for the intern assessment flow:

1. Webhook input (`company_domain`)
2. Tavily research (products + ICP/pains)
3. OpenRouter ad + storyboard generation
4. Pexels asset search
5. 3 x 10s clip render + FFmpeg stitch to 30s
6. Google Drive upload (HTTP Request)
7. Google Sheets logging (HTTP Request)

## Files

- `crowdwisdom_trading_workflow_antigravity.json`: Main workflow import file
- `SETUP_GUIDE.md`: Full setup and credential mapping
- `RUNBOOK.md`: How to run and validate output
- `TROUBLESHOOTING.md`: Known errors and fixes

## Quick Start

1. Start n8n with Execute Command enabled:

```bash
NODES_EXCLUDE='["n8n-nodes-base.localFileTrigger"]' N8N_ENABLE_EXECUTE_COMMAND=true n8n start
```

2. Import workflow JSON from this folder.
3. Configure credentials in nodes (Google Drive OAuth2 + Google Sheets OAuth2).
4. Execute test webhook:

```bash
curl -X POST "http://localhost:5678/webhook-test/crowdwisdom-agent" \
  -H "Content-Type: application/json" \
  -d '{"company_domain":"www.crowdwisdomtrading.com"}'
```

5. Confirm:
- Final video is 30s
- File uploaded to Drive
- Run logged in Sheet1

## Important Runtime Notes

- FFmpeg output path is inside allowed n8n file path:
  - `/Users/anugrahdayal/.n8n-files/...`
- Pexels video search in this workflow uses `GET` (their practical working endpoint for `/videos/search`).
- Sheet range used is `Sheet1!A:Z`.
