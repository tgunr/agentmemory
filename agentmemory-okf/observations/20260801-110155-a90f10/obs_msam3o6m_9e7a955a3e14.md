---
type: Error
title: Memory add failed: store at capacity
description: post_tool_call memory action refused at 1,972/2,200 chars
resource: agentmemory://observation/obs_msam3o6m_9e7a955a3e14
tags: ["memory limit", "memory consolidation", "hermes config", "error"]
timestamp: 2026-08-01T16:55:00.128501+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 5
confidence: 1
---
# Summary

The agent attempted to add a Hermes configuration entry to memory, but the store was already near its 2,200-character cap. The add was rejected, and the system listed existing entries and advised consolidation or removal before retrying. No new facts were persisted.

## Facts
- Memory usage is 1,972/2,200 characters; adding a 498-char entry would exceed the limit.
- The add action returned success=false with an error instructing to consolidate via 'replace' or remove stale entries before retrying.
- Current memory contains 9 entries covering Hermes profiles, PYTHONPATH, worktree testing, Kilo API URLs, Mac/PVE split, engine architecture, and fork integration.
- Suggested remediation: merge overlapping entries with 'replace' or remove less important entries, then re-attempt the add in the same turn.

## Concepts
- memory limit
- memory consolidation
- hermes config

## Files
- `memory`

_Importance: 5 · Confidence: 1_
