---
type: CommandRun
title: Listed email envelopes from iCloud and Gmail via himalaya CLI
description: Filtered envelopes dated 2026-12-23 and 2026-12-24 from both accounts
resource: agentmemory://observation/obs_my2di43q_28daa9ce1a57
tags: ["himalaya CLI", "email envelope listing", "cron email monitoring", "commandrun"]
timestamp: 2026-12-25T02:30:22.022261+00:00
source: agentmemory
session_id: local-e2f7fb32638cefce5aa56e74ff802c1b094c058629f098dfa78b732b247e9243
importance: 5
confidence: 1
---
# Summary

A terminal command enumerated recent email envelopes from two mail accounts using the himalaya CLI, then filtered and printed messages from December 23-24, 2026. The output included automated cron backup notifications and various newsletter/service emails, providing a snapshot of recent inbox activity across both accounts.

## Facts
- Ran himalaya envelope list for iCloud (davec@mac.com) and Gmail (davec@carltontc.com) accounts, saving JSON to /tmp/icloud_env.json and /tmp/gmail_env.json
- Parsed JSON with Python and printed envelopes matching dates starting with 2026-12-23 or 2026-12-24
- iCloud account returned 60 envelopes; output truncated but showed cron syncoid-runner jobs, newsletters (Houston Chronicle, Nextdoor, Etsy, PlantSnap), and service emails (Apple, Uber, USAA, Polymaker)
- Command completed successfully in 2549ms with no error
- Task ID: cron:4146a8cc1cca:60f678dbc70a494c86c065f8df7cf2a1

## Concepts
- himalaya CLI
- email envelope listing
- cron email monitoring

## Files
- `/tmp/icloud_env.json`
- `/tmp/gmail_env.json`

_Importance: 5 · Confidence: 1_
