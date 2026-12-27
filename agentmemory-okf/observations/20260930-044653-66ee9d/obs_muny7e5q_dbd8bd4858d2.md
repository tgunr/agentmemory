---
type: discovery
title: Viewed hermes-config-audit skill
description: Audit workflow for Hermes config defaults, drift detection, and profile sync
resource: agentmemory://observation/obs_muny7e5q_dbd8bd4858d2
tags: ["Hermes config audit", "config defaults drift", "profile sync", "nested provider blocks", "hermes config edit", "discovery"]
timestamp: 2026-09-30T10:14:14.123645+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 3
confidence: 1
---
# Summary

Viewed the hermes-config-audit skill, which provides a read-only workflow for auditing Hermes config.yaml against recommended defaults and detecting drift. It includes a main audit script and a profile-sync template, plus detailed pitfalls about config editing limitations and nested provider block schema.

## Facts
- Skill name hermes-config-audit, version 1.0.0, author davec; tags: hermes, config, audit, defaults, profiles
- Description: audit and inspect Hermes profile and global config defaults, summarize config, diff against recommended defaults, spot customizations affecting model, security, tooling, memory
- Main script: python3 ~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/audit_profile_defaults.py; optional config path as argv[1]
- Bulk profile updates: scripts/sync_profile_configs.py (template to customize)
- Extension points: RECOMMENDED_DEFAULTS table (None means no default expected/unset), summarize_agent and scan_drift blocks
- Skill is read-only; do not edit config.yaml unless user explicitly requests
- Pitfall: hermes config set only handles scalar values; patch/write_file hard-refuse ~/.hermes/config.yaml
- Nested blocks (e.g. providers) require EDITOR wrapper via hermes config edit; verify type is dict not str
- Provider block schema mirrors apple-fm/llamacpp: api, api_key env, default_model, discover_models, name, models
- kilocode base_url https://api.kilo.ai/api/gateway; key env KILOCODE_API_KEY already in .hermes/.env

## Concepts
- Hermes config audit
- config defaults drift
- profile sync
- nested provider blocks
- hermes config edit

## Files
- `~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/audit_profile_defaults.py`
- `~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/sync_profile_configs.py`
- `~/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
