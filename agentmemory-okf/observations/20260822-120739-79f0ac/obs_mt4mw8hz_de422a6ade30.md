---
type: CommandRun
title: Hermes dispatch smoke test: hermes module missing, develop profile valid
description: Ran with HERMES_HOME/PROFILES_DIR/PROFILE=develop from ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mt4mw8hz_de422a6ade30
tags: ["hermes quick_commands profile configuration", "dispatch smoke test", "Python module import", "YAML config", "commandrun"]
timestamp: 2026-08-22T17:10:18.115743+00:00
source: agentmemory
session_id: 20260822_120739_79f0ac
importance: 5
confidence: 1
---
# Summary

A smoke test tried to import the hermes.cli dispatch module but failed because the hermes Python package is not installed/importable. The fallback read of the develop profile YAML succeeded, showing 12 configured exec-type quick_commands, so the profile configuration is intact even though the CLI module cannot be imported.

## Facts
- ImportError: No module named 'hermes' when importing hermes.cli.dispatch_quick_command
- Fallback loaded ~/.hermes/profiles/develop/config.yaml successfully via yaml.safe_load
- develop profile defines 12 quick_commands: route, classify, optimize, session-transfer, session-merge, session-move, project-list, project-stats, project-detect, action, am, llamacpp-swap
- All 12 commands are type 'exec' pointing to scripts under ~/.hermes/skills/ and ~/.hermes/scripts/
- Exit code 0; cwd was /Users/davec/.hermes/hermes-agent

## Concepts
- hermes quick_commands profile configuration
- dispatch smoke test
- Python module import
- YAML config

## Files
- `~/.hermes/profiles/develop/config.yaml`

_Importance: 5 · Confidence: 1_
