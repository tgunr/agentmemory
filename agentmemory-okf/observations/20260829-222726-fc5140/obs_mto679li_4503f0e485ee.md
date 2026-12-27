---
type: FileRead
title: Read TUI gateway dispatch helpers for plugins, bundles, and skills
description: methods_tools.py lines 503-552 of 1384
resource: agentmemory://observation/obs_mto679li_4503f0e485ee
tags: ["TUI gateway", "plugin command dispatch", "skill bundles", "skill commands", "skill scaffold projection", "fileread"]
timestamp: 2026-09-05T09:18:22.803999+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 2
confidence: 1
---
# Summary

A read of methods_tools.py exposed routing logic for plugin commands, skill bundles, and skill commands in the TUI gateway. Bundle and skill invocations are assembled into model-facing messages while UIs receive a separate display projection, with load or dispatch failures surfaced as error 4018. This is relevant for understanding slash-style command routing and rendering.

## Facts
- Read offset 503 with limit 50 from /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py; file is 1384 lines and 69,359 bytes, so output was truncated at line 552.
- Defines dispatch helpers for plugin commands (_dispatch_plugin), skill bundles (_dispatch_bundle), and skill commands (_dispatch_skill) in the TUI gateway.
- _bundle_key_for resolves a name through hermes_cli.commands.resolve_command first, then agent.skill_bundles.resolve_bundle_command_key, returning None on failure.
- _dispatch_bundle calls build_bundle_invocation_message with the bundle key, argument, session task id, and resolved platform; failures return error code 4018, and results include message, notice, and a display projection from _skill_scaffold_projection.
- Code comments state UIs render display rather than message, because the expanded body is model-facing scaffolding; _dispatch_skill builds /name invocation messages via agent.skill_commands.scan_skill_commands and build_skill_invocation_message.

## Concepts
- TUI gateway
- plugin command dispatch
- skill bundles
- skill commands
- skill scaffold projection

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 2 · Confidence: 1_
