---
type: FileRead
title: `/route` CLI dispatch in Hermes shells out to router.py
description: Reference doc explaining how the Hermes CLI dispatches /route and why user confusion occurs
resource: agentmemory://observation/obs_mt2zsmyz_3e06c603c411
tags: ["Hermes CLI dispatch", "model selection routing", "subprocess argv invocation", "slash command registry", "/model picker vs command", "fileread"]
timestamp: 2026-08-21T13:35:52.900141+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 7
confidence: 1
---
# Summary

The reference document explains the dispatch chain for the /route slash command in Hermes: the CLI in hermes-agent/cli.py shells out to the skill's scripts/router.py with the prompt as a plain argv element and only prints the recommendation. This matters because /route does not switch models and missing autocomplete or broken invocations usually trace to the CLI handler or the user misreading the advisory, not the routing logic.

## Facts
- `/route` is not a free shell command; it is dispatched from hermes-agent/cli.py (Hermes core repo, not the skill) via the process_command branch when canonical == "route".
- The CLI runs python3 on a fixed path (~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py), passing the prompt as the final argv element with no shell=True and no quoting wrapper, capture_output=True, timeout=30, then prints the script stdout.
- The CLI only prints stdout and does NOT apply the model; /route is advisory only. TUI/CLI use /model <provider>/<model> directly, while desktop /model is a picker command that opens a model overlay and does not accept a provider/model argument (use the status bar model indicator instead).
- COMMAND_REGISTRY in hermes_cli/commands.py is the source of truth for /route autocomplete/slash menus; a quick_commands: route block in config.yaml alone is insufficient.
- The CLI uses a fixed path string with no profile-aware resolution, so editing scripts/router.py takes effect immediately because the CLI shells out fresh on every /route call (no reload needed).
- Reproduction sequence: run python3 ~/.hermes/skills/.../router.py "<prompt>" directly; if the script works but /route fails, the bug is upstream in the CLI handler (shell quoting, autocomplete, or model switching) or the user ignored the advisory; if the script returns a wrong route, patch router.py and re-run.
- Common reports: "/route picked a model" usually means the user ignored the advisory because their session model was already set; missing autocomplete entry points at COMMAND_REGISTRY; "edited router but behavior unchanged" points to a shadow copy or wrong path.

## Concepts
- Hermes CLI dispatch
- model selection routing
- subprocess argv invocation
- slash command registry
- /model picker vs command

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/references/cli-dispatch.md`
- `hermes-agent/cli.py`
- `hermes_cli/commands.py`
- `scripts/router.py`

_Importance: 7 · Confidence: 1_
