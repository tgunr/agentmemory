---
type: Observation
title: Hermes config.yaml editing recipes
description: Viewed skill hermes-config-layering from references/editing-config-yaml.md
resource: agentmemory://observation/obs_muuqt1i3_0bdeb178f8f9
tags: ["Hermes config.yaml editing", "hermes config set CLI", "slash key in YAML dict", "quick_commands profile isolation", "observation"]
timestamp: 2026-10-05T04:21:30.456649+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

The agent viewed the hermes-config-layering skill documenting programmatic editing of ~/.hermes/config.yaml. It covers the security guard blocking direct file edits, using hermes config set for scalar values (slashes in values are fine), a terminal Python workaround for slash keys in YAML dict keys, MCP server configuration replacing the retired MCP Router, and quick_commands profile isolation requiring edits to the active profile's file.

## Facts
- Skill: hermes-config-layering; file: references/editing-config-yaml.md
- patch and write_file tools are blocked for config.yaml (security-sensitive); use hermes config set for scalars or terminal Python for slash keys/deep maps
- Slash inside a DICT KEY must be written via terminal Python; hermes config set mangles slash keys
- MCP servers are configured under mcp_servers in config.yaml; the old MCP Router is retired
- Config changes apply on /reset or gateway restart, not mid-conversation; quick_commands are not inherited across profiles

## Concepts
- Hermes config.yaml editing
- hermes config set CLI
- slash key in YAML dict
- quick_commands profile isolation

## Files
- `references/editing-config-yaml.md`

_Importance: 5 · Confidence: 1_
