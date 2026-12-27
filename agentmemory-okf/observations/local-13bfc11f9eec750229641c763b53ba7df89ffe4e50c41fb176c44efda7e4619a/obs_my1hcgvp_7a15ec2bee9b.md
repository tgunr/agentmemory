---
type: CommandRun
title: List Gmail emails via himalaya CLI
description: terminal command executed successfully
resource: agentmemory://observation/obs_my1hcgvp_7a15ec2bee9b
tags: ["himalaya", "email CLI", "Gmail", "envelope list", "terminal command", "commandrun"]
timestamp: 2026-12-24T11:30:10.933854+00:00
source: agentmemory
session_id: local-13bfc11f9eec750229641c763b53ba7df89ffe4e50c41fb176c44efda7e4619a
importance: 2
confidence: 1
---
# Summary

The agent ran a Himalaya CLI command to list the first 25 Gmail email envelopes. The command completed successfully in 888ms, returning a formatted table of recent emails including subjects, senders, dates, and sizes from December 24, 2026. No errors occurred and output was truncated after head -50.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25 2&>1 | head -50
- Status: ok, duration: 888ms, no error
- Output table columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Sample senders: Quora Digest, davec@mac.com, MyMiniFactory, Plex, Grok Bot, fduncanh
- Email dates observed: 2026-12-24 (various times and timezones)
- Tool call ID: call_9975fc1b5fa00c218aad9497

## Concepts
- himalaya
- email CLI
- Gmail
- envelope list
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
