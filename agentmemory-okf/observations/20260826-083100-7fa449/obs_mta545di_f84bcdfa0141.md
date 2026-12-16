---
type: file_edit
title: Update macOS memory optimization skill documentation
description: Updating SKILL.md with preferred script paths and Ollama management nuances
resource: agentmemory://observation/obs_mta545di_f84bcdfa0141
tags: ["macOS memory optimization", "launchd guardrails", "Ollama process management", "Hermes quick-commands", "shell script automation", "file_edit"]
timestamp: 2026-08-26T13:39:11.283782+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 5
confidence: 1
---
# Summary

The documentation for the macOS memory optimization skill was updated to reflect the transition from template scripts to production-ready scripts. It also clarifies how to manage Ollama without violating launchd restrictions within the Hermes environment.

## Facts
- Deprecated `suspend-mini.sh` and `resume-mini.sh` templates in favor of `mini-suspend.sh` and `mini-restore.sh`.
- `mini-suspend.sh` supports a `--dry-run` flag and an optional `--ollama` flag.
- `mini-restore.sh` handles relaunching from a quit-list and restarting Ollama if requested.
- Ollama can be stopped via script by targeting PIDs directly, avoiding `launchctl` which is restricted from within the Hermes gateway.
- Hermes quick-commands should be registered as `/mini-suspend` and `/mini-restore` using `type: exec`.

## Concepts
- macOS memory optimization
- launchd guardrails
- Ollama process management
- Hermes quick-commands
- shell script automation

## Files
- `macos/macos-memory-optimization/SKILL.md`
- `~/.hermes/scripts/mini-suspend.sh`
- `~/.hermes/scripts/mini-restore.sh`

_Importance: 5 · Confidence: 1_
