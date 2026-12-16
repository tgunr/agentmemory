---
type: CommandRun
title: Himalaya envelope search failed
description: Attempted to search emails using terminal command
resource: agentmemory://observation/obs_mxp0f2to_29cfc9e23a31
tags: ["CLI syntax error", "himalaya email client", "query parsing", "commandrun"]
timestamp: 2026-12-15T18:03:05.100405+00:00
source: agentmemory
session_id: local-2760f0cd5ddac39db74f8ad383f91712a20bb31b48276d915bb33e3495deb8fe
importance: 3
confidence: 1
---
# Summary

The attempt to search for emails containing "body deadline" via the Himalaya CLI failed due to a syntax error in the query string. The parser incorrectly interpreted the command-line arguments as part of the email search query itself.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default "body deadline" --page-size 20
- Error: cannot parse search emails query `body deadline --page-size 20`
- Parsing error indicates a missing operator (and, or) or space between filters near the dash in `--page-size`
- Exit code: 1

## Concepts
- CLI syntax error
- himalaya email client
- query parsing

_Importance: 3 · Confidence: 1_
