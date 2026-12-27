---
type: CommandRun
title: Email sender frequency analysis across iCloud and Gmail
description: Python script counted sender email/name pairs from /tmp/icloud_recent.json and /tmp/gmail_recent.json envelopes
resource: agentmemory://observation/obs_mxw2cczw_34e2e848d918
tags: ["email envelope analysis", "Python collections.Counter", "JSON parsing", "commandrun"]
timestamp: 2026-12-20T16:31:20.780517+00:00
source: agentmemory
session_id: local-d932e1b7811b9741257df1a3cfbba2376f8747fd4c08f4f148399723de983e21
importance: 3
confidence: 1
---
# Summary

A Python one-liner was executed to analyze recent email envelopes from iCloud and Gmail JSON exports, counting how many messages each sender address/name pair sent. The output lists ranked sender frequencies, useful for understanding email volume patterns and identifying frequent correspondents or bulk mailers.

## Facts
- Terminal command ran python3 script analyzing JSON email envelope files from /tmp/icloud_recent.json and /tmp/gmail_recent.json
- Used collections.Counter to tally (email, name) sender pairs extracted from each message's from field
- Command completed successfully with status ok, duration 200ms, no error
- Top senders by count: davec@mac.com (69, no name), davec@carltontc.com (51 no name + 8 [root] + 1 [CTC Phone System]), HarborFreight@e.harborfreight.com (7)
- Output truncated but included senders such as Amazon, Apple, USPS, Quora, Substack, Kickstarter, and various retailers/services
- Task ID: cron:4146a8cc1cca:6dada757107143288c5107f2c14948ee, tool call ID: call_1b27e2316a43a943a3f108f3

## Concepts
- email envelope analysis
- Python collections.Counter
- JSON parsing

## Files
- `/tmp/icloud_recent.json`
- `/tmp/gmail_recent.json`

_Importance: 3 · Confidence: 1_
