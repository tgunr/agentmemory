---
type: file_edit
title: Update ProjectInfo interface
description: Adding parent_id field to hermes.ts types
resource: agentmemory://observation/obs_mwvb71nb_3e289323fd82
tags: ["TypeScript interface", "Data modeling", "Hierarchical data structures", "file_edit"]
timestamp: 2026-11-24T23:11:40.823365+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 5
confidence: 0.9
---
# Summary

The ProjectInfo interface in the Hermes type definitions was updated to include a parent_id field, allowing for hierarchical project structures. This modification supports linking projects to parent entities.

## Facts
- Added `parent_id: null | string` to the `ProjectInfo` interface.
- The file was updated via a patch operation.

## Concepts
- TypeScript interface
- Data modeling
- Hierarchical data structures

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/types/hermes.ts`

_Importance: 5 · Confidence: 0.9_
