---
type: Search
title: Searched Hermes config for agentmemory-hermes-integration
description: Grep across ~/.hermes YAML/JSON and skill markdown references
resource: agentmemory://observation/obs_mu73lq3s_ea47da87e854
tags: ["Hermes agent configuration", "agentmemory integration", "toolset configuration", "grep search", "search"]
timestamp: 2026-09-18T15:13:15.873479+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 2
confidence: 1
---
# Summary

A terminal grep searched the Hermes home configuration for an agentmemory integration reference. The only visible hit was banner_snapshot.json, which enables the agentmemory toolset and lists relevant tools; output was truncated and markdown skill references were not confirmed.

## Facts
- grep matched /Users/davec/.hermes/cache/banner_snapshot.json, whose JSON includes enabled_toolsets containing "agentmemory".
- The same snapshot lists tools including memory, patch, read_file, search_files, skill_manage, skill_view, skills_list, terminal, tool_search, tool_describe, and tool_call.
- The output was truncated before the second grep for markdown skill references completed, so those results were not observed.
- Search patterns were "agentmemory-hermes-integration" restricted to *.yaml, *.yml, and *.json under ~/.hermes, plus "skills/agentmemory-hermes-integration" in ~/.hermes/skills/*.md.
- The snapshot also showed browser, image_gen, kanban, and tts as unavailable toolsets.

## Concepts
- Hermes agent configuration
- agentmemory integration
- toolset configuration
- grep search

## Files
- `/Users/davec/.hermes/cache/banner_snapshot.json`

_Importance: 2 · Confidence: 1_
