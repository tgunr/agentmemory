---
type: Error
title: Python script failed to find 3MF backup file
description: Attempted to extract MK4 0.4 native baseline from PrusaSlicer3 project
resource: agentmemory://observation/obs_mv2qcxvi_c7a52e2ead80
tags: ["3MF file format", "PrusaSlicer project configuration", "JSON metadata extraction", "error"]
timestamp: 2026-10-10T18:31:08.667927+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 3
confidence: 1
---
# Summary

An inline Python script attempted to inspect a PrusaSlicer 3MF project file to establish a hardware/printer configuration baseline. The execution failed because the specified file path does not exist on the filesystem.

## Facts
- Target file path: /Users/davec/Library/Application Support/PrusaSlicer3-dev/backup_projects/em54fk_mlccx8_unnamed_project.3mf
- Error: FileNotFoundError [Errno 2]
- The script intended to parse 'Metadata/PrusaSlicer3_project.json' from the 3MF zip archive to extract hardware config and printer settings

## Concepts
- 3MF file format
- PrusaSlicer project configuration
- JSON metadata extraction

## Files
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/backup_projects/em54fk_mlccx8_unnamed_project.3mf`

_Importance: 3 · Confidence: 1_
