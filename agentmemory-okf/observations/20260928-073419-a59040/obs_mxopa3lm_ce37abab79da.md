---
type: discovery
title: Locate agentmemory plugins and directories
description: Searching ~/.hermes for agentmemory-related files and plugin structures
resource: agentmemory://observation/obs_mxopa3lm_ce37abab79da
tags: ["agentmemory observer", "plugin architecture", "Hermes filesystem structure", "discovery"]
timestamp: 2026-12-15T12:51:17.050169+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 4
confidence: 1
---
# Summary

The user executed a terminal command to locate all directories matching "agentmemory" within the ~/.hermes directory. This was done to identify active plugins, retired versions, and associated skills for the agentmemory system.

## Facts
- Found agentmemory_observer plugin in ~/.hermes/plugins/agentmemory_observer
- Found multiple retired versions of agentmemory in ~/.hermes/_retired/ directories
- Identified skills related to agentmemory: autonomous-ai-agents/agentmemory-hermes-integration and productivity/agentmemory-reorg-recovery
- The plugin directory contains __init__.py, __pycache__, and plugin.yaml

## Concepts
- agentmemory observer
- plugin architecture
- Hermes filesystem structure

## Files
- `~/.hermes/plugins/agentmemory_observer/plugin.yaml`
- `~/.hermes/plugins/agentmemory_observer/__init__.py`
- `~/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration`
- `~/.hermes/skills/productivity/agentmemory-reorg-recovery`

_Importance: 4 · Confidence: 1_
