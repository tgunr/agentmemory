---
type: file_write
title: Created Basic Memory knowledge graph HTML viewer
description: Standalone D3.js visualization reading from ~/.basic-memory/memory.db
resource: agentmemory://observation/obs_mtg269xy_3d02d7792dd9
tags: ["Basic Memory knowledge graph", "D3.js force-directed graph", "SQLite memory.db", "tag-derived edges", "self-contained HTML visualization", "file_write"]
timestamp: 2026-08-30T17:03:28.719889+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 4
confidence: 1
---
# Summary

An HTML knowledge-graph viewer was generated for the Basic Memory SQLite store, visualizing 188 notes and distinguishing 8 real relations from tag-derived links. The page embeds a stats/search UI and an SVG rendered with D3, making the sparse native edge count explicit through its warning banner.

## Facts
- Wrote /private/tmp/bm_graph.html (8859 bytes), verified true; lint skipped because no linter exists for .html files.
- File is a self-contained HTML page using D3 v7 loaded from cdn.jsdelivr.net and an embedded data object injected where the placeholder __DATA__ appears.
- Layout: 300px sidebar with stats, search input, tag pills, a toggle for derived links, and a detail pane; main area holds an SVG with force nodes/edges.
- Data source is ~/.basic-memory/memory.db (SQLite); 188 notes appear as nodes.
- Graph shows 8 real relations plus 21 observations; most edges are derived (shared tag) and rendered as dashed gray lines, while real relations use the accent color.
- Sidebar warning text states the index has only 8 real relations, so graph richness comes from tags and folders rather than native edges.
- Styling uses a dark theme with CSS variables (--foreground #e6e6e6, --accent #7aa2f7, --card #161616, --tag #3b4252).

## Concepts
- Basic Memory knowledge graph
- D3.js force-directed graph
- SQLite memory.db
- tag-derived edges
- self-contained HTML visualization

## Files
- `/private/tmp/bm_graph.html`

_Importance: 4 · Confidence: 1_
