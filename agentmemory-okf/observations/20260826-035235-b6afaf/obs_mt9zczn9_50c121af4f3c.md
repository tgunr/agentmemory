---
type: FileRead
title: Turboquant MLX serving SKILL.md config conventions
description: Hermes skill file lines 185-244 (of 300)
resource: agentmemory://observation/obs_mt9zczn9_50c121af4f3c
tags: ["Hermes quick_commands bare key convention", "ruamel.yaml config editing", "LaunchAgent com.turboquant.serve", "model switch pattern (single resident model)", "turboquant-current-model marker", "fileread"]
timestamp: 2026-08-26T10:58:06.066474+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 6
confidence: 1
---
# Summary

Read lines 185-244 of the turboquant-mlx-serving SKILL.md, documenting Hermes quick_commands conventions, a bare-key dispatch bug root cause, multi-profile patching requirements, port alignment rules, ruamel.yaml editing approach, and the single-resident-model switch pattern using a generic LaunchAgent and current-model marker file.

## Facts
- File: /Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md
- Hermes strips leading / via cmd_name = cmd[1:] in hermes_cli/commands.py; quick_commands keys must be bare (tq08, tq14, tq27, tq-stop), never /tq08:
- Root cause of real bug: one profile had /tq08: and 7 of 9 profiles had no tq08 at all
- Machine has 9 profiles: ai, cc, default, develop, ollama, personal, ranch, shop, systems; all must be patched consistently
- Use single generic tq-stop (unloads current model + launchd plist), not per-size stop commands
- Provider api port must equal serve port; mismatch makes /model list model but unreachable
- Mass-edit 9 configs with ruamel.yaml: preserve_quotes=True, indent(mapping=2, sequence=4, offset=2)
- Switch pattern: only one model resident at a time on :8000; extend tq_switch.sh rather than separate ports
- Generic LaunchAgent com.turboquant.serve invokes turboquant-serve.sh reading ~/.hermes/turboquant-current-model marker; selects serve vs serve_vlm by path substring
- tq_switch.sh writes marker and launchctl loads plist; tq-stop unloads it; verified working (PID under com.turboquant.serve loads 8B/14B/27B)

## Concepts
- Hermes quick_commands bare key convention
- ruamel.yaml config editing
- LaunchAgent com.turboquant.serve
- model switch pattern (single resident model)
- turboquant-current-model marker

## Files
- `/Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md`

_Importance: 6 · Confidence: 1_
