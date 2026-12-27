---
type: CommandRun
title: Inspected Hermes scripts and profile hook config
description: Ran shell checks for agent memory scripts and launchd-wrapper config
resource: agentmemory://observation/obs_mxvxyaun_f253d12bc66c
tags: ["Hermes agent memory", "shell grep exploration", "profile hooks", "launchd-wrapper config", "memory conversion scripts", "commandrun"]
timestamp: 2026-12-20T14:28:26.349896+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

The agent searched the local Hermes installation for existing memory-related scripts and profile hook configuration. The results show several memory conversion/helper scripts exist, but no matching launchd-wrapper or configured agentmemory startup hook was found in the checked locations.

## Facts
- Listing ~/.hermes/scripts matched am_to_basic_memory.py, am.py, okf_to_agentmemory.py, ollama-switch.sh, and swap-llamacpp-model.sh.
- Grep for iii --config or launchd-wrapper in ~/.hermes/scripts returned no matches.
- ~/.hermes/profiles/develop/hooks produced no output.
- Grep for agentmemory in ~/.hermes/profiles/develop/*.yaml with startup/hook/boot filters returned no output.
- Command exited 0 with duration_seconds 0.18 and captured 102 bytes of stdout.

## Concepts
- Hermes agent memory
- shell grep exploration
- profile hooks
- launchd-wrapper config
- memory conversion scripts

## Files
- `~/.hermes/scripts/am_to_basic_memory.py`
- `~/.hermes/scripts/am.py`
- `~/.hermes/scripts/okf_to_agentmemory.py`
- `~/.hermes/scripts/ollama-switch.sh`
- `~/.hermes/scripts/swap-llamacpp-model.sh`

_Importance: 4 · Confidence: 1_
