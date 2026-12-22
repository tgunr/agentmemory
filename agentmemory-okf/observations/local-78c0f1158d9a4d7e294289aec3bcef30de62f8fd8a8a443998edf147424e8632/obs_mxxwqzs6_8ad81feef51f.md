---
type: CommandRun
title: Search Gmail emails via himalaya CLI
description: Terminal command listing envelope results for messages after 2026-12-19
resource: agentmemory://observation/obs_mxxwqzs6_8ad81feef51f
tags: ["himalaya CLI", "Gmail envelope search", "terminal command execution", "commandrun"]
timestamp: 2026-12-21T23:30:18.150949+00:00
source: agentmemory
session_id: local-78c0f1158d9a4d7e294289aec3bcef30de62f8fd8a8a443998edf147424e8632
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to query Gmail envelopes for messages dated after 2026-12-19. The search returned successfully with sender, subject, date, and size metadata for approximately 50 emails. Results cover personal threads and service notifications, demonstrating mailbox access via command-line envelope search.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail -s 50 "after 2026-12-19" 2>&1 | head -60
- Tool: terminal; duration_ms: 1603; status: ok; is_error: false
- task_id: cron:4146a8cc1cca:bad147fc71c3403eaed641c429b913be; tool_call_id: call_8371bb325c878e6a6b650300
- Results include IDs 114858-114871 with subjects from WebCatalog, davec@mac.com, MyMiniFactory, Quora Digest, Starlink, and Google AI Studio
- Output truncated at 60 lines; email sizes range from ~6 KiB to ~99 KiB

## Concepts
- himalaya CLI
- Gmail envelope search
- terminal command execution

_Importance: 3 · Confidence: 1_
