---
type: Observation
title: Updated hermes-slash-command-dispatch skill documentation
description: skill_manage applied 18 patches to references/dispatch-paths.md
resource: agentmemory://observation/obs_mu6z4zt8_15951d7da9a9
tags: ["hermes-slash-command-dispatch", "quick command argument substitution", "dispatch paths", "observation"]
timestamp: 2026-09-18T13:08:16.840057+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 5
confidence: 1
---
# Summary

The skill_manage tool applied 18 successful patches to update the hermes-slash-command-dispatch skill documentation. The changes correct file path references (notably gateway/run.py moved to gateway/run_inbound.py) and clarify that user argument substitution uses a single shared helper rather than per-path duplicated logic.

## Facts
- 18 patch operations applied to skill "hermes-slash-command-dispatch", all successful
- Corrected dispatch file path from gateway/run.py to gateway/run_inbound.py
- Three dispatch paths must be patched: cli.py, gateway/run_inbound.py, tui_gateway/methods_tools.py
- Argument substitution ($1/$@) lives once in shared helper hermes_cli/quick_command_args.py (substitute_quick_command_args)
- Each path imports and calls substitute_quick_command_args at its exec site; logic is not duplicated per path

## Concepts
- hermes-slash-command-dispatch
- quick command argument substitution
- dispatch paths

## Files
- `references/dispatch-paths.md`
- `hermes_cli/quick_command_args.py`
- `gateway/run_inbound.py`
- `tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
