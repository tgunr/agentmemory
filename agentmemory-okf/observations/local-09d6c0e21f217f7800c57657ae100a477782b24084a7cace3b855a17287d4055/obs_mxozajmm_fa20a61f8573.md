---
type: Error
title: Himalaya envelope search command failed
description: Terminal command error during Gmail search query
resource: agentmemory://observation/obs_mxozajmm_fa20a61f8573
tags: ["CLI syntax error", "query parsing", "himalaya envelope", "Gmail search query", "error"]
timestamp: 2026-12-15T17:31:33.982506+00:00
source: agentmemory
session_id: local-09d6c0e21f217f7800c57657ae100a477782b24084a7cace3b855a17287d4055
importance: 4
confidence: 1
---
# Summary

An attempt to search Gmail emails for a specific date using the Himalaya CLI tool failed due to a query parsing error. The tool expects explicit logical operators or spaces between filters, suggesting the date format or quoting is causing a syntax violation in the search query.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account gmail "date 2026-12-15" --page-size 50 --json
- Error: cannot parse search emails query
- Syntax error indicates a missing space or logical operator (and, or) between filters
- The parser failed at the '-' character within the date string or the transition to the next argument

## Concepts
- CLI syntax error
- query parsing
- himalaya envelope
- Gmail search query

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
