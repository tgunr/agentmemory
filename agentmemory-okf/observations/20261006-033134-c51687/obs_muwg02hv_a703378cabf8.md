---
type: CommandRun
title: Searched Hermes LevelDB storage for project-related keys
description: Python script scanned LevelDB files for projectFilter/projectScope/sidebarProject fragments
resource: agentmemory://observation/obs_muwg02hv_a703378cabf8
tags: ["LevelDB key-value storage", "project scope filtering", "sidebar project", "commandrun"]
timestamp: 2026-10-06T08:54:34.911350+00:00
source: agentmemory
session_id: 20261006_033134_c51687
importance: 3
confidence: 1
---
# Summary

An execute_code call scanned LevelDB files in the Hermes Local Storage directory for project-related key fragments. Two matches were found: 'projectScope' and 'sidebarProjectFilter', suggesting these keys are stored in Hermes's local LevelDB database, likely related to sidebar project filtering or scoping functionality.

## Facts
- Searched directory: /Users/davec/Library/Application Support/Hermes/Local Storage/leveldb
- Regex matched projectFilter, project-filter, projectScope, projectScopeId, sidebarProject with surrounding context
- Found 2 hits: 'projectScope' and 'sidebarProjectFilter'
- Exit code 0, execution duration 0.22 seconds

## Concepts
- LevelDB key-value storage
- project scope filtering
- sidebar project

## Files
- `/Users/davec/Library/Application Support/Hermes/Local Storage/leveldb`

_Importance: 3 · Confidence: 1_
