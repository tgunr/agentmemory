---
type: CommandRun
title: Checked imessage-exporter and chatistics availability
description: Terminal command verified tool presence in PATH
resource: agentmemory://observation/obs_mu5o8gnk_0bfb9a5e0345
tags: ["command-line tool availability", "PATH lookup", "iMessage export utilities", "commandrun"]
timestamp: 2026-09-17T15:15:16.684980+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 2
confidence: 1
---
# Summary

The terminal verified whether imessage-exporter and chatistics exist in the system PATH. Since only the echo separator printed, both iMessage export CLI tools are missing. This appears to be a prerequisite check before running an export workflow.

## Facts
- Ran: which imessage-exporter chatistics 2>/dev/null; echo "---"; command -v imessage-exporter; command -v chatistics
- Output was only "---", meaning neither imessage-exporter nor chatistics was found
- Exit code: 0

## Concepts
- command-line tool availability
- PATH lookup
- iMessage export utilities

_Importance: 2 · Confidence: 1_
