---
type: CommandRun
title: himalaya envelope list for Gmail account
description: Ran terminal command to list Gmail email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mxyez2sb_a6b9477a57d6
tags: ["himalaya email client", "Gmail envelope enumeration", "terminal command pipeline", "cron job", "commandrun"]
timestamp: 2026-12-22T08:00:28.379710+00:00
source: agentmemory
session_id: local-dd1b6b4627acde2fc66fea8d2a2310ac300e4138aa60b5b1c4e818c23d2d2ad7
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to list email envelopes from a Gmail account using the himalaya CLI, with output formatted via awk and sed. The command succeeded in 792ms and returned a table of recent emails with IDs, flags, senders, dates, and sizes. No files were modified; this was a read-only enumeration operation likely part of a cron-driven workflow.

## Facts
- Command: cd /tmp; /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 60 2>/dev/null | awk -F'┆' '{print $1\"|\"$2\"|\"$4\"|\"$5\"|\"$6}' | sed 's/│//g' | head -70
- Tool: terminal, task_id: cron:4146a8cc1cca:5257ab9939af41d9b80be358061c7746, duration_ms: 792, status: ok, no error
- Output contained email ID, flags, sender, date, and size columns; senders included davec@mac.com, Quora Digest, GitHub, Ground News, WebCatalog Inc, MyMiniFactory, Starlink, Google AI Studio, Nextdoor Local News
- Timezone offsets observed: -06:00, +00:00, -08:00; flagged emails marked with *

## Concepts
- himalaya email client
- Gmail envelope enumeration
- terminal command pipeline
- cron job

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
