---
type: CommandRun
title: Bootstrap check fails: yaml module missing in all tested Python interpreters
description: Terminal command run in /Users/davec/hermes-webui
resource: agentmemory://observation/obs_muups09i_c3bacfdbc254
tags: ["Python venv", "ModuleNotFoundError", "bootstrap agent discovery", "security scan auto-approval", "commandrun"]
timestamp: 2026-10-05T03:52:42.578236+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command was run to verify the bootstrap environment. Every tested Python interpreter lacked the yaml module, causing import failures, and the bootstrap helper could not confirm a working launcher Python (_python_can_run_webui_and_agent returned False) because find_agent_dir returned None. The command triggered a HIGH security scan flag for nested shell execution but was auto-approved.

## Facts
- Three Python interpreters tested: /Users/davec/.venv/bin/python3, /Users/davec/.hermes/hermes-agent/venv/bin/python3, /Users/davec/hermes-webui/.venv/bin/python3
- All three failed with ModuleNotFoundError: No module named 'yaml' when importing yaml and from run_agent import AIAgent with PYTHONPATH=/Users/davec/.hermes/hermes-agent
- bootstrap.find_agent_dir() returned None
- bootstrap.discover_launcher_python(ad) resolved to /Users/davec/hermes-webui/.venv/bin/python
- bootstrap._python_can_run_webui_and_agent(/Users/davec/.venv/bin/python3, ad) returned False
- Command was flagged by security scan (HIGH: nested executable body could not be resolved; nested command analysis incomplete) and auto-approved by smart approval

## Concepts
- Python venv
- ModuleNotFoundError
- bootstrap agent discovery
- security scan auto-approval

## Files
- `/Users/davec/hermes-webui`
- `/Users/davec/.hermes/hermes-agent`
- `/Users/davec/hermes-webui/.venv/bin/python3`

_Importance: 5 · Confidence: 1_
