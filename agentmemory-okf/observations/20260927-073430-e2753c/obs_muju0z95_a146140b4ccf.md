---
type: FileRead
title: Read Kilo agent config permissions and indexing settings
description: Lines 915-949 of /Users/davec/.config/kilo/kilo.jsonc
resource: agentmemory://observation/obs_muju0z95_a146140b4ccf
tags: ["Kilo agent configuration", "agentmemory plugin bridge", "tool permission configuration", "semantic indexing", "LanceDB vector store", "OpenTelemetry", "fileread"]
timestamp: 2026-09-27T13:06:11.702874+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 3
confidence: 1
---
# Summary

The tool read a configuration excerpt from a Kilo agent setup, revealing agentmemory tool permissions and plugin wiring plus indexing and experimental settings. This matters because it documents how the agent is configured for memory tools, compaction, semantic search, and local vector storage.

## Facts
- Read a truncated 35-line excerpt (offset 915, limit 35) from /Users/davec/.config/kilo/kilo.jsonc; the file has 964 total lines and 27315 bytes.
- Permission entries allow wildcard access for agentmemory_memory_obsidian_export, agentmemory_memory_commit_lookup, agentmemory_memory_vision_search, and agentmemory_memory_slot_delete.
- The plugin array includes file:///Users/davec/.config/kilo/plugins/agentmemory-kilo-bridge.js.
- Configuration sets compaction auto and prune to true, layout to stretch, default_agent to code, and small_model to kilo/kilo-auto/small.
- Experimental features enabled include codebase_search, semantic_indexing, agent_manager_tool, and openTelemetry.
- Indexing is disabled (enabled false) with provider kilo, model qwen/qwen3-embedding-4b, and vectorStore lancedb; the lancedb configuration begins but was not shown in this excerpt.

## Concepts
- Kilo agent configuration
- agentmemory plugin bridge
- tool permission configuration
- semantic indexing
- LanceDB vector store
- OpenTelemetry

## Files
- `/Users/davec/.config/kilo/kilo.jsonc`
- `/Users/davec/.config/kilo/plugins/agentmemory-kilo-bridge.js`

_Importance: 3 · Confidence: 1_
