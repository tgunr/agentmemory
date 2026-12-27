---
type: CommandRun
title: List Gmail email envelopes via himalaya CLI
description: Ran himalaya envelope list for account gmail with page size 25
resource: agentmemory://observation/obs_mxzmwi1m_6d5f9d466356
tags: ["himalaya CLI", "email envelope listing", "Gmail account integration", "commandrun"]
timestamp: 2026-12-23T04:30:11.290106+00:00
source: agentmemory
session_id: local-84feabe26f761f2572d6174ea321f96b60a6b2bed2db5e61e82b8f15bf31d5f5
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command to list the first 25 Gmail envelopes using the himalaya CLI email client. The command completed successfully and returned a formatted table of recent email headers, including multiple threads from davec@mac.com about Hermes Agent and security or digest notifications from TurnKey, Plex, Ground News, and others. This provides an inventory of recent inbound mail for further context or processing.

## Facts
- Command executed: himalaya envelope list --account gmail --page-size 25 piped to head -50 via terminal
- Tool result: status ok, duration 1496 ms, no error message
- Output is a table with columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Senders include davec@mac.com (Re: Hermes Agent threads), TurnKey GNU/Linux, Ground News, Quora Suggested Spaces, Plex, Maker Forums, Nextdoor
- Message IDs span roughly 114921 to 114936; dates range from 2026-12-22 to 2026-12-23

## Concepts
- himalaya CLI
- email envelope listing
- Gmail account integration

_Importance: 3 · Confidence: 1_
