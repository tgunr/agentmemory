---
type: discovery
title: Explore search module directory structure
description: Listing files in app/src/search/ and command_search/ai_queries/
resource: agentmemory://observation/obs_mxolzf17_63049de4ecb0
tags: ["Rust module structure", "command search", "ai queries", "data source pattern", "discovery"]
timestamp: 2026-12-15T11:18:59.803058+00:00
source: agentmemory
session_id: local-75bdd1d4ab62bfb58cf1abff766f64b51d46aae65705d32067d8532192a74a4c
importance: 3
confidence: 1
---
# Summary

The user executed multiple ls commands to map out the contents of the search directory. This provides visibility into the organization of search-related modules and specific data source implementations within the ai_queries subdirectory.

## Facts
- Directory ~/Desktop/OpenWarp/app/src/search/ contains modules like action, ai_context_menu, ai_queries, command_palette, command_search, and search_bar.rs.
- ai_queries/ contains ai_queries_data_source.rs and ai_queries_search_item.rs.
- The module structure suggests a plugin or command-based search architecture.

## Concepts
- Rust module structure
- command search
- ai queries
- data source pattern

## Files
- `~/Desktop/OpenWarp/app/src/search/mod.rs`
- `~/Desktop/OpenWarp/app/src/search/command_search/mod.rs`
- `~/Desktop/OpenWarp/app/src/search/command_search/ai_queries/ai_queries_data_source.rs`
- `~/Desktop/OpenWarp/app/src/search/command_search/ai_queries/ai_queries_search_item.rs`
- `~/Desktop/OpenWarp/app/src/search/search_bar.rs`

_Importance: 3 · Confidence: 1_
