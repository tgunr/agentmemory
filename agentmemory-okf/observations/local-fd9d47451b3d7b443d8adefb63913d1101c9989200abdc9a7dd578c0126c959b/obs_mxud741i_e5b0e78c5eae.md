---
type: CommandRun
title: Inspected HARD_BUDGET_CAP_MS in fetch provider
description: Terminal grep in /opt/mcp/agentmemory
resource: agentmemory://observation/obs_mxud741i_e5b0e78c5eae
tags: ["TypeScript", "fetch timeout budget", "HARD_BUDGET_CAP_MS", "Math.min", "commandrun"]
timestamp: 2026-12-19T11:59:39.318625+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 3
confidence: 1
---
# Summary

A terminal command searched for the hard budget cap constant in the fetch provider source. The results show a 170000 ms maximum budget that is enforced by clamping the requested timeout value with Math.min.

## Facts
- Grep found HARD_BUDGET_CAP_MS defined as 170000 on line 12 of src/providers/_fetch.ts.
- Line 69 applies the cap via const budgetMs = Math.min(ms, HARD_BUDGET_CAP_MS).
- Command exited with code 0 and no error.

## Concepts
- TypeScript
- fetch timeout budget
- HARD_BUDGET_CAP_MS
- Math.min

## Files
- `/opt/mcp/agentmemory/src/providers/_fetch.ts`

_Importance: 3 · Confidence: 1_
