---
type: CommandRun
title: himalaya envelope search failed due to query syntax error
description: Terminal command searched iCloud and Gmail accounts after 2026-12-21 with -s and -w flags
resource: agentmemory://observation/obs_mxzjovbc_5d589558d181
tags: ["himalaya CLI email search query syntax", "terminal command execution and error handling", "commandrun"]
timestamp: 2026-12-23T03:00:16.392000+00:00
source: agentmemory
session_id: local-93f25e2cc0a76edefde9b15caadbb97cdf578c85aa3ae5144bcaec5623a00b2d
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to search emails on two himalaya accounts (default/iCloud and Gmail) for messages after 2026-12-21 with size and width flags. The himalaya CLI rejected the query because the -s and -w flags were appended directly to the date filter without proper separation. Both account searches failed identically with exit code 1.

## Facts
- Command used himalaya envelope search for accounts "default" and "gmail" with query "after 2026-12-21 -s 60 -w 200"
- Both searches failed with identical error: cannot parse search emails query, found '-' expected space between filters, `and`, `or`, or end of input
- Exit code was 1, tool status was error, duration was 1262ms
- himalaya binary located at /opt/homebrew/bin/himalaya
- Task ID: cron:4146a8cc1cca:8fd056d871f3407b9a1bd557de3c64ec

## Concepts
- himalaya CLI email search query syntax
- terminal command execution and error handling

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
