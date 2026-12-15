---
type: CommandRun
title: Search workspace_paths.py for CWD sentinels
description: Investigating path resolution and sentinel values in terminal backends
resource: agentmemory://observation/obs_mxnslhge_189ec15d39d1
tags: ["path resolution", "CWD sentinels", "terminal backends", "commandrun"]
timestamp: 2026-12-14T21:36:20.894935+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 4
confidence: 1
---
# Summary

The user ran a grep command to inspect how the terminal backend handles current working directory (CWD) sentinels and environment hints. This reveals the specific strings that trigger early exits in path resolution and the supported environment types.

## Facts
- _TERMINAL_CWD_SENTINELS contains: "", ".", "./", "auto", "cwd"
- _ENV_CLASS_NAME_HINTS includes local, ssh, docker, modal, and daytona
- _SSH_HOME_RETRY_AFTER is set to 30.0 seconds
- Path resolution logic uses these sentinels to return None when a raw path matches

## Concepts
- path resolution
- CWD sentinels
- terminal backends

## Files
- `/Users/davec/.hermes/hermes-agent/terminal_backends/workspace_paths.py`

_Importance: 4 · Confidence: 1_
