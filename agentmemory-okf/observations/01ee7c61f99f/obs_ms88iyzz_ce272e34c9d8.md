---
type: Search
title: Search session lineage in models.py
description: Searching for parent/child relationship patterns in session models
resource: agentmemory://observation/obs_ms88iyzz_ce272e34c9d8
tags: ["session lineage", "parent_session_id", "session branching", "database schema", "search"]
timestamp: 2026-07-31T00:59:27.016048+00:00
source: agentmemory
session_id: 01ee7c61f99f
importance: 5
confidence: 1
---
# Summary

The search identified extensive use of parent/child session relationships in the API models. This confirms that the session model is designed to support a lineage/tree structure, likely for branching or compression workflows.

## Facts
- The file /Users/davec/hermes-webui/api/models.py contains significant logic regarding 'parent_session_id'
- Lineage tracking involves 'parent_session_id', 'parent_title', 'parent_source', and '_parent_lineage_root_id'
- The system handles session compression, branching (forks), and stale parent segments
- SQL queries in the model explicitly select 'parent_session_id' and 'end_reason'

## Concepts
- session lineage
- parent_session_id
- session branching
- database schema

## Files
- `/Users/davec/hermes-webui/api/models.py`

_Importance: 5 · Confidence: 1_
