---
type: CommandRun
title: QC post-check passed: all config.yaml files valid
description: Independent live scan of 8 Hermes profile configs plus backup verification
resource: agentmemory://observation/obs_muuqyspm_0e4d7422c329
tags: ["YAML validation", "config integrity check", "backup verification", "commandrun"]
timestamp: 2026-10-05T04:25:58.998377+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

The QC post-check script scanned all Hermes profile config.yaml files and verified YAML validity, Python reference counts, and backup integrity. All checks passed with no errors or secret leakage in the manifest.

## Facts
- Command: /usr/bin/python3 /tmp/qc-postcheck.py; exit code 0
- 8 config.yaml files scanned: root, ai, cc, default, designer, ollama, systems, worker
- All YAML files reported yaml=OK
- syspy/venv/bare counts: root(15/3/0), ai(14/3/0), cc(15/3/0), default(15/3/0), designer(14/3/0), ollama(14/3/0), systems(14/3/0), worker(0/0/0)
- Backup exists: mode=600, size=29650; manifest exists with no secret substrings
- RESULT: PASS, POST rc=0

## Concepts
- YAML validation
- config integrity check
- backup verification

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/designer/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`
- `~/.hermes/profiles/worker/config.yaml`

_Importance: 5 · Confidence: 1_
