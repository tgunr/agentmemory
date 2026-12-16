---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempting to list email envelopes via CLI
resource: agentmemory://observation/obs_mtwn0qwp_edac4527403a
tags: ["CLI syntax error", "query parsing", "himalaya CLI", "commandrun"]
timestamp: 2026-09-11T07:31:21.524332+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_023059
importance: 2
confidence: 1
---
# Summary

The attempt to list email envelopes using the himalaya CLI failed due to a syntax error in the command construction. The parser incorrectly included the output format flag within the search query string.

## Facts
- Command executed: himalaya envelope list --account default after 2026-09-11 -o json
- Error: Parser failed because '-o json' was interpreted as part of the email query instead of a CLI flag
- The query parser expected 'and', 'or', or end of input after the date

## Concepts
- CLI syntax error
- query parsing
- himalaya CLI

_Importance: 2 · Confidence: 1_
