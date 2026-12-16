---
type: CommandRun
title: Search design selection metadata and schema
description: Grep design-selection.js for key data attributes and manifest structure
resource: agentmemory://observation/obs_mxoo4k3u_4d856b022aa2
tags: ["composite ID", "DOM data attributes", "selection state management", "data-cc-design-*", "commandrun"]
timestamp: 2026-12-15T12:18:58.890753+00:00
source: agentmemory
session_id: local-60f8938f69f1e39d2871243b5b9198f7092432048ea9b88a73d2623d33a69bbf
importance: 5
confidence: 1
---
# Summary

The user ran a grep command to inspect the structure of design selection in design-selection.js. This revealed how design metadata is mapped to DOM elements and how the unique identifiers are constructed for selection tracking.

## Facts
- Design records use a composite ID format: "Category|subdir|file"
- Key record properties: id, name, source, category, subdir, file, ext, relPath, path, thumb
- DOM elements use data attributes like data-cc-design-id, data-cc-design-category, and data-cc-design-path
- Selection state is managed via a Map (id -> record) to maintain insertion order

## Concepts
- composite ID
- DOM data attributes
- selection state management
- data-cc-design-*

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_e30ffb16/work/design-selection.js`
- `/Users/davec/.hermes/kanban/workspaces/t_e30ffb16/work/test-design-selection.js`

_Importance: 5 · Confidence: 1_
