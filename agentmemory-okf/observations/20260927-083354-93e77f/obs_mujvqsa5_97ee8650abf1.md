---
type: file_write
title: Layer color script written for Affinity 3
description: Wrote layer-colors.js to ~/affinity-scripts/
resource: agentmemory://observation/obs_mujvqsa5_97ee8650abf1
tags: ["Affinity scripting", "compound command undoable action", "layer coloring", "JavaScript", "file_write"]
timestamp: 2026-09-27T13:54:15.336729+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 5
confidence: 1
---
# Summary

A JavaScript script was written to ~/affinity-scripts/layer-colors.js that colors Affinity 3 layer swatches from a 16-color vibrant palette, optionally recursing into nested layers and repainting vector/text fills, all bundled into a single compound command so one Cmd+Z reverts everything. The file was created successfully, verified, and passed linting with no errors.

## Facts
- Script assigns each layer's tag/swatch color from a 16-color vibrant palette in one undoable step via CompoundCommandBuilder
- Supports optional nested layer coloring (APPLY_TO_NESTED) and object fill recoloring (ALSO_FILL_OBJECTS)
- Palette cycles if there are more than 16 layers
- Resolved path: /Users/davec/affinity-scripts/layer-colors.js; 2947 bytes written; dirs created; verified; lint status ok
- Uses app, Document, DocumentCommand, CompoundCommandBuilder, RGBA8 modules and affinity:common BlendMode

## Concepts
- Affinity scripting
- compound command undoable action
- layer coloring
- JavaScript

## Files
- `/Users/davec/affinity-scripts/layer-colors.js`

_Importance: 5 · Confidence: 1_
