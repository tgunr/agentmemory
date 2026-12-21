---
type: subagent
title: Hermes Config Audit skill details
description: skill_view for hermes-config-audit
resource: agentmemory://observation/obs_munzcb3x_8794c0b3e00c
tags: ["Hermes config audit", "config drift detection", "hermes config set scalar limitation", "nested YAML provider blocks", "scripted EDITOR config edit", "subagent"]
timestamp: 2026-09-30T10:46:03.066246+00:00
source: agentmemory
session_id: 20260930_053127_999441
importance: 5
confidence: 1
---
# Summary

The agent viewed the hermes-config-audit skill, a reusable read-only workflow for auditing Hermes global/profile config defaults and detecting drift. The skill documents the audit script location, extending RECOMMENDED_DEFAULTS, and critical config-editing constraints: hermes config set only stores scalar strings, direct config file writes are blocked, and nested provider blocks must be added via a scripted EDITOR with hermes config edit. kilocode provider connection details were also included.

## Facts
- Skill name: hermes-config-audit, version 1.0.0, author davec, tags: hermes, config, audit, defaults, profiles
- Audits Hermes config.yaml and profile defaults, flags drift from RECOMMENDED_DEFAULTS table; None means no default expected
- Main script: python3 ~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/audit_profile_defaults.py [optional config path argv[1]]
- Bulk profile update template: scripts/sync_profile_configs.py (profiles do not inherit config)
- Read-only skill; do not edit config.yaml unless explicitly requested by user
- hermes config set writes scalar values only as strings; cannot create nested maps; multi-line YAML/JSON becomes a quoted string
- Direct writes to ~/.hermes/config.yaml are hard-refused (security-sensitive configuration)
- Nested blocks require: EDITOR=/tmp/fix_cfg hermes config edit, where fix_cfg is a scripted in-place YAML rewrite
- kilocode provider: base_url https://api.kilo.ai/api/gateway, key env KILOCODE_API_KEY in .hermes/.env; schema mirrors apple-fm/llamacpp
- Verify nested block loads as dict via python3 yaml.safe_load type check

## Concepts
- Hermes config audit
- config drift detection
- hermes config set scalar limitation
- nested YAML provider blocks
- scripted EDITOR config edit

## Files
- `~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/audit_profile_defaults.py`
- `~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/sync_profile_configs.py`
- `~/.hermes/config.yaml`
- `~/.hermes/.env`

_Importance: 5 · Confidence: 1_
