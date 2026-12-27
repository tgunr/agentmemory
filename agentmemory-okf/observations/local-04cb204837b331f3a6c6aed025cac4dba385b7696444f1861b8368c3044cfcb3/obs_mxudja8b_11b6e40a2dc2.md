---
type: CommandRun
title: Node.js environment check: axios missing, fetch available
description: Verified axios availability, fetch type, and global npm packages from /tmp
resource: agentmemory://observation/obs_mxudja8b_11b6e40a2dc2
tags: ["Node.js environment check", "global npm packages", "fetch API", "axios library availability", "commandrun"]
timestamp: 2026-12-19T12:09:07.211679+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 2
confidence: 1
---
# Summary

A terminal command checked whether axios and fetch are available in the Node.js environment and listed globally installed npm packages. axios is missing while fetch is natively available; several AI CLI and MCP-related packages are installed globally. This environment probe helps determine which HTTP client and tools can be relied upon for subsequent tasks.

## Facts
- axios is not available: MODULE_NOT_FOUND
- fetch is available as a native function (typeof fetch = "function")
- Global npm packages include @agentmemory/agentmemory@0.9.27, @anthropic-ai/claude-code@1.0.61, @google/gemini-cli@0.1.7, @kilocode/cli@0.0.15, multiple @modelcontextprotocol servers, and @motesoftware/nanocoder@1.11.2
- Command completed successfully with exit code 0 after 21426ms
- Working directory was /tmp

## Concepts
- Node.js environment check
- global npm packages
- fetch API
- axios library availability

## Files
- `/tmp`

_Importance: 2 · Confidence: 1_
