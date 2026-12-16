---
type: Error
title: Terminal command failed: himalaya envelope search
description: Failed to execute email search via himalaya CLI
resource: agentmemory://observation/obs_mxot73d4_057bcaef1c8d
tags: ["CLI syntax error", "himalaya CLI", "email search query", "error"]
timestamp: 2026-12-15T14:40:55.240080+00:00
source: agentmemory
session_id: local-6b21ec2c0ca65d8aff6f1f94b012137f37099f27b5f33e493efee258f4293e06
importance: 3
confidence: 1
---
# Summary

The user attempted to search for unread Gmail messages using the himalaya CLI. The command failed because the search query syntax was misinterpreted by the tool, likely due to a confusion between CLI flags and the search query parameters.

## Facts
- Command attempted: /opt/homebrew/bin/himalaya envelope search --account gmail --unread --after 2026-12-13
- Exit code: 1
- Error message indicates a parsing failure for the search query: `--unread --after 2026-12-13`
- Parser expected keywords like 'not', 'date', 'after', 'from', 'to', 'subject', 'body', or 'flag' instead of the provided flags

## Concepts
- CLI syntax error
- himalaya CLI
- email search query

_Importance: 3 · Confidence: 1_
