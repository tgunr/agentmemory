---
type: Search
title: Search project hierarchy patterns in projects_db.py
description: Searching for tree/nested/parent logic in the projects database implementation
resource: agentmemory://observation/obs_ms88ii1t_a51e1eb12903
tags: ["directory hierarchy", "path nesting", "project resolution", "search"]
timestamp: 2026-07-31T00:59:05.050119+00:00
source: agentmemory
session_id: 01ee7c61f99f
importance: 5
confidence: 1
---
# Summary

The search for hierarchy-related terms in projects_db.py revealed how project paths are managed and resolved. It confirms that nested projects are handled by selecting the most specific directory in a hierarchy.

## Facts
- Found reference to path.parent.mkdir for directory creation on line 163
- Identified logic regarding folder ownership: a folder owns a path if the path is nested under it
- Conflict resolution strategy: the most specific (longest) folder wins when resolving nested projects

## Concepts
- directory hierarchy
- path nesting
- project resolution

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 5 · Confidence: 1_
