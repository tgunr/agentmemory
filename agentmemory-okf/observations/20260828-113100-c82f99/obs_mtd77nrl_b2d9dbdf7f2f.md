---
type: FileRead
title: Read projects.py implementation
description: Examining cmd_move function logic
resource: agentmemory://observation/obs_mtd77nrl_b2d9dbdf7f2f
tags: ["project hierarchy", "cycle detection", "filesystem synchronization", "slugification", "fileread"]
timestamp: 2026-08-28T17:01:12.845490+00:00
source: agentmemory
session_id: 20260828_113100_c82f99
importance: 4
confidence: 1
---
# Summary

The user read a portion of the projects.py script to understand how project moves and re-parenting are implemented. This reveals the logic for maintaining synchronization between the project registry and the filesystem hierarchy.

## Facts
- cmd_move function handles re-parenting and folder relocation for projects.
- The function includes cycle detection to prevent a project from becoming its own descendant.
- Relocation involves both updating the registry 'parent' link and moving the physical directory via _relocate_disk.
- Paths can be re-derived from a new parent using a slug-based convention: parent/<slug>.

## Concepts
- project hierarchy
- cycle detection
- filesystem synchronization
- slugification

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`

_Importance: 4 · Confidence: 1_
