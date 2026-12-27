---
type: CommandRun
title: Dry-run of qc-apply-pin across Hermes profile configs
description: Maps slash commands to SYSPY vs VENV Python environments
resource: agentmemory://observation/obs_muuqwo2d_04169f4af380
tags: ["environment pinning", "Hermes profile config", "SYSPY vs VENV", "commandrun"]
timestamp: 2026-10-05T04:24:19.665981+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

Ran qc-apply-pin.py in dry-run mode to preview pinning of Hermes slash commands to either system Python (SYSPY) or virtualenv (VENV) across all profile configs. Most commands pin to SYSPY; apply/apply-show/optimize pin to VENV. No files modified due to dry-run.

## Facts
- Command: /usr/bin/python3 /tmp/qc-apply-pin.py; exit implied 0 (DRY rc printed)
- Mode: DRY-RUN; stamp 20261004-232419
- Processes 8+ profile configs: ~/.hermes/config.yaml and ~/.hermes/profiles/{ai,cc,default,designer,ollama,systems,...}/config.yaml
- Commands mapped to SYSPY: action, am, classify, coding, general, model-switch, project-detect, project-list, project-stats, research, route, session-merge, session-move, session-transfer, token-audit, topmem, pu
- Commands mapped to VENV: apply, apply-show, optimize
- Output truncated after systems profile; full list unknown

## Concepts
- environment pinning
- Hermes profile config
- SYSPY vs VENV

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/designer/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`

_Importance: 5 · Confidence: 1_
