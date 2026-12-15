---
type: CommandRun
title: Himalaya CLI search error
description: Attempting to list email envelopes after a specific date
resource: agentmemory://observation/obs_mtvt0ylt_3d0b8a539c37
tags: ["CLI argument parsing", "Email search syntax", "himalaya CLI", "commandrun"]
timestamp: 2026-09-10T17:31:43.020348+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_123106
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes using the Himalaya CLI with a date filter and a limit flag. The command failed because the query parser incorrectly included the limit flag as part of the search string, indicating a syntax error in how arguments are passed to the search query.

## Facts
- Command: himalaya envelope list --account default after 2026-09-09 -s 50
- Error: Parser expected 'and', 'or', or end of input after the date
- The '-s 50' flag is being misinterpreted as part of the search query rather than a CLI argument

## Concepts
- CLI argument parsing
- Email search syntax
- himalaya CLI

_Importance: 2 · Confidence: 1_
