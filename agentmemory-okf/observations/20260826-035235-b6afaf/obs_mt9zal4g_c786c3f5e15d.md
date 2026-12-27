---
type: file_edit
title: Updated Hermes quick_commands docs in turboquant SKILL.md
description: Patched /Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md
resource: agentmemory://observation/obs_mt9zal4g_c786c3f5e15d
tags: ["Hermes quick_commands", "bare keys", "hermes_cli/commands.py", "ruamel.yaml", "YAML configuration", "profile configuration", "file_edit"]
timestamp: 2026-08-26T10:56:13.933182+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 6
confidence: 1
---
# Summary

Patched SKILL.md documentation to clarify Hermes quick_commands configuration for TurboQuant MLX serving. The edit emphasized bare config keys (no leading slash), replaced per-size stop commands with a single generic `tq-stop`, documented the root cause of a real "command doesn't exist" bug, and instructed applying changes to all 9 profiles using ruamel.yaml to preserve YAML formatting.

## Facts
- Replaced per-size `tqNN-stop` with single generic `tq-stop` key in quick_commands YAML example.
- Added BARE KEYS ONLY convention: config keys must be bare (`tq08`, `tq-stop`) without leading slash.
- Hermes dispatch strips leading `/` via `cmd_name = cmd[1:]` in hermes_cli/commands.py, so `/tq08:` never matches `/tq08`.
- Root cause of "tq08 doesn't exist in a new session" bug: one profile had `/tq08:` and 7 of 9 profiles had no `tq08`.
- Machine has 9 profiles: ai, cc, default, develop, ollama, personal, ranch, shop, systems; all must be patched consistently.
- Provider `api` port must equal serve port to avoid unreachable models.
- Recommended ruamel.yaml with preserve_quotes=True and indent(mapping=2, sequence=4, offset=2) for mass-editing 9 configs.
- Removed old advice to keep per-size `/tqNN-stop` commands.

## Concepts
- Hermes quick_commands
- bare keys
- hermes_cli/commands.py
- ruamel.yaml
- YAML configuration
- profile configuration

## Files
- `/Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md`

_Importance: 6 · Confidence: 1_
