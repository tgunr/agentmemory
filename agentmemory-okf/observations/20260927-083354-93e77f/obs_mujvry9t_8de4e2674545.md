---
type: Error
title: kanban_comment failed: unknown task ID
description: post_tool_call hook attempted to comment on task 20260927_083354_93e77f
resource: agentmemory://observation/obs_mujvry9t_8de4e2674545
tags: ["kanban comment", "task ID mismatch", "Affinity 3 script", "error"]
timestamp: 2026-09-27T13:55:09.753905+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 3
confidence: 1
---
# Summary

A post_tool_call hook attempted to post a kanban comment announcing delivery of an Affinity 3 layer-coloring script, but the task ID 20260927_083354_93e77f was unknown to the kanban system, so the comment failed. The script colors layer swatches via Affinity 3 commands, cycles a 16-color palette past 16 layers, and runs from the Window > General > Scripts panel.

## Facts
- Tool: kanban_comment
- Task ID: 20260927_083354_93e77f
- Error returned: unknown task 20260927_083354_93e77f
- Comment body described delivery of ~/affinity-scripts/layer-colors.js, an Affinity 3 script
- Script uses DocumentCommand.createSetTagColour() wrapped in CompoundCommandBuilder for single undo step
- Script features 16-colour UV-print palette, APPLY_TO_NESTED and ALSO_FILL_OBJECTS config flags

## Concepts
- kanban comment
- task ID mismatch
- Affinity 3 script

## Files
- `~/affinity-scripts/layer-colors.js`

_Importance: 3 · Confidence: 1_
