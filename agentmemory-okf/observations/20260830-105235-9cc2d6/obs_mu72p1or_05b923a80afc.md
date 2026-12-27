---
type: FileRead
title: Read quick command and plugin dispatch logic in gateway/run_inbound.py
description: Lines 1020-1075 of gateway/run_inbound.py in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mu72p1or_05b923a80afc
tags: ["quick commands", "slash command dispatch", "plugin command handler", "alias expansion", "exec quick command", "skill bundle rewrite", "command access control", "fileread"]
timestamp: 2026-09-18T14:47:51.240336+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 3
confidence: 1
---
# Summary

Inspected lines 1020-1075 of gateway/run_inbound.py to understand how the gateway handles user-defined quick commands, plugin slash commands, and skill bundle rewrites. The code shows that exec-type quick commands run shell commands directly in the gateway process and that access control was added to prevent unregistered quick commands from bypassing policy (issue #44727). This matters because it reveals the command dispatch pipeline and security boundaries for slash commands before any LLM or skill execution occurs.

## Facts
- Quick commands bypass the agent loop and make no LLM call; they are slash capabilities not present in the command registry.
- Quick command types include "exec" (runs a shell command in the gateway process) and "alias" (expands to another command via _hm_expand_alias_quick_command).
- Access control for quick commands is enforced via _check_slash_access(source, command) before dispatch, addressing gap #44727 where registry-unknown quick commands reached the dispatch sink unchecked.
- Underscores in command names normalize to hyphens so Telegram's underscored autocomplete matches plugin commands registered with hyphens.
- Plugin-registered slash commands are dispatched through hermes_cli.plugins.get_plugin_command_handler, with coroutine results awaited.
- The _hm_bundle_slash_rewrite method rewrites /<bundle> to a bundle invocation message; skill bundles take precedence over individual skill commands, mirroring CLI dispatch.

## Concepts
- quick commands
- slash command dispatch
- plugin command handler
- alias expansion
- exec quick command
- skill bundle rewrite
- command access control

## Files
- `~/.hermes/hermes-agent/gateway/run_inbound.py`

_Importance: 3 · Confidence: 1_
