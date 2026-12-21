---
type: FileRead
title: Read commands.py bundle and agent command logic
description: /Users/davec/hermes-webui/api/commands.py lines 160-254
resource: agentmemory://observation/obs_mrxddidw_7771bed94fbc
tags: ["bundle slash commands", "skill bundles", "agent command execution allowlist", "Codex runtime switch", "config persistence", "fileread"]
timestamp: 2026-07-23T10:29:42.334244+00:00
source: agentmemory
session_id: 20260722_161423_6e28d6
importance: 5
confidence: 1
---
# Summary

Read the middle section of api/commands.py showing how bundle slash commands are resolved into invocation payloads and how agent-side runtime commands are executed, including the Codex runtime switch that modifies active profile config.

## Facts
- resolve_bundle_command expands a bundle slash command into backend invocation payload using _parse_slash_command
- resolve_bundle_command imports build_bundle_invocation_message and resolve_bundle_command_key from agent.skill_bundles
- resolve_bundle_command returns dict with name (bundle_key lstrip "/"), source "bundle", message, loaded_skills, missing_skills
- execute_agent_command runs narrow allowlist: reload-mcp, reload-skills, codex-runtime, credits
- _run_codex_runtime_command uses hermes_cli.codex_runtime_switch apply and parse_args with _CODEX_RUNTIME_LOCK
- _run_codex_runtime_command persists config via webui_config._save_yaml_config_file and reload_config

## Concepts
- bundle slash commands
- skill bundles
- agent command execution allowlist
- Codex runtime switch
- config persistence

## Files
- `/Users/davec/hermes-webui/api/commands.py`

_Importance: 5 · Confidence: 1_
