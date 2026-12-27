---
type: file_write
title: Write Hermes python3 inventory script
description: Created read-only scanner for bare python3 in Hermes configs
resource: agentmemory://observation/obs_muuqtrhv_56a2d1a1d071
tags: ["Python script", "Hermes config", "inventory scanning", "bare python3 detection", "file_write"]
timestamp: 2026-10-05T04:22:04.144241+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 4
confidence: 1
---
# Summary

A read-only Python inventory script was written to /private/tmp/qc-inventory.py to scan Hermes configuration files for bare python3 command usage. It classifies command lines across the root config and 7 named profiles without executing anything or writing to Hermes configs, serving as a diagnostic tool for identifying unpinned python3 invocations.

## Facts
- Wrote /private/tmp/qc-inventory.py (3779 bytes)
- Scans ~/.hermes/config.yaml and ~/.hermes/profiles/*/config.yaml
- Targets 7 profiles: action, am, classify, session-merge, session-move, session-transfer, token-audit
- Classifies lines as command-bare, command-pinned, command-other, comment, other
- Read-only inventory; does not execute commands or modify Hermes configs
- Lint status ok, file verified

## Concepts
- Python script
- Hermes config
- inventory scanning
- bare python3 detection

## Files
- `/private/tmp/qc-inventory.py`

_Importance: 4 · Confidence: 1_
