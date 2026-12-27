---
type: Search
title: Found env var helper usage across agentmemory source
description: search_files for getProviderKey|getEnvVar|requireEnvVar in *.ts under /Users/davec/MCP_Local/agentmemory/src
resource: agentmemory://observation/obs_mwuuyino_1771c8406759
tags: ["environment variable helpers", "getEnvVar", "getProviderKey", "search"]
timestamp: 2026-11-24T15:37:09.108307+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 4
confidence: 1
---
# Summary

A file search located usages of environment variable helper functions in the agentmemory codebase. getEnvVar and getProviderKey are defined in config.ts and consumed by index.ts, audit.ts, and slots.ts for settings like graph weight, data directory, slots, and reflect flags. requireEnvVar was searched for but does not appear in the results.

## Facts
- Tool: search_files, status ok, duration 1061ms, no error
- Pattern searched: getProviderKey|getEnvVar|requireEnvVar, file glob *.ts, limit 10
- Total matches: 10 across 5 files
- config.ts defines getEnvVar at line 350 and getProviderKey at line 354
- index.ts imports getEnvVar and reads AGENTMEMORY_GRAPH_WEIGHT at line 473
- audit.ts imports getEnvVar from ../config.js and reads AGENTMEMORY_DATA_DIR at lines 47 and 89
- slots.ts imports getEnvVar and checks AGENTMEMORY_SLOTS (line 101) and AGENTMEMORY_REFLECT (line 105)
- requireEnvVar was part of the search pattern but no matches were returned

## Concepts
- environment variable helpers
- getEnvVar
- getProviderKey

## Files
- `/Users/davec/MCP_Local/agentmemory/src/config.ts`
- `/Users/davec/MCP_Local/agentmemory/src/index.ts`
- `/Users/davec/MCP_Local/agentmemory/src/functions/audit.ts`
- `/Users/davec/MCP_Local/agentmemory/src/functions/slots.ts`

_Importance: 4 · Confidence: 1_
