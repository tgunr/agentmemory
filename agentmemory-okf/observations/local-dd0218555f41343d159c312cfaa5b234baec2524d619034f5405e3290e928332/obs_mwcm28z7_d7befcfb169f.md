---
type: CommandRun
title: MCP session with local BTT server lists assistants and tools
description: Python script POSTs JSON-RPC to http://127.0.0.1:64832/mcp, initializes session, lists assistants, attempts skill activation, enumerates tools
resource: agentmemory://observation/obs_mwcm28z7_d7befcfb169f
tags: ["MCP protocol", "BetterTouchTool AI assistant", "BTT Config Assistant", "skill activation", "commandrun"]
timestamp: 2026-11-11T21:08:15.470759+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 5
confidence: 1
---
# Summary

A Python script established an MCP JSON-RPC session against a local BetterTouchTool MCP server, initialized the connection, listed 3 configured AI assistants (including the BTT Config Assistant backed by kilo.ai), attempted to activate the "btt-config" skill which failed due to an invalid skill ID count, and then enumerated 16 available MCP tools focused on assistant management and BTT trigger/action discovery. This reveals the local BTT automation surface and its AI-configuration tooling.

## Facts
- MCP server running locally on port 64832 with session ID cookie handling via Mcp-Session-Id header
- Protocol version 2025-06-18 used; client named "hermes" version 1.0
- 3 BetterTouchTool assistants configured: "New AI Assistant" (openai-completion, gpt-4o, api.openai.com) and "BetterTouchTool AI Config Assistant" (openai-completion, kilo-auto/efficient, api.kilo.ai) with activeSkillIds ["btt-config"] and optionalSkillIds ["floating-menu-creator","plugin-editor","plugin-creator"]
- Activation of skill "btt-config" failed: "skill_ids must contain 1–64 exposed skill IDs"
- 16 tools exposed after activation attempt, including list_btt_assistants, activate_btt_assistant, load_bettertouchtool_assistant_instructions, deactivate_btt_assistant, reset_btt_assistant_conversation, search_bettertouchtool_trigger_and_action_definitions
- Config assistant system prompt routes BTT tasks to specific tools: documentation search, trigger/action lookup, trigger creation/update/action management, key sequence snippets, floating menus, plugin compilation

## Concepts
- MCP protocol
- BetterTouchTool AI assistant
- BTT Config Assistant
- skill activation

## Files
- `/tmp`

_Importance: 5 · Confidence: 1_
