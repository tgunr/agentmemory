---
type: file_write
title: Wrote independent post-write audit script qc-postcheck.py
description: Validates qc-apply-pin.py claims by scanning config.yaml files for bare python3 commands and wrong venv usage
resource: agentmemory://observation/obs_muuqyep4_83651d0678e6
tags: ["config audit", "quick_commands", "YAML validation", "venv python pinning", "file_write"]
timestamp: 2026-10-05T04:25:40.832525+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

An independent audit script was created to cross-check qc-apply-pin.py's own claims. It scans all config.yaml files, detects bare python3 commands in quick_commands, ensures specific commands use the venv python, and validates YAML syntax. The script is designed not to trust qc-apply-pin.py's self-reported results.

## Facts
- File written: /private/tmp/qc-postcheck.py (4679 bytes)
- Scans ROOT (~/.hermes/config.yaml) plus all profile configs (~/.hermes/profiles/*/config.yaml)
- Checks for bare `command: python3` entries in quick_commands sections
- Verifies VENV_CMDS (optimize, apply, apply-show) use the venv python (/Users/davec/.hermes/hermes-agent/.venv/bin/python3)
- Validates YAML syntax using the venv python's yaml module
- Counts syspy, venv, and bare command entries for reporting
- Lint status: ok

## Concepts
- config audit
- quick_commands
- YAML validation
- venv python pinning

## Files
- `/private/tmp/qc-postcheck.py`

_Importance: 5 · Confidence: 1_
