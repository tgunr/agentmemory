---
type: file_write
title: Document Quick-Command Naming Conventions
description: Defining slash command and state file architecture for memory optimization
resource: agentmemory://observation/obs_mta545fg_0f9bbe4a33fd
tags: ["slash commands", "namespace scoping", "YAML configuration", "command collision avoidance", "file_write"]
timestamp: 2026-08-26T13:39:11.351484+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 5
confidence: 1
---
# Summary

The user documented the naming decisions and configuration schema for the memory optimization quick-commands. This ensures consistent namespace usage and prevents conflicts with existing Hermes session management.

## Facts
- Slash commands chosen: /mini-suspend and /mini-restore
- State files: ~/.hermes/mini-suspend-state.txt and ~/.hermes/mini-suspend-ollama.flag
- mini-restore selected over mini-resume to prevent collision with Hermes session resume settings
- Commands are registered as 'exec' type in YAML configuration

## Concepts
- slash commands
- namespace scoping
- YAML configuration
- command collision avoidance

## Files
- `references/quick-command-naming.md`

_Importance: 5 · Confidence: 1_
