---
type: Error
title: Himalaya envelope search query failure
description: Terminal command failed due to syntax error in email search query
resource: agentmemory://observation/obs_mxox7p6z_f4b46451ccc3
tags: ["CLI argument parsing", "search query syntax", "himalaya envelope", "error"]
timestamp: 2026-12-15T16:33:21.995457+00:00
source: agentmemory
session_id: local-30b19ab6df1ea51336018a63a6a58c45503bb259b4256b4768da2c1c0e6e6ce2
importance: 4
confidence: 1
---
# Summary

An attempt to search Gmail via the Himalaya CLI tool failed because the query syntax was misinterpreted. The parser appears to be including command-line flags (like --page-size) as part of the email search query itself, suggesting a quoting or argument parsing issue with the tool.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account gmail "date 2026-12-14" --page-size 50 --json
- Error message: cannot parse search emails query `date 2026-12-14 --page-size 50 --json`
- Parser error detail: found '-' expected space between filters, `and`, `or`, or end of input

## Concepts
- CLI argument parsing
- search query syntax
- himalaya envelope

_Importance: 4 · Confidence: 1_
