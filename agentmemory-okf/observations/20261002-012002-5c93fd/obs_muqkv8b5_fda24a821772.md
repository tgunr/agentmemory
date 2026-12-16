---
type: discovery
title: Skill Discovery: hermes-config-audit
description: Inspection of Hermes profile and global configuration defaults
resource: agentmemory://observation/obs_muqkv8b5_fda24a821772
tags: ["config audit", "token overhead", "MCP catalog", "profile drift", "Hermes config", "discovery"]
timestamp: 2026-10-02T06:24:10.191590+00:00
source: agentmemory
session_id: 20261002_012002_5c93fd
importance: 5
confidence: 1
---
# Summary

Discovered the 'hermes-config-audit' skill which provides tools for auditing Hermes configurations and diagnosing token overhead issues. This is critical for understanding model behavior, security settings, and managing the fixed cost of tool schemas and system prompts.

## Facts
- Skill name: hermes-config-audit
- Primary function: Audits config.yaml, summarizes defaults, and identifies drift from recommended values.
- Main audit script: python3 ~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/audit_profile_defaults.py
- Includes a token spend diagnostic tool: scripts/token_audit.py
- Token audit mechanism: Reads request_dump_*.json files to compare tool schemas, system prompts, and conversation sizes.
- Token optimization strategy: Focus on reducing tool catalog size (MCP servers) and skill count to lower fixed overhead.

## Concepts
- config audit
- token overhead
- MCP catalog
- profile drift
- Hermes config

## Files
- `~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/audit_profile_defaults.py`
- `~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/token_audit.py`
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
