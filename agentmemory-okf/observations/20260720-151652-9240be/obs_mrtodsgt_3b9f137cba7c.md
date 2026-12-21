---
type: Error
title: write_file denied by background review: non-whitelisted tool
description: Only memory/skill tools are allowed in this context
resource: agentmemory://observation/obs_mrtodsgt_3b9f137cba7c
tags: ["memory consolidation pipeline", "LLM circuit breaker", "agentmemory derive tiers", "viewer proxy timeout", "error"]
timestamp: 2026-07-20T20:26:46.488192+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 4
confidence: 1
---
# Summary

A write_file attempt containing documentation about empty derived memory tiers was rejected by background review because only memory/skill tools are whitelisted. The rejected content described two live failure modes preventing Layer 2 derivation: an open circuit breaker on mem::consolidate-pipeline and a viewer proxy 10-second timeout that masks real LLM errors as 504s.

## Facts
- Tool write_file was called with markdown content documenting empty derived memory tiers
- Output error: Background review denied non-whitelisted tool: write_file. Only memory/skill tools are allowed.
- The content describes Layer 2 derive pipeline failure modes: open LLM circuit breaker on mem::consolidate-pipeline and viewer proxy 10-second timeout at src/viewer/server.ts:442
- Documentation details gating rules for semantic facts (>=5 summaries), lessons (never auto-saved), crystals (>=1 done/cancelled action), actions (never auto-created), procedural (>=2 recurring patterns), and insights (needs raw material)
- REST port 3111 requires Authorization: Bearer $AGENTMEMORY_SECRET; viewer proxy port 3113 caps calls at 10 seconds

## Concepts
- memory consolidation pipeline
- LLM circuit breaker
- agentmemory derive tiers
- viewer proxy timeout

## Files
- `src/viewer/server.ts`

_Importance: 4 · Confidence: 1_
