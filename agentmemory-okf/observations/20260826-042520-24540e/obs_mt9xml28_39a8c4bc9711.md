---
type: CommandRun
title: Checked hermes-webui locations and .hermes submodule status
description: Terminal command run to inspect webui directories and git submodules
resource: agentmemory://observation/obs_mt9xml28_39a8c4bc9711
tags: ["git submodules", ".gitmodules", "hermes-webui", "commandrun"]
timestamp: 2026-08-26T10:09:34.490046+00:00
source: agentmemory
session_id: 20260826_042520_24540e
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to locate hermes-webui directories and inspect the .hermes git submodules. Found that ~/hermes-webui exists but ~/.hermes/hermes-webui does not. The .hermes repo has one submodule (hermes-agent) tracked at a specific commit, and several webui-related logs/scripts exist under .hermes.

## Facts
- /Users/davec/hermes-webui exists (drwxr-xr-x@, 48 items, Aug 5 07:59)
- /Users/davec/.hermes/hermes-webui does not exist
- webui-related files under /Users/davec/.hermes: logs/webui*.log, scripts/webui-watchdog.sh, webui directory, webui_password.txt
- /Users/davec/.hermes/.gitmodules declares submodule "hermes-agent" at https://github.com/tgunr/hermes-agent.git
- hermes-agent submodule status: +3c3f0c841796c9241fae0422f4db6ab8e0e246b9 (v2026.8.19-739-g3c3f0c8417)

## Concepts
- git submodules
- .gitmodules
- hermes-webui

## Files
- `/Users/davec/hermes-webui`
- `/Users/davec/.hermes/.gitmodules`
- `/Users/davec/.hermes/webui`
- `/Users/davec/.hermes/webui_password.txt`

_Importance: 5 · Confidence: 1_
