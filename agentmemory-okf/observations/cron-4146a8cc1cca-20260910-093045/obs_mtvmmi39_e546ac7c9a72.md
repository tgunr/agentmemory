---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempting to list emails after a specific timestamp
resource: agentmemory://observation/obs_mtvmmi39_e546ac7c9a72
tags: ["CLI parsing error", "email search query", "himalaya CLI", "commandrun"]
timestamp: 2026-09-10T14:32:30.704885+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_093045
importance: 3
confidence: 1
---
# Summary

The attempt to list email envelopes using a timestamp-based query failed due to a parsing error in the Himalaya CLI. The tool expects a different syntax for the 'after' parameter, possibly requiring escaping or a different format.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-10T14:01:57
- Error: cannot parse search emails query
- Parser error: found end of input expected backslash

## Concepts
- CLI parsing error
- email search query
- himalaya CLI

_Importance: 3 · Confidence: 1_
