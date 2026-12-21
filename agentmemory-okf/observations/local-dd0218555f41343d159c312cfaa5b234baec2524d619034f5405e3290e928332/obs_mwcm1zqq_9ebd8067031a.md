---
type: CommandRun
title: Discovered 16 BetterTouchTool MCP tools via local endpoint
description: Python script performed MCP initialize + tools/list handshake against 127.0.0.1:64832/mcp
resource: agentmemory://observation/obs_mwcm1zqq_9ebd8067031a
tags: ["MCP protocol handshake", "MCP session management", "tools/list discovery", "SSE response framing", "BetterTouchTool integration", "JSON-RPC 2.0", "floating menu JSON validation", "trigger and action definitions", "commandrun"]
timestamp: 2026-11-11T21:08:03.501575+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 5
confidence: 1
---
# Summary

A Python script using urllib completed a full MCP handshake against a local BetterTouchTool MCP server and enumerated its tool catalog. The server returns 16 BTT-specific tools covering assistant/skill activation, documentation and trigger/action definition lookup, floating menu creation and validation, and trigger JSON validation. This establishes the client-side protocol details (session header, SSE response handling) needed for subsequent MCP tool calls in this session.

## Facts
- MCP endpoint URL: http://127.0.0.1:64832/mcp, POST with Content-Type: application/json and Accept: application/json, text/event-stream
- Session tracking uses the Mcp-Session-Id request/response header; handshake returns session 39167E4E-E20B-4117-88AD-FF0847FA036F
- Protocol version negotiated: 2025-06-18; clientInfo name "hermes" version "1.0"
- Handshake sequence: initialize request, then notifications/initialized notification, then tools/list (id 2)
- Script strips SSE framing by joining lines starting with "data:" before json.loads
- Server exposes 16 tools, all BetterTouchTool-specific
- Assistant tools: list_btt_assistants, activate_btt_assistant, deactivate_btt_assistant, reset_btt_assistant_conversation, load_bettertouchtool_assistant_instructions
- Skill tools: list_btt_skills, activate_btt_skills, deactivate_btt_skills
- Documentation/definition tools: search_bettertouchtool_documentation, search_bettertouchtool_trigger_and_action_definitions, lookup_btt_action_definition, lookup_btt_trigger_definition
- Floating menu tools: retrieve_floating_menu_creation_guide, validate_floating_menu_json, retrieve_floating_menu_definition
- Validation tool: validate_btt_trigger_json (validates trigger/action JSON without importing)
- Command exited 0 with no errors; working directory /private/tmp

## Concepts
- MCP protocol handshake
- MCP session management
- tools/list discovery
- SSE response framing
- BetterTouchTool integration
- JSON-RPC 2.0
- floating menu JSON validation
- trigger and action definitions

_Importance: 5 · Confidence: 1_
