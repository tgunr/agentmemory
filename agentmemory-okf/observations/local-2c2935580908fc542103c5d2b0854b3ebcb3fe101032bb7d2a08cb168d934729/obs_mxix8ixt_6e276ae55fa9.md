---
type: CommandRun
title: Inspected command registry and desktop slash registry script
description: Grep of hermes_cli/commands.py plus inspection of scripts/dump_desktop_slash_registry.py in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mxix8ixt_6e276ae55fa9
tags: ["CommandDef registry", "COMMAND_REGISTRY", "desktop slash registry", "registry synchronization", "CI check mode", "commandrun"]
timestamp: 2026-12-11T11:47:23.489198+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 3
confidence: 1
---
# Summary

The agent inspected the Hermes command registry to locate command definitions and understand the desktop slash-command registry sync flow. The discovered generator/test pair enforces that any command registry change is reflected in the committed desktop JSON, so edits to commands.py must be followed by regenerating that file.

## Facts
- Grep for CommandDef entries named "subgoal" or "heartbeat" in hermes_cli/commands.py produced no matching lines in the captured output.
- scripts/dump_desktop_slash_registry.py exists and is a bash wrapper that execs python3 via run-in-hermes-env, regenerating apps/desktop/src/lib/desktop-slash-registry.json from COMMAND_REGISTRY.
- The script's docstring states it must be run after changing any desktop= value or alias in hermes_cli/commands.py, otherwise tests/hermes_cli/test_desktop_slash_registry.py fails until the committed JSON matches.
- The script supports a --check mode that writes nothing and exits 1 when the committed JSON differs from the rendered registry, usable in CI without pytest.

## Concepts
- CommandDef registry
- COMMAND_REGISTRY
- desktop slash registry
- registry synchronization
- CI check mode

## Files
- `~/.hermes/hermes-agent/hermes_cli/commands.py`
- `~/.hermes/hermes-agent/scripts/dump_desktop_slash_registry.py`
- `~/.hermes/hermes-agent/apps/desktop/src/lib/desktop-slash-registry.json`
- `~/.hermes/hermes-agent/tests/hermes_cli/test_desktop_slash_registry.py`

_Importance: 3 · Confidence: 1_
