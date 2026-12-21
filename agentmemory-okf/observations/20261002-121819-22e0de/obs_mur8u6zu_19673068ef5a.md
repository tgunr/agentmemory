---
type: FileRead
title: Read CLI initialization mixin lines 195-234
description: hermes_cli/cli_init_mixin.py - API key, turn limits, and toolset setup
resource: agentmemory://observation/obs_mur8u6zu_19673068ef5a
tags: ["CLI initialization mixin", "configuration priority resolution", "toolset validation", "MCP server integration", "plugin toolset discovery", "fileread"]
timestamp: 2026-10-02T17:35:12.614009+00:00
source: agentmemory
session_id: 20261002_121819_22e0de
importance: 5
confidence: 1
---
# Summary

Read a section of the Hermes CLI initialization mixin showing how API keys, turn limits, run budgets, and toolsets are configured during startup. The code demonstrates layered configuration resolution (CLI > config > env > defaults) and defensive validation of toolsets against MCP servers and dynamically discovered plugins.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_cli/cli_init_mixin.py
- Lines read: 195-234 of 455 total lines; file size 27278 bytes; truncated, hint suggests offset=235 to continue
- Lines 195-197 validate OpenRouter API key format and set self.api_key from arg, _keys[0], or _keys[1]
- Lines 199-209 resolve max_turns with priority: CLI arg > agent config > root config > HERMES_MAX_ITERATIONS env var; uses resolve_turn_limit which accepts "none"/"unlimited" -> sys.maxsize
- Line 210 sets run_budget_seconds from CLI flag or agent config run_budget_seconds
- Lines 212-234 initialize enabled/disabled toolsets, validate against MCP server names and plugin toolset keys, report invalid toolsets via i18n message
- CLI_CONFIG is imported from cli module at runtime inside methods

## Concepts
- CLI initialization mixin
- configuration priority resolution
- toolset validation
- MCP server integration
- plugin toolset discovery

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_init_mixin.py`

_Importance: 5 · Confidence: 1_
