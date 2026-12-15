---
type: CommandRun
title: Failed email search via himalaya CLI
description: Attempting to list envelopes after a specific date
resource: agentmemory://observation/obs_mtz63817_e1ffaa2504ab
tags: ["CLI query syntax", "email search filtering", "himalaya CLI", "commandrun"]
timestamp: 2026-09-13T02:00:42.086104+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_210005
importance: 3
confidence: 1
---
# Summary

The user attempted to filter email envelopes by date using the himalaya CLI, but the query syntax provided was rejected by the tool's parser. This indicates a need to investigate the correct query DSL for himalaya searches.

## Facts
- Command used: himalaya envelope list --account default -s 100 date after 2026-09-13
- Error: 'date after 2026-09-13' is an invalid query syntax for the himalaya tool
- The parser failed specifically at the 'after' keyword

## Concepts
- CLI query syntax
- email search filtering
- himalaya CLI

_Importance: 3 · Confidence: 1_
