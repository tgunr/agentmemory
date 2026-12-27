---
type: CommandRun
title: Himalaya envelope search failed due to query syntax error
description: Terminal command searching emails across default and gmail accounts for 2026-12-25 and 2026-12-24
resource: agentmemory://observation/obs_my3g2xv1_1da28a2aacdb
tags: ["himalaya CLI email search", "query syntax error", "terminal command execution", "commandrun"]
timestamp: 2026-12-25T20:30:19.117445+00:00
source: agentmemory
session_id: local-d44085bd5163686a4c2c125ba5266f476a870035ed79fecbb6c04083ef6660dc
importance: 4
confidence: 1
---
# Summary

A terminal command was run to search email envelopes using the himalaya CLI across two accounts and two dates. The command failed because `-s 100 -w 200` was appended directly after the date filter without a separating keyword like `and`, causing a query parse error in all four iterations. No emails were retrieved; the user must revise the himalaya query syntax.

## Facts
- Tool: terminal; command searched himalaya envelopes for accounts "default" and "gmail" on dates 2026-12-25 and 2026-12-24 with -s 100 -w 200
- Error: query syntax error "found '-' expected space between filters, `and`, `or`, or end of input" caused by `-s` flag immediately following date query without separator
- All four account/date combinations produced the identical syntax error
- Exit code 0, duration 2040ms, status ok despite query errors in output

## Concepts
- himalaya CLI email search
- query syntax error
- terminal command execution

_Importance: 4 · Confidence: 1_
