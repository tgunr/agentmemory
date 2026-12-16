---
type: CommandRun
title: Search email envelopes via Himalaya
description: Running terminal command to list emails for a specific date
resource: agentmemory://observation/obs_mxp3kzrl_0d96ba6e61fb
tags: ["CLI email client", "himalaya", "email envelope search", "JSON output parsing", "commandrun"]
timestamp: 2026-12-15T19:31:39.921653+00:00
source: agentmemory
session_id: local-78a62c4d9c93cdc5f197b093897dc978656f22b4d1446d92193e773aac2e2f97
importance: 3
confidence: 1
---
# Summary

The user executed a Himalaya CLI command to search for email envelopes associated with the date 2026-12-15. The output provides a JSON list of emails received on that day, which can be used for further processing or retrieval.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account default --json "date 2026-12-15"
- Found multiple email envelopes for 2026-12-15 including subjects from AirWeights, MultiBuild via Thangs, TargetDailyNews.com, Ground News, and USAA.
- Email metadata includes message-id, from/to addresses, timestamps, and size.

## Concepts
- CLI email client
- himalaya
- email envelope search
- JSON output parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
