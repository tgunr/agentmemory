---
type: discovery
title: Skill Documentation: hermes-slash-command-dispatch
description: Troubleshooting Hermes slash command argument dispatch issues
resource: agentmemory://observation/obs_mt9yqpr1_8b9046e47f20
tags: ["slash commands", "shell argument injection", "quick_commands configuration", "Hermes dispatch paths", "shell-quoting", "discovery"]
timestamp: 2026-08-26T10:40:46.809931+00:00
source: agentmemory
session_id: 20260826_053455_b533ce
importance: 5
confidence: 1
---
# Summary

The user inspected the 'hermes-slash-command-dispatch' skill, which serves as a guide for fixing Hermes slash commands that run but receive empty arguments. It identifies invalid configuration types and insufficient argument injection in the gateway, CLI, and TUI dispatch paths.

## Facts
- Slash commands in Hermes use `quick_commands` configuration.
- Supported `type` values for quick commands are only `exec` and `alias`; `type: slash` is invalid.
- Config files are profile-specific, located at `~/.hermes/profiles/<name>/config.yaml`.
- Three main dispatch paths exist: `cli.py`, `gateway/run.py`, and `tui_gateway/methods_tools.py`.
- A known bug exists where `$1` and `$@` in `exec` commands receive empty arguments because user input is not injected into the shell subprocess.

## Concepts
- slash commands
- shell argument injection
- quick_commands configuration
- Hermes dispatch paths
- shell-quoting

## Files
- `~/.hermes/hermes-agent/gateway/run.py`

_Importance: 5 · Confidence: 1_
