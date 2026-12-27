---
type: file_write
title: Created /private/tmp/qc-apply-pin.py config-pinning script
description: Line-oriented transform to pin bare python3 argv[0] in Hermes quick_commands
resource: agentmemory://observation/obs_muuqwirm_9e759790eccc
tags: ["config pinning", "Hermes quick_commands", "line-oriented text transform", "file_write"]
timestamp: 2026-10-05T04:24:12.797114+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

A helper script was created to pin remaining bare `python3` argv[0] values in Hermes configs, mapping venv-needing commands to the hermes-agent venv and others to /usr/bin/python3, with dry-run default and guarded live apply.

## Facts
- Written to /private/tmp/qc-apply-pin.py (11605 bytes); lint status ok
- Transforms only the quick_commands section; never uses yaml.safe_dump and never executes command bodies
- optimize, apply, apply-show map to /Users/davec/.hermes/hermes-agent/.venv/bin/python3 (needs yaml + hermes_cli)
- All other bare quick_command entries map to /usr/bin/python3
- Targets ~/.hermes/config.yaml plus ~/.hermes/profiles/*/config.yaml
- Default dry-run writes copies under /tmp/qc-pin-out/; --apply writes live files after hash-guard with 0600 backups in ~/.hermes/backups
- Validates resulting YAML via the venv python (yaml.safe_load)

## Concepts
- config pinning
- Hermes quick_commands
- line-oriented text transform

## Files
- `/private/tmp/qc-apply-pin.py`

_Importance: 5 · Confidence: 1_
