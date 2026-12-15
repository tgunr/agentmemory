---
type: Error
title: Terminal command timed out
description: himalaya envelope list command failed due to 300s timeout
resource: agentmemory://observation/obs_mxob6ta3_45cc57fadcc3
tags: ["command timeout", "CLI automation", "himalaya CLI", "error"]
timestamp: 2026-12-15T06:16:49.083137+00:00
source: agentmemory
session_id: local-5615c9313c94093657fed4f8219abe2fe6bd3af1ca3de2f1c4b560f69810e22c
importance: 3
confidence: 1
---
# Summary

The attempt to list envelopes using the himalaya CLI exceeded the allocated 300-second timeout. This resulted in an exit code 124, preventing the generation of the triage JSON file.

## Facts
- Command: himalaya envelope list --account default --json -s 25
- Exit code: 124 (Timeout)
- Timeout duration: 300s
- Redirection targets: /tmp/triage-default-list.json and /tmp/triage-default-list.err

## Concepts
- command timeout
- CLI automation
- himalaya CLI

## Files
- `/tmp/triage-default-list.json`
- `/tmp/triage-default-list.err`

_Importance: 3 · Confidence: 1_
