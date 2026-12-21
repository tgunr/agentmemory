---
type: file_edit
title: Harden _resolve_hermes_bin against PATH shadowing attack
description: Security fix for Hermes update/restart argv resolution (#111569)
resource: agentmemory://observation/obs_mun5dkty_b41b60b05607
tags: ["security hardening", "PATH shadowing", "subprocess probe", "isolated interpreter", "argv resolution", "file_edit"]
timestamp: 2026-09-29T20:47:13.842772+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 7
confidence: 1
---
# Summary

A security patch was applied to _resolve_hermes_bin() in gateway/run.py to prevent PATH shadowing attacks during Hermes update/restart. The function now probes whether hermes_cli is importable in an isolated subprocess before using python -m hermes_cli.main, falling back to the installation-bound launcher argv if the probe fails. This mirrors hermes_cli.kanban_db_dispatch._module_hermes_argv and addresses issue #111569 where an attacker-planted hermes binary could shadow the running install.

## Facts
- Modified function _resolve_hermes_bin() in /Users/davec/.hermes/hermes-agent/gateway/run.py
- Added subprocess probe using sys.executable -I -c "import hermes_cli" with 60s timeout to verify importability in isolated interpreter
- If probe succeeds, returns [sys.executable, "-m", "hermes_cli.main"]; if fails, falls back to hermes_cli._launchers.runtime_command(Path(__file__).resolve().parents[1])
- Addresses issue #111569: attacker-planted hermes on PATH shadowing the running install during /update or /restart re-exec
- Expanded docstring explaining source installs via .hermes/bin/hermes launcher cannot re-derive path in fresh -m child (ModuleNotFoundError)
- Mirrors hermes_cli.kanban_db_dispatch._module_hermes_argv
- Lint status: ok
- Warning: file was previously read with offset/limit pagination (partial view)

## Concepts
- security hardening
- PATH shadowing
- subprocess probe
- isolated interpreter
- argv resolution

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 7 · Confidence: 1_
