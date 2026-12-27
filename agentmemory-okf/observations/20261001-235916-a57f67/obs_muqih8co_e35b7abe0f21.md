---
type: discovery
title: Hermes Config Audit skill discovered
description: skill_view returned definition for hermes-config-audit
resource: agentmemory://observation/obs_muqih8co_e35b7abe0f21
tags: ["Hermes config audit", "config drift detection", "hermes config set scalar limitation", "nested YAML block editing via scripted EDITOR", "proveedor kilocode configuración", "discovery"]
timestamp: 2026-10-02T05:17:17.829547+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 6
confidence: 1
---
# Summary

Viewed the hermes-config-audit skill definition, which provides a reusable workflow for auditing Hermes config.yaml against recommended defaults and flagging drift. The skill includes important operational constraints: hermes config set only writes scalar strings (never nested YAML), direct file writes to the config are blocked, and nested provider blocks must be added via a scripted EDITOR invoked by hermes config edit. This matters for any future config modification work.

## Facts
- Skill name: hermes-config-audit, version 1.0.0, author davec
- Tags: hermes, config, audit, defaults, profiles
- Main script: ~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/audit_profile_defaults.py, optionally takes config path as argv[1]
- Bulk profile sync template: scripts/sync_profile_configs.py (profiles don't inherit config)
- config set stores values as string scalars only; cannot write nested maps; direct writes to ~/.hermes/config.yaml are hard-refused
- Nested blocks require EDITOR=/tmp/fix_cfg hermes config edit with a scripted in-place text replace
- Provider block schema mirrors apple-fm/llamacpp with api, api_key env var, default_model, discover_models, name, models slug map
- kilocode base_url: https://api.kilo.ai/api/gateway, key env: KILOCODE_API_KEY

## Concepts
- Hermes config audit
- config drift detection
- hermes config set scalar limitation
- nested YAML block editing via scripted EDITOR
- proveedor kilocode configuración

## Files
- `~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/audit_profile_defaults.py`
- `~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/sync_profile_configs.py`
- `~/.hermes/config.yaml`

_Importance: 6 · Confidence: 1_
