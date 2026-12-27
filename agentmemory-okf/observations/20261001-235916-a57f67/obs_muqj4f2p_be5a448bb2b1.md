---
type: CommandRun
title: Hermes config edit adds token-audit quick command
description: Terminal command via post_tool_call hook
resource: agentmemory://observation/obs_muqj4f2p_be5a448bb2b1
tags: ["Hermes quick_commands", "CLI configuration editing", "editor wrapper script", "commandrun"]
timestamp: 2026-10-02T05:35:19.581007+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 5
confidence: 1
---
# Summary

A terminal command backed up the Hermes configuration, created an editor wrapper script that injects a token audit quick command via /tmp/add_token_audit_qc.py, then invoked `hermes config edit` with that wrapper as EDITOR. The operation succeeded, confirming the config now contains 29 quick commands including a `token-audit` entry pointing to the token_audit.py script.

## Facts
- Backed up ~/.hermes/config.yaml to /tmp/config.yaml.bak-qc- with a unix timestamp suffix
- Created wrapper script /tmp/fix_qc that executes python3 /tmp/add_token_audit_qc.py "$1"
- Set EDITOR=/tmp/fix_qc and ran `hermes config edit`
- Config file opened: /Users/davec/.hermes/config.yaml
- quick_commands now has 29 entries
- token-audit maps to python3 ~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/token_audit.py "$@"
- Exit code 0

## Concepts
- Hermes quick_commands
- CLI configuration editing
- editor wrapper script

## Files
- `/Users/davec/.hermes/config.yaml`
- `/tmp/fix_qc`
- `/tmp/add_token_audit_qc.py`
- `~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/token_audit.py`

_Importance: 5 · Confidence: 1_
