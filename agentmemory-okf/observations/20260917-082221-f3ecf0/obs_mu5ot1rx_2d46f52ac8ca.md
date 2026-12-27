---
type: CommandRun
title: iMessage export completed successfully
description: Exported messages to /Users/davec/Downloads/Eviction as txt
resource: agentmemory://observation/obs_mu5ot1rx_2d46f52ac8ca
tags: ["iMessage export", "command-line data export", "message backup", "commandrun"]
timestamp: 2026-09-17T15:31:17.177594+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 5
confidence: 1
---
# Summary

The imessage-exporter command ran successfully via terminal, building a cache across 5 categories and exporting iMessage conversations as text files to /Users/davec/Downloads/Eviction. The export covered 3 chatrooms with an estimated size of 2.10 MB over the date range 2026-03-14 to 2026-09-17, completing with exit code 0.

## Facts
- Command: imessage-exporter -f txt -o /Users/davec/Downloads/Eviction --custom-name "James West" -t "9363640481,9564002406,loveharder217806@gmail.com" -s 2026-03-14 -e 2026-09-17 2>&1
- Output directory: /Users/davec/Downloads/Eviction
- Export format: txt
- Estimated export size: 2.10 MB
- Filtered for 2 handles across 3 chatrooms
- Date range: 2026-03-14 to 2026-09-17
- Cache built in 5 steps: chats, chatrooms, participants, tapbacks, translations
- Exit code: 0, no errors

## Concepts
- iMessage export
- command-line data export
- message backup

## Files
- `/Users/davec/Downloads/Eviction`

_Importance: 5 · Confidence: 1_
