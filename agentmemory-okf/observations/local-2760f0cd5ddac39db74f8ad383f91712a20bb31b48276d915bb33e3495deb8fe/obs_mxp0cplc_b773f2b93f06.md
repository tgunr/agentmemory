---
type: Error
title: Terminal command failed: himalaya envelope search
description: Failed attempt to search emails via CLI
resource: agentmemory://observation/obs_mxp0cplc_b773f2b93f06
tags: ["CLI argument parsing", "himalaya email client", "query syntax error", "error"]
timestamp: 2026-12-15T18:01:14.640213+00:00
source: agentmemory
session_id: local-2760f0cd5ddac39db74f8ad383f91712a20bb31b48276d915bb33e3495deb8fe
importance: 4
confidence: 1
---
# Summary

An attempt to search emails using the 'himalaya' CLI tool failed because the search query syntax was misinterpreted. The parser failed on the '--date' and '--limit' flags, indicating they may need to be passed differently or are being treated as part of the search query string rather than CLI arguments.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default --date 2026-12-15 --limit 50
- Error: cannot parse search emails query
- Parser expected keywords like 'not', 'date', 'after', 'from', 'to', 'subject', 'body', or 'flag' but encountered '-'
- The tool 'himalaya' uses a specific query syntax that does not appear to accept standard CLI flags as part of the search query string

## Concepts
- CLI argument parsing
- himalaya email client
- query syntax error

_Importance: 4 · Confidence: 1_
