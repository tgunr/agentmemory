---
type: file_write
title: Create token-audit quick_commands insertion helper
description: Python script for safe, idempotent edits to config.yaml
resource: agentmemory://observation/obs_muqj5cg2_d4c6d8f09e9a
tags: ["Python script generation", "YAML configuration editing", "idempotent file modification", "Hermes quick_commands", "CLI helper", "file_write"]
timestamp: 2026-10-02T05:36:02.880274+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 5
confidence: 1
---
# Summary

Wrote a Python helper that inserts one token-audit entry into the quick_commands section of config.yaml while preserving existing YAML structure. It detects the block by indentation, inserts alphabetically among existing entries, skips when already present, and validates the result after writing. This is intended to be used as an editor helper for hermes config edits.

## Facts
- Wrote /tmp/add_token_audit_qc.py; resolved path was /private/tmp/add_token_audit_qc.py, 2456 bytes, verified, lint status ok.
- The script inserts a single token-audit entry into the top-level quick_commands block of a config.yaml path passed as argv[1].
- It locates quick_commands by regex, determines the block extent using indentation, and refuses to modify anything outside that block; it exits if no block or zero entries are found.
- It is idempotent: if token-audit already exists it prints already present and exits without changing the file.
- The new entry uses args_hint '[count]', command python3 ~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/token_audit.py "$@", a description of per-request token overhead, and type exec.
- After writing, it reloads the YAML with yaml.safe_load, asserts quick_commands is a mapping containing token-audit, and prints the entry count change and configured command.

## Concepts
- Python script generation
- YAML configuration editing
- idempotent file modification
- Hermes quick_commands
- CLI helper

## Files
- `/tmp/add_token_audit_qc.py`
- `/private/tmp/add_token_audit_qc.py`

_Importance: 5 · Confidence: 1_
