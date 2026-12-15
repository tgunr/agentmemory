---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempting to list envelopes via CLI with date filter
resource: agentmemory://observation/obs_mtw2n8wy_46ebbb5fba4f
tags: ["CLI syntax error", "himalaya cli", "command line arguments", "commandrun"]
timestamp: 2026-09-10T22:00:59.356747+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_170033
importance: 3
confidence: 1
---
# Summary

An attempt to list envelopes for a specific date using the Himalaya CLI failed due to a syntax error. The CLI parser misidentified the JSON output flag as part of the email search query, indicating a potential issue with argument ordering or quoting.

## Facts
- Command: himalaya envelope list --account default date 2026-09-10 -o json
- Error: Syntax error in search query; expected 'and', 'or', or end of input after date
- The flag '-o json' was incorrectly interpreted as part of the search query string

## Concepts
- CLI syntax error
- himalaya cli
- command line arguments

_Importance: 3 · Confidence: 1_
