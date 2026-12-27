---
type: CommandRun
title: Config args_hint converted to string; fork command and prompt cache locations identified
description: Ran in /Users/davec/.hermes and hermes-agent directory
resource: agentmemory://observation/obs_muwf0ibt_14ec55ec8bc9
tags: ["YAML configuration", "CLI command aliases", "system prompt caching invalidation", "commandrun"]
timestamp: 2026-10-06T08:26:55.815141+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 5
confidence: 1
---
# Summary

Converted the audit-context args_hint in ~/.hermes/config.yaml from YAML list notation to a quoted string and verified the config still parses with 30 quick commands. Then searched the hermes-agent codebase to locate the /fork command alias and all places that invalidate the cached system prompt.

## Facts
- Modified /Users/davec/.hermes/config.yaml: changed audit-context args_hint from list form '[repo-path]' to string form '"[repo-path]"'
- YAML config loads successfully; quick_commands contains 30 entries; audit-context args_hint is now '[repo-path]' string
- /fork command exists as alias on Session command in hermes_cli/commands.py:103 with args_hint="[--here] [name]"
- System prompt cache invalidation occurs at agent/agent_runtime_helpers.py:2379 and agent/system_prompt.py:824, 825, 858

## Concepts
- YAML configuration
- CLI command aliases
- system prompt caching invalidation

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/commands.py`
- `/Users/davec/.hermes/hermes-agent/agent/agent_runtime_helpers.py`
- `/Users/davec/.hermes/hermes-agent/agent/system_prompt.py`

_Importance: 5 · Confidence: 1_
