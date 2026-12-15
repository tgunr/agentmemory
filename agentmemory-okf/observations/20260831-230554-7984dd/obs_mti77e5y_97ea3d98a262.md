---
type: Error
title: Session search failed
description: Attempted to search current session lineage
resource: agentmemory://observation/obs_mti77e5y_97ea3d98a262
tags: ["session lineage", "context window", "error"]
timestamp: 2026-09-01T04:59:51.283458+00:00
source: agentmemory
session_id: 20260831_230554_7984dd
importance: 1
confidence: 1
---
# Summary

An attempt was made to search the message history of the current active session. The operation was rejected because the search anchor is already part of the active context, making the search redundant.

## Facts
- The tool session_search failed with a scroll rejection error
- Error message: "scroll rejected: anchor lives in the current session lineage (already in your active context)"
- The search targeted session_id 20260831_230733_628f7a

## Concepts
- session lineage
- context window

_Importance: 1 · Confidence: 1_
