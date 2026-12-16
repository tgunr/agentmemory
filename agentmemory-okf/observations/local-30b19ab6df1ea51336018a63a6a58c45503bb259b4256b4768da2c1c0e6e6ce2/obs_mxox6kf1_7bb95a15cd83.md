---
type: Error
title: Command Failure: Himalaya envelope search
description: Attempted to search Gmail emails via CLI
resource: agentmemory://observation/obs_mxox6kf1_7bb95a15cd83
tags: ["CLI argument parsing", "himalaya envelope", "Gmail search query syntax", "error"]
timestamp: 2026-12-15T16:32:29.149243+00:00
source: agentmemory
session_id: local-30b19ab6df1ea51336018a63a6a58c45503bb259b4256b4768da2c1c0e6e6ce2
importance: 4
confidence: 1
---
# Summary

The attempt to search Gmail using the Himalaya CLI failed because the flags --date and --limit were interpreted as part of the search query string rather than command-line arguments. This indicates a syntax error in how the command is being constructed or how the tool parses arguments.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account gmail --date 2026-12-15 --limit 50
- Error: cannot parse search emails query `--date 2026-12-15 --limit 50`
- The parser expected keywords like 'not', 'date', 'after', 'from', 'to', 'subject', 'body', or 'flag' instead of the provided flags.
- Exit code 1

## Concepts
- CLI argument parsing
- himalaya envelope
- Gmail search query syntax

_Importance: 4 · Confidence: 1_
