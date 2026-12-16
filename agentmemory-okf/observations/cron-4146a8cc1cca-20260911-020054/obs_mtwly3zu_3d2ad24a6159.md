---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempting to list emails for a specific date via CLI
resource: agentmemory://observation/obs_mtwly3zu_3d2ad24a6159
tags: ["CLI argument parsing", "himalaya CLI", "search query syntax", "commandrun"]
timestamp: 2026-09-11T07:01:18.900472+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_020054
importance: 3
confidence: 1
---
# Summary

An attempt to list email envelopes for a specific date using the himalaya CLI failed due to a syntax error. The tool is misinterpreting the output flag as part of the search query string, suggesting a need to adjust argument placement or escaping.

## Facts
- Command: himalaya envelope list --account default date 2026-09-11 -o json
- Error: parser failed to recognize the '-o' flag within the query string
- The CLI interprets 'date 2026-09-11 -o json' as a single search query rather than command arguments

## Concepts
- CLI argument parsing
- himalaya CLI
- search query syntax

_Importance: 3 · Confidence: 1_
