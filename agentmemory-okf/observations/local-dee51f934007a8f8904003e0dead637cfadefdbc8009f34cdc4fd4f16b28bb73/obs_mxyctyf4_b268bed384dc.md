---
type: CommandRun
title: Checked himalaya envelope list help options
description: Cron task exploring himalaya CLI envelope listing flags
resource: agentmemory://observation/obs_mxyctyf4_b268bed384dc
tags: ["himalaya CLI", "email envelope listing", "commandrun"]
timestamp: 2026-12-22T07:00:30.208430+00:00
source: agentmemory
session_id: local-dee51f934007a8f8904003e0dead637cfadefdbc8009f34cdc4fd4f16b28bb73
importance: 2
confidence: 1
---
# Summary

Ran the himalaya envelope list help to discover available filtering and pagination options. The CLI exposes mailbox selection, pagination, recipient rendering, attachment flagging, and config overrides, with a 25-envelope default page size.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --help exited 0
- Envelope list supports -m/--mailbox, -p/--page, -s/--page-size, -w/--max-width, -r/--recipient, --has-attachment, -c/--config
- Default page size is 25 when not configured; page 1 shows most recent envelopes
- Envelopes are ordered by date descending (most recent first)

## Concepts
- himalaya CLI
- email envelope listing

_Importance: 2 · Confidence: 1_
