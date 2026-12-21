---
type: Error
title: Memory add failed due to capacity limit
description: memory tool at 1,367/1,375 chars, consolidation required before retry
resource: agentmemory://observation/obs_msaiuc0u_07e3a1376aa3
tags: ["memory consolidation", "agent memory limit", "hermes-agent", "error"]
timestamp: 2026-08-01T15:23:45.582248+00:00
source: agentmemory
session_id: 20260801_094203_7f3ac6
importance: 4
confidence: 1
---
# Summary

The memory add operation was rejected because the memory store is at capacity (1,367 of 1,375 chars). The system returned an error requiring consolidation via 'replace' or 'remove' before the new entry about the user's local/main branch and feature-testing habits can be added. Four existing entries cover Hermes development, business context, port preferences, and temp file preferences.

## Facts
- Memory 'add' action failed: store at 1,367/1,375 chars; new entry (298 chars) would exceed limit
- Error instructs to consolidate using 'replace' to merge overlapping entries or 'remove' stale entries, then retry the add
- 4 current entries exist: hermes-agent repo development on local branch, Carlton Crafted business context with cc/ai profiles, canonical port preference (3113 for agentmemory), and /tmp preference over /var/folders/.../T/
- Failed entry content: user has local/main branch diverging from upstream my_main; tests features carefully and corrects description/behavior mismatches directly

## Concepts
- memory consolidation
- agent memory limit
- hermes-agent

_Importance: 4 · Confidence: 1_
