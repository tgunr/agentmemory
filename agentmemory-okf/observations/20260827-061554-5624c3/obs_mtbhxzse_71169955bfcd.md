---
type: CommandRun
title: SCP file transfer timed out after 420 seconds
description: Post-tool-call observation of failed terminal command
resource: agentmemory://observation/obs_mtbhxzse_71169955bfcd
tags: ["SCP file transfer", "command timeout", "remote copy", "commandrun"]
timestamp: 2026-08-27T12:26:04.861217+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 4
confidence: 1
---
# Summary

A terminal SCP command attempted to copy paypal_crossref.py from a local macOS path to the remote host pro.local, but the operation timed out after 420 seconds (7 minutes) without completing. The failure prevented the file from being transferred to the remote analysis directory.

## Facts
- Command: scp /Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py pro.local:~/Documents/Finance/USAA/analysis/paypal_crossref.py
- Tool: terminal
- Error: timed out after 420.0s
- Source path: /Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py
- Destination host: pro.local
- Hook context: post_tool_call

## Concepts
- SCP file transfer
- command timeout
- remote copy

## Files
- `/Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py`

_Importance: 4 · Confidence: 1_
