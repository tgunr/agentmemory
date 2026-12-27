---
type: Error
title: Terminal command blocked by lifecycle guard on cloud-synced path
description: Attempt to run Categorize Panel Voice.app directly from terminal failed
resource: agentmemory://observation/obs_mwzf8wtm_9256122f642d
tags: ["lifecycle guard", "cloud-synced path / iCloud Drive", "script scanning gateway process", "error"]
timestamp: 2026-11-27T20:16:11.050273+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

The terminal command to run Categorize Panel Voice.app directly was blocked by a lifecycle guard. The guard refuses to scan scripts located on cloud-synced paths such as iCloud Drive, preventing execution inside the gateway process. The command failed with exit code 1 after 687ms.

## Facts
- Tool: terminal, command attempted to killall CategorizePanel then execute "$HOME/Applications/Categorize Panel Voice.app/Contents/MacOS/CategorizePanel"
- Command was blocked because the path resides on a cloud-synced location (iCloud Drive / ~/Library/CloudStorage)
- Lifecycle guard refuses to open/scans scripts on cloud-synced paths; requires a regular text file under 1 MiB before execution inside gateway process
- Exit code: 1, duration_ms: 687, status: error
- Task ID: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40

## Concepts
- lifecycle guard
- cloud-synced path / iCloud Drive
- script scanning gateway process

## Files
- `/Users/davec/Library/Mobile Documents/com~apple~CloudDocs/3CL/design/$HOME/Applications/Categorize Panel Voice.app/Contents/MacOS/CategorizePanel`

_Importance: 5 · Confidence: 1_
