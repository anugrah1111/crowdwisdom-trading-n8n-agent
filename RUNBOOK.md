# Runbook

## A) Execute in test mode (recommended)

1. In n8n, click `Execute workflow` (webhook test mode).
2. Trigger with:

```bash
curl -X POST "http://localhost:5678/webhook-test/crowdwisdom-agent" \
  -H "Content-Type: application/json" \
  -d '{"company_domain":"www.crowdwisdomtrading.com"}'
```

## B) Execute in active mode

1. Activate workflow in n8n.
2. Trigger with:

```bash
curl -X POST "http://localhost:5678/webhook/crowdwisdom-agent" \
  -H "Content-Type: application/json" \
  -d '{"company_domain":"www.crowdwisdomtrading.com"}'
```

## C) Critical node checks

Check these nodes for success:

1. `Render Clips + Final Video (FFmpeg)`:
   - `exitCode = 0`
2. `Read Final Video (Binary)`:
   - output contains `binary.data`
3. `Upload Final Video to Google Drive (HTTP POST)`:
   - has `id` and `webViewLink`
4. `Set Drive File Public Permission (HTTP POST)`:
   - returns `type: "anyone", role: "reader"`
5. `Log Success Run (Sheets HTTP POST)`:
   - `updatedRows = 1`

## D) Verify final duration is 30s

From execution data:
- `final_video.duration_seconds` should be `30`.

Optional local check:

```bash
ffprobe -v error -show_entries format=duration \
  -of default=noprint_wrappers=1:nokey=1 \
  /Users/anugrahdayal/.n8n-files/<run-folder>/<filename>.mp4
```

## E) Expected final response shape

Key fields in response JSON:

- `status`
- `summary`
- `social_ad_concepts`
- `hooks`
- `final_ad_angles`
- `storyboard`
- `final_video.drive_file_id`
- `final_video.drive_video_link`
- `google_sheets_log.status`
