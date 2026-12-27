---
type: CommandRun
title: Himalaya email search returns empty results
description: Searching Gmail for emails after 2026-12-23
resource: agentmemory://observation/obs_my3nljzn_b46e239b8f41
tags: ["email search", "himalaya CLI", "Gmail envelope search", "commandrun"]
timestamp: 2026-12-26T00:00:44.915103+00:00
source: agentmemory
session_id: local-1205adfeee43aea29da87324d7613b3213aef278cbbb659dd1dac6fcb0a4469a
importance: 3
confidence: 1
---
# Summary

A himalaya CLI command was run to search Gmail envelopes for emails dated after December 23, 2026, requesting page 3 with 50 results per page. The command completed successfully with exit code 0 but returned an empty result set, indicating no matching emails were found.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope search --account gmail -w 200 -s 50 -p 3 "after 2026-12-23"
- Exit code: 0, status: ok, duration: 1183ms
- Result table empty: no emails found matching the search criteria

## Concepts
- email search
- himalaya CLI
- Gmail envelope search

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
