---
type: discovery
title: Locate agentmemory related files
description: Searching common directories for agentmemory assets
resource: agentmemory://observation/obs_mxophdl1_aaceced17919
tags: ["agentmemory", "plugin architecture", "directory discovery", "discovery"]
timestamp: 2026-12-15T12:56:56.581882+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 4
confidence: 1
---
# Summary

Executed a broad search across common user directories to identify all instances of 'agentmemory' files. This reveals the distribution of agentmemory plugins, skills, and configuration files within the .hermes directory structure.

## Facts
- Found multiple agentmemory_observer plugins in ~/.hermes/profiles and ~/.hermes/_retired
- Found agentmemory.yaml in ~/.hermes/hermes-agent/plugin-catalog/
- Identified agentmemory skills: autonomous-ai-agents/agentmemory-hermes-integration and productivity/agentmemory-reorg-recovery
- Debug log located at ~/.hermes/agentmemory_observer_debug.log

## Concepts
- agentmemory
- plugin architecture
- directory discovery

## Files
- `/Users/davec/.hermes/agentmemory_observer_debug.log`
- `/Users/davec/.hermes/hermes-agent/plugin-catalog/agentmemory.yaml`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration`
- `/Users/davec/.hermes/skills/productivity/agentmemory-reorg-recovery`

_Importance: 4 · Confidence: 1_
