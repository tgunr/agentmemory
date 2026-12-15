---
type: discovery
title: Skill View: hermes-profile-sync
description: Details of the skill used to synchronize MCP servers and skills across Hermes profiles
resource: agentmemory://observation/obs_muqmgv1b_03c9020286b5
tags: ["MCP server synchronization", "YAML surgical merge", "Hermes profile management", "profile synchronization", "discovery"]
timestamp: 2026-10-02T07:08:59.017582+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 7
confidence: 1
---
# Summary

The user retrieved the definition of the 'hermes-profile-sync' skill. This skill is a complex procedure for mirroring global MCP server configurations and skill categories into individual Hermes profiles while preserving unique local settings.

## Facts
- The skill propagates MCP servers and skills from a global config/profile to all other sibling profiles.
- Global config is located at ~/.hermes/config.yaml; per-profile configs are at ~/.hermes/profiles/<name>/config.yaml.
- Global skills are in ~/.hermes/skills; per-profile skills are in ~/.hermes/profiles/<name>/skills.
- Procedure requires surgical YAML merging of mcp_servers blocks to preserve comments and ordering, rather than a full file rewrite.
- Merging logic: global mcp_servers win on key collisions, but profile-only servers are preserved.

## Concepts
- MCP server synchronization
- YAML surgical merge
- Hermes profile management
- profile synchronization

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/skills`
- `~/.hermes/profiles/`

_Importance: 7 · Confidence: 1_
