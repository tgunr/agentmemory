---
type: Error
title: Himalaya envelope search command failed
description: Terminal execution error during email search
resource: agentmemory://observation/obs_mxouzlhi_e040df572412
tags: ["CLI argument parsing", "himalaya CLI", "email search query syntax", "error"]
timestamp: 2026-12-15T15:31:04.710998+00:00
source: agentmemory
session_id: local-597d98abdc7005242c82ccc21efe030e7911633e6eb0880b2c21d09426525a90
importance: 4
confidence: 1
---
# Summary

The attempt to search Gmail emails using the Himalaya CLI failed because the command-line arguments were incorrectly parsed as the search query itself. This indicates a syntax error in how the tool handles flags versus the search query string.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account gmail --after 2026-12-14 --limit 50
- Error: cannot parse search emails query `--after 2026-12-14 --limit 50`
- The parser expected keywords like 'not', 'date', 'after', 'from', etc., but failed on the provided arguments
- Exit code: 1

## Concepts
- CLI argument parsing
- himalaya CLI
- email search query syntax

_Importance: 4 · Confidence: 1_
