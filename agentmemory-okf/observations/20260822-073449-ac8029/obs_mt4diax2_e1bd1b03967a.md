---
type: Search
title: Search kilo configs for memory/provider/agentmemory/honcho
description: 50 matches across opencode.jsonc and kilo.jsonc in ~/.config/kilo
resource: agentmemory://observation/obs_mt4diax2_e1bd1b03967a
tags: ["MCP server configuration", "agentmemory MCP tools", "basic-memory provider", "qdrant-memory / qdrant-multi", "provider config", "tool deny rules", "kilo.jsonc / opencode.jsonc", "memory tools inventory", "search"]
timestamp: 2026-08-22T12:47:31.524695+00:00
source: agentmemory
session_id: 20260822_073449_ac8029
importance: 5
confidence: 1
---
# Summary

Grepped the two Kilo/opencode JSONC config files for memory-related provider and MCP tool entries. The results map the agentmemory MCP integration (npx @agentmemory/mcp in opencode; a shell wrapper at /Volumes/AI/agentmemory-kilo-hooks/agentmemory-wrapper.sh in kilo), the basic-memory and qdrant-memory providers, the full inventory of agentmemory memory_* tools, and the deny rules that deprecate basic-memory listing and qdrant-memory in favor of desktop-commander and qdrant-multi. This establishes the authoritative config surface for memory tooling.

## Facts
- Search pattern "memory|provider|agentmemory|honcho" in *.jsonc under /Users/davec/.config/kilo returned 50 total matches.
- /Users/davec/.config/kilo/opencode/opencode.jsonc line 3: "provider" block; line 18: "agentmemory" MCP server with command ["npx","-y","@agentmemory/mcp"]; line 37: "plugin": ["./plugins/agentmemory-capture.ts"].
- /Users/davec/.config/kilo/kilo.jsonc line 3: "provider" block; line 296: "agentmemory" provider using wrapper /Volumes/AI/agentmemory-kilo-hooks/agentmemory-wrapper.sh; line 367: "basic-memory" using /Users/davec/.local/bin/basic-memory.
- kilo.jsonc lines 618-675 define agentmemory MCP tools: memory_smart_search, memory_save, memory_recall, memory_lesson_save, memory_lesson_recall, memory_profile, memory_sessions, memory_audit, memory_diagnose, memory_action_create, memory_slot_list, memory_signal_send, memory_frontier, memory_next, memory_lease, memory_action_update, memory_relations, memory_insight_list, memory_export; plus basic-memory_recent_activity.
- kilo.jsonc lines 681-741 configure qdrant-memory_qdrant-find and basic-memory tools (write_note, recent_activity, search_notes, build_context, fetch); lines 720-723 add agentmemory_memory_graph_query and memory_timeline.
- Deny rules in kilo.jsonc lines 773-777: basic-memory_list_directory denied (redirect comment: basic-memory -> desktop-commander for dir listing); qdrant-memory_qdrant-find and qdrant-memory_qdrant-store denied (qdrant-memory -> qdrant-multi superset).
- kilo.jsonc lines 791-815 contain additional agentmemory tool config: memory_slot_create, memory_signal_read, memory_checkpoint, memory_sketch_create, memory_snapshot_create, memory_facet_tag, memory_verify, memory_facet_query, memory_governance_delete.

## Concepts
- MCP server configuration
- agentmemory MCP tools
- basic-memory provider
- qdrant-memory / qdrant-multi
- provider config
- tool deny rules
- kilo.jsonc / opencode.jsonc
- memory tools inventory

## Files
- `/Users/davec/.config/kilo/kilo.jsonc`
- `/Users/davec/.config/kilo/opencode/opencode.jsonc`
- `/Users/davec/.config/kilo/opencode/plugins/agentmemory-capture.ts`
- `/Volumes/AI/agentmemory-kilo-hooks/agentmemory-wrapper.sh`
- `/Users/davec/.local/bin/basic-memory`

_Importance: 5 · Confidence: 1_
