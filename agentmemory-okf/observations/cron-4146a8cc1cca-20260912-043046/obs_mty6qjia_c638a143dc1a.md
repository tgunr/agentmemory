---
type: CommandRun
title: Himalaya envelope list command failed
description: Attempted to list envelopes using date filter
resource: agentmemory://observation/obs_mty6qjia_c638a143dc1a
tags: ["CLI argument parsing", "himalaya CLI", "envelope management", "commandrun"]
timestamp: 2026-09-12T09:31:03.871048+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_043046
importance: 3
confidence: 1
---
# Summary

The attempt to list envelopes with a date-based search filter failed because the 'himalaya' CLI incorrectly interpreted the search string as a numeric page-size value. This suggests a syntax error in the command flags or a bug in the CLI argument parsing.

## Facts
- Command used: himalaya envelope list --account default -s "date after 2026-09-12"
- Error: invalid value 'date after 2026-09-12' for '--page-size <NUMBER>'
- The CLI misparsed the search string as the page-size argument

## Concepts
- CLI argument parsing
- himalaya CLI
- envelope management

_Importance: 3 · Confidence: 1_
