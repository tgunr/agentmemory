---
type: CommandRun
title: Memory add failed: workspace org preference entry exceeds 2,200 char limit
description: post_tool_call hook on memory tool; current usage 1,981/2,200 chars
resource: agentmemory://observation/obs_mtd7hfz6_8b43f2c96fc8
tags: ["memory consolidation", "workspace project structure", "global knowledge base", "AGENTS.md pointers", "commandrun"]
timestamp: 2026-08-28T17:08:49.307332+00:00
source: agentmemory
session_id: 20260828_113100_c82f99
importance: 5
confidence: 1
---
# Summary

Attempted to add a workspace organization preference to agent memory, but the write was rejected because memory is nearly full (1,981/2,200 chars). The entry described where real subprojects should live (dedicated projects/ subfolder) and the preference for a single global knowledge base over per-project KB files. The system requires consolidating or removing existing entries before the add can succeed.

## Facts
- Memory add action failed: entry at 1,981/2,200 chars; adding 381 chars would exceed limit
- Rejected entry: workspace org preference — real subprojects go in parent's dedicated projects/ subfolder (e.g. epoxy/projects/), NOT mixed with scaffolding dirs (design/molds/materials/casts/photos)
- Prefers ONE global KB at /Volumes/projects/knowledge-base/PROBLEMS-REMEDIES.md via problem-remedy-kb with [Epoxy] tag, pointers in project AGENTS.md, over per-project KB files
- System instructs to consolidate using memory 'replace' to merge overlapping entries or 'remove' stale entries, then retry add in same turn
- Existing entries include MCP Router guide, AgentMemory integration, CNC profile, Affinity 2, DTF decals, TX UV printing, macOS Tahoe beta issues, and /Volumes/davec warning

## Concepts
- memory consolidation
- workspace project structure
- global knowledge base
- AGENTS.md pointers

## Files
- `/Volumes/projects/knowledge-base/PROBLEMS-REMEDIES.md`

_Importance: 5 · Confidence: 1_
