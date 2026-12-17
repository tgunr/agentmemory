---
type: FileRead
title: Read Hermes default config
description: Inspecting /Users/davec/.hermes/profiles/default/config.yaml
resource: agentmemory://observation/obs_mta0lum8_b506ea0a16a3
tags: ["command allowlist", "quick commands", "AgentMemory", "skill management", "fileread"]
timestamp: 2026-08-26T11:32:59.069188+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 5
confidence: 1
---
# Summary

The user read the Hermes profile configuration to understand the available quick commands, skill paths, and memory settings. This provides a map of the agent's specialized capabilities and the underlying script architecture.

## Facts
- The configuration defines a command allowlist including shell commands via -c/-lc flags.
- Numerous quick_commands are mapped to Python scripts in ~/.hermes/skills/.
- Key commands include 'route', 'classify', 'optimize', 'session-transfer', 'am' (AgentMemory), and 'suspend-mini'.
- Memory provider is set to 'agentmemory' with 'memory_enabled: true'.
- The 'am' command provides search/query capabilities for AgentMemory.

## Concepts
- command allowlist
- quick commands
- AgentMemory
- skill management

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 5 · Confidence: 1_
