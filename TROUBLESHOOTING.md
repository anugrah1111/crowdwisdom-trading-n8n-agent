# Troubleshooting

## 1) Unrecognized node type: `n8n-nodes-base.executeCommand`

Cause: Execute Command is excluded by default in your n8n build.

Fix:

```bash
NODES_EXCLUDE='["n8n-nodes-base.localFileTrigger"]' N8N_ENABLE_EXECUTE_COMMAND=true n8n start
```

Then re-import workflow JSON.

---

## 2) `Read Final Video (Binary)` says file access not allowed

Cause: n8n allows file reads only from `/Users/anugrahdayal/.n8n-files`.

Fix:
- Ensure output path is under `/Users/anugrahdayal/.n8n-files/...`
- Run full workflow once (not only single-node execute with stale input)

---

## 3) Google Drive/Sheets node says `Credentials not found`

Cause: credential not selected in node.

Fix:
- Open node -> `Authentication = Predefined Credential Type`
- Select correct credential in dropdown:
  - Drive nodes -> `Google Drive OAuth2 API`
  - Sheets nodes -> `Google Sheets OAuth2 API`

---

## 4) Google OAuth error `redirect_uri_mismatch` or callback errors

Fix in Google Cloud OAuth client:
- Authorized redirect URI must include:
  - `http://localhost:5678/rest/oauth2-credential/callback`
- Save changes, wait a few minutes, reconnect credential in n8n.

---

## 5) Google Sheets error `Unable to parse range`

Cause: wrong tab/range name.

Fix:
- Use `Sheet1!A:Z:append`
- Ensure tab exists and is named exactly `Sheet1`.

---

## 6) Video still 10 seconds

Check:

1. Node name is `Render Clips + Final Video (FFmpeg)` (not simulated node).
2. `Render Clips + Final Video (FFmpeg)` exit code is `0`.
3. Upload path comes from `Read Final Video (Binary)` (stitched output), not a single raw Pexels clip.

---

## 7) Pexels request fails on POST

Known behavior with this workflow:
- `Pexels Scene Search (POST)` node currently uses `GET` for `/videos/search` because that endpoint is stable in practice.
