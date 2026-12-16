---
type: Error
title: Terminal command failed: himalaya envelope search
description: Failed email search due to syntax error in query string
resource: agentmemory://observation/obs_mxot6xez_ed682a1885ea
tags: ["CLI syntax error", "query parsing", "himalaya envelope", "error"]
timestamp: 2026-12-15T14:40:47.531883+00:00
source: agentmemory
session_id: local-4809ca9e5d3e2a7df49e6050e07d7f5c03882a417068cba356a3d2997e646e13
importance: 3
confidence: 1
---
# Summary

An attempt to search for emails using the Himalaya CLI tool failed because the query parser misinterpreted the input. The parser expects specific logical operators between filters and failed upon encountering the hyphen in the date/json argument structure.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account default "after 2026-12-14" --json
- Error: cannot parse search emails query `after 2026-12-14 --json`
- Parser error: found '-' expected space between filters, `and`, `or`, or end of input
- The error indicates the parser is incorrectly treating parts of the command or the date as part of the query string rather than separate arguments

## Concepts
- CLI syntax error
- query parsing
- himalaya envelope

_Importance: 3 · Confidence: 1_
