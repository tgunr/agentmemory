---
type: Observation
title: Loaded hermes-profile-sync skill for cross-profile MCP/skills sync
description: Reusable procedure mirrors the desktop app's global config into Hermes profiles; content truncated after verification section.
resource: agentmemory://observation/obs_muqnr64k_12ef1c813d4c
tags: ["Hermes profiles", "MCP server configuration sync", "YAML surgical merge", "skills directory sync", "config backup", "observation"]
timestamp: 2026-10-02T07:44:59.584983+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

The agent loaded the hermes-profile-sync skill to learn how to propagate a profile's MCP servers and skills into all sibling Hermes profiles. The skill defines a source-of-truth hierarchy and a surgical YAML merge procedure that backs up configs, preserves profile-only servers, and copies missing skill categories. The details matter because a naive full-file YAML dump or using the smaller per-profile gateway config would corrupt configuration.

## Facts
- Skill hermes-profile-sync v1.0.0 by davec, MIT license, tags: hermes, config, profiles, mcp, skills, sync.
- Built from a real run duplicating the desktop app's full server set (21 servers) and 38 skill categories into 8 sibling profiles.
- Source of truth is the desktop app's global ~/.hermes/config.yaml (mcp_servers block near line 775, 18-21 native servers); the mcpServers JSON pasted from UI is YAML on disk with @url:/@file: markers, not a separate file.
- profiles/default/config.yaml is a separate much smaller per-profile gateway config (2 servers) and does not reflect the live desktop session.
- Global skills root is ~/.hermes/skills (38 categories); per-profile skills are ~/.hermes/profiles/<name>/skills.
- Procedure: back up each target to config.yaml.bak-sync-<timestamp>; merge with merged = dict(profile_mcp); merged.update(global_mcp) so global wins collisions; preserve profile-only servers mcp-router, BetterTouchTool, linear, comfyui.
- Write back by replacing only the ^mcp_servers:$ block lines and re-indenting the dumped map by 2 spaces; never yaml.safe_dump the whole file because it strips comments/order.
- Copy missing skill categories using comm -23 of global vs profile ls then shutil.copytree, keeping profile-only categories; external_dirs like ~/sources/hermes-knowledge/skills usually already match.
- For audit-only inspection use autonomous-ai-agents/hermes-config-audit instead; for editing a single profile's own settings use hermes config edit.

## Concepts
- Hermes profiles
- MCP server configuration sync
- YAML surgical merge
- skills directory sync
- config backup

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/skills`
- `profiles/default/config.yaml`

_Importance: 5 · Confidence: 1_
