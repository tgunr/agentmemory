---
type: CommandRun
title: Searched standalone bundle for memory and project tools
description: Ran grep on dist/standalone.mjs in /Users/davec/MCP_Local/agentmemory
resource: agentmemory://observation/obs_mtaj9czd_8af332b8b1fd
tags: ["tool discovery", "standalone bundle", "MCP server tools", "memory functions", "commandrun"]
timestamp: 2026-08-26T20:15:09.047044+00:00
source: agentmemory
session_id: 20260826_151050_b6b001
importance: 4
confidence: 1
---
# Summary

A terminal grep was run to inventory tools exposed in the standalone MCP bundle. The search revealed numerous memory-related tool functions but no project listing tools (listProjects/list_projects/getProjects), indicating project management tools may not be present or may use different naming in this build. This matters for understanding what capabilities the standalone server exposes to clients.

## Facts
- Command searched for memory_[a-z_]+, listProjects, list_projects, getProjects patterns in dist/standalone.mjs
- Found many memory_* functions: memory_heal, memory_facet_tag, memory_facet_query, memory_verify, memory_lesson_save, memory_lesson_recall, memory_obsidian_export, memory_reflect, memory_insight_list, memory_slot_list, memory_slot_get, memory_slot_create, memory_slot_append, memory_slot_replace, memory_slot_delete, memory_save, memory_recall, memory_smart_search, memory_sessions, memory_export, memory_audit, memory_governance_delete
- No matches for listProjects, list_projects, or getProjects were found in the output
- Memory functions appear duplicated across multiple line numbers (e.g., memory_save at 1466, 1519, 1563, 1611), likely due to bundling/minification

## Concepts
- tool discovery
- standalone bundle
- MCP server tools
- memory functions

## Files
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`

_Importance: 4 · Confidence: 1_
