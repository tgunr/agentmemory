---
type: CommandRun
title: Query project database for agentmemory
description: Searching SQLite profile database for agentmemory related projects and folders
resource: agentmemory://observation/obs_mtf8txci_ddcc673aed35
tags: ["SQLite database", "project metadata", "file system structure", "commandrun"]
timestamp: 2026-08-30T03:22:03.664580+00:00
source: agentmemory
session_id: 20260829_222045_99a6be
importance: 4
confidence: 1
---
# Summary

The user executed a multi-step SQLite query to locate project metadata and directory structures associated with 'agentmemory'. This identifies the primary storage location and workspace directories for the AgentMemory service.

## Facts
- Profile DB location: /Users/davec/.hermes/profiles/ai/projects.db
- Project 'agentmemory' (ID: ec1fdb9f-cab9-4471-8d89-33797906d1ca) primary path: /Volumes/AI/agentmemory
- Project 'agentmemory-2' (ID: p_40415cbd) primary path: /Volumes/AI/agentmemory
- Folders for ec1fdb9f include /Volumes/AI/agentmemory (source) and /Users/davec/.hermes/profiles/ai/workspace/agentmemory (workspace)

## Concepts
- SQLite database
- project metadata
- file system structure

## Files
- `/Users/davec/.hermes/profiles/ai/projects.db`
- `/Volumes/AI/agentmemory`
- `/Users/davec/.hermes/profiles/ai/workspace/agentmemory`

_Importance: 4 · Confidence: 1_
