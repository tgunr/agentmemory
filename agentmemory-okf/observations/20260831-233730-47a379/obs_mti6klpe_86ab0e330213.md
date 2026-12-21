---
type: discovery
title: Inventory of claude-export tree, OKF bundle, and agentmemory process
description: Environment recon command listing export archives, consolidated OKF markdown files, and agentmemory runtime/ports
resource: agentmemory://observation/obs_mti6klpe_86ab0e330213
tags: ["claude export layout", "OKF bundle markdown consolidation", "agentmemory MCP server", "port health check", "conversation JSON export", "discovery"]
timestamp: 2026-09-01T04:42:07.967367+00:00
source: agentmemory
session_id: 20260831_233730_47a379
importance: 4
confidence: 1
---
# Summary

An environment recon command enumerated the local Claude export layout, the consolidated OKF markdown bundle, and the agentmemory server process/ports. This establishes where conversation and project data live and which memory server instance is active, which matters for retrieval/export pipelines. The port check results were lost to output truncation, so the healthy endpoint is still unconfirmed.

## Facts
- ~/data/claude-export/raw/conversations.json is ~31,247,405 bytes (~31 MB)
- Raw export contains light_metadata-000/users.json and light_metadata-000/login_history.json plus projects/ with many per-project JSON files keyed by UUID (e.g. 68754df9-9635-4704-9751-a70ce53dc8bb.json, 01974513-2a9e-7635-afe6-c25da46530fc.json)
- Companion archives exist: conversations-000.zip, light_metadata-000.zip, projects-000.zip in ~/data/claude-export
- Consolidated OKF bundle at ~/data/consolidated-okf/bundle/ contains claude__<uuid>.md markdown files (e.g. claude__4bcb5de4-d068-4d87-8ad0-18b8b302cb18.md, claude__f1a422f3-a24e-4442-bcef-380e82e70c2e.md)
- agentmemory server is running as node process PID 24709: /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs
- A hermes-agent mcp_stdio wrapper process PID 24705 runs via /opt/homebrew/Caskroom/miniconda/base/bin/python3.13 ~/.hermes/hermes-agent/tools/mcp_stdio_wat...
- Port health checks were issued against 3100, 8001, 8002, 3000 but the output was truncated so HTTP status codes are not captured

## Concepts
- claude export layout
- OKF bundle markdown consolidation
- agentmemory MCP server
- port health check
- conversation JSON export

## Files
- `/Users/davec/data/claude-export/raw/conversations.json`
- `/Users/davec/data/claude-export/raw/projects/68754df9-9635-4704-9751-a70ce53dc8bb.json`
- `/Users/davec/data/claude-export/raw/light_metadata-000/users.json`
- `/Users/davec/data/claude-export/conversations-000.zip`
- `/Users/davec/data/consolidated-okf/bundle/claude__4bcb5de4-d068-4d87-8ad0-18b8b302cb18.md`
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`

_Importance: 4 · Confidence: 1_
