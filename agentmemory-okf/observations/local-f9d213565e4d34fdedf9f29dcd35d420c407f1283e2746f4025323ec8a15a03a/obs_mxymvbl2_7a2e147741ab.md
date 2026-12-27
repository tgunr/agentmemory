---
type: CommandRun
title: Searched hermes-agent codebase for env_passthrough patterns
description: Ran grep queries via terminal tool to trace env_passthrough, credential save, youtube, and build_env references
resource: agentmemory://observation/obs_mxymvbl2_7a2e147741ab
tags: ["env_passthrough", "terminal.env_passthrough", "client_env_passthrough", "configuration defaults", "commandrun"]
timestamp: 2026-12-22T11:41:30.086997+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

Executed a code snippet that grepped the hermes-agent codebase for env_passthrough and related patterns. Found env_passthrough is a configuration key used across session client env, compatibility mappings, config defaults, gateway workers, slash commands, kanban dispatch, SSH workspace FS, and speech transcription. The output was truncated, so youtube and build_env results are not confirmed.

## Facts
- Tool execute_code ran 4 grep commands against ~/.hermes/hermes-agent with 9182ms duration, status ok, no error
- env_passthrough referenced in agent/session_client_env.py (CONFIG_KEY = 'client_env_passthrough'), hermes_agent/compat/moves.py (maps tools.env_passthrough to terminal_backends.env_passthrough), hermes_cli/config_defaults.py (defaults [] for both env_passthrough and client_env_passthrough)
- env_passthrough also appears in gateway/session_managed_worker.py, gateway/slash_commands_session.py, hermes_cli/kanban_db_dispatch.py, hermes_cli/ssh_workspace_fs.py, speech/transcription/command.py, speech/command_provider.py
- grep for save_provider_env_credential, youtube, and build_env patterns did not return visible matches in the truncated output
- task_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a

## Concepts
- env_passthrough
- terminal.env_passthrough
- client_env_passthrough
- configuration defaults

## Files
- `/home/davec/.hermes/hermes-agent/agent/session_client_env.py`
- `/home/davec/.hermes/hermes-agent/hermes_agent/compat/moves.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py`
- `/home/davec/.hermes/hermes-agent/gateway/session_managed_worker.py`
- `/home/davec/.hermes/hermes-agent/gateway/slash_commands_session.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/ssh_workspace_fs.py`
- `/home/davec/.hermes/hermes-agent/speech/transcription/command.py`
- `/home/davec/.hermes/hermes-agent/speech/command_provider.py`

_Importance: 5 · Confidence: 1_
