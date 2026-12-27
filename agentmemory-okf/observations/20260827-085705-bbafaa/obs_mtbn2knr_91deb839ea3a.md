---
type: discovery
title: hermes-config-audit skill overview
description: Reusable workflow for auditing Hermes config.yaml against recommended defaults
resource: agentmemory://observation/obs_mtbn2knr_91deb839ea3a
tags: ["Hermes config audit", "config defaults drift", "nested config editing via EDITOR", "profile config sync", "discovery"]
timestamp: 2026-08-27T14:49:37.044846+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

Viewed the hermes-config-audit skill, which provides a reusable workflow for inspecting Hermes config.yaml, summarizing actionable defaults, and flagging drift from recommended values. The skill documents critical pitfalls around programmatic config editing, notably that config set cannot write nested maps and direct writes are blocked, requiring a scripted EDITOR approach via hermes config edit.

## Facts
- Skill name: hermes-config-audit, version 1.0.0, author davec
- Audit script: python3 ~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/audit_profile_defaults.py
- Accepts optional config path as argv[1]; defaults to current global config.yaml
- Bulk profile updates use scripts/sync_profile_configs.py (template, customize per change)
- Read-only by default; do not edit config.yaml unless user explicitly requests
- hermes config set works for scalar values only; cannot write nested maps
- To add nested blocks use hermes config edit with a scripted EDITOR (chmod +x /tmp/fix_cfg)
- Verify nested provider blocks load as dict, not str, via yaml.safe_load
- Provider block schema mirrors apple-fm/llamacpp: api, api_key, default_model, discover_models, name, models

## Concepts
- Hermes config audit
- config defaults drift
- nested config editing via EDITOR
- profile config sync

## Files
- `~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/audit_profile_defaults.py`

_Importance: 5 · Confidence: 1_
