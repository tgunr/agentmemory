---
type: discovery
title: Inspect Hermes profiles and workspace configurations
description: Scanning ~/.hermes/profiles for project and workspace settings
resource: agentmemory://observation/obs_mthikr9h_38f0ae6d825e
tags: ["profile configuration", "workspace management", "docker mount configuration", "hermes profiles", "discovery"]
timestamp: 2026-08-31T17:30:24.385671+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 4
confidence: 1
---
# Summary

The agent ran a shell loop to grep configuration details from various Hermes profiles. This revealed the workspace directory settings and Docker mounting configurations for each environment, identifying a consistent use of a specific python script for session movement.

## Facts
- Multiple profiles exist: ai, cc, default, develop, ollama, personal, ranch, shop, systems
- Most profiles have docker_mount_cwd_to_workspace set to false
- The 'default' profile uses a python3 command pointing to session_move.py
- All profile workspace/project paths point to ~/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/scripts/session_move.py

## Concepts
- profile configuration
- workspace management
- docker mount configuration
- hermes profiles

## Files
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/develop/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/personal/config.yaml`
- `~/.hermes/profiles/ranch/config.yaml`
- `~/.hermes/profiles/shop/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`
- `~/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/scripts/session_move.py`

_Importance: 4 · Confidence: 1_
