---
type: CommandRun
title: Inspect Telegram settings in Hermes profile config
description: Read ~/.hermes/profiles/cc/config.yaml telegram-related sections
resource: agentmemory://observation/obs_mu9jge8k_92b7d055ad27
tags: ["Hermes configuration", "Telegram integration", "YAML config", "MCP servers", "streaming", "agent memory", "commandrun"]
timestamp: 2026-09-20T08:12:33.425246+00:00
source: agentmemory
session_id: 20260920_030430_a1574b
importance: 3
confidence: 1
---
# Summary

Read the user's Hermes cc profile YAML config to inspect Telegram integration settings. Telegram has streaming and rich_messages enabled, reactions disabled, and no chat allowlist; the profile also wires up the agentmemory MCP server and a set of Telegram-available tools.

## Facts
- Command: cat ~/.hermes/profiles/cc/config.yaml 2>/dev/null | grep -A5 telegram (exit code 0)
- telegram streaming is enabled: true, while discord streaming is false
- runtime_footer.enabled is false
- telegram reactions: false, allowed_chats is empty string, extra.rich_messages: true
- A separate list shows telegram mapped to: spotify
- mcp_servers.agentmemory uses command /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs and enabled: true
- Another telegram list includes tools: browser, clarify, code_execution, computer_use, connections

## Concepts
- Hermes configuration
- Telegram integration
- YAML config
- MCP servers
- streaming
- agent memory

## Files
- `~/.hermes/profiles/cc/config.yaml`

_Importance: 3 · Confidence: 1_
