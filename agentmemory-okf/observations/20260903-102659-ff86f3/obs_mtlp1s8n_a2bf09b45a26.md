---
type: discovery
title: Hermes environment and agentmemory_observer plugin inspection
description: post_tool_call terminal reconnaissance of ~/.hermes and plugin config
resource: agentmemory://observation/obs_mtlp1s8n_a2bf09b45a26
tags: ["Hermes CLI", "agentmemory_observer plugin", "AgentMemory REST API", "~/.hermes directory structure", "discovery"]
timestamp: 2026-09-03T15:42:41.203941+00:00
source: agentmemory
session_id: 20260903_102659_ff86f3
importance: 5
confidence: 1
---
# Summary

The user ran a reconnaissance command to inspect the Hermes agent runtime environment. It confirmed the agentmemory_observer plugin is installed and configured to forward tool-call observations to a local AgentMemory REST API, listed the ~/.hermes directory layout, and displayed the hermes CLI help. This establishes the context for memory observation capture in this Hermes installation.

## Facts
- No KILOCODE environment variables were set (env | grep -i KILOCODE returned empty)
- Plugin agentmemory_observer version 1.0.0, type python, manifest_version 1 is installed at ~/.hermes/plugins/agentmemory_observer/plugin.yaml
- Plugin description: Automatically sends tool call observations to the local AgentMemory REST API
- ~/.hermes contains 49+ subdirectories including plugins, memories, logs, sessions, hooks, credentials, state, and .kilo
- hermes CLI exposes subcommands including chat, memory, tools, hooks, plugins, config, doctor, backup, and many others

## Concepts
- Hermes CLI
- agentmemory_observer plugin
- AgentMemory REST API
- ~/.hermes directory structure

## Files
- `~/.hermes/plugins/agentmemory_observer/plugin.yaml`

_Importance: 5 · Confidence: 1_
