---
type: CommandRun
title: Himalaya envelope search failed
description: Failed attempt to search emails using Himalaya CLI
resource: agentmemory://observation/obs_mxp4ogn8_68f4bbfc73d4
tags: ["CLI syntax error", "email search query", "Himalaya CLI", "commandrun"]
timestamp: 2026-12-15T20:02:21.380930+00:00
source: agentmemory
session_id: local-aaf4448c84be78dbc5072204e8174d52b36ee82927488c45e5c61668a2912e73
importance: 3
confidence: 1
---
# Summary

The user attempted to search for emails from 'family' after a specific date using the Himalaya CLI. The query failed because the search syntax requires explicit logical operators like 'and' or 'or' between filter terms.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account default "after 2026-12-14 from family"
- Error: syntax error in search query parser
- Parser expected a space, 'and', 'or', or end of input after the date, but found 'f' (from 'family')
- Exit code: 1

## Concepts
- CLI syntax error
- email search query
- Himalaya CLI

_Importance: 3 · Confidence: 1_
