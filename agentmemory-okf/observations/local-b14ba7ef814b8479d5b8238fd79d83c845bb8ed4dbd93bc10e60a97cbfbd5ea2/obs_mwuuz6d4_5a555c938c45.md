---
type: Search
title: Search for loadEnvFile usages in agentmemory src
description: Grep *.ts under /Users/davec/MCP_Local/agentmemory/src
resource: agentmemory://observation/obs_mwuuz6d4_5a555c938c45
tags: ["environment loading", "config module", "search"]
timestamp: 2026-11-24T15:37:39.832732+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 2
confidence: 1
---
# Summary

A search for "loadEnvFile" across TypeScript files in the agentmemory src directory returned five matches confined to config.ts, spanning the function definition, a test hook, boot-time hydration logic, and two call sites.

## Facts
- 5 matches found, all in /Users/davec/MCP_Local/agentmemory/src/config.ts
- Line 46 defines loadEnvFile(): Record<string, string>
- Line 78 is a test hook comment about clearing memoized .env
- Line 115 comments on hydrating ~/.agentmemory/.env into process.env at boot
- Line 123 iterates Object.entries(loadEnvFile())
- Line 346 calls loadEnvFile() again

## Concepts
- environment loading
- config module

## Files
- `/Users/davec/MCP_Local/agentmemory/src/config.ts`

_Importance: 2 · Confidence: 1_
