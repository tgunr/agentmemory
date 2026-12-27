---
type: CommandRun
title: himalaya email search fails due to --page-size flag placement
description: Post-tool-call observation of terminal command execution
resource: agentmemory://observation/obs_my2qd42t_03dbf34f9df0
tags: ["himalaya CLI email search query syntax", "command-line flag parsing", "commandrun"]
timestamp: 2026-12-25T08:30:23.717102+00:00
source: agentmemory
session_id: local-fce3d4533f6cd6a3072b5c369f4009ad3cf7dc998026e81f926ed21f6fc48818
importance: 4
confidence: 1
---
# Summary

A himalaya email search command was executed to find emails with subject "Sanoid" using --page-size 15, but himalaya rejected the query because --page-size was embedded in the search query string rather than passed as a standalone CLI flag. The command completed with exit code 0 due to the pipe to head, but produced a parse error and no useful output.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default subject Sanoid --page-size 15 2>&1 | head -30
- Tool: terminal, duration: 919ms, exit_code: 0, status: ok
- Error: himalaya cannot parse `subject Sanoid --page-size 15` — expected space between filters, `and`, `or`, or end of input
- The `--page-size` flag must be passed as a separate himalaya CLI argument, not embedded in the query string
- Task ID: cron:4146a8cc1cca:7249691842274f5a9ab550a13a89d1b6

## Concepts
- himalaya CLI email search query syntax
- command-line flag parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
