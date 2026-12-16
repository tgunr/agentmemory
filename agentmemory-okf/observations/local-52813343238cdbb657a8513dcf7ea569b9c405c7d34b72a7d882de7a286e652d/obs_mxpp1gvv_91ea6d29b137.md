---
type: Error
title: Himalaya envelope search command failed
description: Terminal command execution error due to malformed query syntax
resource: agentmemory://observation/obs_mxpp1gvv_91ea6d29b137
tags: ["CLI syntax error", "himalaya CLI", "query parsing", "email search query", "error"]
timestamp: 2026-12-16T05:32:20.539424+00:00
source: agentmemory
session_id: local-52813343238cdbb657a8513dcf7ea569b9c405c7d34b72a7d882de7a286e652d
importance: 4
confidence: 1
---
# Summary

An attempt to search Gmail emails using the 'himalaya' CLI tool failed. The parser incorrectly included command-line flags as part of the search query string, causing a syntax error. The user needs to correct the query syntax or the way arguments are passed to the tool.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account gmail "date 2026-12-15" --page-size 50 --json
- Error message: cannot parse search emails query `date 2026-12-15 --page-size 50 --json`
- Parser error: found '-' expected space between filters, `and`, `or`, or end of input
- The tool interpreted the command-line arguments (--page-size, --json) as part of the search query string due to a parsing error

## Concepts
- CLI syntax error
- himalaya CLI
- query parsing
- email search query

_Importance: 4 · Confidence: 1_
