---
type: CommandRun
title: Himalaya CLI Gmail envelope search executed
description: Searched Gmail account for 20 most recent emails ordered by date descending
resource: agentmemory://observation/obs_mxxn417l_3985daa9fa4d
tags: ["himalaya email CLI", "Gmail envelope search", "command-line email client", "commandrun"]
timestamp: 2026-12-21T19:00:30.369969+00:00
source: agentmemory
session_id: local-41d39e66a3489b9c7d8511937efb61ede10c6de6023835647314ffec8df59a5a
importance: 3
confidence: 1
---
# Summary

The agent ran a himalaya CLI command to enumerate the 20 most recent email envelopes in a Gmail account, sorted by date descending. The results show a mix of personal correspondence, payment notifications from Google, marketing from Nextdoor and Link, and an AI Studio throughput notice, all from December 21, 2026. No errors occurred; output was piped through head -40 and truncated in the observation.

## Facts
- Tool: terminal; command: /opt/homebrew/bin/himalaya envelope search -s 20 --account gmail "order by date desc" 2>&1 | head -40
- Status: ok, duration: 1246ms, task ID: cron:4146a8cc1cca:e6b220a6c719404f9d40b47540541f9c
- Retrieved 20 emails from Gmail, all dated 2026-12-21, ordered newest first
- Senders include davec@mac.com (Hermes Agent thread), Google AI Studio, Nextdoor, Link, Google Payments
- Output is a table with columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE; some rows flagged with asterisk

## Concepts
- himalaya email CLI
- Gmail envelope search
- command-line email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
