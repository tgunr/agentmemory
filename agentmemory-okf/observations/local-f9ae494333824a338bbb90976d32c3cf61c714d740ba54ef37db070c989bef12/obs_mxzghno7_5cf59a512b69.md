---
type: CommandRun
title: Himalaya envelope search failed to parse query
description: Unread email search via himalaya CLI returned a query parse error
resource: agentmemory://observation/obs_mxzghno7_5cf59a512b69
tags: ["himalaya CLI", "email search query parsing", "CLI flag placement", "commandrun"]
timestamp: 2026-12-23T01:30:41.047339+00:00
source: agentmemory
session_id: local-f9ae494333824a338bbb90976d32c3cf61c714d740ba54ef37db070c989bef12
importance: 3
confidence: 1
---
# Summary

The himalaya CLI envelope search command failed because the query parser interpreted `--page-size 20` as part of the search query rather than a command-line option. The search for unseen emails did not execute. The flag placement or quoting needs correction before retrying.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail 'flag unseen' --page-size 20
- Error: cannot parse search emails query `flag unseen --page-size 20`
- Parser expected space between filters, `and`, `or`, or end of input after `flag unseen`
- The --page-size 20 flag was absorbed into the query string instead of being treated as an option
- Tool exit_code was 0 but command output contained the error

## Concepts
- himalaya CLI
- email search query parsing
- CLI flag placement

_Importance: 3 · Confidence: 1_
