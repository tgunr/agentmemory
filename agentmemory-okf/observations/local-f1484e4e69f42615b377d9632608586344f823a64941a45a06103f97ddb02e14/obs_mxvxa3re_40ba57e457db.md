---
type: discovery
title: Located local AgentMemory MCP server configuration in Hermes
description: Grepping ~/.hermes for agentmemory revealed a local MCP server and an observer tool in config.yaml
resource: agentmemory://observation/obs_mxvxa3re_40ba57e457db
tags: ["AgentMemory MCP server", "Hermes configuration", "local MCP server", "memory provider plugin catalog", "agentmemory_observer", "discovery"]
timestamp: 2026-12-20T14:09:37.417141+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 6
confidence: 1
---
# Summary

A search for agentmemory references in the Hermes config and profile directories found a locally built AgentMemory MCP server running from /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs, pointed at http://10.1.2.1:3111 with a secret sourced from environment. The config also registers an observer component and a search/query tool, indicating AgentMemory is wired into the Hermes agent as a memory backend. This helps understand available tooling and memory persistence for the agent.

## Facts
- ~/.hermes/config.yaml line 460 defines an "agentmemory" entry with command /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs
- The agentmemory config sets env var AGENTMEMORY_SECRET from ${AGENTMEMORY_SECRET} and AGENTMEMORY_URL=http://10.1.2.1:3111
- ~/.hermes/config.yaml line 821 lists agentmemory_observer, and line 928 describes a tool: "Search/query the local AgentMemory instance"
- ~/.hermes/profiles/develop/cache/plugin-catalog.json (generated 2026-12-20T12:40:13) contains community plugin entries such as 0bull, 0g-provider, and 0gm-memory, including their repos, versions, and env requirements
- The ~/.hermes directory listing and grep were executed via hermes_tools terminal; no errors reported

## Concepts
- AgentMemory MCP server
- Hermes configuration
- local MCP server
- memory provider plugin catalog
- agentmemory_observer

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/develop/cache/plugin-catalog.json`

_Importance: 6 · Confidence: 1_
