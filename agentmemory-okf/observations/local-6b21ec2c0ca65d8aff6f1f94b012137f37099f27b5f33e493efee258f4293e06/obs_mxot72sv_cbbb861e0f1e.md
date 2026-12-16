---
type: CommandRun
title: Terminal command failure: himalaya envelope search
description: Attempted to search for unread emails after a specific date
resource: agentmemory://observation/obs_mxot72sv_cbbb861e0f1e
tags: ["CLI syntax error", "himalaya email client", "query parsing", "commandrun"]
timestamp: 2026-12-15T14:40:54.511943+00:00
source: agentmemory
session_id: local-6b21ec2c0ca65d8aff6f1f94b012137f37099f27b5f33e493efee258f4293e06
importance: 3
confidence: 1
---
# Summary

The attempt to use flags --unread and --after directly as a query string failed because the himalaya CLI expects a specific query syntax rather than command-line flags passed as the search argument. This indicates a syntax error in how the search filter is being constructed for the himalaya tool.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account default --unread --after 2026-12-13
- Exit code: 1
- Error: cannot parse search emails query
- Parser expected keywords like 'not', 'date', 'after', 'from', 'to', 'subject', 'body', or 'flag' instead of the provided sequence

## Concepts
- CLI syntax error
- himalaya email client
- query parsing

_Importance: 3 · Confidence: 1_
