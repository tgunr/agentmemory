---
type: conversation
title: AgentMemory data migration clarification
description: clarify tool asked about relocating live AgentMemory store
resource: agentmemory://observation/obs_mxu5hfac_e58dba32669b
tags: ["AgentMemory", "data migration", "clarify", "$HOME/data/agentmemnory", "conversation"]
timestamp: 2026-12-19T08:23:43.524700+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

The clarify tool prompted for a decision on relocating the AgentMemory live data store from /opt/mcp/agentmemory/data to /home/davec/data/agentmemory. The user responded that they want both memories preserved if possible; otherwise they prefer keeping the older/larger set and want to use $HOME/data/agentmemnory as the target path. The response was submitted successfully with no error.

## Facts
- clarify tool offered three choices for AgentMemory data: move /opt/mcp/agentmemory/data to /home/davec/data/agentmemory and restart :3111, leave in place with /alpha/data copy, or merge without restart
- Live store: /opt/mcp/agentmemory/data, 10,743 keys, 424 MB, running on :3111 since Dec 19 01:40
- Older store: /home/davec/data/agentmemory, 31 keys, 348K; live store is a strict superset
- User response: keep both memories if possible; otherwise keep older/larger set; use $HOME/data/agentmemnory path
- clarify outcome: submitted; no error; duration 220,105 ms

## Concepts
- AgentMemory
- data migration
- clarify
- $HOME/data/agentmemnory

## Files
- `/opt/mcp/agentmemory/data`
- `/home/davec/data/agentmemory`

_Importance: 5 · Confidence: 1_
