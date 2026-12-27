---
type: Search
title: Found quick_commands references in methods_tools.py
description: Searched *.py for quick_commands in tui_gateway directory
resource: agentmemory://observation/obs_mu77aunu_0467917bb7f9
tags: ["quick_commands", "RPC handlers", "configuration catalog", "search"]
timestamp: 2026-09-18T16:56:47.032392+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 3
confidence: 1
---
# Summary

A file search for "quick_commands" pattern across Python files in the tui_gateway directory returned 6 matches, all concentrated in methods_tools.py. The results show quick_commands are cataloged, loaded from profile config, invoked as RPC handlers, and discovered dynamically with error handling for unavailable discovery.

## Facts
- Search found 6 total matches in 1 file: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Line 396 defines _catalog_quick_commands(cat: _Catalog) -> None
- Line 397 loads quick_commands from config via _load_cfg().get("quick_commands", {})
- Line 442 calls _catalog_quick_commands(cat)
- Line 444 shows a warning message for quick_commands discovery unavailability
- Line 494 retrieves a specific quick command by name from config
- Line 535 documents that quick_commands live in profile's config/home, not upstream of RPC handlers

## Concepts
- quick_commands
- RPC handlers
- configuration catalog

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 3 · Confidence: 1_
