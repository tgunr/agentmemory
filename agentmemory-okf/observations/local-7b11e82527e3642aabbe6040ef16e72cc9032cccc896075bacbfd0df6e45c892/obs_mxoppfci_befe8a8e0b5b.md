---
type: Error
title: Himalaya envelope search command failed
description: Terminal execution error due to malformed search query
resource: agentmemory://observation/obs_mxoppfci_befe8a8e0b5b
tags: ["CLI argument parsing", "Himalaya envelope", "Gmail search query syntax", "error"]
timestamp: 2026-12-15T13:03:12.114435+00:00
source: agentmemory
session_id: local-7b11e82527e3642aabbe6040ef16e72cc9032cccc896075bacbfd0df6e45c892
importance: 3
confidence: 1
---
# Summary

The attempt to search Gmail emails using the Himalaya CLI failed because the query parser misidentified the `--page-size` flag as part of the search string. The syntax for the date filter needs adjustment to separate the search query from the CLI arguments.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account gmail "after 2026-12-13" --page-size 50
- Error message: cannot parse search emails query `after 2026-12-13 --page-size 50`
- Parser expected space, 'and', 'or', or end of input after the date filter
- Exit code: 1

## Concepts
- CLI argument parsing
- Himalaya envelope
- Gmail search query syntax

_Importance: 3 · Confidence: 1_
