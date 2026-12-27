---
type: CommandRun
title: Grep search for env_passthrough and secret_scope configuration
description: Post-tool-call observation from execute_code searching Hermes agent codebase
resource: agentmemory://observation/obs_mxymgjgn_7ffeb6f75bf9
tags: ["environment variable passthrough configuration", "secret scope management", "Hermes agent configuration", "commandrun"]
timestamp: 2026-12-22T11:30:00.455271+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

An execute_code tool ran multiple grep commands to investigate environment passthrough and secret scope configuration in the Hermes agent. Results show env_passthrough is configured as an empty list in config.yaml, and secret_scope.py contains the core scope management functions including set_secret_scope and reset_secret_scope. The _cmd_config_set and keys-settings results were truncated in the output.

## Facts
- Tool: execute_code, duration 6962ms, status ok, no error
- config.yaml line 1163: env_passthrough: [] (empty list)
- secret_scope.py defines: set_secret_scope, reset_secret_scope, current_secret_scope, current_secret_scope_home, build_profile_secret_scope, refresh_installed_secret_scope
- Searched files: ~/.hermes/config.yaml, ~/.hermes/hermes-agent/agent/secret_scope.py, ~/.hermes/hermes-agent/tools/environments/local.py, ~/.hermes/hermes-agent/hermes_cli/config.py, ~/.hermes/hermes-agent/apps/desktop/src/app/settings/keys-settings.tsx
- Search terms: env_passthrough, secret_scope, _cmd_config_set, keysCustom/Custom

## Concepts
- environment variable passthrough configuration
- secret scope management
- Hermes agent configuration

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/hermes-agent/agent/secret_scope.py`
- `~/.hermes/hermes-agent/tools/environments/local.py`
- `~/.hermes/hermes-agent/hermes_cli/config.py`
- `~/.hermes/hermes-agent/apps/desktop/src/app/settings/keys-settings.tsx`

_Importance: 5 · Confidence: 1_
