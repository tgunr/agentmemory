---
type: CommandRun
title: Himalaya email search failed due to malformed query syntax
description: Attempted to search Gmail envelopes after 2026-12-23 with limit 60
resource: agentmemory://observation/obs_my1s2m9g_64b0cb6002bf
tags: ["Himalaya CLI", "email search query syntax", "commandrun"]
timestamp: 2026-12-24T16:30:27.124344+00:00
source: agentmemory
session_id: local-bf432dd362643de683fb879fcc17464ee0d593d91224b894d4f9df8dff9cea88
importance: 2
confidence: 1
---
# Summary

The search command did not execute because Himalaya interpreted part of the command as a query filter. The `-s 60` option appears to have been included in the query string instead of being parsed as a separate CLI option.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail "after 2026-12-23" -s 60
- Himalaya returned a parse error for query `after 2026-12-23 -s 60`
- The parser found '-' where it expected a space, `and`, `or`, or end of input
- Exit code was 0 despite the error output

## Concepts
- Himalaya CLI
- email search query syntax

_Importance: 2 · Confidence: 1_
