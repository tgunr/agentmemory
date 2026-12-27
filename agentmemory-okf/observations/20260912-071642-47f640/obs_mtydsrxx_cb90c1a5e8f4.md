---
type: CommandRun
title: Timed out search for KiloUsageBar source and binary strings
description: Search across /Users/davec, /tmp, and binary inspection exceeded 180s
resource: agentmemory://observation/obs_mtydsrxx_cb90c1a5e8f4
tags: ["timeout", "binary inspection", "file search", "commandrun"]
timestamp: 2026-09-12T12:48:45.422631+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

The combined search and binary inspection command exceeded the 180-second timeout. The find operations across large directory trees likely caused the delay. No results were returned before timeout.

## Facts
- Command timed out after 180 seconds with exit code 124
- Searched for main.swift under paths containing "Kilo" in /Users/davec
- Searched for *.swift files under /tmp and /private/tmp
- Attempted strings extraction on ~/.hermes/scripts/KiloUsageBar binary filtering for kilo_usage, kilo.ai, left, Pass, split, /

## Concepts
- timeout
- binary inspection
- file search

## Files
- `~/.hermes/scripts/KiloUsageBar`

_Importance: 3 · Confidence: 1_
