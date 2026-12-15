---
type: discovery
title: Hermes Config Audit Skill Discovery
description: Inspecting the hermes-config-audit skill definition
resource: agentmemory://observation/obs_muqi0las_df88c115e77a
tags: ["configuration drift", "Hermes config", "YAML nested maps", "security-sensitive configuration", "discovery"]
timestamp: 2026-10-02T05:04:21.449612+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 6
confidence: 1
---
# Summary

The agent discovered the 'hermes-config-audit' skill, which is used to identify configuration drift in Hermes. The documentation provides a critical workaround for updating nested configuration maps since direct file writes and standard 'config set' commands are restricted or limited.

## Facts
- Skill name: hermes-config-audit
- Purpose: Audits Hermes profile and global config defaults against recommended values.
- Core script: python3 ~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/audit_profile_defaults.py
- Direct writes to ~/.hermes/config.yaml via patch/write_file tools are blocked for security.
- The 'hermes config set' command only supports scalar values and cannot create nested maps.
- To add nested blocks, the recommended method is using 'hermes config edit' with a scripted EDITOR wrapper.

## Concepts
- configuration drift
- Hermes config
- YAML nested maps
- security-sensitive configuration

## Files
- `~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/audit_profile_defaults.py`
- `~/.hermes/config.yaml`

_Importance: 6 · Confidence: 1_
