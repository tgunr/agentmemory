---
type: CommandRun
title: himalaya email search failed due to query flag parsing
description: Terminal command searched himalaya envelopes for default and gmail accounts
resource: agentmemory://observation/obs_my26064u_f2fcf2ddf584
tags: ["himalaya CLI", "email search query parsing", "CLI flag vs query argument separation", "commandrun"]
timestamp: 2026-12-24T23:00:27.534621+00:00
source: agentmemory
session_id: local-e224578170defd718e506661af934e80b69804df112092706ef0481950970a23
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to search emails via himalaya CLI for two accounts since Dec 23 and for unread messages. The searches failed because himalaya's query parser treats --page-size as part of the query rather than a CLI flag, producing parse errors on the hyphen. No email data was retrieved, and the command syntax needs revision to separate flags from the search query.

## Facts
- Tool: terminal, command ran a bash loop over accounts "default" and "gmail"
- Binary: /opt/homebrew/bin/himalaya envelope search --account <acct>
- Query 1: "after 2026-12-23 --page-size 40" failed with parse error on '-'
- Query 2: "not flag seen --page-size 30" failed with parse error on '-'
- Himalaya does not accept --page-size inline with the search query string
- All four searches (2 accounts × 2 queries) returned parse errors; no emails retrieved
- Shell exit code was 0 despite himalaya command errors

## Concepts
- himalaya CLI
- email search query parsing
- CLI flag vs query argument separation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
