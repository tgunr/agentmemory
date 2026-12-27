---
type: discovery
title: Described browser_vault and Apple Notes MCP tools
description: tool_describe returned schemas for two available capabilities
resource: agentmemory://observation/obs_mxemle8a_1e7bf7e65398
tags: ["tool schema introspection", "browser vault / password manager", "Apple Notes MCP", "credential autofill", "discovery"]
timestamp: 2026-12-08T11:38:23.434273+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 2
confidence: 1
---
# Summary

The agent introspected two tools—browser_vault for credential, card, and address management, and Apple Notes MCP for note operations—to learn their parameters before invocation. browser_vault offers list/fill/save_login/enter_code/unlock with onepassword/bitwarden backends, while Apple Notes offers search/list/create with an optional folder. No errors occurred.

## Facts
- browser_vault supports actions: list, fill, save_login, enter_code, unlock; backends onepassword and bitwarden; target browser or preview
- browser_vault never types, asks for, or repeats passwords, card numbers, CVC, or codes; secrets never enter the conversation
- mcp__apple_mcp__notes supports operations: search, list, create; optional folderName defaults to 'Claude'
- Tool call completed successfully with status ok and no error message

## Concepts
- tool schema introspection
- browser vault / password manager
- Apple Notes MCP
- credential autofill

_Importance: 2 · Confidence: 1_
