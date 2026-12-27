---
type: CommandRun
title: Inspected AgentMemory.initialize platform/local defaults
description: Ran sed on ~/.hermes/profiles/develop/plugins/agentmemory/__init__.py lines 226-245
resource: agentmemory://observation/obs_mxvxgwcs_27c92e6b13cc
tags: ["Python class initialization", "Hermes agent memory plugin", "platform detection", "commandrun"]
timestamp: 2026-12-20T14:14:54.410833+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 3
confidence: 1
---
# Summary

Inspected the initialize method of AgentMemory to understand how _platform and _local are set. The code shows platform defaults to "cli" and local mode is enabled for cli, oneshot, tui, desktop, and acp platforms. CWD resolution falls back to a terminal-scoped function when not explicitly provided.

## Facts
- self._platform defaults to "cli" via kwargs.get("platform") or "cli"
- self._local is True when platform is one of: cli, oneshot, tui, desktop, acp
- self._cwd falls back to scope_terminal_cwd() from agent.runtime_cwd if not provided
- session_id must be a non-empty string or ValueError is raised
- _base URL is validated; invalid raises ValueError(URL_ERROR)

## Concepts
- Python class initialization
- Hermes agent memory plugin
- platform detection

## Files
- `~/.hermes/profiles/develop/plugins/agentmemory/__init__.py`

_Importance: 3 · Confidence: 1_
