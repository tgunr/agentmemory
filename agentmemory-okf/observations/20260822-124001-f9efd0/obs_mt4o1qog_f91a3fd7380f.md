---
type: Search
title: Session search: hermes storage new format update
description: Returned comparison of memory tools including Hermes plugin and agentmemory details
resource: agentmemory://observation/obs_mt4o1qog_f91a3fd7380f
tags: ["session_search", "memory tools comparison", "Hermes plugin", "agentmemory", "LongMemEval benchmark", "search"]
timestamp: 2026-08-22T17:42:34.572671+00:00
source: agentmemory
session_id: 20260822_124001_f9efd0
importance: 4
confidence: 1
---
# Summary

A session_search for "hermes storage new format update" returned a memory tool comparison session. Key findings include Hermes native plugin PR #4154 with documented gaps, and agentmemory's verified 95.2% R@5 on LongMemEval-S as a self-hosted SQLite-based alternative.

## Facts
- Session ID: 20260822_074946_306990, model upstage/solar-pro4:free, desktop source
- Hermes has a native plugin (PR #4154) reviewed by Hindsight team with gap notes
- Identified Hermes plugin gaps: missing timestamp/document_id/tags on retain, missing tag filtering on recall, new client per tool call lifecycle
- agentmemory: self-hosted memory engine + MCP server, SQLite + iii-engine, 95.2% R@5 on LongMemEval-S
- agentmemory consolidation: 4-tier Working → Episodic → Semantic → Procedural with Ebbinghaus decay

## Concepts
- session_search
- memory tools comparison
- Hermes plugin
- agentmemory
- LongMemEval benchmark

## Files
- `session_id: 20260822_074946_306990`

_Importance: 4 · Confidence: 1_
