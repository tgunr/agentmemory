---
type: Error
title: Himalaya envelope search command failed
description: Terminal command execution error
resource: agentmemory://observation/obs_mxouzl0p_86fa4527d3b2
tags: ["CLI argument parsing", "himalaya CLI", "email search query syntax", "error"]
timestamp: 2026-12-15T15:31:04.105387+00:00
source: agentmemory
session_id: local-597d98abdc7005242c82ccc21efe030e7911633e6eb0880b2c21d09426525a90
importance: 4
confidence: 1
---
# Summary

An attempt to search emails using the Himalaya CLI failed because the parser incorrectly interpreted the command-line flags as the search query itself. This suggests a syntax error in how the command is structured or how the CLI handles these specific arguments.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account default --after 2026-12-14 --limit 50
- Error: cannot parse search emails query
- Parser expected keywords like 'not', 'date', 'after', 'from', 'to', 'subject', 'body', or 'flag'
- The tool appears to be treating the flags as part of the query string rather than CLI arguments

## Concepts
- CLI argument parsing
- himalaya CLI
- email search query syntax

_Importance: 4 · Confidence: 1_
