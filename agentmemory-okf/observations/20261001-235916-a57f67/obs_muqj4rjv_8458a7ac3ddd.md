---
type: CommandRun
title: Hermes config invalid YAML with duplicated token-audit entries
description: ~/.hermes/config.yaml fails hermes config check; token-audit quick_command repeated many times
resource: agentmemory://observation/obs_muqj4rjv_8458a7ac3ddd
tags: ["YAML configuration validation", "hermes quick_commands", "duplicate config entries", "commandrun"]
timestamp: 2026-10-02T05:35:35.801099+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 6
confidence: 1
---
# Summary

The hermes configuration file at ~/.hermes/config.yaml is invalid YAML due to a mapping construction error, so hermes cannot load it. The file contains numerous duplicated token-audit quick_command entries (at least 14 occurrences found before truncation), indicating repeated accidental additions or a merge/append error. Each duplicate invokes token_audit.py to display per-request token overhead.

## Facts
- hermes config check reports: config.yaml is not valid YAML (while constructing a mapping)
- grep found token-audit quick_command entries at lines 92, 103, 114, 124, 260, 331, 528, 696, 703, 1003, 1011, 1019, 1027, 1053 (output truncated)
- Each token-audit entry runs: python3 ~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/token_audit.py "$@"
- token-audit description: Show per-request token overhead (schemas vs system prompt vs conversation); type: exec; args_hint: [count]
- Backup files referenced at /tmp/config.yaml.bak-qc-*

## Concepts
- YAML configuration validation
- hermes quick_commands
- duplicate config entries

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/token_audit.py`

_Importance: 6 · Confidence: 1_
