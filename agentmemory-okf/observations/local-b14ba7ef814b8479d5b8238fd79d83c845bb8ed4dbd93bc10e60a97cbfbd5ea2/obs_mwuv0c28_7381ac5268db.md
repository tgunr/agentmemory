---
type: Search
title: ENV_FILE usage found in agentmemory config
description: Searched *.ts for ENV_FILE pattern in /Users/davec/MCP_Local/agentmemory/src/config.ts
resource: agentmemory://observation/obs_mwuv0c28_7381ac5268db
tags: ["environment variable configuration", ".env file loading", "ENV_FILE", "agentmemory config", "search"]
timestamp: 2026-11-24T15:38:33.872086+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

A search_files call located all references to ENV_FILE in the agentmemory config module. The variable determines which .env file is loaded, supporting an override via AGENTMEMORY_ENV_FILE with a fallback to the user home directory. This reveals the environment-file loading pattern central to the project's configuration.

## Facts
- ENV_FILE defined at line 25: defaults to ~/.agentmemory/.env if AGENTMEMORY_ENV_FILE env var unset
- ENV_FILE used at line 48 for existsSync check
- ENV_FILE used at line 52 with readFileSync and parseEnvContent
- ENV_FILE used as default parameter in export function envFileLabel at line 192
- Total 4 matches, all within config.ts

## Concepts
- environment variable configuration
- .env file loading
- ENV_FILE
- agentmemory config

## Files
- `/Users/davec/MCP_Local/agentmemory/src/config.ts`

_Importance: 5 · Confidence: 1_
