---
type: CommandRun
title: Inspect external quick-command sync script
description: Read the first 40 lines of the Hermes sync-external.sh script
resource: agentmemory://observation/obs_muuwskgq_881844c2c645
tags: ["Hermes configuration sync", "quick commands", "ruamel.yaml round-trip", "profile config propagation", "gateway config caching", "Bash script", "commandrun"]
timestamp: 2026-10-05T07:09:06.071371+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 3
confidence: 1
---
# Summary

The agent inspected the helper script for syncing external Hermes quick commands from the hermes-knowledge repo. The output exposed the merge, profile propagation, and gateway restart behavior, which is useful for understanding configuration updates across machines.

## Facts
- The terminal command read ~/sources/hermes-knowledge/scripts/sync-external.sh through cat and head -40; exit_code was 0 and output was truncated after the script setup.
- The script is a Bash helper that pulls shared slash commands from the hermes-knowledge repo into this machine's Hermes config after the hub publishes changes via /sync-to-external.
- It defines REPO_ROOT as $HOME/sources/hermes-knowledge, CONFIG_FILE as $HOME/.hermes/config.yaml, SHARED_QUICK_CMD as the repo's config/quick-commands.yaml, and SQ as the repo's scripts/sync-quick-commands.py.
- It checks that CONFIG_FILE and SHARED_QUICK_CMD exist and exits with an error if either is missing.
- It selects a Python interpreter that can import yaml and ruamel.yaml, trying python3 first and then $HOME/.hermes/hermes-agent/venv/bin/python if executable and importable; otherwise it exits with an error listing the tried interpreters and prints the chosen interpreter.
- It begins a heredoc passed to the chosen Python; the displayed output stopped before the Python code.
- The documented behavior has three parts: merge every quick_command from the shared YAML into the local root config so shared keys win and local-only keys are untouched, using a ruamel round-trip to preserve comments and formatting; run sync-quick-commands.py --apply to propagate shared commands into every local profile config; and remind the user to restart the gateway because messaging gateways cache config at boot, while the desktop/TUI path re-reads config per dispatch and needs no restart.

## Concepts
- Hermes configuration sync
- quick commands
- ruamel.yaml round-trip
- profile config propagation
- gateway config caching
- Bash script

## Files
- `~/sources/hermes-knowledge/scripts/sync-external.sh`
- `~/sources/hermes-knowledge/config/quick-commands.yaml`
- `~/sources/hermes-knowledge/scripts/sync-quick-commands.py`
- `~/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
