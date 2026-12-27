---
type: CommandRun
title: Search maxTokens/MAX_TOKENS in agentmemory config and providers
description: Grep in /opt/mcp/agentmemory to trace max token configuration plumbing
resource: agentmemory://observation/obs_mxud7aky_e2bff7503368
tags: ["maxTokens token limit", "MAX_TOKENS environment variable", "provider configuration", "config defaults parsing", "commandrun"]
timestamp: 2026-12-19T11:59:47.794524+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 2
confidence: 1
---
# Summary

A grep was run to trace how token limits flow through the agentmemory codebase. The results show the provider layer reads a single config.maxTokens value, and the config layer resolves it from the MAX_TOKENS environment variable with a default of 4096. This confirms a single source of truth for the token limit that can be overridden via environment variable.

## Facts
- src/providers/index.ts line 67 sets maxTokens: config.maxTokens when building provider requests
- src/providers/index.ts references config.maxTokens at lines 87, 93, 107, 115, and 128
- src/config.ts line 232 defines maxTokens via parseInt(env["MAX_TOKENS"] || "4096", 10), giving a default of 4096

## Concepts
- maxTokens token limit
- MAX_TOKENS environment variable
- provider configuration
- config defaults parsing

## Files
- `/opt/mcp/agentmemory/src/providers/index.ts`
- `/opt/mcp/agentmemory/src/config.ts`

_Importance: 2 · Confidence: 1_
