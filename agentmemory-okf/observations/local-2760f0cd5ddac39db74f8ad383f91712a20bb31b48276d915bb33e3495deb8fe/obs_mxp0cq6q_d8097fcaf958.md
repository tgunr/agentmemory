---
type: Error
title: Terminal command failure: himalaya envelope search
description: Failed attempt to search Gmail emails via CLI
resource: agentmemory://observation/obs_mxp0cq6q_d8097fcaf958
tags: ["CLI syntax error", "himalaya envelope", "email search query", "error"]
timestamp: 2026-12-15T18:01:15.410272+00:00
source: agentmemory
session_id: local-2760f0cd5ddac39db74f8ad383f91712a20bb31b48276d915bb33e3495deb8fe
importance: 3
confidence: 1
---
# Summary

The attempt to use the 'himalaya' CLI to search for emails failed because the search query syntax was incorrectly formatted. The tool expected specific filter keywords rather than flag-style arguments within the search query segment.

## Facts
- Command run: /opt/homebrew/bin/himalaya envelope search --account gmail --date 2026-12-15 --limit 50
- Exit code: 1
- Error: cannot parse search emails query `--date 2026-12-15 --limit 50`
- Expected query keywords: not, date, after, from, to, subject, body, flag, or nested filter

## Concepts
- CLI syntax error
- himalaya envelope
- email search query

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
