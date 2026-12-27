---
type: discovery
title: Hermes Config Audit skill definition retrieved
description: skill_view for name: hermes-config-audit
resource: agentmemory://observation/obs_muuqsovd_f1ccb0d7991f
tags: ["Hermes config audit", "config drift detection", "profile defaults", "configuration management", "discovery"]
timestamp: 2026-10-05T04:21:14.086357+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 3
confidence: 1
---
# Summary

The agent retrieved the hermes-config-audit skill definition, a reusable workflow for auditing Hermes config.yaml against recommended defaults. The skill provides a Python audit script, a bulk profile sync template, and guidance on verifying config values by reading the file directly rather than relying on memory. It documents known baseline values and warns against treating config pruning as a significant token savings.

## Facts
- Skill name: hermes-config-audit, version 1.0.0, author: davec
- Tags: hermes, config, audit, defaults, profiles
- Purpose: audit and inspect Hermes profile and global config defaults; summarize config, diff against recommended defaults, flag customizations affecting model, security, tooling, and memory behavior
- Main script: python3 ~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/audit_profile_defaults.py (optionally takes config path as argv[1])
- Bulk profile update template: scripts/sync_profile_configs.py (profiles don't inherit config)
- Config file audited: ~/.hermes/config.yaml (example path /Users/davec/.hermes/config.yaml)
- Read-only skill; do not edit config.yaml unless explicitly requested by user
- Never report config values from conversation memory; always re-read the file
- Known verified baselines: compression.threshold 0.5, agent.max_turns 60, kanban.max_in_progress 1, kanban.failure_limit 1
- Verification command uses ~/.hermes/hermes-agent/venv/bin/python3 with yaml.safe_load
- Config version check: hermes config check (expect: Config version: 49)

## Concepts
- Hermes config audit
- config drift detection
- profile defaults
- configuration management

## Files
- `~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/audit_profile_defaults.py`
- `~/.hermes/config.yaml`
- `~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/sync_profile_configs.py`

_Importance: 3 · Confidence: 1_
