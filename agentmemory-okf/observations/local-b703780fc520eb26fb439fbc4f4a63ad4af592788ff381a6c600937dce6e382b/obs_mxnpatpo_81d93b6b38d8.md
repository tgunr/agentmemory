---
type: task
title: Create task: Exclude "Gray" tagged DXF files from gallery
description: New kanban task created for design gallery filtering logic
resource: agentmemory://observation/obs_mxnpatpo_81d93b6b38d8
tags: ["Finder tags", "DXF file filtering", "manifest/render pipeline", "PHP gallery implementation", "task"]
timestamp: 2026-12-14T20:04:04.716303+00:00
source: agentmemory
session_id: local-b703780fc520eb26fb439fbc4f4a63ad4af592788ff381a6c600937dce6e382b
importance: 5
confidence: 1
---
# Summary

A new task has been created to modify the design gallery display. The implementation should leverage existing tag reading logic from a local imgtagplus fork to filter out DXF files tagged as "Gray" in Finder.

## Facts
- Target file: /Volumes/alpha/sites/cc/designs/index.php
- Logic source: imgtagplus fork at /Users/davec/Desktop/DXF/imgtagplus-fork
- Goal: Exclude DXF files with Finder "Gray" tag from category design grid, counts, and thumbnails
- Must verify hourly panelrender timer and manifest.json reflect exclusions

## Concepts
- Finder tags
- DXF file filtering
- manifest/render pipeline
- PHP gallery implementation

## Files
- `/Volumes/alpha/sites/cc/designs/index.php`
- `/Users/davec/Desktop/DXF/imgtagplus-fork`

_Importance: 5 · Confidence: 1_
