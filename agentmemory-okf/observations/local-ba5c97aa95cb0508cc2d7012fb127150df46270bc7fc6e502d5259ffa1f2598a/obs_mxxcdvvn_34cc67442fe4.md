---
type: CommandRun
title: Himalaya email search query failed due to syntax error
description: Search for emails after 2026-12-19 with -s 100 flag
resource: agentmemory://observation/obs_mxxcdvvn_34cc67442fe4
tags: ["himalaya CLI", "email search query syntax", "command-line pipeline error masking", "commandrun"]
timestamp: 2026-12-21T14:00:14.243247+00:00
source: agentmemory
session_id: local-ba5c97aa95cb0508cc2d7012fb127150df46270bc7fc6e502d5259ffa1f2598a
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to search emails using himalaya envelope search for messages after 2026-12-19 with a size limit of 100. The query failed because himalaya's query parser requires a separator such as `and` or `or` between filters, and rejected `-s` appearing directly after the date. The shell pipeline returned exit code 0 even though himalaya emitted an error, potentially masking the failure in automation.

## Facts
- Command executed: cd ~ && /opt/homebrew/bin/himalaya envelope search --account default 'after 2026-12-19' -s 100 2&>1 | tail -60
- Himalaya error: cannot parse search emails query `after 2026-12-19 -s 100`
- Parse error location: query:1:18, found '-' expected space between filters, `and`, `or`, or end of input
- Shell exit code was 0 despite himalaya error due to pipeline masking
- Command duration: 856ms

## Concepts
- himalaya CLI
- email search query syntax
- command-line pipeline error masking

_Importance: 3 · Confidence: 1_
