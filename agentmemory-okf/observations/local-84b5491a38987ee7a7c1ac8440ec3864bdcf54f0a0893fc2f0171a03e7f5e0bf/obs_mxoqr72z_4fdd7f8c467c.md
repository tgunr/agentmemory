---
type: Error
title: himalaya envelope search command failed
description: Syntax error in email search query
resource: agentmemory://observation/obs_mxoqr72z_4fdd7f8c467c
tags: ["CLI argument parsing", "himalaya envelope", "email search query", "error"]
timestamp: 2026-12-15T13:32:34.331973+00:00
source: agentmemory
session_id: local-84b5491a38987ee7a7c1ac8440ec3864bdcf54f0a0893fc2f0171a03e7f5e0bf
importance: 4
confidence: 1
---
# Summary

An attempt to search Gmail via the 'himalaya' CLI tool failed due to a parsing error. The tool interpreted the command-line arguments as part of the email search filter rather than separate flags, suggesting a quoting or argument parsing issue.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account gmail "after 2026-12-13" --page-size 50 --json
- Error: cannot parse search emails query because it expected a space, 'and', 'or', or end of input after the date
- The parser incorrectly included the subsequent flags (--page-size, --json) as part of the search query string

## Concepts
- CLI argument parsing
- himalaya envelope
- email search query

_Importance: 4 · Confidence: 1_
