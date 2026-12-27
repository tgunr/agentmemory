---
type: CommandRun
title: himalaya envelope list rejects --offset flag
description: Terminal command failed due to unsupported argument
resource: agentmemory://observation/obs_mxzhjtef_fd1f6023ccac
tags: ["CLI argument validation", "himalaya email client", "command-line pagination", "commandrun"]
timestamp: 2026-12-23T02:00:21.399910+00:00
source: agentmemory
session_id: local-91b725d1e7de1092d9941cde3dea7db9f3d107319fefa5a0c379ea4d0de537ae
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes using himalaya with an --offset flag for pagination. The CLI rejected --offset as an unsupported argument, showing that himalaya envelope list only accepts --account and --page-size. This matters because any automation relying on offset-based pagination for himalaya envelopes will fail and must use page-size only or alternative approaches.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope list --account default --page-size 40 --offset 30 2>&1 | tail -45
- Error: unexpected argument '--offset' found
- Valid usage: himalaya envelope list --account <NAME> --page-size <N>
- Command duration: 186ms, shell exit code: 0

## Concepts
- CLI argument validation
- himalaya email client
- command-line pagination

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
