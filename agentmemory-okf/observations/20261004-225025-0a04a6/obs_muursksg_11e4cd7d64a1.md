---
type: CommandRun
title: Hermes Python path verification across three environments
description: Ran launchctl-booted diagnostic comparing venv313, pyenv313base, and agentvenv311 sys.path and yaml imports
resource: agentmemory://observation/obs_muursksg_11e4cd7d64a1
tags: ["Python venv / pyenv environment diagnostics", "sys.path and site-packages resolution", "editable install path hook (__editable__.hermes_agent.finder.__path_hook__)", "launchctl bootstrap gui plist", "hermes-agent runtime Python", "commandrun"]
timestamp: 2026-10-05T04:49:08.413967+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

Executed a multi-environment Python diagnostic to compare how Hermes agent resolves site-packages and yaml across venv, pyenv, and the dedicated agent virtualenv. The result confirms yaml imports successfully in venv313 and agentvenv311 but fails in the base pyenv313 environment, and shows differing hermes_agent editable install versions (0.20.0 vs 0.21.5) with distinct runtime path hooks. Output was written to /tmp/hermes-path-result.json.

## Facts
- Command cleaned temp files, bootstrapped /tmp/local.hermes.verify.path.plist via launchctl, polled for /tmp/hermes-path-result.json up to 60s, result appeared after ~2s
- venv313: Python 3.13.2 at /Users/davec/.venv/bin/python3, yaml import OK, hermes_agent 0.20.0 editable path hook present, venv site-packages in path
- pyenv313base: Python 3.13.2 at /Users/davec/.pyenv/versions/3.13.2/bin/python3.13, yaml ModuleNotFoundError, user site enabled, no hermes-agent path hook
- agentvenv311: Python 3.11.15 at /Users/davec/.hermes/hermes-agent/venv/bin/python3, yaml import OK, hermes_agent 0.21.5 editable path hook, uses .hermes-runtime python generation-1785849147 cpython-3.11-macos-aarch64-none
- Diagnostic wrote /tmp/hermes-path-result.json; exit code 0
- Command required security approval: blocked nested executable body could not be resolved (grouped/dynamic shell value)

## Concepts
- Python venv / pyenv environment diagnostics
- sys.path and site-packages resolution
- editable install path hook (__editable__.hermes_agent.finder.__path_hook__)
- launchctl bootstrap gui plist
- hermes-agent runtime Python

## Files
- `/tmp/hermes-path-result.json`
- `/tmp/hermes-path.out.log`
- `/tmp/hermes-path.err.log`
- `/tmp/local.hermes.verify.path.plist`

_Importance: 5 · Confidence: 1_
