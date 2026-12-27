---
type: Search
title: Search for agent ID scoping functions in config.ts
description: Locate multi-agent memory isolation helpers in agentmemory repo
resource: agentmemory://observation/obs_mrtm5bh3_1c28a492b290
tags: ["multi-agent memory isolation", "AGENT_ID env scoping", "config module", "search"]
timestamp: 2026-07-20T19:24:11.989571+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 3
confidence: 1
---
# Summary

A grep across src/state/schema.ts and src/config.ts confirmed that multi-agent memory isolation is implemented in config.ts via AGENT_ID env parsing. getAgentId and isAgentScopeIsolated are the public accessors used by recall paths.

## Facts
- src/config.ts exports getAgentId() returning string | undefined
- src/config.ts exports isAgentScopeIsolated() returning boolean
- src/config.ts defines loadAgentScope() parsing optional AGENT_ID env var
- AGENT_ID env var is trimmed and sliced to 128 chars; empty value returns null
- isAgentScopeIsolated is true only when AGENT_ID is set AND scope=isolated

## Concepts
- multi-agent memory isolation
- AGENT_ID env scoping
- config module

## Files
- `src/config.ts`
- `src/state/schema.ts`

_Importance: 3 · Confidence: 1_
