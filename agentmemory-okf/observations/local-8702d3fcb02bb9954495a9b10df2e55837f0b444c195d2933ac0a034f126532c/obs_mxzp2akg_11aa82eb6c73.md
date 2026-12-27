---
type: CommandRun
title: Himalaya Gmail envelope search executed via terminal
description: Searched Gmail for emails after 2026-12-21 using himalaya CLI
resource: agentmemory://observation/obs_mxzp2akg_11aa82eb6c73
tags: ["himalaya CLI", "email search", "Gmail", "terminal command", "commandrun"]
timestamp: 2026-12-23T05:30:40.768640+00:00
source: agentmemory
session_id: local-8702d3fcb02bb9954495a9b10df2e55837f0b444c195d2933ac0a034f126532c
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to search Gmail envelopes for messages after 2026-12-21, limited to 100 results. The query completed successfully in 964ms and returned a formatted table of email metadata, including flagged security alerts and personal correspondence threads.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail -s 80 "after 2026-12-21" 2>&1 | head -100
- Tool: terminal, duration 964 ms, status ok, no error
- Search returned email envelopes including IDs 114924-114936 with subjects, senders, dates, and sizes
- Notable results include TurnKey security alert, Plex sign-in notification, and multiple Re: Hermes Agent threads from davec@mac.com

## Concepts
- himalaya CLI
- email search
- Gmail
- terminal command

_Importance: 3 · Confidence: 1_
