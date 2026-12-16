---
type: discovery
title: BTT MCP Tool Definitions Discovered
description: Exploring BetterTouchTool automation capabilities via MCP
resource: agentmemory://observation/obs_mwzawmbz_a87acf2c8253
tags: ["BetterTouchTool", "MCP (Model Context Protocol)", "automation triggers", "action definitions", "discovery"]
timestamp: 2026-11-27T18:14:39.119691+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

The system has discovered the capabilities of the BetterTouchTool (BTT) MCP server. These tools allow for searching, looking up, and inspecting trigger and action definitions required to programmatically generate BTT configurations.

## Facts
- mcp__BTT__search_bettertouchtool_trigger_and_action_definitions allows searching for native BTT names/IDs.
- mcp__BTT__lookup_btt_trigger_definition provides trigger structure, required fields, and line numbers for detailed definitions.
- mcp__BTT__lookup_btt_action_definition retrieves complete action sections including native keys, constraints, and default values.
- Native BTT identities take precedence over prose examples when constructing JSON configurations.

## Concepts
- BetterTouchTool
- MCP (Model Context Protocol)
- automation triggers
- action definitions

_Importance: 5 · Confidence: 1_
