---
type: CommandRun
title: Added quick_command for token_audit.py via hermes config edit
description: hermes config edit via custom EDITOR wrapper to inject quick command
resource: agentmemory://observation/obs_muqj8ph2_6f1e1b7f1094
tags: ["hermes config edit", "quick_commands", "token audit", "commandrun"]
timestamp: 2026-10-02T05:38:39.732145+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 5
confidence: 1
---
# Summary

Used a custom EDITOR wrapper to programmatically edit ~/.hermes/config.yaml and register a new quick_command pointing to token_audit.py. The edit succeeded, increasing quick_commands from 28 to 29 entries. This adds a token audit entry point to the hermes quick commands list.

## Facts
- Backed up config to /tmp/config.yaml.bak-qc2-1790919517
- Created /tmp/fix_qc wrapper script invoking /tmp/add_token_audit_qc.py
- hermes config edit reported: quick_commands 28 -> 29 entries
- Added quick command: python3 ~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/token_audit.py "$@"
- Exit code 0, no errors

## Concepts
- hermes config edit
- quick_commands
- token audit

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/token_audit.py`

_Importance: 5 · Confidence: 1_
