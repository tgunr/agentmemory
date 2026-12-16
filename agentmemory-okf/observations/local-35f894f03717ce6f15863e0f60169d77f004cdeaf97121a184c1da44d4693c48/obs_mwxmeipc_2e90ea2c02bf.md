---
type: discovery
title: Discover NextCloud MCP tools
description: Inspecting available tool capabilities for NextCloud integration
resource: agentmemory://observation/obs_mwxmeipc_2e90ea2c02bf
tags: ["MCP", "NextCloud", "calendar API", "mail account management", "discovery"]
timestamp: 2026-11-26T14:00:57.648209+00:00
source: agentmemory
session_id: local-35f894f03717ce6f15863e0f60169d77f004cdeaf97121a184c1da44d4693c48
importance: 3
confidence: 1
---
# Summary

The agent used tool_describe to inspect the schema of NextCloud MCP tools. It identified specific capabilities for listing calendars and mail accounts, providing insight into the available NextCloud integration surface.

## Facts
- mcp__NextCloud__calendar_list_calendars: Lists user-visible calendars
- mcp__NextCloud__mail_list_accounts: Lists authenticated user mail accounts (id, name, email)
- Mail tool is read-only and does not contact the mail server

## Concepts
- MCP
- NextCloud
- calendar API
- mail account management

_Importance: 3 · Confidence: 1_
