---
type: CommandRun
title: Found duplicate agentmemory session notes
description: Python scan of ~/.startup/basic-memory/summary/agentmemory
resource: agentmemory://observation/obs_mtg0pnst_bd9fb6e95d78
tags: ["agentmemory", "duplicate notes", "session ID deduplication", "commandrun"]
timestamp: 2026-08-30T16:22:33.911494+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 4
confidence: 1
---
# Summary

A diagnostic Python script scanned the agentmemory note directory and identified 5 session IDs that each have two different markdown files sharing the same am_session header, revealing duplicate notes created with different naming conventions.

## Facts
- Script scanned .md files in ~/.startup/basic-memory/summary/agentmemory for am_session headers
- Found 5 sessions with duplicate note files sharing the same session ID
- Session 2026061309072923008600 has web-search-for-slow-roasted-duck-recipes-with-cooking-techni.md and 20260613_090729_23008600.md
- Session 20260718061804159701 has fix-and-audit-agentmemory-observer-plugin-secret-fallback.md and 20260718_061804_159701.md
- Duplicates follow pattern of descriptive slug filename vs timestamp-based filename for same session

## Concepts
- agentmemory
- duplicate notes
- session ID deduplication

## Files
- `/Users/davec/.startup/basic-memory/summary/agentmemory`

_Importance: 4 · Confidence: 1_
