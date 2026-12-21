---
type: CommandRun
title: Investigated agentmemory project isolation across profiles
description: Inspected dist/standalone.mjs, dist/index.mjs, and Hermes profile configs for agentmemory MCP project handling.
resource: agentmemory://observation/obs_mtaj8ee6_b9fa038cf742
tags: ["agentmemory MCP", "MCP server configuration", "project isolation", "Hermes profiles", "Node standalone build", "commandrun"]
timestamp: 2026-08-26T20:14:24.220511+00:00
source: agentmemory
session_id: 20260826_151050_b6b001
importance: 5
confidence: 1
---
# Summary

The user is investigating whether agentmemory MCP supports project-scoped isolation and whether Hermes profiles pass a project argument. Build artifacts show project-related fields, but the configs only exposed the standalone.mjs command so far, so the next step is to inspect tool schemas and config arguments directly.

## Facts
- dist/standalone.mjs contains many occurrences of project: and "project" at lines 283, 314, 389, 411, 420, 631, 683, 704, 759, 946, 964, 982, 1106, 1128, 1168, and 1184, indicating project-related fields or logic in the built MCP server.
- dist/index.mjs contains multiple "projects" references at lines 174, 1820, and 5554-5596, including generic plural project terminology.
- agentmemory MCP is configured in Hermes profiles ai, cc, default, develop, ollama, personal, ranch, shop, and systems, each using command /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs.
- The root /Users/davec/.hermes/config.yaml also enables agentmemory with the same command at lines 812-813.
- The grep did not reveal an explicit project or args entry in the matched config blocks; only the agentmemory command and adjacent desktop-commander entries appeared.

## Concepts
- agentmemory MCP
- MCP server configuration
- project isolation
- Hermes profiles
- Node standalone build

## Files
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`
- `/Users/davec/MCP_Local/agentmemory/dist/index.mjs`
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/.hermes/profiles/personal/config.yaml`
- `/Users/davec/.hermes/profiles/ranch/config.yaml`
- `/Users/davec/.hermes/profiles/shop/config.yaml`
- `/Users/davec/.hermes/profiles/systems/config.yaml`
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
