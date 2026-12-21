---
type: CommandRun
title: Himalaya envelope list via terminal
description: Ran himalaya to list email envelopes for default account
resource: agentmemory://observation/obs_mxx1o3tn_bc4ae2cf2551
tags: ["himalaya email CLI", "envelope listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-21T09:00:15.323272+00:00
source: agentmemory
session_id: local-fcc568579c12e4b4fb4d8859766fe1edc397a3c9b59e744f35a2db5b27a29bc5
importance: 3
confidence: 1
---
# Summary

A terminal command executed himalaya to list email envelopes for the default account with a page size of 15. The command completed successfully in 1267ms, returning a formatted table of recent emails including subjects from MuseHub, Ollama, system monitoring, retailers, and cron jobs.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 15 2>&1 | head -40
- Tool: terminal, task_id: cron:4146a8cc1cca:10eaa4fc2a8e4e438c731e8049e5619d
- Status: ok, duration: 1267ms, no error
- Output: table of 15 email envelopes with ID, FLAGS, SUBJECT, FROM, DATE, SIZE columns
- Senders include MuseHub, Ollama, root, Harbor Freight, Northridge Recommendation Posts, Green Tractor Talk, davec@carltontc.com, FedEx Delivery Manager, PwnCNC
- Dates range from 2026-12-20 to 2026-12-21

## Concepts
- himalaya email CLI
- envelope listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
