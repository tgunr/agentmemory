---
type: CommandRun
title: Inspected Obsidian graph.json structure
description: Ran Python to check top-level keys and node/link counts in /Users/davec/basic-memory/.obsidian/graph.json
resource: agentmemory://observation/obs_mtg2vjf2_5a13c92d0d4b
tags: ["Obsidian graph.json", "graph view configuration", "commandrun"]
timestamp: 2026-08-30T17:23:07.395925+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 3
confidence: 1
---
# Summary

Inspected the Obsidian graph.json file to determine its structure and whether it contains graph nodes/edges. The file holds view/display configuration only, with no nodes or links arrays, meaning it does not store graph relationship data.

## Facts
- graph.json top-level keys are view settings: collapse-filter, search, showTags, showAttachments, hideUnresolved, showOrphans, collapse-color-groups, colorGroups, collapse-display, showArrow
- No 'nodes' or 'links' keys exist at the top level, so graph.json contains configuration, not graph data
- Sample includes textFadeMultiplier, nodeSizeMultiplier, lineSizeMultiplier
- Command exited with code 0 and no error

## Concepts
- Obsidian graph.json
- graph view configuration

## Files
- `/Users/davec/basic-memory/.obsidian/graph.json`

_Importance: 3 · Confidence: 1_
