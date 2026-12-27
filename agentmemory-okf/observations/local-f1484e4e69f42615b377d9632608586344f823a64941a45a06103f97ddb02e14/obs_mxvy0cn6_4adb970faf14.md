---
type: CommandRun
title: Agentmemory MCP API route discovery via SSH
description: Inspected remote agentmemory MCP server and local bundle exports
resource: agentmemory://observation/obs_mxvy0cn6_4adb970faf14
tags: ["MCP server", "agentmemory", "API exports/routes", "SSH inspection", "memory migration", "snapshot restore", "obsidian export", "mesh export", "commandrun"]
timestamp: 2026-12-20T14:30:01.985556+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 6
confidence: 1
---
# Summary

Ran SSH commands against a remote agentmemory MCP server, grepped its dist/index.mjs for API symbols, then repeated the scan on the local bundle. This revealed the server's export, migration, restore, and replay route surface. The local bundle is missing two graph migration routes present remotely, which may matter for compatibility checks.

## Facts
- SSH to 10.1.2.1 in BatchMode=yes succeeded; process 2060666 cwd resolves to /opt/mcp/agentmemory
- Remote /opt/mcp/agentmemory/dist/index.mjs exposes api::export, api::graph-import-graphify, api::graph-index-migrate, api::import, api::mesh-export, api::migrate, api::obsidian-export, api::replay::import, api::snapshot-restore
- Local /Volumes/AI/agentmemory/dist/index.mjs exposes api::export, api::import, api::mesh-export, api::migrate, api::obsidian-export, api::replay::import, api::snapshot-restore (no graph-import-graphify or graph-index-migrate)
- Command completed with exit code 0 in 0.48s; 324 bytes stdout captured

## Concepts
- MCP server
- agentmemory
- API exports/routes
- SSH inspection
- memory migration
- snapshot restore
- obsidian export
- mesh export
- replay import
- graph index migration

## Files
- `/opt/mcp/agentmemory/dist/index.mjs`
- `/Volumes/AI/agentmemory/dist/index.mjs`

_Importance: 6 · Confidence: 1_
